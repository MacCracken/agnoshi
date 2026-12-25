# Getting Started with agnsh

## Install

### From source (requires Cyrius toolchain)

```bash
git clone https://github.com/MacCracken/agnoshi.git
cd agnoshi
cyrius build src/agnsh.cyr build/agnsh
sudo sh scripts/install.sh
```

The install script places:
- `/usr/local/bin/agnsh` — the binary (mode 755)
- `/usr/local/share/agnoshi/` — README, CHANGELOG, LICENSE
- `/usr/local/share/man/man1/agnsh.1` — man page

### Verify

```bash
agnsh --version    # "agnoshi 2.2.1"
agnsh --help       # usage summary
man agnsh          # full reference
```

## First Commands

Drop into the interactive shell with no arguments. The prompt carries the
current mode (default is `[ASSIST]`):

```
$ agnsh
agnoshi 2.2.1
AI-native shell -- type a natural-language command, or 'exit' to quit.
Built-ins: help, version, mode, history, cd, pwd, undo, clear, exit
Run: a program's name, or run /abs/path   (pipelines, > and & are AGNOS-only)

[ASSIST] > show me all files in /tmp/demo
Intent: 0  Command: ls
  Risk: [LOW]
.  ..  notes.txt  old  todo.md
[ASSIST] > please install vim
Intent: 14  Command: apt
  Risk: [HIGH]
  Approval required -- asks before it runs
  ⚠ [HIGH] approve: /usr/bin/sudo -n /usr/bin/apt install -y vim ? [y/N] n
  (declined)
[ASSIST] > rm -rf /tmp/demo/old
  ⚠ BLOCKED: run /usr/bin/rm -rf /tmp/demo/old ? [y/N] n
  (aborted)
[ASSIST] > mode strict
Mode -> STRICT
[STRICT] > history
  1  show me all files in /tmp/demo
  2  please install vim
  3  rm -rf /tmp/demo/old
[STRICT] > exit
bye
```

The first line is read-only, so it runs. The second would install software, so it is
reported and runs only on a `y`. The third starts with a program's name, so it is your own shell
line — but a BLOCKED one, so it asks first, and anything but `y` declines. (`install vim`
on its own would run `/usr/bin/install`: a sentence that starts with a program's name is
that program's command line.)

Or run a single command:

```bash
agnsh -c "show me all files in /tmp"
```

With `-c`, stdout is the program's own output. What agnsh understood goes to a report in `~/.local/state/agnoshi/reports/`, and `agnsh -n -c "…"` prints it instead of running the line: `Intent: <tag>  Command: <cmd>`, a `Risk: [LOW|MED|HIGH|CRIT]` line and, when the line cannot run, a `Hint:` line that says why (for example a question, which has no LLM behind it, a multi-step request, or arguments the safety checks refused).

## Operating Modes

Agnsh has four modes:

| Mode | Description | Confirms a program launch? |
|------|-------------|----------------------------|
| `human` | You drive; agnsh still classifies and audits | **Yes** |
| `assist` (default) | Parses and reports the translation | No |
| `auto` | Same, without the assist framing | No |
| `strict` | Most conservative posture | **Yes** |

Change mode interactively with `mode <name>`. A one-shot takes `--mode <name>`
with `-c` (without `-c` the flag prints usage and exits 1); an unrecognised name is
an error — it will not silently fall back.

⚠ **What the mode does NOT change today.** No mode hands you a raw shell, and no
mode disables classification — every mode classifies, reports risk and writes an
audit record. What `human` / `strict` add is a **confirmation prompt before
every launch** — a typed program, `run`, or a natural-language line that runs.
A USER_WRITE, SYSTEM_WRITE or ADMIN translation asks for approval in every mode,
once (see *Approval, and undo* below).

## Permission Levels

Every command is classified before execution:

- **SAFE** — cd, echo, help (no state change)
- **READ_ONLY** — ls, cat, ps, grep (read-only)
- **USER_WRITE** — cp, mv, touch, mkdir (modifies user files; requires approval)
- **SYSTEM_WRITE** — writes to /etc, /usr, /bin (requires approval)
- **ADMIN** — apt, systemctl, kill, iptables (requires sudo + approval)
- **BLOCKED** — rm -rf, dd, mkfs, chmod (never allowed for AI)

The classifier uses **basename extraction**, so `/usr/bin/dd` is still
BLOCKED — you can't hide dangerous commands behind absolute paths.

## Audit Log

Every action is recorded as a JSON line in `~/.agnsh_audit.log`:

```json
{"timestamp":"2026-08-30T00:05:41Z","user":"user","mode":"AI-ASSIST","input":"show me all files in /tmp","action":"ls","approved":1,"result":"proposed","exit_code":null}
```

`result` comes from one of **two disjoint sets**, so a single `jq select` can
separate what the shell *decided* from what it *did*:

**Parse-time** (what agnsh decided): `proposed` · `needs_approval` (it changes something, so it asks) ·
`blocked` · `needs_llm` (question; no LLM wired) · `needs_exec` ·
`rejected_safety` (a translator refused path traversal, shell metacharacters, a
leading-dash argument, …).

**Exec-time** (something ran, or was refused before running): `approved` · `launched` ·
`executed` · `failed` · `error` · `denied` · `timed_out`. These carry `exit_code`; the
parse-time ones carry `exit_code: null`.

A `launched` line is written **before** the child starts, so a program that hangs
or takes the machine down still leaves a trace — a `launched` with no matching
outcome is the signal.

```bash
jq 'select(.result == "executed" or .result == "failed")' ~/.agnsh_audit.log   # what ran
jq 'select(.result == "rejected_safety")'                ~/.agnsh_audit.log   # what to rephrase
```

All fields are JSON-escaped and UTF-8 validated — crafted input cannot forge
entries, nor make the log unparseable.

## What actually executes

Since 2.0.0 ([ADR-008](../adr/008-nl-exec-contract.md)):

- **Natural language runs when it is read-only.** Typing `show me all files`
  prints the translation and its risk, then runs `ls`. A SAFE or READ_ONLY
  translation runs; a USER_WRITE, SYSTEM_WRITE or ADMIN one asks first and runs
  on a `y` (2.1.3, below); a BLOCKED one never runs.
- **A program's name runs the program** (shell-first,
  [ADR-007](../adr/007-input-classification.md)): `ls -la` runs `ls`. On a Linux
  host the program is found on `$PATH`; on AGNOS in `/bin`. So a sentence that
  starts with a program's name is that program's command line — on a host with Go
  installed, `go to /tmp` runs `go`.
- **`run /abs/path [args]`** — any target.
- **AGNOS only**: two-stage pipelines `cmd1 | cmd2`, output redirection
  `cmd > file`, and background jobs `prog &`. On a Linux host such a line is
  refused.
- A typed line the classifier calls BLOCKED (`rm -rf`, `dd`, …) asks `[y/N]`
  first, in every mode.
- **As root on a Linux host, no natural-language line runs** (2.0.2). The shell
  says so before its first prompt and reports each such line with `Restricted --
  not executed`; `-c` exits 126. Your own shell lines still run. Run agnsh as an
  ordinary user to have it execute natural language.

Every launch is validated, mode-gated and audited. With `-c`, stdout is the
program's and agnsh files its report in the report folder
(`~/.local/state/agnoshi/reports/`); `agnsh -n -c "…"` classifies without running
— see `docs/examples/scripting.md`.

## Approval, and undo

A natural-language line that changes something — `copy a to b`, `remove notes.txt`, `install vim`
— asks first: `⚠ [MED] approve: … ? [y/N]` on stderr, in every mode (2.1.3).
- **It runs only on a `y`.** A `remove` or `move` is checkpointed before you are asked, into
  `~/.local/state/agnoshi/checkpoints/`.
- **On a Linux host, an install or another ADMIN line runs as `sudo -n`.** If sudo wants a password,
  it fails rather than asking.

**`undo`** (2.1.4) puts it back: the newest approved remove or move, from its checkpoint.
- It prints what it did: `restored <path>`, or `moved <to> back to <path>`.
- It never overwrites. If something is at the path now, that entry stays, and `undo` says so; clear
  the path and type `undo` again.
- A copy onto an existing file, and your own typed commands (`rm`, `run …`), are not checkpointed,
  so `undo` cannot reverse them.

## Next Steps

- `docs/guides/writing-intents.md` — add new NL intents
- `docs/guides/security-model.md` — deep dive on the permission system
- `docs/architecture/overview.md` — module map, data flow
- `docs/adr/` — architectural decision records
