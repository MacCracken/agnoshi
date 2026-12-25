# Agnoshi

**AI-native natural language shell for AGNOS.**

Agnoshi (Sanskrit: not-knowing → discovering through inquiry) is the AI shell for AGNOS. It is a shell that understands natural language: a line whose first word is a program runs that program, and anything else is classified, reported, audited and run: at once when its translation is read-only, and only after your yes when it changes something.

Written in [Cyrius](https://github.com/MacCracken/cyrius) — a sovereign, self-hosting systems language with zero external dependencies.

**2.2.1 · Cyrius 6.7.24 · 28 modules · ~8.3 K src lines in the binary · 144 KB static binary (DCE, x86_64) · 396 KB aarch64 · 0 runtime deps · 1145 unit + 26 security + 358 parse-corpus + 173 smoke tests · 100% host-reachable fn coverage**

## Features

- **Natural language that runs** (2.0.0) — SAFE and READ_ONLY translations execute; the rest ask first, or never run ([ADR-008](docs/adr/008-nl-exec-contract.md))
- **Never as root** (2.0.2) — on a Linux host, agnsh running as root reports natural language and runs none of it; your own shell lines still run
- **Shell first** — a program's name runs the program, on AGNOS and (via `$PATH`) on Linux ([ADR-007](docs/adr/007-input-classification.md))
- **Natural language interpretation** — keyword-based intent parser, 44 intent types
- **30+ domain translators** — filesystem, process, network, packages, git, firewall, user/group, services
- **Security-first** — every command classified (SAFE / READ_ONLY / USER_WRITE / SYSTEM_WRITE / ADMIN / BLOCKED), with basename extraction so `/usr/bin/dd` cannot bypass the blocklist
- **Audit logging** — structured JSON log of every action *and every refusal*, with timestamp, user, mode, result and exit code
- **A report per one-shot** — `-c` keeps stdout for the program and files what agnsh understood in the report folder
- **Four modes** — human, assist, auto, strict
- **Single static binary** — `agnsh`, no dynamic dependencies

**Approval before it changes anything (2.1.3).** A USER_WRITE, SYSTEM_WRITE or ADMIN
natural-language line asks `[y/N]` on stderr, in every mode, and runs only on a yes
([ADR-011](docs/adr/011-approval-gated-exec.md)).
- **Removes and moves** are checkpointed first, and one that cannot be checkpointed is refused.
- **On a Linux host, ADMIN** runs as `sudo -n`.
- **BLOCKED never runs.** A recursive remove is BLOCKED.

**`undo` (2.1.4)** puts back what the newest approved remove or move changed: the file, or the move,
from its checkpoint. It never overwrites what is at a path now.

⚠ **Not shipped**: a sandbox. `SECURITY.md` says exactly what does and does not hold today.

## Install

```bash
# Resolve the version-pinned stdlib snapshot into ./lib/ (gitignored).
# Pin lives in cyrius.cyml ([deps] stdlib + cyrius = "6.7.24"); cyrius.lock pins each file's hash.
cyrius deps

# Build from source
cyrius build src/agnsh.cyr build/agnsh

# Install to /usr/local/bin
sudo sh scripts/install.sh
```

**On AGNOS** agnsh is the system shell (`/bin/agnsh`, exec'd by kybernet at boot). Build it with
`cyrius build --agnos src/agnsh.cyr build/agnsh_agnos`. Since 2.0.1 it needs **agnos 1.57.7** or
later — its waits are the kernel's blocking `waitpid` and its pipeline stages spawn with
`SPAWN_F_CLEANFD` — and 1.57.8 for a PTY-hosted shell to wait in the kernel rather than poll. From
1.57.18 the kernel has a working directory, and a program's relative paths follow `cd`.
`scripts/agnos-qemu-test.py` runs it on the agnos kernel in QEMU; `scripts/agnos-qemu-bench.py`
measures how it waits there and checks each launcher's `agnsh -c` exit status.

## Usage

```bash
agnsh                           # interactive shell
agnsh -c "show me all files"    # one-shot: runs `ls`; the report goes to the report folder
agnsh -n -c "remove old.log"    # --dry-run: classify and print the report, run nothing
agnsh --version                 # print version
agnsh --help                    # show usage
```

## Architecture

```
src/                                COMPILED INTO THE BINARY (src/agnsh.cyr's include graph)
├── agnsh.cyr         — binary entry point (CLI flags, interactive loop)
├── sanitize.cyr      — input validation, safety predicates, JSON escape
├── statepaths.cyr    — where the state files live ($HOME, or uid-qualified /tmp)
├── cwd.cyr           — the working directory: `cd` and `pwd` (2.2.0)
├── mode.cyr          — operating mode (human/assist/auto/strict)
├── permissions.cyr   — command classification, permission levels
├── intent.cyr        — Intent + Translation types, 44 intent tags
├── commands.cyr      — command-line parsing, builtin detection
├── translate.cyr     — 40+ per-intent translators
├── interpreter.cyr   — NL parse + translate pipeline
├── approval.cyr      — risk assessment and the `[y/N]` approval prompt (2.1.3)
├── audit.cyr         — JSON audit log + audit-record construction
├── history.cyr       — command history (persistent, 0600 at open)
├── report.cyr        — the NL report folder (XDG on the host, /.agnsh_reports on AGNOS)
├── run_agnos.cyr     — AGNOS launch path: exec, pipelines, redirect, bg jobs, and the
│                       shell-line gate both targets share (its pure parsers are host-testable)
├── run_host.cyr      — the Linux host's $PATH lookup and argv launcher (host-only)
├── console.cyr       — a session started on /dev/null (a kybernet service) opens /dev/console,
│                       as a plain process with no controlling terminal (host-only, 2.1.2)
├── security.cyr      — who agnsh runs as: a host session as root is restricted (2.0.2);
│                       its sudo escalation runs approved ADMIN lines (2.1.3)
├── checkpoint.cyr    — the checkpoint store: what a remove or move destroys, kept for undo
│                       (ADR-009)
└── nlexec.cyr        — the NL path: verdict, report, execution

src/                                PRESENT BUT NOT IN THE BINARY
├── session.cyr       — shell session lifecycle
├── completion.cyr    — tab completion engine
├── prompt.cyr        — prompt rendering with git branch
├── config.cyr        — shell configuration
├── aliases.cyr       — user-defined aliases
├── output.cyr        — output formatting (auto/json/table)
├── ui.cyr            — terminal UI helpers
└── main.cyr          — legacy pre-port entry, never linked
```

⚠ **The split matters.** Anything in the second group is not in the shipped
binary, so features only it implements — `session.cyr`'s session, tab completion,
the git-branch prompt — do not exist at runtime today. Wire-up slices are in
`docs/development/roadmap.md` (the 2.2.x arc).

## Documentation

- **Getting started**: `docs/guides/getting-started.md`
- **Writing new intents**: `docs/guides/writing-intents.md`
- **Security model**: `docs/guides/security-model.md`
- **Architecture**: `docs/architecture/overview.md`
- **Examples**:
  - Common commands: `docs/examples/common-commands.md`
  - Scripting: `docs/examples/scripting.md`
  - Server hardening: `docs/examples/server-hardening.md`
- **ADRs** (architectural decisions):
  - 001: Port from Rust to Cyrius
  - 002: Struct construction via alloc + store64
  - 003: Keyword parser instead of regex
  - 004: Split translate match across functions
  - 005: String type discipline (cstring vs Str)
  - 006: cstring/Str dispatch discipline (refines 005)
  - 007: Input classification — shell first, then specific before broad (refines 003)
  - 008: The NL execution contract — what runs, where the `-c` report goes, how the host reaches a program (2.0.0)
  - 009: The checkpoint store — what a remove or move destroys, kept for undo (2.0.3)
  - 010: Console sessions without a controlling terminal (2.1.2)
  - 011: Approval-gated execution — checkpoint, ask, then run (2.1.3)
  - 012: The working directory — `cd` and `pwd` (2.2.0)
- **Security audit**: `docs/audit/2026-04-13.md` (21 findings, all resolved)
- **Man page**: `docs/agnsh.1` (install via `scripts/install.sh`)

## Security

See `docs/guides/security-model.md` for the deep dive. v1.0.0 closed 21 audit findings (5 critical, 7 high, 9 medium). v1.3.1 P(-1) added a 14-pattern CI lint shield (see `scripts/lint-cstr-str.sh` + ADR-006) that retroactively catches all seven Cyrius 4.5 → 5.10 stdlib-drift bug variants that surfaced over v1.2.0/v1.3.0.

**Key protections that ship today:**
- Command basename extraction (prevents `/usr/bin/dd` bypass of the blocked list)
- Path traversal and shell metacharacters rejected before any launch
- Argument validation on every ADMIN-level translator (`useradd`, `passwd`, `firewall_*`, git)
- Audit log JSON-escaped **and UTF-8 validated**, so one crafted byte cannot make the log unparseable
- State files opened `O_NOFOLLOW`, created 0600, audit-log mode re-asserted every open
- `>` refuses to truncate the shell's own audit log or history, and (AGNOS, 1.9.14) refuses a symlink as its target
- Programs launch from an argument vector, never through `/bin/sh -c`; the host's `$PATH` lookup searches absolute entries only (2.0.0)
- A typed line the classifier calls BLOCKED (`rm -rf`, `dd`, `mkfs`, …) asks `[y/N]` in every mode; the AI never runs one (2.0.0)
- On a Linux host the report folder is 0700 with 0600 reports, and a folder that is a symlink, someone else's, or writable by others is refused (2.0.0). On AGNOS the folder is 0755, because `mkdir` takes no mode there

⚠ **Documented elsewhere but NOT active in the binary** — the code exists and
is unwired: terminal-escape stripping in the git-branch prompt, and the
child-process environment whitelist. `docs/guides/security-model.md` marks each one.

## Benchmarks

Headline numbers from the 1.0.0 port-arc snapshot (Rust 0.90 baseline → Cyrius 4.5.0):

| Metric | Rust 0.90 | Cyrius 1.0 | Δ |
|--------|-----------|-----------|---|
| Parse NL→Intent | 32 us | 1 us | **32× faster** |
| Translate Intent→cmd | 167 ns | 680 ns | 4× slower |
| Full pipeline | 32.2 us | 1.7 us | **19× faster** |
| Binary size | 3.8 MB | 146 KB | **−96%** |
| Startup | ~5 ms | microseconds | near-instant |

Full per-benchmark detail in `benchmarks-rust-v-cyrius.md`. Current binary on Cyrius 6.7.24 is 144 KB (x86_64, DCE) / 396 KB (aarch64). 2.2.0 was 204 KB / 479 KB on 6.7.18; cyrius 6.7.20 took that off, by keeping zeroed globals out of the file. ⚠ The aarch64 figure is not like-for-like with x86_64: aarch64 DCE NOPs unreachable functions in place rather than removing them, so about 220 KB of it is unreachable code. Run `cyrius build tests/bench_core.bcyr build/bench_core && ./build/bench_core` for an in-tree refresh; `bench-history.csv` carries the bracketed runs.

## Rust Legacy

The original Rust implementation was preserved in `rust-old/` through the v1.0–v1.3.1 port-arc + hardening cycle (27,251 lines, 62 modules, 1,241 unit tests, 30 criterion benchmarks, version 0.90.0). Removed in v1.3.2 per the AGNOS first-party-standards "Delete `rust-old/` only after the Cyrius version has equal or better test coverage and benchmarks" criterion — v1.3.1's CI lint shield, ADR-006 architectural rigor, 301 + 26 + 59 unit/security/smoke tests, and the bracketed `bench-history.csv` numbers all clear that bar.

The historical record lives in:
- `benchmarks-rust-v-cyrius.md` — the v1.0.0 port-arc comparison frozen by design (Rust 0.90 vs Cyrius 4.5.0)
- `docs/adr/001-cyrius-port.md` — the port rationale
- git history of the v0.x → v1.0.0 commits (`git log --oneline` shows the port slices)

## License

GPL-3.0-only
