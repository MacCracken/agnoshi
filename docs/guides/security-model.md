# Security Model Deep Dive

This guide explains how agnsh protects the user and system.

## Threat Model

**In scope:**
- User accidentally running destructive commands
- AI misinterpreting intent and running dangerous commands
- Command injection via malicious natural language input
- Audit log tampering
- Privilege escalation via crafted inputs
- Terminal escape sequences manipulating approval UI
- Path traversal
- Symlink attacks on state files

**Out of scope:**
- Kernel exploits (covered by AGNOS at the kernel layer)
- Physical access to the machine
- Malicious Cyrius compiler (covered by Cyrius bootstrap chain)
- Compromised LLM gateway (runs as a separate process; agnsh treats its
  output as untrusted)

## Defense Layers

### 1. Classification

Every command maps to one of six `PermissionLevel` values. The classifier
in `src/permissions.cyr:analyze_command_permission` uses
**basename extraction** via `src/sanitize.cyr:get_command_basename`:

```
/usr/bin/dd    -> basename("dd")    -> BLOCKED
./rm           -> basename("rm")    -> ADMIN (or BLOCKED with dangerous flags)
../bin/chmod   -> basename("chmod") -> BLOCKED
ls             -> basename("ls")    -> READ_ONLY
```

This prevents path-based bypass of the blocklist.

### 2. Argument Sanitization

User-controlled strings reaching `execve` must pass `is_safe_arg`
(cstring-typed) or `safe_arg_in_str` (Str-typed; for parser-extracted
values). The two-variant split is required because Cyrius distinguishes
`cstring` (null-terminated) and `Str` (fat-pointer) types and the wrong
helper on the wrong type causes silent runtime fallthroughs — see
[ADR-006](../adr/006-cstr-str-dispatch-discipline.md) for the discipline.

```cyrius
# Cstring caller (permissions module compares against literal cmd names):
if (is_safe_arg(arg_cstring) == 0) { return translate_unknown(intent); }

# Str caller (translator-side; receives parser-extracted Str):
if (safe_arg_in_str(load64(intent + 8)) == 0) { return translate_unknown(intent); }
```

Rejected characters: `; | & $ ( ) < > ` ` \n`

For paths, `is_safe_path` / `safe_path_in_str` additionally rejects `..`
(traversal). Both were fused into a single pass in 1.9.6 — the verdict is
unchanged, they are just no longer four traversals of the same string.

⚠ **The lint shield does not "enforce the cstring-vs-Str dispatch"** — it cannot.
`scripts/lint-cstr-str.sh` matches seven specific textual antipatterns (A–G):
literal arguments to Str-typed helpers, cross-arch-broken raw syscalls,
static-buffer escape, unchecked `sys_chmod`, `strlen` inside an `_in_str` body,
and `str_data()` handed to a path-taking syscall. Its known blind spot is a
cstring carried in a **variable**, which is invisible to the literal-matching
categories — that is precisely how the dead SHELL_COMMAND classifier (1.9.1)
and the `audit_format_table` defect (1.9.8) both passed a clean lint run. **A
green shield is not proof.**

### 3. rm Flag Parsing

The rm classifier parses every argument to detect dangerous flags even
when combined or reordered:

- Long form: `--recursive`, `--force`, `--no-preserve-root`
- Short form: per-character scan for `r`, `f`, `R` in any `-` prefixed arg
- `--` (end-of-flags marker): always flagged as dangerous

### 4. Approval UI Hardening — ✅ Active since 2.1.3

Since 2.1.3 an approval-tier natural-language line asks before it runs
([ADR-011](../adr/011-approval-gated-exec.md)).

- **The prompt** (`ApprovalManager_request`, `src/approval.cyr`) writes to stderr. It strips control
  bytes from the line it shows (`strip_control_chars`), so a file name carrying an ESC sequence
  cannot restyle or reposition what the user is approving.
- **Its answer** is one line read through `read_line`, so a typed-ahead line is not lost. `y` or `Y`
  approves, and everything else declines. EOF (no answer) and, on a Linux host, 300 seconds with no
  line (timed out) decline too.
- **The mode-gate confirmation** (`verb_confirm`, `src/sanitize.cyr`) strips control bytes the same
  way since 2.1.3. Until then it wrote the action straight to the terminal. `is_safe_path` rejects
  shell metacharacters and traversal but not control bytes, so that was a real, if narrow, gap.

### 5. Audit Log Integrity

`AuditEntry_to_json` manually builds the JSON using `json_escape` for every
string field. Quotes, backslashes, newlines, tabs, and control chars are
all escaped. Crafted input cannot terminate a string early and inject
fake fields.

⚠ **Escaping alone was not enough.** Until 1.9.1 bytes ≥ 0x80 were copied through
unvalidated, so a single high byte made the record invalid UTF-8 and therefore
invalid JSON — and on a whole-file parse one poisoned line takes the entire log
down with it, which an actor whose own entry would read `rejected_safety` could
trigger deliberately. UTF-8 is now **validated**: well-formed sequences pass
byte-exact (so `café` stays `café` rather than becoming mojibake), invalid bytes
become U+FFFD, and overlongs and surrogates are rejected.

**What is recorded.** Two disjoint label sets, so one `select` separates them:

- *parse-time* (the shell's decision): `proposed`, `needs_approval`, `blocked`,
  `rejected_safety`, `needs_llm`, `needs_exec`
- *exec-time* (what it actually did, 1.9.2): `launched`, `executed`, `failed`,
  `error`, `denied`, and since 2.1.3 `approved` and `timed_out` — each with an
  `exit_code` field (JSON `null` when none applies)

A `launched` record is written **before** the child starts, so a program that
hangs, kills the shell, or reboots the machine still leaves a trace — a
`launched` with no matching outcome *is* the signal. Refusals are recorded too,
with `"approved":0`. `>` refuses to truncate the audit log or the history file.

⛔ **On agnos, none of that held before 1.9.14.** agnos before 1.58.0 ignores `AO_APPEND`
(`ext2_open` starts every file at position 0), and the writer relied on it, so
each record was written at offset 0 over the previous one. Measured in QEMU on
agnos 1.57.5 with `scripts/agnos-qemu-test.py`: a session that wrote six
records left one complete record on disk — the last — plus the torn tails of
longer ones. The writer now seeks to the end on agnos before writing, and refuses to
write if the seek fails (a lost record is recoverable; one written over the log
is not). Linux hosts were never affected — `O_APPEND` is honoured there.

### 6. Checkpoint / Undo — ✅ checkpoint since 2.1.3, `undo` since 2.1.4

The checkpoint store (`src/checkpoint.cyr`, rewritten in 2.0.3 —
[ADR-009](../adr/009-checkpoint-store.md)) runs before every approved natural-language remove or move
(2.1.3, [ADR-011](../adr/011-approval-gated-exec.md)). It runs before the prompt, so a file it cannot
save refuses the command unasked, and a declined or failed command leaves no checkpoint behind.
The **`undo`** builtin (2.1.4, `nl_undo`) restores the newest group, newest entry first. An entry
whose path is taken now stays in the store with its reason, and `undo` exits 1. `cp` onto an
existing file and typed shell lines are not checkpointed, so `undo` cannot reverse them.

What the store guarantees:

- **A folder of its own** — `$XDG_STATE_HOME/agnoshi/checkpoints/` (default
  `~/.local/state/agnoshi/checkpoints/`; `/.agnsh_checkpoints/` on AGNOS), under
  the report folder's rules: on a Linux host 0700, and refused unless it is a real
  directory you own that nobody else can write; on AGNOS 0755, because `mkdir`
  takes no mode there.
- **Entries created 0600**, exclusively and never through a symlink, and removed
  again if their write fails.
- **Only regular files are saved**, up to 64 MiB. The source is opened read-only,
  non-blocking and without following a symlink, then re-checked on the descriptor.
  A directory, symlink, device or larger file is refused, and the command with it.
- **A restore never overwrites.** It creates exclusively, never through a symlink,
  and drops setuid, setgid and sticky from the saved permission bits.
- **The newest 100 groups are kept**, one group per command.

### 7. Privilege Escalation — ✅ `sudo -n` after an approval, since 2.1.3

An **approved ADMIN natural-language line** on a Linux host runs as `<sudo> -n <line>`
(`security_sudo_line`, `src/security.cyr`).
- **sudo is re-verified** as root-owned at the moment of escalation (`verify_sudo_path`), not trusted
  from the session's start.
- **`-n` means agnsh never collects a password**: a sudo that needs one fails, and the outcome
  record says `failed`.
- **The line goes through the one host launcher** (`host_exec`), with agnsh's environment.
  `execute_with_privileges` and `execute_command`, its second, empty-environment launcher, are
  deleted.
- **Nothing else invokes sudo.** A restricted session (root) runs no natural-language line, so it
  never escalates.
- **agnos** has no sudo and no uid model, so an approved ADMIN line runs there as agnsh does.

### 7a. Restricted sessions — root on a Linux host — ✅ Active since 2.0.2

The other half of `src/security.cyr` is live. agnsh running as root on a Linux
host (uid or euid 0) is **restricted**: it reports every natural-language line
and runs none of them, whatever the tier and the mode ([ADR-008](../adr/008-nl-exec-contract.md)
§ 1, amended in 2.0.2). An AI-proposed command never runs as root there. The
user's own shell lines still run, with the BLOCKED confirmation as before. `-c`
exits 126 (`running as root (restricted)`), the interactive shell warns once
before its first prompt, and the audit log records the refusal — the parse-time
`proposed`, then an exec `denied`.

AGNOS is never restricted: it has no Unix uid model (`getuid` is 0 for everyone)
and gates privilege per action, so the check is compiled out there (CHANGELOG
1.8.4) and agnos builds no context at all.

### 7b. Child environment — what actually happens

Neither target uses the documented whitelist (`build_safe_env` exists in
`src/sanitize.cyr` and has **no caller anywhere**). The two real behaviours:

- **Host** (`run`, barewords and NL execution, all through `host_exec`): the
  child **inherits agnsh's environment**, since 2.0.0 (ADR-008 § 3). Until then
  the host `run` passed an empty one (`lib/process.cyr`'s `_exec3`, a NULL
  `envp`); this section still said so until 2.0.2.
- **AGNOS**: the child **inherits agnsh's entire environment**, deliberately —
  `sh_build_env_blob` walks agnsh's own envp and passes it on, clamped to
  ≤1024 B / ≤16 entries. This is the 1.7.0 env-inheritance feature. `PWD` and
  `OLDPWD` are agnsh's own since 2.2.0 and follow `cd`; the rest is what agnsh was
  started with, which at boot is the seed `HOME=/`. There is little to
  inherit — but it is inheritance, not filtering.

### 8. Terminal Input Paths

- Commit messages checked for leading `-` (flag injection). ✅ **Active** — and
  note this guard was *inert* until 1.9.1: it was cstring-typed while the parser
  handed it a `Str`, so `git commit -m -oh-no-a-flag` was accepted. It now uses
  the ADR-006 `_in_str` twin.
- ⚠ Git branch name from `.git/HEAD` — the guard exists
  (`safe_branch_name_in_str`, itself fixed in 1.9.8 for the same Str/cstring
  reason) but its only caller is `src/prompt.cyr`, which is **not compiled**.
  The live prompt renders no branch at all.
- ⚠ Usernames from `/etc/passwd` — `is_safe_username`'s only caller is
  `security_get_username_safe` (`src/security.cyr`, compiled since 2.0.2). It
  runs only when `SecurityContext_username` is first called, and nothing in the
  binary calls that yet: agnsh never reads `/etc/passwd`.

## File Permissions

| File | Mode | Why |
|------|------|-----|
| `~/.agnsh_history` | 0600 | Contains command history — may reveal secrets |
| `~/.agnsh_audit.log` | 0600 | Forensic record — tampering breaks investigations |
| `~/.local/state/agnoshi/checkpoints/` | 0700 / entries 0600 | Created by the first approved NL remove or move (2.1.3) |
| `/usr/local/bin/agnsh` | 0755 | Binary — exec, not writable by users |

As of 1.9.4 the history and the audit log are created **0600 at open** (not
chmod'd afterwards — that sequence was itself a race), opened `O_NOFOLLOW`, and the audit log's mode is
**re-asserted on every open** rather than only at creation: a log made under a
looser umask, restored from a backup, or copied into place used to keep whatever
mode it had, indefinitely. The history save repairs an existing file's mode the
same way. Since 1.9.15 both repairs go through the **open descriptor**
(`fchmod`): a path chmod issued after the `O_NOFOLLOW` open followed a symlink
swapped in between the two calls, re-permissioning whatever it pointed at.
agnos keeps the mode a file is created with since 1.57.18, so agnsh's files are
0600 there as well (0644 on an older kernel). It has no call that changes a mode, so
nothing repairs one there. Its `mkdir` takes no mode either: the report and checkpoint
folders are 0755 on agnos.

⚠ **The audit log's path is overridable in-process, by design.**
`audit_path_override_set` (`src/statepaths.cyr`, 1.9.10) redirects it. It exists
because the audit writers resolve their own destination — so before it, a test
had no file to read back and the six functions that write the security log had
**no assertion of any kind**. They now have assertions on record *content*.

The reason this is not a hole, stated rather than assumed: **nothing in the shell
calls the setter.** Cyrius has no dynamic dispatch, no reflection and no
call-by-name, so a function with no call site is unreachable from any
input-driven path — an attacker with control of a command line cannot get to it.
`scripts/lint-cstr-str.sh` **Category H** fails the build if any file under
`src/` other than the definition site so much as names it, which is what stops a
future edit from quietly turning a test hook into a runtime redirect. The
override is per-process and cannot persist between runs.

⚠ **When `$HOME` is unset** these fall back to `/tmp/agnsh_history.<uid>` and
`/tmp/agnsh_audit.log.<uid>`. The uid qualifier (1.9.4 — they were previously
fixed, shared names) removes the collision between users on a multi-user host and
the pre-creation race in which another user creates the file first and thereby
owns your audit trail. **It does not make `/tmp` a safe home for an audit log**:
a same-uid process is unaffected, and the directory is still world-writable. Treat
the fallback as degraded operation for a broken environment, not a supported
configuration.

## What Can Still Go Wrong

**Things agnsh cannot prevent:**

- ⚠ **A caveat about `mode human`**: it does **not** hand the user a raw shell
  and does not disable classification. What it changes is that program launches
  gain a confirmation prompt (`mode_needs_confirm` covers `human` and `strict`).
  Every mode still classifies, still reports risk, and still audits.
- Alias expansion — ⚠ `src/aliases.cyr` is **not compiled**, so neither the risk
  nor the metacharacter mitigation described in earlier revisions of this guide
  exists today.
- **Typed shell lines skip the permission tiers.** The natural-language path
  enforces its classification: SAFE and READ_ONLY run (2.0.0), and the higher
  tiers run only after an approval (2.1.3). A user who types a program's name or
  `run /abs/path` is gated by `is_safe_path`, the mode confirmation, and — for a
  line the classifier calls BLOCKED — a confirmation in every mode (ADR-008). The
  other tiers do not gate typed lines: they are the user's own commands, and
  gating them would stop agnos's kriya file verbs.
- Race conditions between permission check and execution (TOCTOU) if the
  filesystem is mutated by another process. Full TOCTOU protection would
  require inode-locking at the kernel layer.

**Hardening items from the 2026-05-11 audit — current status** (that audit
deferred them "to v1.4.0"; both were in fact closed in the 1.9.x arc):

- **Symlink races on state-file open** — ✅ **CLOSED on x86_64 in 1.9.1;
  on aarch64 and agnos only in 1.9.13.**
  `~/.agnsh_audit.log` and `~/.agnsh_history` are opened with
  `O_NOFOLLOW`, and the history file is created 0600 **at open** rather
  than being chmod'd afterwards (the old create-then-chmod sequence was
  itself a race). Exploit before the fix was worse than originally
  described: `sys_chmod` followed the symlink too, so a pre-placed link
  meant a *write plus re-permission* of an arbitrary user-owned file —
  and for the history file, which opens `O_TRUNC`, a lossy **rewrite** of it.
  ⛔ **The 1.9.1 "correction" that stood here was itself wrong, and it
  shipped.** Before 1.9.1 this guide said `O_NOFOLLOW` "differs per arch —
  `0o400000` on x86_64, `0o100000` on aarch64". That was right: x86_64 uses
  the `asm-generic/fcntl.h` set, and arm64 overrides four flags in
  `arch/arm64/include/uapi/asm/fcntl.h`, where `O_NOFOLLOW` is `0o100000`
  (32768) and `0o400000` (131072) is `O_LARGEFILE`. 1.9.1 replaced that
  with "neither x86_64 nor aarch64 overrides it", pinned 131072 for both,
  and said not to reintroduce a per-arch split — so every aarch64 release
  from 1.9.1 to 1.9.12 opened both state files with `O_LARGEFILE` and **no**
  `O_NOFOLLOW`, and the race stayed fully open there. Reproduced under
  `qemu-aarch64` in 1.9.13 (a planted symlink was appended to, truncated
  and chmod'd 0600) and fixed by taking the stdlib's per-target
  `O_NOFOLLOW` (cyrius ≥ 6.6.4). CI now runs both test suites on aarch64
  under qemu-user, including a planted-symlink test. On **agnos**,
  `file_open` maps the bit to `AO_NOFOLLOW` since cyrius 6.6.4, which the
  kernel honours from agnos 1.56.53; before that it was dropped. The last
  write path without it, the `>` redirect target's raw open in
  `run_agnos.cyr`, gained `AO_NOFOLLOW` in 1.9.14: in QEMU on agnos 1.57.5,
  `echo pwned > /redir-link` wrote through a planted symlink into its target
  before the fix and is refused (`cannot open redirect target`) after it.
- **chmod-failure logging** — ✅ **superseded in 1.9.4.** The chmod is no longer
  the primary protection: a new history file is created **0600 at open**, and the
  audit log's mode is re-asserted on every open. A failed chmod now only matters
  for a file that already existed with looser permissions, and it still emits an
  operator-visible stderr warning in both cases.

## Forward Shield (v1.3.1)

The v1.3.1 P(-1) audit added `scripts/lint-cstr-str.sh`. It now covers **seven**
bug categories (A–G) — Category F (`strlen` inside an `_in_str` body) landed in
v1.3.3 and Category G (`str_data()` handed to a path-taking syscall) in 1.9.1.
Category **H** (1.9.10) is not a string bug: it keeps the audit log's test override
out of `src/`. The next free letter is **I**.

⚠ **Read the blind spot before trusting a green run**: categories A/B match only
a **literal** argument, so a cstring carried in a *variable* is invisible. That
is exactly how the dead SHELL_COMMAND classifier (1.9.1) and the
`audit_format_table` defect (1.9.8) both survived a clean lint.

The original five categories: Str-typed fns with cstring arg
(1st position × 5 + 2nd position × 3), cross-arch-broken raw syscalls
(SYS_OPEN / CHMOD / STAT × 3), static-buffer escape via `str_from(&buf)`
(× 2), unchecked `sys_chmod` return (× 1). Together they catch the
seven distinct bug variants that surfaced over v1.2.0/v1.3.0 at lint
time — each previously took a probe / SIGSEGV / first-use crash to
discover. See [ADR-006](../adr/006-cstr-str-dispatch-discipline.md) for
the operational rules, and [`docs/audit/2026-05-11-pminus1.md`](../audit/2026-05-11-pminus1.md)
for the full audit pass.

## Incident Response

If you suspect the audit log has been tampered with:

1. Check file modification times vs the `timestamp` fields
2. Verify file permissions (should be 0600)
3. JSON-parse each line — malformed lines indicate tampering or disk error
4. Compare against system audit (`auditd`) if available

## Reporting Vulnerabilities

See SECURITY.md — email the maintainers rather than opening a public issue.
