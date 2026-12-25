# Architecture Overview

## Module Map

```
agnoshi
├── src/
│   ├── agnsh.cyr           -- binary entry point (CLI + interactive loop)
│   ├── sanitize.cyr        -- input validation, JSON escape, env whitelist
│   ├── statepaths.cyr      -- where the state files live ($HOME / uid-qualified /tmp)
│   ├── mode.cyr            -- operating mode (human/assist/auto/strict)
│   ├── permissions.cyr     -- command classification (6-tier permission model)
│   ├── intent.cyr          -- Intent + Translation types, 45 intent tags
│   ├── interpreter.cyr     -- NL parse + translate dispatch
│   ├── translate.cyr       -- 40+ per-intent translators
│   ├── commands.cyr        -- command-line parsing, builtin detection
│   ├── approval.cyr        -- risk assessment, human approval UI
│   ├── security.cyr        -- who agnsh runs as: root on a Linux host is restricted (2.0.2)
│   ├── session.cyr         -- shell session lifecycle
│   ├── checkpoint.cyr      -- the checkpoint store: what a remove/move destroys, kept for undo
│   ├── audit.cyr           -- JSON audit log + audit-record construction
│   ├── history.cyr         -- command history (0600 perms)
│   ├── aliases.cyr         -- user-defined aliases
│   ├── completion.cyr      -- tab completion engine
│   ├── config.cyr          -- shell configuration
│   ├── output.cyr          -- output formatting (auto/json/table)
│   ├── prompt.cyr          -- prompt rendering
│   ├── ui.cyr              -- terminal UI helpers
│   ├── statepaths.cyr      -- state-file paths ($HOME, or uid-qualified /tmp)
│   ├── cwd.cyr             -- cd and pwd: the kernel's working directory (2.2.0, ADR-012)
│   ├── run_agnos.cyr       -- launch path: sh_run_program + (AGNOS) pipelines, redirect, bg jobs
│   ├── run_host.cyr        -- the Linux host's $PATH lookup and argv launcher
│   ├── console.cyr         -- a session started on /dev/null opens /dev/console (host, 2.1.2)
│   ├── nlexec.cyr          -- the NL path: verdict, report, execution
│   ├── report.cyr          -- the report folder (-c files what agnsh understood there)
│   └── main.cyr            -- legacy pre-port entry, never linked
│
│   ⚠ COMPILED (src/agnsh.cyr's include graph): sanitize, statepaths, report,
│     cwd (2.2.0), mode, permissions, intent, commands, translate, interpreter,
│     approval, audit, history, run_agnos, run_host, console (2.1.2),
│     security (2.0.2), checkpoint (2.0.3), nlexec — plus agnsh.cyr itself.
│     NOT COMPILED: session, completion, prompt, config, aliases, output, ui,
│     main. Features only they implement (session.cyr's session, tab completion,
│     the git-branch prompt) do NOT exist at runtime. The approval prompt, sudo,
│     checkpoints and undo do, since 2.1.3 and 2.1.4.
├── lib/                    -- Cyrius stdlib (gitignored; populated by `cyrius deps`
│                              from the pinned snapshot in cyrius.cyml [deps] stdlib)
├── tests/
│   ├── test_core.tcyr      -- 1145 unit tests
│   ├── test_security.tcyr  -- 26 security regression tests
│   ├── test_parse_corpus.tcyr -- 358 classifier checks against docs/examples
│   ├── agnos_hostsh.cyr    -- agnos-only driver for scripts/agnos-qemu-bench.py
│   ├── bench_core.bcyr     -- 13 criterion-style benchmarks
│   └── test.sh             -- run all test suites
├── scripts/
│   ├── install.sh          -- install to /usr/local/bin
│   ├── uninstall.sh        -- clean removal
│   ├── smoke-test.sh       -- 173 end-to-end binary tests
│   ├── agnos-qemu-test.py  -- agnsh on the agnos kernel in QEMU (manual)
│   ├── agnos-qemu-bench.py -- how agnsh waits there, and its -c exit statuses (manual)
│   └── bench-history.sh    -- benchmark CSV tracker
└── docs/
    ├── agnsh.1             -- man page
    ├── architecture/       -- this directory
    ├── adr/                -- architectural decision records
    ├── audit/              -- security audit reports
    └── development/        -- roadmap, contribution workflow
```

## Data Flow

**Dispatch order** ([ADR-007](../adr/007-input-classification.md)): builtins and `run` first; then,
on AGNOS, the `/bin` launchers — pipeline, redirect, bareword. A shell line runs and never reaches the
parser, and a `|` / `>` line whose stage is not a program is an error, not natural language. Only
what is left reaches `Interpreter_parse`, which tries its specific tier (anchored phrases) before its
broad tier (single keywords). On the Linux host a `|`, `>` or `&` line is refused and a bareword
found on `$PATH` runs (`run_host.cyr`, 2.0.0); what is left reaches the parser.

```
User Input (stdin)
    |
    v
[Interpreter_parse]  --> Intent struct (64 bytes: tag + 7 fields)
    |   specific tier, then broad tier (ADR-007)
    |                      |
    |                      v
    |                  [Interpreter_translate] --> Translation (cmd, args, perm, explanation)
    |                                                 |
    |                                                 v
    |                                         [analyze_command_permission]
    |                                                 |
    |                                                 v
    |                                         [print_intent_result]
    |                                           prints Intent / Command / Risk,
    |                                           and "Approval required" or
    |                                           "WARNING: BLOCKED" as a REPORT
    |                                                 |
    |                                                 v
    |                                         [audit_one_shot] -> JSON line
    |                                           result: proposed / needs_approval
    |                                                   / blocked / rejected_safety
    |
    |                                                 |
    |                          SAFE / READ_ONLY only (2.0.0, ADR-008), and never
    |                          in a restricted session — root on a Linux host
    |                          (security.cyr, 2.0.2): reported, audited `denied`:
    |                                                 v
    |                                         [nl_launch] -> the same launcher
    |                                           as `run` (below); -c files the
    |                                           report in the report folder
    |
    |   2.1.3: USER_WRITE and above ask first (ADR-011) -- [nl_launch_gated]:
    |   ADMIN -> `sudo -n` (host), REMOVE/MOVE -> checkpoint (ADR-009), then
    |   ApprovalManager_request's [y/N], then the launcher without its mode gate
    |
    +--> SHELL LINES (checked before the parser, ADR-007):
    |      run /abs/path, or a bareword -> [shell-line gate: BLOCKED confirms in
    |      every mode] -> [sh_launch_line] -> host fork/execve (run_host.cyr),
    |      or AGNOS #37/#43
    |      host: bareword found on $PATH; `|`, `>`, `&` refused
    |      AGNOS: bareword /bin/<name>, cmd1 | cmd2, cmd > file, prog &
    |                                                 |
    |                                                 v
    |                       [audit_exec] -> "launched" BEFORE the child starts,
    |                       then executed / failed / error (with exit_code);
    |                       a refusal logs "denied" with approved:0
    |
    +--> History.add() --> ~/.agnsh_history (0600 at open, O_NOFOLLOW)
```

## Type System

Everything in Cyrius is i64. Structs are contiguous i64 fields at 8-byte offsets.

**Intent (64 bytes):**
```
offset 0:  tag (IntentTag enum value)
offset 8:  field1 (primary string: path, name, query)
offset 16: field2 (secondary: pattern, destination, service_name)
offset 24: field3 (tertiary)
offset 32: field4 (quaternary)
offset 40: int1 (flags, count, PID)
offset 48: int2 (secondary integer)
offset 56: vec1 (packages list, args vec)
```

**Translation (56 bytes):**
```
offset 0:  command (Str: executable name)
offset 8:  args (vec of Str)
offset 16: description (Str)
offset 24: permission (PermissionLevel enum)
offset 32: explanation (Str)
offset 40: mcp_tool (Str or 0)
offset 48: mcp_args (Str or 0, JSON payload)
```

## Permission Model

Every command is classified into one of six levels:

| Level | Meaning | Approval Required |
|-------|---------|-------------------|
| SAFE (0) | No state change (cd, echo, help) | No |
| READ_ONLY (1) | System query (ls, cat, ps) | No |
| USER_WRITE (2) | User file mod (cp, mv, touch) | Yes |
| SYSTEM_WRITE (3) | System path mod | Yes |
| ADMIN (4) | Requires sudo | Yes |
| BLOCKED (5) | Never allowed for AI | Human-only |

**Basename-first classification**: `/usr/bin/dd` → `dd` → BLOCKED. Prevents path-based bypass.

## Dependencies

**Build-time:**
- Cyrius 6.7.24 (pinned in `cyrius.cyml`: `cyrius = "6.7.24"`)
- Cyrius stdlib snapshot — declared in `cyrius.cyml` under `[deps] stdlib` (string, fmt, alloc, vec, str, syscalls, io, fs, chrono, hashmap, args, tagged, process, fnptr, net, sakshi, assert, bench). `./lib/` is gitignored — `cyrius deps` repopulates from the version-pinned snapshot before any build/check/lint step (43 files at 6.7.24 on a clean checkout; it does not delete files an earlier pin vendored, so clear `./lib/` first after a pin bump). `cyrius.lock` (tracked since 2.0.4) records each vendored file's sha256: `cyrius deps` refuses a snapshot that disagrees with it under an unchanged pin, and CI runs `cyrius deps --locked` (since 2.1.0: it also catches a lock left stale by a moved pin) and `cyrius deps --verify`. (`json` was dropped from this list in v1.7.1: cyrius 6.2.25 folded standalone `json.cyr` into the `bayan` distlib, and agnoshi never consumed it — its `json_escape` is local to `src/sanitize.cyr`.)

**Runtime:**
- None (statically linked ELF, ~144 KB x86_64 (DCE) / ~396 KB aarch64 on Cyrius 6.7.24; was 146 KB on 4.5.0 at v1.0.0, and 204 KB / 479 KB at 2.2.0 on Cyrius 6.7.18; 6.7.20 keeps zeroed globals out of the file. aarch64 DCE NOPs unreachable functions in place instead of removing them, so much of the aarch64 figure is unreachable code)
- On AGNOS: agnos 1.57.7 or later (2.0.1: `WAIT_BLOCK`, `SPAWN_F_CLEANFD`), and 1.57.8 for a PTY-hosted shell to wait in the kernel
- Optional: MCP gateway at `127.0.0.1:8090` for audit/agent/service queries
- Optional: LLM gateway at `127.0.0.1:8088` for question-mode answers

## Language Migration

This project was ported from Rust to Cyrius in April 2026. The original
Rust implementation lived in `rust-old/` through the v1.0–v1.3.1
port-arc + hardening cycle and was removed in v1.3.2 (see the v1.3.2
CHANGELOG entry for the parity audit). The historical record stays in
`benchmarks-rust-v-cyrius.md` (port-arc performance comparison, frozen
by design) and `docs/adr/001-cyrius-port.md` (port rationale).

Key changes:
- 27,251 lines Rust → 4,042 lines Cyrius (85% reduction)
- 3.8 MB dynamic binary → 146 KB static binary (−96%)
- Parse pipeline: 32 us → 1 us (**32× faster**)
- No external runtime deps (was: tokio, reqwest, serde, clap, regex, etc.)
