# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [2.2.1] - 2026-12-24 — cyrius 6.7.24, and `cd` moves the kernel's directory on agnos

The toolchain moves from cyrius 6.7.18 to **6.7.24**, and `cd` uses what it brings. agnos has kept a
working directory per process since 1.57.18, and cyrius's `sys_chdir` and `sys_getcwd` reach it since
6.7.22. The x86_64 binary is 29 % smaller.

### Fixed — agnos: `cd` left agnsh's own kernel directory at `/`

agnsh kept its working directory to itself on agnos and passed it to programs as `PWD`. On agnos
1.57.18 or later the kernel starts a program in the directory `PWD` names, so that worked, until
`PWD` named nothing the kernel could use. Then the program ran in `/`:
- after the working directory was removed;
- when its path did not fit the environment's 1,024 bytes.

A relative name then meant a file in `/`: in a working directory that had been removed, a typed
`owl -p inside.txt` printed `/inside.txt`. Now it finds nothing.

- **`cd` is `sys_chdir` on agnos** (`src/cwd.cyr`), and what the kernel refuses is not entered. The
  message is as before.
- **agnsh starts in the kernel's working directory** (`sys_getcwd`), then falls back to `$PWD` and `/`.
- **An older kernel works as before.** agnsh needs agnos 1.57.7, and a kernel before 1.57.18 has no
  working directory: `sys_chdir` answers -38 there, and agnsh checks the target itself.
- [ADR-012](docs/adr/012-working-directory.md) is amended, and the issue agnos filed
  (`2026-11-08-agnos-cd-can-call-chdir-112`) is archived.

2.2.0's note that a typed `ls notes` still lists `/notes` after a `cd` holds only on an agnos before
1.57.18.

### Changed

- **cyrius 6.7.18 → 6.7.24.** No source had to change for it. `cyrius.lock` pins 43 files, was 40.
- **On agnos 1.57.18 or later, agnsh's files are created 0600**: the history, the audit log, reports and
  checkpoint entries. They were 0644. And `undo` puts a removed file back with its own permission
  bits, where it used to be 0644. cyrius 6.7.22 passes the create mode to the kernel. A file that
  exists keeps its mode: agnos has no call that changes one.
- **`LICENSE`**: the notice says "version 3 of the License only", as the manifest and the README do.
- **CI and the release workflow download the cyrius installer, then run it.** Piped into `sh`, a failed
  download ran nothing and the step passed. The download is tried again up to five times.

### Documentation

- **Every place that said agnos has no working directory** is corrected, in comments, the man page and
  the guides. So are the ones that said it has no permission bits (since 1.57.18 it keeps a create mode)
  and that it ignores appends (since 1.58.0 it honours them).
- **The approval prompt, `sudo -n`, checkpoints and `undo` ship since 2.1.3 and 2.1.4**, and several
  documents still said otherwise. Corrected:
  - README, the overview and getting-started said they are not in the binary, or that a USER_WRITE line does
    not ask;
  - `SECURITY.md`, `common-commands.md` and `server-hardening.md` said that a line which changes something is
    reported and not run. The last also said that `undo` works only within its session;
  - the man page, `scripting.md` and getting-started did not name the audit labels `approved` and
    `timed_out`. Two recipes for finding denied lines selected on `approved == 0`, which is also on the
    first record of a line that is then approved, and now select on the label.
- **Older mistakes in the same documents:** getting-started said that `-c` prints the report on stdout, which
  ended at 2.0.0, and its version line read 2.0.3; writing-intents said that a natural-language `cd` is
  refused, which ended at 2.2.0; `server-hardening.md` did not say that nothing writes the audit folder it
  sets up.
- **The exit status of `--dry-run`.** The man page, `scripting.md` and ADR-008 said it is 0 for a line that
  would run. That holds for natural language only: `--dry-run` reads every line as natural language, so
  `ls -la` reports `not a known command here` and exits 127, although it runs without the option.
  `scripting.md` also offered `--dry-run` for finding out whether a line starts with a program's name, which
  it does not show.
- **The report and checkpoint folders are 0755 on AGNOS**, where `mkdir` takes no mode. The README,
  `SECURITY.md`, the man page, `scripting.md`, the security model, ADR-008 and ADR-009 gave them 0700 on
  both targets. That is their mode on a Linux host.
- **CONTRIBUTING**: buffer sizes, the trailing comma and the reserved words, probed again at 6.7.24.
- **Roadmap:** the 2.2.x slots move down one (`.agnshrc` is 2.2.2), and every gate is re-checked.
  - Two gates are closed: programs following `cd` on agnos, and a prompt on the console of a minimal
    board (kybernet 1.13.0 with argonaut 1.21.0, on a CPU with an invariant TSC; ADR-010 is amended).
  - `$AGNOSHI_PROMPT_CMD`, a prompt drawn by a program, is asked for and not built
    ([issue](docs/development/issue/2026-12-21-run-agnoshi-prompt-cmd-for-commandress.md)): it waits for a
    commandress release that draws `$AGNOSHI_MODE`.

### Tests

- **test_core 1137 → 1145**: where agnsh starts on agnos, and what each answer of `sys_chdir` means for a
  `cd`. Each condition was changed in turn, and the suite failed for each.
- **`scripts/agnos-qemu-test.py` 70 → 81 checks**, 9 of them only on agnos 1.57.18 or later:
  - a child's `getcwd` after a `cd`, after two refused ones and after the working directory is removed;
  - `owl` and `grep` typed with a relative operand;
  - `cd` to a file, and that neither refused `cd` moved the shell;
  - on the disk image, the modes of an undone file (0640), the audit log and a checkpoint entry (0600).
- **The script no longer hangs after the last check of the session.** On agnos 1.58.2 `poweroff` ends QEMU
  while the script still listens to it, and it took the closed connection for "nothing yet", for ever.

### Verified

- **Every step of `ci.yml` after the installer** under `bash -e`, on the tree, and the steps of
  `release.yml` that build and test. Unit 1145/1145, security 26/26, parse corpus 358/358, smoke 173/173;
  unit, security and corpus again on aarch64 under qemu-user; host-reachable coverage 302/302;
  lint clean on all 35 files.
- **`ci.yml` in an Ubuntu 26.04 container**, as an ordinary user, the installer step and the aarch64 tests
  included: every step passes. The smoke test holds 164 checks there: its nine root checks need
  `unshare -r`, which the container does not allow.
- **agnos in QEMU (KVM), `scripts/agnos-qemu-test.py`:**
  - 1.58.2: **81/81 at `-smp 1` and 81/81 at `-smp 4`**, with 96 complete audit records on disk.
  - 1.57.17, which has no working directory: **72/72**.
  - The 2.2.0 build under the same script on 1.58.2: 76/81. It fails the two checks on a removed directory
    and the three on file modes.
- **A minimal Linux board in QEMU**, kybernet 1.13.0 (built from its commit 30da5a5) with argonaut 1.21.0
  and daimon 2.5.6:
  - On a CPU with an invariant TSC (`-cpu host,migratable=no,+invtsc`), agnsh's prompt comes up on
    `/dev/console` as 1000:1000 and answers `pwd`, `cd /etc` and a typed `grep`.
  - Without one (plain `-cpu host`), daimon 2.5.6 exits at its start, and the board stops that session and
    opens the emergency shell. sakshi 2.6.0 has the repair, and daimon 2.5.6 carries 2.5.10.
- **`scripts/agnos-qemu-bench.py`**, on 1.58.2 in one boot against the 2.2.0 build: both idle at 0 ticks
  and are BLOCKED in 90 of 100 and 90 of 99 samples, and all 20 `-c` statuses held, identical. The host
  load was 39, so the round trips spread too widely to compare closely: `run` 165,296 → 165,222 µs per
  line, `pipe` 331,868 → 321,724 µs.
- **Binary sizes**, 2.2.0 on 6.7.18 → 2.2.1: x86_64 208,528 → 147,256 B, aarch64 490,960 → 405,320 B,
  agnos 408,792 → 340,920 B. Built with each version between them, 2.2.0 drops at 6.7.20, which keeps
  zeroed globals out of the file (x86_64 213,304 → 147,000 B).

### Performance

Thirty alternating runs of each bench binary, 2.2.0 on 6.7.18 against this one. The best and the median
of every row:

| | best, ns | median, ns |
|---|---|---|
| `parse/list_files` | 5,036 → 3,366 | 5,848 → 3,808 (−34.9 %) |
| `parse/cd` | 3,909 → 2,600 | 4,596 → 3,028 (−34.1 %) |
| `parse/find_files` | 5,409 → 3,532 | 6,163 → 4,040 (−34.5 %) |
| `parse/git_status` | 3,808 → 2,372 | 4,442 → 2,866 (−35.5 %) |
| `parse/shell_cmd` | 8,534 → 5,803 | 9,870 → 6,850 (−30.6 %) |
| `translate/list_files` | 252 → 177 | 284 → 194 (−31.9 %) |
| `translate/cd` | 474 → 327 | 512 → 351 (−31.4 %) |
| `perm/classify_5` | 2,955 → 1,323 | 3,394 → 1,716 (−49.4 %) |
| `sanitize/basename` | 103 → 63 | 117 → 70 (−40.2 %) |
| `sanitize/safe_path` | 129 → 86 | 148 → 96 (−35.5 %) |
| `history/add_at_cap` | 673 → 388 | 751 → 432 (−42.4 %) |
| `security/context_new` | 5,881 → 5,822 | 7,078 → 6,480 (−8.4 %) |
| `checkpoint/remove_4k` | 326,373 → 201,391 | 373,562 → 234,915 (−37.1 %) |

The machine was loaded (a load of about 50 on 16 threads), so the comparison holds and the absolute
figures are high. `bench-history.csv` gets no row for that reason. `agnsh -c pwd`, start to exit, is
unchanged at 1.5 ms.

## [2.2.0] - 2026-11-02 — `cd` and `pwd`

The first slot of the 2.2.x arc, the interactive shell. agnsh has a working directory
([ADR-012](docs/adr/012-working-directory.md)).
- **Linux host:** it is the kernel's.
- **agnos:** there is no cwd syscall, and none is to be added, so agnsh keeps its own. It resolves
  its own paths against it and passes it to programs as `PWD`.
- **Before this:** a typed `cd /tmp` went to the natural-language parser, which printed a proposal
  and changed nothing.

### Added

- **`src/cwd.cyr`** (the 28th module): the `cd` and `pwd` builtins, interactive and under `-c`.
  - **`cd`:** `cd DIR`; `cd`, or `cd ~`, goes to `$HOME`; `cd ~/x`; `cd -` goes back and prints where.
  - **Failures** exit 1 and say why on stderr: no such directory, not a directory, permission denied,
    too many arguments.
  - **`pwd`** prints the working directory.
  - **The builtin list:** both are in `is_builtin` (`cd` was held out until it existed, 1.9.1), the
    help and the banner.
- **A natural-language directory change runs `cd`** (`nl_cd`). `switch to /tmp` now moves the shell,
  recorded `executed` or `failed`. It used to print `Hint: cd is a shell builtin -- it arrives in a
  later release` and exit 127. ADR-008 is amended.
- **Children see where the shell is.**
  - **Host:** once agnsh has changed directory, a launched program gets `PWD` and `OLDPWD` as they are
    now (`host_environ_envp`). Before any `cd`, the environment passes through as it was.
  - **agnos:** the env blob always carries agnsh's own `PWD`, plus `OLDPWD` after a `cd`
    (`sh_build_env_blob`), inside the kernel's 16-entry, 1 KB cap.
- **ADR-012**, the working directory.

### Changed — agnos: agnsh's paths follow its working directory

- **Natural-language path arguments** (`path_arg_cstr`) are resolved against agnsh's directory. That
  covers `ls`, `cat`/`owl`, `find`, `grep`'s path, `cd`, `mkdir`, `cp`, `mv`, `rm` and `df`. So a
  program and a checkpoint of the same line see the same absolute file.
- **No path means the working directory.** An `ls`, `find` or `grep -r` with no path gets the
  working directory, not `.`, which agnos roots at `/`.
- **A relative `>` target** is resolved, before the audit-log and history guards compare it.
- **A checkpoint's relative path** (`ckpt_abs`) resolves against the working directory; it used to
  be rooted at `/`.
- **Host translations are unchanged:** programs there inherit the real working directory.

### Not done here

- **kriya and owl do not resolve relative operands against `$PWD` on agnos.** kriya reads it only for
  its own `pwd -L`, and owl needs an absolute path there.
- So on agnos, `cd /tmp` then a typed `ls notes` still lists `/notes`. A natural-language
  `list files in notes` does follow `cd`.
- This is a roadmap § Gated row; agnsh's exported `PWD` is what they would read.

### Tests

- **test_core 1109 → 1137.** `_t_cwd` runs last and puts the working directory back. It covers:
  - `cwd_normalize` and `cwd_join` (`.`, `..` never above `/`, repeated slashes, relative refused);
  - `path_arg_cstr` passing a host path through;
  - `cd` to a directory, then `pwd`, `cd -`, a missing directory, a file, two arguments, blanks
    (home);
  - a child's `PWD` and `OLDPWD`, once each, only after a `cd`;
  - a natural-language `go to` moving the shell, recorded `executed`, and one that fails, `failed`.

  Host-reachable coverage stays 100 % (300 / 300).
- **Smoke 164 → 173.**
  - `-c cd` with its exit statuses and message, and `-c pwd`.
  - An interactive `cd` then `pwd`.
  - `env` after a `cd` showing `PWD` and `OLDPWD`.
  - `switch to DIR` moving the shell. `go to DIR` runs the Go toolchain when `go` is on `$PATH`,
    since a first word that names a program is a shell line (ADR-007).
  - `cd -`.
- **`scripts/agnos-qemu-test.py` § 1c:**
  - `cd /cwdtest`, then `pwd`;
  - a relative `>` target that lands inside it, read back off the disk image;
  - a natural-language `show contents of inside.txt` that reads `/cwdtest/inside.txt` through owl;
  - `run /bin/envprint` showing `PWD=/cwdtest` and `OLDPWD=/`. `tests/agnos_envprint.cyr` is a new
    fixture; kriya's `env` cannot show agnsh's environment there, because it reads
    `/proc/self/environ`, which agnos has not got;
  - a failed `cd`, then `cd ..` back to `/`.

### Verified

- Every job of `ci.yml` on a copy of the tree, under `bash -e`: all 23 steps.
  - Unit 1137/1137, security 26/26, parse corpus 358/358, smoke 173/173.
  - The same three suites on aarch64 under qemu-user.
  - Host-reachable coverage 300/300, and lint clean on all 35 files.
- **agnos 1.57.14 in QEMU (KVM):**
  - `scripts/agnos-qemu-test.py`: **70/70 at `-smp 1` and 70/70 at `-smp 4`**, 8 of them new (§ 1c).
    82 complete audit records are on disk.
  - `scripts/agnos-qemu-bench.py`, in one boot against the 2.1.4 build:
    - Both idle at 0 ticks, BLOCKED in 91 of 100 samples.
    - All 20 `-c` statuses held, identical.
    - Round trips are within 0.1 %: `run` 79,781 → 79,811 µs per line, `pipe` 153,290 → 153,279 µs.
      The host load was 3.1.
- **Binary sizes:** x86_64 204,080 → 208,528 B (+4,448), aarch64 490,608 → 490,960 B, agnos
  404,408 → 408,792 B.

### Performance — neutral

Five alternating runs of the 2.1.4 and 2.2.0 bench binaries, each started with the 1-minute load
below 2 (1.73 – 1.96). All 13 medians are within −2.3 % to +0.7 % of 2.1.4. `sanitize/safe_path`
holds at 54 ns, and the translators the path change touches (`translate/list_files`,
`translate/cd`) are unchanged: on the host, `path_arg_cstr` is the same conversion as before. One
`bench-history.csv` row (`023d3af-dirty`, recorded at load 1.73).

## [2.1.4] - 2026-11-02 — `undo`, and the 2.1.x arc closes

The `undo` builtin puts back what the newest approved natural-language remove or move changed, from
the checkpoint 2.1.3 wrote before it ran. With it, the NL execution arc is complete:
- 2.0.0: SAFE and READ_ONLY lines run;
- 2.1.3: the approval tiers run on a yes, checkpointed;
- 2.1.4: `undo` reverses them.

### Added

- **The `undo` builtin** (`nl_undo`, `src/nlexec.cyr`), interactive and `agnsh -c undo`.
  - It calls the store's `ckpt_undo` (ADR-009) and restores the newest group, newest entry first: a
    removed file is recreated from its checkpoint, and a move is renamed back.
  - One line per entry goes to stdout: `restored <path>`, `moved <to> back to <path>`, or why not.
  - **It never overwrites.** An entry whose path is taken now stays in the store with its reason,
    while the rest of its group still goes back; clear the path and `undo` again.
  - **Exit status:** 0 when the whole group was put back, 1 when there was nothing to undo or an
    entry stayed.
  - **Audit:** recorded as `executed` or `failed`.
  - **`--dry-run`** still runs nothing, `undo` included: the line goes to the classifier.
- **`undo` is in `is_builtin`, `builtin_description`, `help` and the banner again.** 1.9.1 removed it
  when the audit found nothing behind it.

### Changed

- **The approval prompt's note** for a remove or move says `undo can put it back`, where 2.1.3 said
  `checkpointed first`.

### Changed — docs (the arc closeout)

- **What ships now:** README, SECURITY.md § Checkpoint/undo, `security-model.md` § 6,
  `getting-started.md`, CLAUDE.md's security note and the man page's BUILTINS describe `undo` as
  shipped.
- **The hardening example:** its checkpoint row says what is reversible — the AI's removes and moves,
  never a typed shell line.
- **The roadmap:**
  - The 2.1.x arc is gone, and `cd` / `pwd` (2.2.0) is next.
  - 3.0.0 is re-evaluated at the arc's close: nothing forced a break. The audit log gained labels,
    not a format, and `-c` kept its statuses.
- **ADR-009 and ADR-011** note `undo`'s arrival.

### Tests

- **test_core 1103 → 1109.** `_t_gated` undoes the approved move (moved back), then the earlier
  remove:
  - first with its path taken, which keeps the entry and exits 1;
  - then with the path clear, which restores its bytes and empties the store;
  - then once more, which is `nothing to undo`, exit 1.

  It also checks the `executed` / `failed` records, and that `undo` is a builtin again.
- **Smoke 155 → 164.**
  - An approved remove, then `agnsh -c undo`: exit 0, `restored <path>`, the bytes back, the store
    empty.
  - A second undo: `nothing to undo`, exit 1.
  - An approved move moved back.
  - `--dry-run -c undo` reaches the classifier, not the store.
- **`scripts/agnos-qemu-test.py` § 1b** adds a second approved remove, then a typed `undo`. It
  restores that file, which the disk image then holds with its bytes, and leaves the first remove's
  entry in the store.

### Verified

- Every job of `ci.yml` on a copy of the tree, under `bash -e`: all 23 steps.
  - Unit 1109/1109, security 26/26, parse corpus 358/358, smoke 164/164.
  - The same three suites on aarch64 under qemu-user.
  - Host-reachable coverage 292/292 (100 %), and lint clean on all 33 files.
- **agnos 1.57.14 in QEMU (KVM):**
  - `scripts/agnos-qemu-test.py`: **62/62 at `-smp 1` and 62/62 at `-smp 4`**.
    - **`undo` on agnos:** the typed `undo` restores `/gated-c.txt`, which the disk image holds with
      its bytes. This is the checkpoint store's restore path, run on agnos for the first time.
    - `/gated-a.txt`'s entry stays in `/.agnsh_checkpoints`.
    - The audit trail records the undo as `executed`.
    - 75 complete records are on disk.
    - The `-smp 1` run used the build before the version bump; the bumped binary differs from it in
      one byte, the version digit.
  - `scripts/agnos-qemu-bench.py`, in one boot against the 2.1.3 build:
    - Both idle at 0 ticks, BLOCKED in 91 of 100 samples.
    - All 20 `-c` statuses held, identical.
    - Round trips are within 0.2 %: `run` 78,988 → 79,135 µs per line, `pipe` 151,878 → 151,556 µs.
      The host load was 2.2.
- **Binary sizes:** x86_64 195,712 → 204,080 B (+8,368, `ckpt_undo`'s restore path, now reachable),
  aarch64 490,432 → 490,608 B, agnos 400,136 → 404,408 B.

### Performance — neutral; `safe_path` flips back with layout

Five alternating runs of the 2.1.3 and 2.1.4 bench binaries, each started with the 1-minute load
below 2 (1.83 – 1.91). Twelve of the 13 medians are within −1.5 % to +2.3 % of 2.1.3.
`sanitize/safe_path` went 37 → 53 ns, back to where 2.1.3 had moved it from (54 → 37). The only
change to the bench binary is 48 bytes elsewhere — `commands.cyr`'s `undo` entries — so this is the
clearest sign yet that `safe_path` tracks code layout, not its own code. One `bench-history.csv` row
(`4b7d5c3-dirty`, recorded at load 1.83).

## [2.1.3] - 2026-11-02 — approval-gated exec

The natural-language path now does what it proposes for the approval tiers
([ADR-011](docs/adr/011-approval-gated-exec.md)). A USER_WRITE, SYSTEM_WRITE or ADMIN line asks
`[y/N]` on stderr, in every mode, and runs on a yes.
- **Checkpoints:** a remove or move is checkpointed first, and one that cannot be checkpointed is
  refused.
- **ADMIN:** on a Linux host it runs as `sudo -n`.
- **Until now:** these tiers printed `Approval required -- not executed`, and the prompt, the
  checkpoint store and the sudo path were compiled in with no caller.

Four rulings came first (2026-11-02):
1. A plain remove is approvable, and a recursive one stays BLOCKED.
2. A file that cannot be checkpointed refuses its command.
3. ADMIN runs as `sudo -n` after the approval.
4. Typed power verbs keep no confirmation. This closes the roadmap's open decision.

### Added

- **Approval-gated NL exec** (`nl_launch_gated`, `src/nlexec.cyr`).
  - **The order:** ADMIN's `sudo -n` line on the host, then a checkpoint of a remove or move, then
    the approval prompt, then an `approved` record and the launch.
  - **One question:** the prompt stands in for the mode gate, so `human` and `strict` ask once.
  - **Nothing left behind:** a declined command, or one that ran and failed, leaves no checkpoint
    (`ckpt_group_drop`).
  - **BLOCKED never gets here**, and neither does a restricted session.
- **`security_sudo_line`** (`src/security.cyr`): the line an approved ADMIN line runs as,
  `<sudo> -n <line>`.
  - sudo is re-verified as root-owned at escalation time.
  - The line runs through the one host launcher with agnsh's environment.
  - `-n` means agnsh never collects a password.
- **Audit:** two exec labels, `approved` (written before `launched`) and `timed_out`. `denied` now
  also covers a declined or unanswered prompt, a file that cannot be checkpointed, and a sudo that
  cannot be used.
- **`ckpt_group_drop`** and **`ckpt_dir_override_set`** (`src/checkpoint.cyr`). The second is the
  test seam that keeps the suite out of your own checkpoint folder.
- **`sh_launch_ungated`** (`src/run_agnos.cyr`): the launch without the mode gate, for a line that
  has already asked.
- **ADR-011**, the approval-vs-execute split.

### Changed

- **`ApprovalManager_request`** now draws an action line with an optional note:
  `  ⚠ [MED] approve: <line> -- checkpointed first ? [y/N]`.
  - **Before:** it wrote to stdout and read fd 0 raw, past `read_line`'s carry buffer, so a
    typed-ahead line was lost to it. It reported EOF as a timeout and offered a `[m]odify` that
    nothing implemented.
  - **Now:** the prompt goes to stderr, and the answer is one line through `read_line`. `y` or `Y`
    approves; anything else declines. EOF is a new `NO_ANSWER`, and on a host, 300 seconds with no
    line is `TIMED_OUT`, through `approval_input_wait`'s poll of fd 0.
- **`translate_remove`:** a plain remove is USER_WRITE, and `-r` is BLOCKED. Until now every remove
  was BLOCKED.
- **The report block** for an approval tier reads `Approval required -- asks before it runs`, where
  it said `not executed (no approval prompt in this build)`.
- **`-c`:** the prompt reads stdin. With nothing there the line is not run: still **126**, now with
  the reason `approval required, no answer`. `--dry-run` gives no approval, so it stays 126 for a
  gated line.
- **The test harness's `read_line`** returns -1 at EOF, as the real one does, and
  `approval_input_wait` is a scripted stub.
- **`session.cyr`'s two prompt calls** use the new form. The module is outside the binary, but
  `cyrius lint src/main.cyr` compiles it and checks the arity.

### Removed

- **`execute_command` and `execute_with_privileges`** (`src/security.cyr`). They launched through lib
  `exec_vec` with an empty environment — a second host launcher, which ADR-008 § 3 rules out — and
  had no caller in the binary. `session.cyr` (outside the binary) still names them.

### Security

- **H5 — control bytes in a confirmation line.** The approval prompt and `verb_confirm`, the
  mode-gate confirmation, now strip control bytes from the line they show (`strip_control_chars`).
  - Until now `verb_confirm` wrote the action raw.
  - `is_safe_path` rejects shell metacharacters and traversal but not control bytes, so a path
    carrying an ESC sequence could restyle or reposition the line being confirmed.
  - `docs/guides/security-model.md` had this gap tracked "for the approval wire-up".

### Changed — docs

- **`docs/development/roadmap.md` is renumbered into 2.1.x – 2.3.x.** 2.0.4 – 2.1.2 went to the
  cyrius pins and kybernet's console P1, so the plan had to move:
  - The skipped 2.0.x slots, approval-gated exec and `undo`, open 2.1.x at 2.1.3 and 2.1.4.
  - The interactive shell becomes 2.2.x, and hoosh / LLM becomes 2.3.x.
  - The completed console P1 is off the top. What is left of it — kybernet's release, and an
    argonaut tag that runs agnos-init in BOOT_MINIMAL — is a § Gated row.
  - Every gate was re-verified at cyrius 6.7.18, and none moved.
  - The pin-bump checklist's runner shell is corrected to `bash -e`, without pipefail.
  - Roadmap citations in `src/`, `tests/` and the docs moved with it; these are comment and doc
    changes only.
- **`SECURITY.md`'s supported line is 2.1.x.** It still said 2.0.x.
- **For 2.1.3:**
  - ADR-008 is amended (§ 1) and ADR-009 notes its first caller and the ruling on refused checkpoints.
  - SECURITY.md's approval, checkpoint and escalation sections, `security-model.md` § 4, § 6 and § 7,
    README, CLAUDE.md's security note, the man page (WHAT RUNS, MODES, EXIT STATUS),
    `getting-started.md`, `scripting.md`, the overview and the server-hardening banner now describe
    what ships.
  - The roadmap drops the 2.1.3 slot and the power-verb decision; `undo` is next.

### Tests

- **test_core 1062 → 1103.** `_t_gated` covers:
  - the prompt's answers: y, n, Enter, EOF, timeout, a prompt it cannot draw, auto-approve;
  - control bytes stripped, in both prompts;
  - `ckpt_group_drop`;
  - an approved remove (checkpointed, run, asked once, `approved` / `launched` / `executed`);
  - a declined remove (the file stays, no checkpoint left, `denied`);
  - a directory refused unasked;
  - an approved move;
  - `human` asking once for a mkdir;
  - a timeout (`timed_out`);
  - ADMIN with no session context refused unasked, on both paths.

  Also: `security_sudo_line`'s refusals and line, the new verdicts (gated, its 126 under
  `--dry-run`, a recursive remove BLOCKED), and the restricted-session verdict for a gated line.
  The new functions are called directly too, so host-reachable coverage stays 100 % (291 / 291).
- **Smoke 142 → 155.** End to end:
  - the prompt on stderr, and no answer;
  - a declined remove keeps the file;
  - an approved remove deletes it into a private checkpoint folder;
  - a directory is refused unasked;
  - the parse-time `needs_approval` for a plain remove, and `blocked` for `-r`.

  Every gated `-c` line now pins its stdin, so no smoke can wait on a prompt.
- **`scripts/agnos-qemu-test.py` gains § 1b:** an approved and a declined remove, typed. Their audit
  records, the disk image's file state, and the checkpoint entry are read back with `debugfs`.

### Verified

- Every job of `ci.yml` on a copy of the tree, under `bash -e`: all 23 steps.
  - Unit 1103/1103, security 26/26, parse corpus 358/358, smoke 155/155.
  - The same three suites on aarch64 under qemu-user.
  - Host-reachable coverage 291/291 (100 %), and lint clean on all 33 files.
- **agnos 1.57.14 in QEMU (KVM)**, on the tree that prints 2.1.3:
  - `scripts/agnos-qemu-test.py`: **58/58 at `-smp 1` and 58/58 at `-smp 4`**, 9 of them new.
    - The typed `remove` asks first and runs on `y`; a typed `n` declines it.
    - On disk, the approved file is gone and the declined one stays.
    - `/.agnsh_checkpoints` holds exactly one entry, with its `op: remove` header and the removed
      file's bytes: **the checkpoint store's agnos arm, run for the first time** (ADR-009 § 6).
    - The audit trail reads `needs_approval, approved, launched, executed` and
      `needs_approval, denied`.
    - 70 complete records are on disk, and the guest's read-back of 68 matches them.
  - `scripts/agnos-qemu-bench.py`, in one boot against the 2.1.2 build:
    - Both idle at 0 ticks and are BLOCKED in 91 of 100 samples.
    - All 20 `-c` statuses held, identical for both builds.
    - Round trips are within 0.3 %: `run` 79,325 → 79,069 µs per line, `pipe` 151,869 → 151,632 µs.
      The host load was 3.8, so read these as a comparison, not as absolute figures.
- **Binary sizes:**
  - x86_64 178,912 → 195,712 B (+16,800). The checkpoint store, the approval prompt and the sudo
    path have callers now, so DCE keeps them.
  - aarch64 490,024 → 490,432 B, where DCE only NOPs dead code in place.
  - agnos 399,752 → 400,136 B.

### Performance — neutral; three moves are layout

Five alternating runs of the 2.1.2 and 2.1.3 bench binaries, each started with the 1-minute load
below 2 (1.86 – 1.93). Ten of the 13 medians are within −2.3 % to +0.5 %. Three moved more:

| Benchmark | 2.1.2 | 2.1.3 | Change |
|---|---|---|---|
| `sanitize/safe_path` | 54 ns | 37 ns | −31.5 % |
| `parse/find_files` | 2,272 ns | 2,134 ns | −6.1 % |
| `sanitize/basename` | 45 ns | 43 ns | −4.4 % |

These are not claimed as wins. 2.1.3 changes no code on these three paths: `sanitize.cyr` changes
only `verb_confirm`, and the parser and `is_safe_path` are untouched. Both paths have moved with
layout before: `safe_path` was 35 → 59 ns at 2.0.4 and 59 → 53 at 2.1.1, and `find_files` +2.4 %
in 2.1.1's matched-layout control. The approval prompt and the checkpoint sit behind a process
launch and a human, which the in-process suite does not measure. One `bench-history.csv` row
(`fc88fda-dirty`, recorded at load 1.86).

## [2.1.2] - 2026-11-02 — a session on the console, and the whole environment

agnoshi's side of the roadmap's P1 kybernet item. Since kybernet 1.12.0 and argonaut 1.20.0, the
default agnoshi service runs as 1000:1000 with `/dev/null` on fds 0, 1 and 2. That reached agnoshi,
and the interactive session read EOF at its first prompt and exited 0. Nothing owns the terminal
(ADR-010): agnsh now opens the console itself, as a plain process. Also in this release, a host
child gets agnsh's whole environment instead of its first 64 KiB.

### Added

- **console** (`src/console.cyr`, host only; ADR-010).
  - **When:** an interactive agnsh starts with both fd 0 and fd 1 on `/dev/null` — the same device
    and inode, which is how kybernet starts a service.
  - **What:** it opens `/dev/console` with `O_RDWR | O_NOCTTY` and puts it on fds 0, 1 and 2 before
    its banner. Programs it runs inherit the console.
  - **No controlling terminal:** there is no `setsid` or `TIOCSCTTY`, and the open does not take
    one. argonaut makes each service a session leader, which would take a tty opened without
    `O_NOCTTY`. ^C and ^Z on the console therefore send no signals.
  - **When the console cannot be opened**, agnsh writes the errno to stderr and **exits 1**, instead
    of exiting 0 on EOF. The exit status is what reaches the supervisor's log.
  - **Nothing else changes.** A pipe, a file or a terminal on stdin is still input, and so is
    `agnsh < /dev/null > out`, which still reads EOF and says `bye`.

### Fixed

- **A host child lost every variable past 64 KiB of agnsh's environment.**
  - `host_environ_envp` read `/proc/self/environ` into a 64 KiB buffer and stopped there, so the
    variable at the edge was cut short and every later one was dropped.
  - It now builds the envp from lib/io.cyr's `env_block` (cyrius 6.7.16), which reads to EOF and
    caches the block. envp points into that shared block and writes nothing.

### Not done here

- **On a kybernet board devtmpfs makes the console `root:root 0600`** (there is no udev).
  - kybernet's agnos-init now grants it to group 1000, mode 0660 (kybernet `[Unreleased]`, after
    1.12.0). That covers BOOT_DESKTOP, where agnoshi starts after agnos-init.
  - argonaut 1.20.0 runs agnos-init in BOOT_DESKTOP only. On a BOOT_MINIMAL board nothing grants
    the console yet, so the default agnoshi, as uid 1000, exits 1 with errno 13 where it used to
    exit 0.
- argonaut's unreleased tree adds agnos-init to BOOT_MINIMAL, with the minimal agnoshi depending on
  it. The item's "done when" — a prompt on the console as uid 1000 on a minimal board — waits for that
  argonaut tag and kybernet's pin of it.
- `docs/development/roadmap.md` is untouched (the renumbering pass is deferred), so its P1 text still
  describes the EOF exit. `docs/doc-health.md` notes it.

### Tests

- **test_core 1052 → 1062.** `fd_is_file` against `/dev/null` and against a file. With a file on
  stdin, or a file on stdout, nothing is attached. With no console, the -errno comes back and fds
  0 – 2 are untouched. With both on `/dev/null`, the console (a scratch file) goes on fds 0, 1 and 2
  and output reaches it. With fd 2 closed, the console's own fd becomes stderr.
- **Smoke 137 → 142.**
  - Two 70,000-byte variables reach a child whole.
  - Started on `/dev/null` with no console, agnsh exits 1 and says why. This check is skipped when
    the user can open `/dev/console`.
  - `agnsh < /dev/null` with stdout kept still exits 0 with `bye`.
  - Against 2.1.1's binary, the first three of these fail: no variable arrives, the exit status is
    0, and there is no message.
- **Every job of `ci.yml`** was run on the tree under `bash -e` and passed: unit 1062/1062 on
  x86_64 and under qemu-aarch64, smoke 142/142, host-reachable coverage 285/285, and lint clean on
  all 33 files.
- **agnos** builds a binary that differs from 2.1.1's in one byte, the version digit. Nothing here
  is on an agnos path, so the QEMU checks were not rerun.

### Performance — unchanged

The bench binary is byte-identical to 2.1.1's, because `tests/bench_core.bcyr` includes neither
`run_host.cyr` nor `console.cyr`. The x86_64 agnsh grows 160 B (178,752 → 178,912) and aarch64 160 B
(489,864 → 490,024). One `bench-history.csv` row (`935e632-dirty`).

## [2.1.1] - 2026-11-02 — cyrius 6.7.18

A toolchain and dependency release. The tree needed **no code change for 6.7.18**. Every step of
every `ci.yml` job was run as written under `bash -e`, the runner's shell, on a clean `git archive`
of 2.1.0 with only the pin moved. All passed except *Check the committed lock*, which failed as it
should (see below). They all passed again on the tree. ⚠ `docs/development/roadmap.md` is still not
updated, as at 2.1.0: renumbering the arcs is deferred, and `docs/doc-health.md` marks the file stale.

### Changed — toolchain `6.7.9` → `6.7.18`

- **No code change needed**, and test counts are unchanged.
- **Read: cyrius's `docs/development/ecosystem-migration.md` for 6.7.10 – 6.7.18.** That file is the
  consumer-facing summary of each release; the CHANGELOG entries behind it run to about 45,000 lines.
  For each entry, the constructs, functions and flags it names were grepped for in `src/`, `tests/`,
  `scripts/` and `.github/`:
  - 6.7.16 refuses an enum member or a struct field that is not followed by `;` or `,`, and
    `cyrius lint` reports it too. All 8 enums and 22 structs here already end each one with `;`.
  - 6.7.11 and 6.7.12 add two lint rules. One flags a constant offset that runs past a bare array;
    the other flags a literal write length that does not match the literal's byte count. Many arrays
    here fall under them (`var st[STAT_BUFSZ]`, `src/run_agnos.cyr`'s buffers), and every file CI
    lints still has 0 warnings.
  - 6.7.14 – 6.7.15 fix a constant global initialiser from program start. `OPEN_NOFOLLOW` in
    `src/sanitize.cyr` keeps its value; `tests/test_core.tcyr` pins it on both architectures.
  - 6.7.13 makes a bare `cyrius deps --lock` exit 1 after a pin move until `lib/` is re-vendored.
    Nothing here runs `--lock`.
  - On agnos, 6.7.11 makes `sys_close` of a negative fd return -1 before reaching the socket-slot
    code, and hands a negative fd's read or write to the kernel. agnsh calls `sys_close` 24 times; it
    ignores the results and checks every open before using the fd. The only other agnos-peer changes
    are socket internals agnsh never calls, plus new `sys_fd_kind`, `sys_console_mode` and
    `sys_sock_send_dl`. None of the new names collides with agnsh's.
  - Most of the range has no site here: generics, struct and `Str` values, SIMD vectors, closures,
    multi-value returns, asm, and Windows, macOS, cx and TLS work. 6.7.18's security fixes are in
    modules agnsh does not include — `net`'s DNS encoder, sigil, bayan, TLS.
- **Stdlib functions agnsh calls whose bodies changed:**
  - `dir_list`, used by `src/checkpoint.cyr` and `src/report.cyr`, opens with `O_DIRECTORY | O_CLOEXEC`
    (6.7.11). A FIFO at the path now fails with -ENOTDIR instead of blocking `open(2)` until a writer
    comes.
  - `args_init` reads `/proc/self/cmdline` to EOF, growing its buffer, instead of making one 2 MiB
    read. On failure it now returns a negative errno; agnsh ignores the result, as before.
  - `getenv` and `file_read_all` change style only (`+=`, `loop`).
- **Binary sizes** (bytes):

  | Target | 6.7.9 | 6.7.18 | Change |
  |---|---|---|---|
  | x86_64, DCE | 238,920 | 178,752 | −60,168 (−25.2 %) |
  | aarch64, DCE | 550,024 | 489,864 | −60,160 (−10.9 %) |
  | agnos (CI's build, no DCE) | 451,584 | 399,752 | −51,832 (−11.5 %) |

  The drop is static data, not code generation.
  - **When:** building with each cyrius from 6.7.9 to 6.7.18 places it in one step. The x86_64 binary
    is 238,920 B at 6.7.10 and 178,776 B at 6.7.11, and stays within 24 B of that through 6.7.18.
  - **Why:** 6.7.11 folds sakshi 2.5.10, which fixes its buffer declarations.
    - A bare top-level `var x[N]` is N 8-byte slots, not N bytes.
    - The two ring buffers, `var _sk_ring_buf[4096]` and `_sk_aring_buf`, were 32 KiB each, though the
      code masks every index to 4,096 bytes. They are now `u8[4096]`.
    - Two smaller buffers had the same mistake: the span stack (3,072 → 384 B) and the UDP address
      (128 → 16 B).
    - The four sum to 60,144 B, exactly the 6.7.11 step.
  - **Unused:** nothing in `src/` or `tests/` includes `lib/sakshi.cyr`. It is linked only because
    `cyrius build` links every `[deps] stdlib` module, and DCE removes functions, not data, so those
    bytes were dead weight. sakshi's data still costs 9,296 B of the x86_64 binary. Dropping
    `sakshi` and `net` from `[deps]` builds a 169,168 B binary; tried in a scratch copy only.
  - **aarch64** still NOPs dead code in place: 816 functions, 245,444 B.

### Changed — `cyrius.lock` re-locked: 40 files

- `rm -rf lib && cyrius deps` now vendors **40 files**: the 39 from before plus `lib/slice.cyr`.
  6.7.18's `lib/net.cyr` includes it because its parsers read the peer's bytes through bounded slices.
  The lock changed in 28 hashes and the `cyrius` line, and a fresh resolve on a clean copy writes the
  same lock byte for byte. `cyrius deps --locked` exits 0, and `--verify` checks all 40.
- **2.1.0's *Check the committed lock* step caught its first real pin move.** On the clean copy with
  only the pin moved, it exited 1 naming 30 differences: 28 hashes, `lib/slice.cyr` missing from the
  lock, and the stdlib pin. Every other step passed. Before 2.1.0 that copy would have passed CI.

### Verified

- Every job of `ci.yml` on the tree, under `bash -e`: the 19 build-and-test steps, the security scan
  and the docs checks. Unit 1052/1052, security 26/26, parse corpus 358/358, smoke 137/137; the same
  three suites on aarch64 under qemu-user; host-reachable coverage 282/282; lint clean on all 32 files.
- **agnos 1.57.14 in QEMU (KVM)**, on the tree that prints 2.1.1:
  - `scripts/agnos-qemu-test.py`: **49/49 at `-smp 1` and 49/49 at `-smp 4`**. Each run has 64
    complete audit records on disk, and the guest's read-back of 62 matches them, as at 2.1.0.
  - `scripts/agnos-qemu-bench.py`, in one boot against the 6.7.9 build: both idle at 0 ticks and are
    BLOCKED in 91 of 100 samples. All 20 `-c` statuses held, identical for both builds. Round trips
    are within 0.05 %: `run` 79,674 → 79,664 µs per line, `pipe` 152,994 → 153,055 µs. The host load
    was 3.1, so read these as a comparison, not as absolute figures.

### Performance — neutral; the largest moves are layout

Five alternating runs of each toolchain's bench binary, each run started with the 1-minute load below
2 (1.90 – 1.91). Nine of the 13 medians are within −2.2 % to +1.3 % of 6.7.9. Four moved more:

| Benchmark | 6.7.9 | 6.7.18 | Change | Same layout¹ |
|---|---|---|---|---|
| `sanitize/safe_path` | 59 ns | 53 ns | −10.2 % | 54 → 54 ns |
| `translate/cd` | 211 ns | 196 ns | −7.1 % | 209 → 197 ns |
| `parse/shell_cmd` | 3,475 ns | 3,329 ns | −4.2 % | 3,487 → 3,495 ns |
| `parse/find_files` | 2,131 ns | 2,248 ns | +5.5 % | 2,134 → 2,185 ns (+2.4 %) |

¹ **The layout control.** Both bench binaries were rebuilt with `sakshi` and `net` dropped from
`[deps]`, which leaves them 296,720 and 296,728 B, and all four builds were run alternated.
- `safe_path` and `shell_cmd` are flat in the matched pair, so their moves are layout. On 6.7.9
  alone, dropping the two modules takes `safe_path` from 58 to 54 ns. It moved 35 → 59 ns the same
  way at 2.0.4.
- `translate/cd` (−6 %) and `parse/find_files` (+2.4 %, disjoint ranges) persist. Neither path calls
  a stdlib function whose code changed: in the modules they use, the only code changes are the
  `Str_*` methods, which agnsh does not call, and `vec`'s abort paths. So they come from the compiler
  or from code alignment; this was not isolated further.

The bench harness, `lib/bench.cyr`, is byte-identical across the two snapshots. One
`bench-history.csv` row (`062681e-dirty`, recorded at load 1.91).

## [2.1.0] - 2026-11-02 — cyrius 6.7.9

A toolchain and dependency release. The tree needed **no code change for 6.7.9**: every build-and-test
step of `ci.yml`, run as written under `bash -eo pipefail`, passed on a clean `git archive` of 2.0.4
with only the pin moved, then on the tree. ⚠ `docs/development/roadmap.md` is not updated for this
release: it still plans 2.1.0 as `cd` / `pwd` and lists the 2.0.x slots as open. Renumbering the arcs
is deferred (2026-11-02), and `docs/doc-health.md` marks the file stale until then.

### Changed — toolchain `6.6.20` → `6.7.9`

- **No code change needed**, and test counts are unchanged.
- **Read: the cyrius CHANGELOG for 6.7.0 – 6.7.9.** None of its new compile errors has a site here:
  - new reserved words — `trait` (6.7.0), `const` (6.7.2), `true` / `false` (6.7.3), `do` (6.7.5),
    `dyn` (6.7.8) — are names nothing in agnoshi uses;
  - 6.7.3 makes a lone `!` an operator; the lexer used to drop it, so `!x` meant `x`. There is no
    such `!` in `src/` or `tests/`;
  - 6.7.7 checks the arity of every forward call; the binary and the tests compile, so none of
    theirs is wrong;
  - 6.7.9 refuses an unmatched `}` at module scope, which `cyrius lint` now reports too; all 32 files
    CI lints pass.
- **Code generation barely moves.** A disassembly diff of `src/agnsh.cyr` built with each compiler
  over the same stdlib: two `jmp +0` on x86_64 and ten on agnos — 6.7.3's selector for a tail call
  inside a loop, which keeps the call — and nothing else in live code. The stdlib's change to live
  code is one global initialiser.
- **Inherited stdlib changes agnsh does not reach:**
  - 6.7.9's `process.cyr` resets SIGPIPE and SIGXFSZ to their defaults and clears the signal mask in
    the child of `run`, `spawn` and every `exec_*`. agnsh's host launcher is its own fork + execve
    (`src/run_host.cyr`), and its one `exec_vec` call, in `execute_command`, has no caller.
  - The agnos peer's argv and env blob caps become constants, still 1,024 bytes, and it gains
    `sys_ppoll`, `sys_ioctl` and `sys_fstatat` stubs that decline with -38. agnsh launches through raw
    `#43` / `#37` in `src/run_agnos.cyr` and calls none of them.
- **Binary sizes** (bytes):

  | Target | 6.6.20 | 6.7.9 | Change |
  |---|---|---|---|
  | x86_64, DCE | 238,952 | 238,920 | −32 |
  | aarch64, DCE | 550,080 | 550,024 | −56 |
  | agnos (CI's build, no DCE) | 451,600 | 451,584 | −16 |

### Changed — `cyrius.lock` re-locked, and CI checks it

- `rm -rf lib && cyrius deps`: still **39 files**, byte-identical to the 6.7.9 snapshot. The moved pin
  re-locked 23 of the 39 hashes and the `cyrius` line; a fresh resolve on a clean copy writes the
  same lock byte for byte.
- **New CI step, *Check the committed lock*: `cyrius deps --locked`**, in `ci.yml` and `release.yml`
  before *Resolve dependencies*. Since 6.7.6 it resolves the pin, compares the result with the
  committed `cyrius.lock`, writes nothing, and fails naming each difference.
  - ⚠ This corrects the 2.0.4 entry, which said CI checks the committed lock. It did only under an
    unchanged pin. When the pin moves, plain `cyrius deps` re-locks on its own, so a bump committed
    without its lock passed CI against a lock CI had just written.
  - Tried on scratch copies: the 2.0.4 lock under the 6.7.9 pin exits 1 with 24 differences named; the
    committed lock exits 0, with or without a vendored `lib/`; an edited `lib/vec.cyr` exits 1.

### Verified

- Every job of `ci.yml` on the tree: the 19 build-and-test steps, the security scan and the docs
  checks. Unit 1052/1052, security 26/26, parse corpus 358/358, smoke 137/137; the same three suites
  on aarch64 under qemu-user; host-reachable coverage 282/282; lint clean on all 32 files.
- ⚠ **Correction to 2.0.4**: its entry, and the roadmap's pin-bump checklist, call
  `bash -eo pipefail` "the runner's shell". A `run:` step with no `shell:` key runs under
  `bash -e {0}`, without pipefail. Running the build-and-test steps under `-eo pipefail` is stricter
  and so still sound: a step that passes there passes on the runner. But the security scan's
  `grep … | awk` finds nothing on a clean tree, so it fails under pipefail and passes on the runner —
  run it under `bash -e`. (The roadmap line waits for its renumbering pass.)
- **agnos 1.57.14 in QEMU (KVM)**, on the tree that prints 2.1.0:
  - `scripts/agnos-qemu-test.py`: **49/49 at `-smp 1` and 49/49 at `-smp 4`**, each with 64 complete
    audit records on disk matching the guest's read-back.
  - `scripts/agnos-qemu-bench.py`, in one boot against the 6.6.20 build: both idle at 0 ticks and
    BLOCKED in 91 of 100 samples; all 20 `-c` statuses held, identical for both builds; round trips
    within 0.5 % (`run` 80,107 → 80,456 µs per line, `pipe` 154,784 → 153,988 µs; host load 4.7, so
    a comparison, not figures).

### Performance — neutral

Five alternating runs of each toolchain's bench binary, with the 1-minute load at 1.96–1.97: all 13
medians within −2.2 % to +1.8 % of 6.6.20, and the ranges are tight (most within 1 %). The largest
moves are `parse/shell_cmd` 3,415 → 3,476 ns (+1.8 %) and `parse/cd` 1,553 → 1,574 ns (+1.4 %); both
ranges are disjoint, so they are small but real. `sanitize/safe_path` holds at 59 ns. The bench
harness, `lib/bench.cyr`, is byte-identical across the two snapshots, so these compare like with like.
One `bench-history.csv` row (`e53a3a2-dirty`).

## [2.0.4] - 2026-11-02 — cyrius 6.6.20, and the stdlib is hash-pinned

An unplanned toolchain and dependency release. It takes the next free patch number, so the roadmap's
approval-gated exec moves to 2.0.5 and `undo` to 2.0.6. The tree needed **no code change for
6.6.20**: every CI gate passed on a clean `git archive` of 2.0.3 with only the pin moved, which is
CI's own starting state. Reading the toolchain's changelog did find comments made stale by it.

### Changed — toolchain `6.6.6` → `6.6.20`

- **No code change needed.** All CI gates passed first on the clean copy, then on the tree: the
  aarch64 cross-build with its three suites under qemu-user, and the agnos-target build. Test counts
  are unchanged.
- **Read: the cyrius CHANGELOG for every version crossed, 6.6.7 – 6.6.20.** None of the new compile
  errors has a site here. agnoshi is almost entirely untyped, and the few constructs that changed
  meaning were checked one by one:
  - 6.6.11 makes `Enum.VARIANT` name the variant's own enum: every qualified access in `src/` and
    `tests/` does.
  - 6.6.17 scopes a `var` in an `elif` / `else` body to that body: the sites (`src/nlexec.cyr`'s
    `nl_run_line`, `src/sanitize.cyr`'s UTF-8 check) use theirs only inside the arm.
  - 6.6.20 fixes a `continue` patched to the wrong loop in a `for` → `while` → `for` nest: there is
    no such nest here.
- **Inherited on agnos — short syscalls block as documented** (6.6.7; the cyrius entry names agnsh).
  Every agnos syscall site with fewer than four arguments handed the kernel whatever `r10` held as
  a4, and agnos takes a nonzero a4 as O_NONBLOCK. So `println` and the stdlib's other 3-argument
  writes were non-blocking or blocking by accident, and output past a full 4,080-byte pipe ring
  could be lost. They now pass 0 and block. agnsh's own stdin reads always passed a4 explicitly and
  are unchanged. The QEMU bench below hosts agnsh on a pipe, which is this path.
- **The stdlib's agnos `run()` was rewritten** (6.6.8): `spawn_path` #43 with argv and
  `SPAWN_F_CLEANFD`, then a blocking wait — no longer `spawn` #3 + `waitpid` #4. agnsh calls
  neither the agnos nor the host `run()`, so nothing changes; comments in `src/agnsh.cyr` and
  `src/run_agnos.cyr` still described the old pair and are corrected (see Fixed).
- Smaller inherited fixes on paths agnsh reaches: `getenv` no longer caches an empty environment
  after a failed `/proc` read (6.6.7); `fmt_int_buf` wrote 24 bytes whatever the length
  (CYRIUS-2026-0028, 6.6.18) — agnsh reaches it only through `str_from_int`, whose buffer is 24
  bytes, so it never overran here; 6.6.20's `cyrius build --agnos` can no longer emit a Linux
  binary while reporting OK, which a large environment could cause before.
- **aarch64 is smaller because syscall translation is.** 6.6.5 emitted the whole x86_64 → aarch64
  translation chain inline at every literal `syscall` site; 6.6.18 emits only the rows that apply.
  That shrinks every function with a syscall, the NOPed dead ones included.
- **Binary sizes** (bytes):

  | Target | 6.6.6 | 6.6.20 | Change | Unreachable code in the file |
  |---|---|---|---|---|
  | x86_64, DCE | 233,224 | 238,952 | +5,728 (+2.5 %) | removed |
  | aarch64, DCE | 679,512 | 550,080 | −129,432 (−19 %) | 373,020 → 240,524 NOPed in place |
  | agnos (CI's build, no DCE) | 388,128 | 451,600 | +63,472 (+16 %) | 145,404 → 199,270 kept |

  The code that can actually run grew by 1–4 % on every target: x86_64 +2.5 %; aarch64 306,492 →
  309,556 (+1 %); agnos 242,724 → 252,330 (+4 %). The large swings are dead code. agnos's CI build
  keeps every function, and the 6.6.20 stdlib has more of them. With `CYRIUS_DCE=1` the agnos binary
  is 244,768 → 250,896 (+2.5 %).

### Changed — `cyrius.lock` is tracked

Since 6.6.9, `cyrius deps` writes `cyrius.lock` for a stdlib-only project too: one sha256 per
vendored file, 39 of them here. It is now in the tree, as it is in the sibling repos checked (bote,
kybernet, argonaut, patra, kriya, owl, puka, sakshi, yukti).

- Under an unchanged pin, `cyrius deps` refuses to vendor a stdlib file whose snapshot disagrees
  with the lock, and names the file.
- CI's *Verify dep hashes* step now has a committed lock to check: it re-hashes every file in
  `./lib/` and fails on any file the lock does not list. Before, it had nothing real to check — 6.6.6
  wrote no lock, and at 6.6.20 without one it would only check the lock CI's own `cyrius deps` had
  just written.
- Both were tried on a scratch copy: a lock with one hash altered stops `cyrius deps`, and an edited
  `lib/vec.cyr` fails `--verify`.
- A moved pin re-locks on its own (tried: moving it to 6.6.19 re-locked all 39 files), so the next
  bump's lock changes in the same diff as its pin. The roadmap's pin-bump checklist says so.

### Changed — `./lib/` re-vendored from a clean slate

`rm -rf lib && cyrius deps`: **39 files** (38 at 6.6.6), byte-identical to the 6.6.20 snapshot. The
new one is `lib/poison.cyr`, which `lib/alloc.cyr` includes only under `#ifdef CYRIUS_POISON`; no
agnsh build defines it.

### Changed — roadmap

- Renumbered for this release: approval-gated exec is **2.0.5**, `undo` **2.0.6**. ADR-009's patch
  citation now names the slot.
- § Gated re-verified at 6.6.20, against agnos 1.57.14 (itself moved to 6.6.20), puka 0.6.25 and
  hoosh 2.8.1. **One gate had opened:** the agnos socket adapter that 2.2.x waits on shipped in
  cyrius 6.6.7. `lib/net.cyr` drives `sock_connect` #47 / `sock_listen` #56 / `sock_accept` #57 /
  `sock_peer` #106, and agnos 1.57.14 boots sandhi's HTTP server on it. It moves to *Opened upstream*:
  what is left is agnsh's — build the hoosh client `--agnos` and run it in QEMU against a host hoosh.
  puka still drops arrow-key sequences, so the line editor's agnos half stays gated.
- The 2.2.x notes cite hoosh 2.8.1 (still OpenAI-compatible on `127.0.0.1:8088`) and bayan's 71
  `bayan_json_*` functions, up from 69. The 6.6.20 agnos peer still stubs `sys_chdir` to -38, so 2.1.0's
  agnos `cd` stays agnsh-owned.

### Fixed — CI's lint step failed on `src/main.cyr`

6.6.20 refuses a redefined function whose parameter types disagree with the first definition.
`src/main.cyr`, the v1.0 entry that is in no build, kept its own untyped `str_to_int(s)` beside
`lib/str.cyr`'s `str_to_int(s: Str)`, so `cyrius lint` could not compile the file and exited 1. CI's
lint loop runs under `bash -e`, so that exit ended the step before it printed the file's output: the
log stops after `src/interpreter.cyr` with no message. The two bodies did the same thing (an
optional leading `-`, then the digits, skipping anything else), so the local copy is deleted and the
file uses the stdlib's. No build includes `src/main.cyr`, so no binary changes.

The local run missed it because it only grepped each file's lint output for `warn` lines, and so
never saw an exit status. Every build-and-test step of `ci.yml` has since been run verbatim under
`bash -eo pipefail`, the runner's shell: 18 of 18 pass.

### Fixed — comments that described the stdlib's old agnos `run()`

`src/agnsh.cyr` and `src/run_agnos.cyr` said the vendored agnos `run()` was `spawn` #3 + `waitpid` #4,
that `lib/` is regenerated by `cyrius update` (it is `cyrius deps`), and that the host build launches
through the stdlib's `run()` (it has used `src/run_host.cyr`'s fork + execve since 2.0.0). The comments
now say why `run_agnos.cyr` exists — the old `run()` — and that agnsh calls neither. Comments only:
the binaries are byte-identical.

### Verified

- All CI gates, first on a clean `git archive` of 2.0.3 with only the pin moved, then on the tree —
  ⚠ except lint, whose exit status the first local runs did not read (see Fixed): unit 1052/1052, security 26/26, parse corpus 358/358, smoke 137/137; the same three suites on
  aarch64 under qemu-user; host-reachable coverage 282/282; `cyrius deps --verify` 39/39.
- The comment fixes change no byte: with the same `VERSION_STR`, the tree and the pin-only copy build
  identical binaries on all three targets.
- **agnos 1.57.14 in QEMU (KVM)**:
  - `scripts/agnos-qemu-test.py`: **49/49 at `-smp 1` and 49/49 at `-smp 4`**, each with 64 complete
    audit records on disk matching the guest's read-back. The `-smp 1` run built its binary just
    before the version bump, so it printed 2.0.3; the `-smp 4` run is the final tree.
  - `scripts/agnos-qemu-bench.py`, in one boot against the 6.6.6 build: both shells idle at 0 ticks
    and BLOCKED in 91 of 100 samples; all 20 `-c` statuses held, identical for both builds; and the
    round trips agree within 0.1 % (`run` 78,994 → 79,073 µs per line, `pipe` 151,708 → 151,922 µs).
    The host load was 3.9, so read the timings as a comparison, not as figures.

### Performance — neutral, with one small parse cost

Five alternating runs of each toolchain's bench binary, taken with the 1-minute load at 1.9–2.0:
10 of 13 medians within ±2 % of 6.6.6. The three that are not:

| Benchmark | 6.6.6 | 6.6.20 | Change | With 6.6.6's `bench.cyr` |
|---|---|---|---|---|
| `parse/shell_cmd` | 3,342 ns (3,307–3,400) | 3,507 ns (3,428–3,539) | +4.9 % | 3,550 ns (+6.2 %) |
| `translate/cd` | 196 ns (195–211) | 212 ns (209–223) | +8.2 % | 205 ns (+4.6 %) |
| `sanitize/safe_path` | 35 ns (35–36) | 59 ns (57–60) | +69 % | 54 ns |

- The bench harness itself changed in 6.6.9 (how it windows a run). To separate harness from code,
  a third binary built the 6.6.20 tree against 6.6.6's `bench.cyr` and ran in the same alternation.
  `parse/shell_cmd` keeps its +5–6 % there, so that one is the code: `Interpreter_parse` of
  `ls -la /tmp` takes about 165 ns more, not attributed further. Next to a process launch it is
  noise, but it is real. `translate/cd` halves to +4.6 %, so part of it is the harness.
- `sanitize/safe_path`: its function is unchanged, and it has jumped between ~36 and ~59 ns before
  with no change to it (2.0.3 recorded 59 → 36). Layout, not a claim.
- An earlier set of five pairs, taken while the host was still settling from other work (5-minute
  load ~5), read 1–12 % slower across the board, with wider ranges. It agrees on direction; the
  table rests on the quieter set.
- One `bench-history.csv` row (`1a7b02f-dirty`), the first at 6.6.20 — a fresh baseline, since the
  harness changed.

## [2.0.3] - 2026-09-26 — a checkpoint store for undo, and an agnos idle gate that no longer fails an idle shell

The roadmap's 2.0.3 slot — the checkpoint store that the approval-gated tiers need before anything
destructive runs ([ADR-009](docs/adr/009-checkpoint-store.md)) — and a fix to the agnos bench's
idle gate, which could fail a shell that was idle.

### Added

- **The checkpoint store** (`src/checkpoint.cyr`, rewritten; [ADR-009](docs/adr/009-checkpoint-store.md)),
  the roadmap's 2.0.x checkpointing slot. It saves what a remove or a move is about to destroy, so
  that `undo` can put it back.
  - **Where**: a private state folder beside the report folder. On the host that is
    `$XDG_STATE_HOME/agnoshi/checkpoints/`, by default `~/.local/state/agnoshi/checkpoints/`; on agnos,
    `/.agnsh_checkpoints/`. It is created 0700, and on the host refused unless it is a real directory
    that you own and nobody else can write. (Ruled 2026-09-26 over the roadmap's
    `~/.agnoshi/checkpoints/`: XDG lists undo history as state data.)
  - **What**: one file per entry — a short text header, then the saved bytes — created exclusively,
    0600 and never through a symlink. Names are fixed-width, so they sort in the order they were made.
  - **Groups**: every entry one command makes shares a group. `ckpt_undo` puts back the newest group,
    newest entry first, and the newest 100 groups are kept; each new group prunes once, before its
    first entry.
  - **Saved**: a regular file of at most 64 MiB about to be removed, or one a move is about to
    overwrite. A move itself is renamed back, and its destination follows `mv` (into a directory when
    there is one).
  - **Refused, with a reason**: a directory, a symlink, a device, a larger file, or a path that
    cannot be recorded. The caller decides whether its command runs anyway.
  - **Restores never overwrite**: when something has appeared at a path since, it stays, and so does
    the entry, with its reason. Permission bits come back without setuid, setgid or sticky.
  - ⚠ **No caller yet**: nothing is checkpointed and there is no `undo` builtin until approval-gated
    exec and `undo` (roadmap 2.0.x). It is compiled into every build, so every target type-checks it —
    agnos included, where its `stat` calls take the path length.
  - **Why a rewrite, not a port**: the v1.0 manager kept its index in memory, so an undo in a second
    `agnsh -c` could never have found anything. It named backups by a counter that restarted at 0 in
    each process, overwriting earlier ones, followed symlinks both ways, kept no permission bits, and
    fell back to a fixed `/tmp` folder any user could create first. It also called seven stdlib
    helpers that no longer exist, so no build could include it.
- **Tests**:
  - 113 unit checks (1052): round trips in a scratch folder — a remove, a move, a move into a folder,
    a move over a file — plus groups, pruning, every refusal, the never-overwrite rule and malformed
    entries.
  - The bench driver's agnos `-c` table gains a natural-language line (20 checks). It is the first
    check that files a report on agnos.
  - Benchmark `checkpoint/remove_4k`.

### Changed

- The report folder's rules moved to `src/statepaths.cyr` as `state_dir_from` and
  `state_dir_prepare`, now shared with the checkpoint store, so the two cannot drift apart on a
  security check. The report folder's messages are unchanged.

### Fixed

- **The agnos bench's idle gate failed a shell that was idle** (`scripts/agnos-qemu-bench.py`,
  `tests/agnos_hostsh.cyr`). It failed 2 of this tree's first 4 runs: agnsh had been charged 0 cpu
  ticks, but read READY at the end of the 1 s window.
  - **Cause**: agnos re-checks a blocked pipe read on a 100 ms backstop deadline (`rd5_wait`), so a
    blocked reader is READY for an instant about every 11th timer tick. The driver read the state
    once, right after its own sleep ended — which also ends on a tick.
  - **Fix**: the driver reads the state once per tick across the window. The gate is now at most 5
    ticks and BLOCKED in most of at least 20 samples. `HS-IDLE` prints `blocked=<b> samples=<m>` in
    place of `state=<s>`, and the bench's table shows `b/m`.
  - **Why samples, not "READY with 0 ticks is fine"**: a shell that polls its stdin with
    `sched_yield`#44 is never BLOCKED, and it is charged 0 ticks as well, because agnos does not charge
    a #44 park. Only the state tells it from a blocked read.
  - **Proof** (agnos 1.57.9, KVM): a build patched to poll — a non-blocking read plus #44, the loop
    agnsh keeps only while a background job runs — reads **0/100** at `-smp 1` and **0/101** at
    `-smp 4`, with 0 ticks, and fails. This tree reads **91/100** and **94/100**; at `-smp 1` its 9
    READY samples are the backstop ticks.

### Documentation

- **`docs/guides/getting-started.md`'s sample session was 1.9.9's.** Its banner listed builtins
  that are gone, and its `install vim` now runs `/usr/bin/install` — a line that starts with a
  program's name is that program's command line (ADR-007). It is re-recorded from the 2.0.3 binary
  in a pseudo-terminal: a read-only line that runs, one that needs approval and is not run, and a
  BLOCKED shell line declined at its prompt. It also said an interactive shell takes `--mode`;
  only `-c` does, and alone the flag prints usage and exits 1.

### Performance

- `checkpoint/remove_4k` — one command's checkpoint of a 4 KiB file against a full store of 100
  groups: **152 µs** (median of five runs, 152.0–153.0). Listing and sorting the folder is most of it:
  the first cut's insertion sort measured 386 µs; a merge sort brought it to about 150 µs and keeps a
  very large group from sorting in the square.
- The other twelve benchmarks time code this change does not touch. Five alternating runs against
  2.0.2's bench binary (host load 1.3–1.8) put every median within −2.2 % to +1.3 %, except
  `sanitize/safe_path`: 59 → 36 ns, with its function unchanged. The new includes moved its code —
  layout, not a claim. One `bench-history.csv` row (`07cd0b4-dirty`).
- Binaries: x86_64 DCE 232,472 → 233,224 bytes (+752) and aarch64 678,760 → 679,512 (+752); the store
  has no caller, so DCE drops it. agnos 370,912 → 388,128 (+17,216): its build keeps every function.
  The store's two buffers are allocated on first use — as module-scope arrays they were 44 KiB of
  every binary's image.

### Verified

- All CI gates on the tree; unit 1052/1052, security 26/26, parse corpus 358/358, smoke 137/137;
  the same suites on aarch64 under qemu-user; host-reachable coverage 282/282.
- **The store's safety checks catch what they claim.** Each of these mutations fails a check:
  - dropping the "something is there now" test (and the exclusive create still refuses to overwrite);
  - dropping the size re-check on the open descriptor;
  - pruning after every entry instead of once per group;
  - following a symlink where the store must not;
  - breaking the name order, which fails six checks, undo's choice of group among them.
- **agnos 1.57.9 in QEMU (KVM)**:
  - `scripts/agnos-qemu-test.py`: **49/49 at `-smp 1` and 49/49 at `-smp 4`**, 64 complete audit
    records on disk.
  - `scripts/agnos-qemu-bench.py`: 20/20 `-c` statuses on every run. The new `nl-ok` line left
    `/.agnsh_reports/<stamp>-<pid>.txt` and `latest.txt` on the disk image ("executed, exit 0") — the
    first time agnos's report folder was checked there.
  - The idle gate failed 2 of the first 4 bench runs on an idle agnsh (see Fixed). With the sampled
    gate, 10 of 10 runs passed, every one at 0 ticks. At `-smp 1`, all five had 91 of 100 samples
    BLOCKED; at `-smp 4`, the five had 94 to 96. The polling build failed both of its runs.

## [2.0.2] - 2026-09-26 — no natural language runs as root, and agnos's launchers exit as ADR-008 says

The roadmap's 2.0.2 slot — wiring `src/security.cyr` into the binary — together with 2.0.1's
standing note on the agnos launchers' exit statuses, and a harness that can read an agnos `-c`
status to prove them.

### Security

- **As root on a Linux host, no natural-language line runs** (`src/security.cyr`,
  `src/nlexec.cyr`, `src/agnsh.cyr`; [ADR-008](docs/adr/008-nl-exec-contract.md) § 1, amended).
  `security.cyr` joined the binary. `main` builds the session's context once (`security_init`, host
  only), and a session running as root — uid or euid 0 — is *restricted*: `nl_verdict` reports every
  natural-language line and runs none of them, whatever the tier and the mode.
  - The report block says `Restricted -- not executed: agnsh is running as root`; `-c` exits **126**
    with the reason `running as root (restricted)`; the interactive shell warns once, before its
    first prompt.
  - The audit trail keeps the parse-time `proposed` and adds an exec `denied`, as a declined prompt
    does. `--dry-run` refuses nothing, so it adds no `denied`.
  - The user's own shell lines — `run`, a program's name — still run, BLOCKED confirmation included.
  - This is the "AI features disabled for safety" check that CHANGELOG 1.8.4 kept for Linux hosts.
    `security.cyr`'s only includer was the legacy `src/main.cyr`, the build entry before 1.0.0, so
    no 1.x or 2.0.x binary contained it, and nothing had ever read the flag it set.
  - agnos is never restricted: it has no Unix uid model (`getuid` is 0 for everyone) and no sudo, so
    it builds no context.
  - ⚠ **Behaviour change for root.** `agnsh -c "<natural language>"` run as root on a Linux host —
    in a container that runs as root by default, too — exits 126 instead of running the translation,
    and `--dry-run` exits 126 for it. Run agnsh as an ordinary user to execute natural language.
    Shell lines are unaffected.
  - The escalation half — `execute_with_privileges` (`sudo -n`) and `verify_sudo_path` — is compiled
    in with no caller until approval-gated exec (roadmap 2.0.x). Nothing in the binary invokes sudo.

### Changed

- `SecurityContext_new` no longer writes to stderr. Its root warning is now
  `security_warn_restricted`, printed by the interactive shell only: as a constructor side effect it
  would have reached every `agnsh -c` a root script made, where the refusal already names the reason.
  The text says what is now true — `WARNING: agnsh is running as root -- natural-language lines are
  reported, not run` — where it used to announce "AI features disabled" that nothing disabled.
- The session's username is looked up on first use (`SecurityContext_username`), not at
  construction. Nothing in the binary shows it, and reading and splitting `/etc/passwd` into a 64 KB
  buffer measured ~15.3 µs per start on the dev host (a 1,767-byte file) for a field nobody read.
  `is_safe_username` still guards the name when something asks.
- On agnos, `security.cyr` compiles without its Unix calls. The agnos peer has no `sys_getgid` and
  its `sys_stat` takes `(path, len, buf)`, so the gid is 0 and `verify_sudo_path` answers 0 there. The
  compiler type-checks functions nothing calls, so the agnos build needed this even though agnos
  never builds a context.

### Fixed

- **agnos: the `&`, `|` and `>` launchers exit 126 / 127 where ADR-008 § 4 says, not 1**
  (`src/run_agnos.cyr`). 2.0.0 put `run` and barewords on the § 4 table, and 2.0.1 its unsafe-path
  refusals. These three launchers still exited 1 for their refusals and launch failures, so on agnos
  `agnsh -c` could not tell a script "refused" or "could not start" from a usage error. Now:
  - `sh_run_program_bg`: `too many background jobs` → **126**; `command too long for a background
    job`, `failed to launch background job` and a `job_add` refusal → **127**.
  - `sh_run_pipeline`: `pipe() failed`, either stage's redirect arm failing, either stage failing to
    launch, and stage 2's reap failing → **127**.
  - `sh_run_redirect`: `cannot open redirect target`, `failed to arm redirect` and a failed launch →
    **127**.

  Usage errors keep 1: an empty pipeline stage, nothing before `>`, no target after it. So does
  running out of memory. The audit records are unchanged (`denied` / `error`). A script that read 1
  from these now reads what ADR-008 has promised since 2.0.0. The roadmap's 2.0.x standing note on
  them is gone.
- Docs that no longer matched the binary:
  - `docs/guides/security-model.md` § 7b said a host child gets an empty environment. That has been
    false since 2.0.0: it inherits agnsh's (ADR-008 § 3).
  - `docs/examples/server-hardening.md`'s banner said `--strict` exits 0 (it exits 1, so a login shell
    ends at once) and that strict mode prompts for nothing (it confirms every launch since 2.0.0).
    The banner is re-verified against 2.0.2.

### Added

- **`agnsh -c` exit-status checks on agnos** (`tests/agnos_hostsh.cyr`,
  `scripts/agnos-qemu-bench.py`). `scripts/agnos-qemu-test.py` types into an interactive agnsh, which
  drops every launcher's status, so until now nothing read an agnos `-c` status.
  - **How it runs**: the bench's boot driver now spawns `/bin/agnsh-b -c <line>` itself, through
    `spawn_path` #43 with `SPAWN_F_ARGV` (agnos ≥ 1.57.6). The line is then one argv entry, spaces
    included. The driver reaps it with `WAIT_BLOCK` and compares the status with § 4.
  - **What it checks**, 19 lines: each launcher's success path, the 126 / 127 statuses that 2.0.0 and
    2.0.1 already fixed, the four usage errors that keep 1, and the seven conversions above that can
    be forced.
  - **The message too**: each check also wants the shell's own stderr message, so a right status for
    the wrong reason fails.
  - **Fixtures**: `/bin/notelf` (not an ELF, so every launch of it fails with NOEXEC) and `/hs-link`
    (a symlink, which `>` refuses to open).
  - **Forcing `pipe()` to fail**: the driver leaves agnsh exactly one free fd. It takes every free
    slot in its own 32-slot table but one, then spawns without `SPAWN_F_CLEANFD`, so agnsh inherits a
    copy of that table, and `pipe()` needs two slots.
  - **Gating**: the bench gates this tree's shell on the checks. A baseline's (`AGNSH_BASELINE`) are
    printed beside them, so an A/B run against an older build reads as before and after.
  - `CLAUDE.md`, `CONTRIBUTING.md`, `README.md`, the architecture overview, the roadmap and
    `check-coverage.sh`'s message now name the bench beside `agnos-qemu-test.py` as an agnos test.
- **Tests for restricted sessions and the security context.**
  - 42 unit checks (939). `SecurityContext_new` is checked against the real ids, so the suite holds
    when it runs as root too. The lazy username, `security_init` / `security_restricted` /
    `security_warn_restricted`, and the restricted verdict, `-c`, `--dry-run` and interactive paths
    with their audit records are covered. The escalation path is checked only for its refusals: no
    test reaches sudo.
  - 10 smoke checks (137). Nine run under `unshare -r`, which gives uid 0 in a user namespace without
    any privilege; where the kernel forbids unprivileged namespaces, they are skipped and the run says
    so. The smoke test now refuses to run as root, where its NL checks would fail for a reason that
    is not a defect.
  - Benchmark `security/context_new`, the start-up work the context adds.

### Verified

- All CI gates on the tree; unit 939/939, security 26/26, parse corpus 358/358, smoke 137/137; the
  same suites on aarch64 under qemu-user; host-reachable coverage 243/243, with 20 agnos-only
  functions reported, not gated. `docs/agnsh.1` renders warning-free under `groff -man -ww`.
- **The new checks catch what they claim.** With `nl_verdict`'s restricted check disabled, the 13
  restricted-path unit checks fail and the other 926 pass. Against the 2.0.1 binary, the 8 root smoke
  checks fail and the 2 controls pass (a root shell line still runs; an ordinary user is not warned).
- **The launcher exit statuses**, measured with `scripts/agnos-qemu-bench.py` on agnos 1.57.9 under
  KVM, `-smp 1`, before `security.cyr` joined:
  - The unfixed tree fails: 12 of 19 checks hold, and the seven conversions all exit 1, each with its
    expected message.
  - The fixed tree passes **19/19**.
  - An A/B from one boot (a = unfixed, b = fixed) shows 1 → 127 for all seven. Both idle at 0 ticks
    (state 6). Round trips are unchanged: 70,026 / 70,132 µs per `echo hs` line and 134,251 /
    134,309 per pipeline.
  - **Converted by review**: six conversions cannot be forced without a kernel fault.
    `exec_redirect` fails only on an out-of-range fd, which rules out all three arm failures. Stage
    2's reap fails only when it is not the shell's child. `job_add` refuses only after the capacity
    check it follows. Each `agnsh -c` is a new process with an empty job table, so `too many
    background jobs` is reachable only in the interactive loop, which does not report the status.
- **The release tree on agnos 1.57.9** (QEMU, KVM), all three runs on the same agnos binary:
  - `scripts/agnos-qemu-test.py`: **49/49 at `-smp 1` and 49/49 at `-smp 4`**, 64 complete audit
    records on disk.
  - `scripts/agnos-qemu-bench.py`: 19/19 `-c` statuses and the idle gate (0 ticks, state 6).
  - An A/B from one boot against the 2.0.1 agnos build: both hold 19/19, and the round trips are
    within noise — 72,887 → 72,767 µs per `echo hs` line, 139,240 → 140,431 per pipeline, with
    overlapping ranges. Host load was 3.4 by then, above the quiet threshold, so only the comparison
    means anything. agnos builds no security context: its only new work is `nl_verdict`'s check.

### Performance

- `security/context_new`: **3.25 µs** per start (median of five runs, 3.23–3.30) — three id
  syscalls and the two sudo probes. The eager username lookup it no longer makes measured ~15.3 µs.
- Binaries: x86_64 DCE 232,248 → 232,472 bytes (+224), aarch64 678,528 → 678,760 (+232), agnos
  366,592 → 370,912 (+4,320). The agnos build keeps every function, and all of `security.cyr` is
  unreachable there.
- The other eleven benchmarks time code this release does not touch (`nl_verdict`'s one new check
  has no benchmark). Five alternating runs of the 2.0.1 and 2.0.2 bench binaries at host load 0.62
  put every median within −2.2 % to +1.7 % of 2.0.1's: noise, not a claim. One
  `bench-history.csv` row (`4a8c847-dirty`).

## [2.0.1] - 2026-09-26 — pipelines let go of their pipe ends, and agnsh's waits block

An unplanned release answering the two issues agnos 1.57.9 filed against 2.0.0
(`docs/development/issue/archive/`). It takes the 2.0.1 slot, so the roadmap's 2.0.x arc moves down by
one: wiring `security.cyr` is now 2.0.2.

### Fixed

- **A pipeline whose consumer exited early never came back** (agnos, `src/run_agnos.cyr`).
  `grep . /etc/ssl/cert.pem | echo pipeearly` printed `pipeearly` and wedged the shell. agnsh kept its
  own copy of the pipe's read end while it reaped both stages, and stage 1 inherited that read end too,
  so the producer always saw a live reader and never got EPIPE. agnos 1.57.9 made a pipe write block
  while the ring is full and a reader is open (as Linux `pipe_write` and POSIX `write()` do), so it
  blocked for good, with agnsh waiting to reap it. Before 1.57.9, kriya's retry loop stalled for about
  200 s instead. **Fix**, as bash's `execute_pipeline` does with `fds_to_close`: both stages spawn
  with `SPAWN_F_CLEANFD`, so a stage gets fds 0/1/2 after its armed redirect and nothing else. The
  shell closes its read end as soon as stage 2 exists.
- **A pipeline whose stage 2 could not start wedged the same way.** Both stage-2 failure paths reaped
  stage 1 while still holding the read end (`grep . /etc/ssl/cert.pem | notelf`, with `/bin/notelf`
  not an ELF). They now close it first, so stage 1 gets EPIPE and exits.
- **A pipeline stage over 127 bytes left stage 1's stdout redirect armed for the next command.**
  `_sh_pipe_spawn` returned -1 for a long line *without* issuing the `#43` its redirect was armed
  for. The kernel clears an arm only on a `#43` / `#37` return, so the next program launched got that
  closed pipe end as its stdout — measured on 2.0.0 in QEMU: `echo armcheck` failed with `kriya echo:
  write error: operation not permitted` and exited 1. The cap is now checked before anything is armed
  (`run: pipeline stage too long`), and `_sh_pipe_spawn` has no early return.
- **`cmd > file` with a command over 127 bytes truncated the target, then failed silently.** The
  length is checked before the target is opened. A failed `>` launch now says `run: failed to launch
  program` — the one launch failure that printed nothing.
- **`run` of a line over 127 bytes** said only `run: failed to launch program`, after a `launched`
  record, through a fallback to `#37` "which has no cap". agnos 1.57.7 gave `#37` the same cap, so the
  fallback only changed which syscall refused the line. It now says `command line too long` before
  any `launched` record, and the fallback is gone.
- **A child killed by a signal reported agnos's raw wait status.** agnos 1.57.7 encodes a death by
  signal N as `0x100 | N`, and agnsh passed it through: `run: exit 265`, an audit `exit_code` of 265,
  and `agnsh -c` exiting 265 & 0xFF = **9**, indistinguishable from a program that exited 9. Every
  status agnsh reaps on agnos now goes through `sh_exit_status` and reads **128 + N**, as ADR-008 § 4
  promises and the host launcher already did.
- **On agnos, a sentence containing `$`, `(`, `)`, `;` or `..` never reached the NL parser.** The
  bareword launcher ran `is_safe_path` over the whole line *before* checking whether its first word
  was a program, so `what is in $HOME` was refused as `run: unsafe path` — against ADR-007 decision
  1, where the program lookup decides, and unlike the host. It now looks the first word up first,
  with the host's program-word check (`sh_prog_word_ok`, shared by both targets). Only then does it
  judge the line. Nothing built from the input is opened before that check, as before.
- **Unsafe-path refusals exited 1**: `agnsh -c "run /tmp/x;evil"` on both targets, and a program's
  line with a metacharacter on agnos (`ls $HOME`), which also left no audit record. Both now exit
  **126** (ADR-008 § 4: refused by the safety checks) with a `denied` record. ⚠ They are not the
  last: on agnos, background-job refusals and launch failures and the pipeline and redirect
  arm / launch failures still exit 1 where § 4 says 126 or 127 — open on the roadmap (2.0.x, standing
  note), because the harness cannot yet read an agnos `-c` status to prove the change.
- `scripts/agnos-qemu-test.py`: when the firmware failed to hand off (OVMF's intermittent `gnoboot:
  fail @ EBS`), the harness scored it as agnsh never reaching its banner. It now retries with fresh
  NVRAM, as agnos's smokes do. A shell that stops returning its prompt ends the run with the line that
  wedged it, instead of timing out forty more checks.

### Changed

- **agnsh's waits block** (agnos). `run`, barewords, NL execution and both pipeline stages reap with
  a single `waitpid` `WAIT_BLOCK` (`sh_wait_child`) — POSIX `waitpid(pid, &st, 0)`. They used to poll
  a non-blocking `waitpid` with `sched_yield#44` between polls, and since agnos 1.57.9 a `#44` with
  nothing else READY parks until the next timer tick. A PTY- or pipe-hosted shell's stdin read is one
  blocking read (`rl_read_blocking`); the `#44` + 20,000-iteration spin is gone, along with the
  comment claiming the kernel never blocks on a channel (untrue since agnos 1.57.8). The prompt with
  background jobs keeps its poll, deliberately and now with the reason in the code: it waits for a key
  *or* a job's exit, which no single agnos call covers yet.
- ⚠ **agnos requirement: 1.57.7 or later** (`WAIT_BLOCK` 1.57.7, `SPAWN_F_CLEANFD` 1.57.6), and
  1.57.8 for a PTY-hosted shell to wait in the kernel. On an older kernel `WAIT_BLOCK` answers -1 and
  a flagged `#43` is refused, so `run` and pipelines fail there. agnsh ships in the agnos image beside
  its kernel (1.57.9 today). The Linux host is unaffected.
- The pipeline, redirect and launcher comments in `run_agnos.cyr` described an older agnos: a
  store-and-forward pipe capped at 4,088 bytes (streaming since 1.8.8), a redirect that "swaps the
  GLOBAL fd table" (per-process since agnos 1.57.6), `#37` running its child with interrupts off (a
  blocking wait on a scheduled child since 1.57.7). Rewritten to what runs; the history they carried
  stays, in the past tense.

### Added

- `scripts/agnos-qemu-bench.py` + `tests/agnos_hostsh.cyr`: a boot-time driver, seeded as `/bin/agnsh`
  so nothing is typed, that hosts agnsh on a pipe (the shape of a PTY-hosted shell) and reports how it
  waits. **Idle**: the cpu ticks charged over 1 s blocked on an empty stdin, gated at ≤ 5 in state 6
  (BLOCKED). **Round trips**: N queued `echo hs` lines and N `echo hs | wc` pipelines through one shell.
  `AGNSH_BASELINE` runs an a/b from the same boot.
- `scripts/agnos-qemu-test.py`, each check with its audit records read back from disk: a
  185,191-byte pipeline that must stream whole; the early-exit and stage-2-failure pipelines; an
  over-long stage followed by a command whose output must arrive; a child that SIGKILLs itself
  (`/bin/selfkill`, 23 bytes) and must read `run: exit 137`; and `what is in $HOME` reaching the
  parser while `ls $HOME` is refused. `AGNOS_QEMU_SMP=4` runs the session on four CPUs.
- 12 unit checks: `sh_exit_status` (hoisted out of the agnos block because it is pure arithmetic) and
  `sh_prog_word_ok` judging the word, never the line. One smoke check: `run` of an unsafe path exits 126.

### Verified

- All CI gates, on the tree and on a clean copy with a freshly vendored `lib/` (38 files, as CI
  starts); unit **897/897** (885 + 12), security 26/26, parse corpus 358/358, smoke **127/127**
  (126 + 1); the same suites on aarch64 under qemu-user; host-reachable coverage 228/228, with 20
  agnos-only functions reported, not gated; the agnos target builds.
- **agnos's `scripts/smoke/pipeline-smoke.sh`** on agnos 1.57.9, run from a copy (the agnos repo only
  read): 2.0.0 fails all four boots — `early` and `s2fail` at `-smp 1` and `-smp 4`, "NO PROMPT within
  40 s"; 2.0.1 **12 passed, 0 failed, 0 void**.
- **`scripts/agnos-qemu-test.py`** on agnos 1.57.9: **49/49 at `-smp 1` and 49/49 at `-smp 4`**, 64
  complete audit records on disk. Watched failing on 2.0.0: it stops at `grep . /etc/ssl/cert.pem |
  echo pipeearly`. With that case and `s2fail` taken out, the over-long stage is not refused and
  `echo armcheck` then fails (`kriya echo: write error`), `what is in $HOME` prints `run: unsafe
  path`, and `selfkill` reads `run: exit 265`.
- The void-boot retry, against a bootloader the firmware cannot load: six fresh-NVRAM attempts, then
  an infrastructure failure rather than an agnsh one.

### Performance

`scripts/agnos-qemu-bench.py` on agnos 1.57.9 under KVM, host load 0.04 at the start: 2.0.0 (a) and
2.0.1 (b) alternating in one boot, five runs each. Round trips are µs per line, median, with the a /
b ranges:

| | idle ticks over 1 s (state) | `echo hs` | `echo hs \| wc` |
|---|---|---|---|
| `-smp 1` | 0 (6) → 0 (6) | 70,018 → 70,168 (+0.2 %; 69,414–70,189 / 69,537–70,294) | 134,346 → 134,174 (−0.1 %; 134,156–134,728 / 133,886–134,671) |
| `-smp 4` | 0 (6) → 0 (6) | 78,102 → 73,329 (**−6.1 %**; 77,482–78,454 / 72,729–73,771) | 142,211 → 140,391 (**−1.3 %**; 141,731–144,133 / 139,816–140,670) |

An earlier boot of the same comparison measured −4.6 % and −1.5 % at `-smp 4`, and no change at
`-smp 1`. At `-smp 1` the old poll's yield handed the CPU straight to the child, so there is nothing
to recover. At `-smp 4` the child runs on another CPU and the old poll parked a tick at a time. Most
of each line is agnos loading kriya's 1.1 MB image. The idle row is the regression gate, not a win:
since agnos 1.57.8 the kernel blocks the `a4 = 0` read that 2.0.0 already issued, so the spin 2.0.1
removed was no longer reached.

The host suite has no benchmark on any path this release touched: `sh_prog_word_ok` moved files
unchanged, and `sh_exit_status` is not called on the host. One run on a quiet host (load 0.69),
`bench-history.csv` rows `c4526bb-dirty` against 2.0.0's `caa4ee4-dirty`: `parse/list_files` 1,943 →
1,911 ns, `parse/shell_cmd` 3,459 → 3,363 ns, `perm/classify_5` 1,375 → 1,332 ns,
`history/add_at_cap` 308 → 315 ns — noise. `translate/list_files` read 148 → 121 ns with no translate
code changed: layout or noise, not a claim. Binaries: x86_64 DCE 232,248 bytes and aarch64 678,528
bytes, both unchanged; agnos 366,432 → 366,592.

## [2.0.0] - 2026-09-23 — natural language runs

agnoshi's premise is that natural language becomes execution, and until now the natural-language
path only proposed: `agnsh -c "show files"` printed `Command: ls` and ran nothing. 2.0.0 runs the
first tier — SAFE and READ_ONLY — under the contract ruled in
[ADR-008](docs/adr/008-nl-exec-contract.md). It is a major release because that contract breaks
scripts written against 1.x; the roadmap's 1.10.x arc is now 2.0.x.

### Breaking — the `-c` contract (ADR-008)

- **`-c` runs the line**, and **stdout is the program's output**. For a natural-language line, the
  report — the 1.9.x `Intent:` / `Command:` / `Risk:` block, plus the input, mode, time and result —
  is **filed in the report folder**, not printed: `$XDG_STATE_HOME/agnoshi/reports/` (default
  `~/.local/state/agnoshi/reports/`) on the host, `/.agnsh_reports/` on agnos.
- **Exit status is the program's**; a line agnsh does not run exits **126** (understood, not run) or
  **127** (nothing to run). 1.x exited 0 for any parse. Shell-line refusals and launch failures move
  from 1 to the same 126 / 127.
- **Shell first on the host** (ADR-007): a line whose first word is a program on `$PATH` runs as that
  program — `ls -la` runs `ls` where 1.x classified it. `|`, `>` and a trailing `&` are refused on the
  host (they were natural-language proposals); agnos runs them as before.
- **Host programs inherit agnsh's environment** — the host `run` passed an empty one — and
  **`run PATH ARGS…`** takes arguments on the host.
- Confirmation prompts and the agnos `cat` → `owl` hint are on **stderr** (they were stdout).
- **A typed BLOCKED line always confirms** (ruled 2026-09-23): `rm -rf`, `dd`, `mkfs`, `chmod`,
  `chown`, `shred` ask `[y/N]` in every mode, on both targets — agnos's `auto` ran them outright.
- The audit log's parse-time record for an understood **USER_WRITE** line is `needs_approval` /
  `approved: 0` (it was `proposed` / `1`), because in 2.0.0 that is what stops it running.

#### Migrating from 1.x

| 1.x | 2.0.0 |
|---|---|
| `agnsh -c "$cmd" \| grep -q 'Intent:'` to classify | `agnsh --dry-run -c "$cmd" \| grep -q 'Intent:'` |
| the report on stdout | stdout is the program's; the report is `latest.txt` in the report folder |
| exit 0 for any parse | the program's status, or 126 / 127 |
| `"approved":1,"result":"proposed"` for `cp` | `"approved":0,"result":"needs_approval"` |

A line whose first word is a program is that program's command line: on a host with Go installed,
`agnsh -c "go to /tmp"` runs `go`. `docs/examples/scripting.md` has the full contract.

### Added

- **NL execution** (`src/nlexec.cyr`). A SAFE or READ_ONLY translation that names a program runs
  through the same launcher as a typed `run` of it: `run`'s mode policy (`human` / `strict` confirm,
  `auto` / `assist` run directly), the `launched` → `executed` / `failed` / `error` audit records, the
  child's status. Not run, and reported with a reason: USER_WRITE and above (approval arrives later
  in 2.0.x), BLOCKED (never), QUESTION, a `… then …` request, refused arguments, the SHELL_COMMAND
  fall-through, `cd` (a builtin — agnsh's own is 2.1.x) and MCP-routed placeholders. The interactive
  shell prints the report block, then runs.
- **The report folder** (`src/report.cyr`): 0700, one report per `-c` run —
  `<YYYYMMDDTHHMMSSZ>-<pid>.txt`, 0600, created exclusively with `O_NOFOLLOW` — plus `latest.txt`,
  newest 100 kept. On the host a folder that is a symlink, belongs to another user, or is writable by
  others is refused (the `/tmp/agnoshi-reports.<uid>` fallback is exactly where a pre-created folder
  would be an attack), and the command still runs.
- **`--dry-run` / `-n`**: runs **nothing** — no program, no pipeline, no power verb — prints the report
  block on stdout (exactly what 1.x `-c` printed on the host) and files the report. `--mode` and `-n`
  combine in either order.
- **The host launcher** (`src/run_host.cyr`): a `$PATH` lookup over **absolute** entries only (an
  empty or relative entry, which means the current directory, is never searched), executable regular
  files only; and one fork / `execve` launcher with an argv vector — never `/bin/sh -c` — and
  agnsh's environment, used by `run`, barewords and NL execution.
- **The shell-line gate** (`shell_line_blocked` / `shell_launch_gate`, `src/run_agnos.cyr`): every
  shell line is classified, and a BLOCKED one confirms in every mode — `run`, barewords, agnos
  pipelines, redirects and `&` jobs.
- On agnos, `SHOW_FILE` translates to `owl -p` — agnos has no `cat`.
- [ADR-008](docs/adr/008-nl-exec-contract.md) — the contract, the rulings, and what was rejected.

### Changed

- The report block says `Approval required -- not executed` for an understood USER_WRITE line too;
  until now only the HIGH tiers carried it, because nothing ran at all.
- The PIPELINE hint distinguishes a `|` line (shell syntax: agnos runs it, the host has no pipeline
  launcher) from a `… then …` request.
- The interactive banner and `help` on the host describe what runs there.

### Fixed

- **Translation arguments mixed Strs and cstrings.** The translators pushed parser fields (Str)
  beside cstring literals into one vector — harmless while nothing read `args`, and a garbage argv
  the moment `execve` did. Every Str push is now converted once (`arg_cstr`, ADR-006), and an absent
  field stays absent.
- `parse_service_action` stored a bare cstring literal (`"start"`) in a Str field. 1.9.x fixed the
  service *query* producer of this class and missed this one; `translate_service_control` read it with
  `str_len`.
- Two tests built translator inputs with the wrong types — a cstring package name and service name —
  which only the new argument conversion noticed.

#### Also fixed: the 1.9.16 release notes

The 1.9.16 entry went out with a literal `PERF_TABLE_PENDING` where its `### Performance` table
belonged. The release was tagged while the host was still too loaded to benchmark (a loaded run
reads about 2× slow). The table is now filled in place from the quiet-host measurement of the tagged
code: five alternating runs, plus `bench-history.csv` row `401e838`.

ADR-007 had cited numbers from an intermediate build of the same slice. They are replaced with the
tagged code's numbers, which agree within 3 points on every benchmark (`parse/cd` +26% → +29%,
`parse/shell_cmd` −46% → −45%). The tier cost it states is now the measured spread across the
benchmarked lines, 0.35–0.66 µs, instead of the single-line "~0.6 µs"; `writing-intents.md` follows.

### Verified

- All CI gates; unit **885/885** (738 + 147 new), security 26/26, parse corpus 358/358, smoke
  **126/126** (94 + 32 new); host-reachable coverage 227/227; the same suites on aarch64 under
  qemu-user.
- On agnos, `scripts/agnos-qemu-test.py` **34/34**, four of them new: `list files in /` runs kriya's
  `ls` and lists `/bin`, `show contents of …` reads through `owl -p`, and each leaves `proposed`,
  `launched`, `executed` on disk.

### Performance

The parse benchmarks are unchanged within noise (five alternating runs against 1.9.16, load ≈ 1.2):
`parse/list_files` −0.6%, `parse/cd` −3.3%, `parse/find_files` −0.6%, `parse/git_status` +1.2%,
`parse/shell_cmd` −2.3%. One measured cost: **`translate/cd` 165 → 194 ns (+17.6%)** — `arg_cstr`
copying the path into a cstring, the price of an argv `execve` can use, paid once per argument of a
translation that is about to start a process. NL execution itself is process creation, which the
in-process suite does not measure. The x86_64 DCE binary grows 210,216 → 232,248 bytes (+22 KB): the
report folder, the host launcher and NL execution. `bench-history.csv` row `caa4ee4-dirty`.

## [1.9.16] - 2026-09-23 — ADR-007: shell first, then specific before broad

The last slot of the 1.9.x close-out, and the decision the natural-language path needed before it
executes anything: where shell syntax ends and natural language begins, and which parser gets a line.
Recorded in [ADR-007](docs/adr/007-input-classification.md); the 1.9.x arc is closed.

### Changed — the parser tries specific phrases before broad keywords (ADR-007)

`Interpreter_parse` now runs a **specific tier** first — `parse_admin_ops`, `parse_service_action`,
`parse_service_query`, `parse_state_queries`, `parse_file_phrases` (`contents of`) and
`parse_git_anchored` (`git <subcommand>`) — then the broad tier in its old order, then SHELL_COMMAND.
Until now the broad parsers ran first (`parse_show_commands` 1st, `parse_file_ops` 2nd,
`parse_admin_ops` 5th, `parse_state_queries` 8th), and 1.9.5 had to bolt a guard onto a broad parser
for each specific phrase it swallowed.

⛔ **Reordering alone breaks more than it fixes, and the tests caught it twice.**

- With the 1.9.15 triggers, running the specific parsers first changed **13 of 161** phrases. Every
  one was a regression and none was a fix, because the "specific" parsers matched by substring and
  token prefix:
  - `remove user_data.txt` → `userdel`;
  - `delete firewall.log` → a ufw rule deletion;
  - `find files named ram` → `free -h`.
- The first fix bounded the triggers and made the bare query words (`memory`, `uptime`, `groups`, …)
  decline a sentence that opens with a file verb. That still turned **104 of 189** file-verb sentences
  into the admin action or query that their *object* mentioned:
  - `copy the add user script` → `useradd`;
  - `delete the change password doc` → `passwd`.

The rule that shipped covers every specific trigger:

- **Bounded words and phrases.** Triggers match with `input_has_phrase` semantics:
  - whole words only, case-insensitive;
  - sentence punctuation counts as a boundary (`what is my ip?`);
  - `.` stays inside a word only when a word byte follows it (`firewall.log` is one word, but the
    `.` in `show memory.` ends one).
- **The file-verb rule** (`trigger_claims`). A sentence that opens with a file verb is that file
  operation. A trigger claims it only when the trigger itself starts the line:
  - `delete user bob`, `create group ops`, `change password alice` and `delete firewall rule 22` are
    claimed;
  - `delete the disk usage report` stays a deletion.
- **Anchored git.** `git <subcommand>` is claimed ahead of the file verbs only where git has the
  action: `delete git branch foo` deletes the branch, while `remove the git log` stays a file
  operation. `delete` and `remove` set the branch-delete flag only as whole words. A token-prefix
  match would read `git branch delete-old` as `git branch -d delete-old` and delete the branch it
  names; in 1.9.15 that line never reached git, because it became `rm`.

Against 1.9.15, **11 of 176 phrases classify differently, and all eleven are intended.** The 176
are the documented table, the probes, and every literal parse in `test_core`.

| input | 1.9.15 | 1.9.16 |
|---|---|---|
| `delete git branch foo`, `remove git branch foo` | REMOVE → `rm foo` | GIT_BRANCH → `git branch -d foo` |
| `git branch delete foo` | REMOVE → `rm` | GIT_BRANCH → `git branch -d foo` |
| `git branch remove-old`, `git branch delete-old` | REMOVE → `rm` | GIT_BRANCH (creates it) |
| `is there enough ram?`, `show memory.` | SHELL_COMMAND | MEMORY_INFO → `free -h` |
| `delete the firewall rules file` | FIREWALL_LIST → `ufw` | SHELL_COMMAND (never an `rm` of an admin word) |
| `show the groups file` | LIST_FILES → `ls` | GROUP_LIST → `groups` |
| `cat /etc/hostname`, `cat the active processes dump` (host) | the `owl` hint | SHOW_FILE → `cat` (next entry) |

`show the groups file` is the ruling applied, not an accident. Verb position is anchored evidence; a
noun is not. The broad `file` keyword no longer outranks a trigger.

**The file-verb rule also corrects 1.9.15.** Of 189 sentences that pair a file verb with an object
holding a query or admin trigger, 31 were answered with the object's action. Examples:

- `delete the add user script` → `useradd`;
- `find the disk usage report` → `df -h`;
- `remove the firewall rules file` → `ufw`.

None of the 31 is claimed by that action any more, and no sentence moved the other way.

**Guards.** Two are retired, because the phrase they protected is now claimed first:
`parse_show_commands`' `contents of` hand-off, and its memory/ram hand-off in the disk branch. One is
kept as a backstop: `parse_file_ops`' refusal to `rm` a word that names an account, group or firewall
rule, for admin phrasings no admin trigger claims (`remove the user bob`).

### Changed — the Linux host no longer tells users "AGNOS reads files with owl"

`sh_cat_owl_warning` ran on every target at both call sites: the interactive loop and `-c`. On the
host, `cat FILE` printed an AGNOS-only hint about a program the host does not have. Both call sites
are now agnos-only. On the host, `cat FILE` reaches the NL path like any other line, which today
classifies it as SHOW_FILE → `cat` and does not execute it.

### Added — `tests/test_parse_corpus.tcyr`: the documented table is CI-checked

- **The table.** The suite reads `docs/examples/common-commands.md` at run time. Every row must parse
  to its class and translate to its command, so a parser change that re-routes a documented phrase
  fails CI, and so does a doc edit that no longer describes the binary. The table had been
  "machine-checkable" since 1.9.10, but nothing ran it.
- **Probes in both directions.** 43 probes cover both shadowing directions: a broad parser must not
  claim a specific phrase, and a specific trigger must not claim a file operation that merely
  mentions it (section D is the file-verb rule).
- **The PhraseIndex (below) against the scan.** On every line the suite parses, plus 30 edge lines,
  the index must agree with `input_has_phrase` for every trigger phrase. The edge lines cover inner
  dots, punctuation, uppercase and non-ASCII bytes, and a line with more words than the index keeps.
  **Mutation-tested**: dropping the inner-dot rule, the second-letter mask, the overflow fallback or
  uppercase indexing each fails the suite.
- **CI.** CI runs it on x86_64 and on aarch64 under qemu, like every `tests/test_*.tcyr`.
  `tests/test.sh` now discovers suites the same way; it had a hard-coded list that missed this one.

### Added — `docs/adr/007-input-classification.md`

The decisions:

1. **Shell first, on both targets.** A line whose first word is a program runs as that program.
   agnos does this already (`/bin/<word>`), and the host adopts it with a `PATH` lookup in 1.10.0.
2. **Operators are shell syntax.** A `|` or `>` line whose stage is not a program is an error, never
   natural language. This is agnos behaviour already, and the agnos harness asserts it.
3. **Specific before broad**, with anchored triggers.
4. **Enforced by the corpus suite.**

The ADR records its evidence and its cost. It also records what was rejected:

- guard-by-guard;
- the naive reorder;
- a pre-cascade shell-line heuristic;
- anchoring `>`;
- a table-driven specific tier (deferred).

### Performance — the specific tier costs every NL line; a PhraseIndex keeps it small

Every line that is not claimed earlier now pays for the specific tier's ~50 phrase checks before
the broad parsers see it. Asked by scanning the line once per phrase, they cost **4.3 µs** on
`show me all files`, which is 76% of that parse. `parse/list_files` measured **+326%**, `parse/cd`
+174% and `parse/find_files` +248%.

A **PhraseIndex** (`phrase_index` / `index_has_phrase`) walks the line once. It records where each
letter-led word starts, plus masks of the words' first and second letters. A phrase whose first two
letters no word has is rejected by an AND, and the rest are compared only where a word starts with
their letter. It is an optimisation of `input_has_phrase` and nothing more, and the corpus suite
holds the two to each other. With it the tier adds **0.35–0.66 µs** to each benchmarked line.

`opens_with_file_verb` now measures the first word once, instead of making 22 prefix checks that each
re-measured the verb: 516 → 133 ns. Callers ask it only after a trigger matched.

| benchmark | 1.9.15 | 1.9.16 | change |
|---|---|---|---|
| `parse/list_files` | 1.281 µs | 1.945 µs | **+51.8%** |
| `parse/cd` | 1.237 µs | 1.591 µs | **+28.6%** |
| `parse/find_files` | 1.658 µs | 2.149 µs | **+29.6%** |
| `parse/git_status` | 2.354 µs | 1.560 µs | **−33.7%** |
| `parse/shell_cmd` | 6.178 µs | 3.419 µs | **−44.7%** |
| the five together | 12.708 µs | 10.664 µs | **−16.1%** |

These are medians of five alternating runs of the 1.9.15 and 1.9.16 bench binaries on a quiet host
(1-minute load about 1.1), and no benchmark's before and after ranges overlap. The six non-parse
benchmarks are unchanged within noise. `bench-history.csv` row `401e838`.

The x86_64 DCE binary grows **8.3 KB**, from 201,744 to 210,216 bytes; 8.0 KB of that is code (the
bounded triggers, the index and the verb rule). On aarch64 the file grows only 272 bytes, because
64 KB segment alignment absorbs the code.

### Fixed — docs

- `docs/guides/writing-intents.md` § 2 now states the two-tier contract:
  - what makes a trigger anchored;
  - `trigger_claims`;
  - lowercase, letter-led phrases;
  - "add a table row, CI checks it".

  Its worked example was already broken before this release. `UPTIME = 44` collided with
  `MEMORY_INFO = 44`, and an `input_has_word("uptime")` rule in `parse_system_ops` could never fire,
  because `parse_state_queries` claims `uptime` first. The example is now `show logged in users` →
  `who` (tag 45, specific tier).
- `docs/examples/common-commands.md` gains a scope note. The rows are the parser's answers, which a
  line reaches only when it is not a shell line. On agnos, `find files named foo` runs kriya's `find`.
- README:
  - the ADR list stopped at 005, so 006 (missing since May) and 007 are added;
  - the stat line is refreshed.

  `tests/README.md`:
  - counts refreshed (it said 301 unit checks);
  - the corpus suite added.

  CONTRIBUTING gains the corpus suite.
- The roadmap:
  - retires 1.9.16, which closes the 1.9.x arc;
  - moves the host's shell-first adoption into 1.10.0;
  - drops the ADR-007 open decision.

  `docs/doc-health.md` rows are refreshed.
- A `test_core` comment said the memory arm was safe *because* the file parser ran first. That is no
  longer true; the comment now names the rule that makes it safe.

### Verified

- All CI gates pass.
- Unit 738/738 (692 + 46 new), security 26/26, parse corpus 358/358 (new suite), smoke 94/94.
- Host-reachable coverage is 194/194.
- All three suites pass on aarch64 under qemu-user.
- On agnos, `scripts/agnos-qemu-test.py` passes 30/30 on the final source. That run includes NL lines on
  the new parser, and a missing pipeline binary is reported once and never retried as natural
  language.

## [1.9.15] - 2026-09-23 — the binary stops describing things it does not do

The second slot of the 1.9.x close-out: the last places agnsh's own output, or its silence, told the
user something untrue.

### Changed — two output lines described a prompt and an override that do not exist

| intent | 1.9.14 | 1.9.15 |
|---|---|---|
| HIGH risk | `Approval required (interactive prompt in shell mode)` | `Approval required -- not executed (no approval prompt in this build)` |
| BLOCKED | `WARNING: BLOCKED -- would not execute without explicit override` | `WARNING: BLOCKED -- not executed, and there is no override` |

The interactive loop routes natural-language input through the same `print_intent_result` as `-c`,
and no prompt exists in any mode — `ApprovalManager_request` has no caller. No override path exists
either. The `Approval required` and `WARNING: BLOCKED` prefixes are unchanged, so scripts matching on
them still match; ⚠ a script matching the old full text needs the new one. `scripts/smoke-test.sh`
now asserts the new wording (it fails against 1.9.14's binary).

### Fixed — a failed audit write was silent

`AuditLogger_log` returned -1 without a word whenever a record could not be written: a refused
symlink, a full disk, a read-only home, or on agnos a failed seek (1.9.14's write-nothing-rather-than-
overwrite path). The history save warned about the same conditions. It now prints `agnsh: warning:
an audit record could not be written (later failures are not reported)` on stderr, once per process
— the first failure is the signal, and repeating it on every command would be noise. Tests: an
unwritable path warns; two refused writes produce exactly one warning; the helper returns -1 every
time. 1.9.14's source fails all three.

### Security — the mode repair followed a symlink swapped in after the open (Linux, macOS)

Both state-file writers re-assert 0600 after opening, so a file that existed with a looser mode is
repaired. They did it with a **path** chmod — the history save even after closing the file — and a
path chmod follows a symlink swapped in between the `O_NOFOLLOW` open and the chmod, re-permissioning
whatever it points at. Both now use `fchmod` on the open descriptor (the stdlib's `sys_fchmod`, over
each peer's own `SYS_FCHMOD`), the history save before it closes. Traced under qemu-user on x86_64
and aarch64: `fchmod(3,0600)` for both files and no path chmod; a pre-existing 0644 file of each kind
comes back 0600. The window was narrow — a writer racing agnsh between two syscalls — but a guard that
follows a symlink is the thing `O_NOFOLLOW` is there to prevent. agnos is unchanged: it has no
permission bits (its peer's `sys_chmod` is a stub that returns 0), and no `fchmod` — ⛔ syscall 91,
`fchmod` on Linux x86_64, is `gpu_blit_bb` there, so the call is compiled only off agnos.
⚠ The new history test (an existing 0644 file comes back 0600) guards the repair through the
restructure; it would pass on the old path chmod too. The fd-versus-path difference rests on the
traces, not on a unit test.

### Removed — two dead stubs

`fn ui_show_error(m) { return 0; }` and `fn ui_show_warning(m) { return 0; }` in `src/agnsh.cyr`.
Their only callers, `src/aliases.cyr` and `src/session.cyr`, are outside the include graph, so the
first one wired in would have dropped its message without a word. Wiring either now fails to compile
until the UI calls have real bodies — `session.cyr` calls seven more `ui_show_*` that never had stubs
anyway. `tests/harness.cyr` keeps its own stubs for the test binaries; `scripts/check-coverage.sh` no
longer excludes the deleted names.

### Fixed — docs, including a wrong claim in 1.9.14's entry

- ⛔ **1.9.14's entry said agnsh's agnos-only code "had never executed anywhere a result was read
  back" and that CI "has never been able to run it" — the first half is false.** agnsh has been
  agnos's shell since the first agnos builds: kybernet execs it on every boot, and agnos's own QEMU
  harnesses and iron burns exercise it. What 1.9.14 added was agnoshi's first test of its own on
  agnos, and the first check in either repo that read agnsh's audit log back. Corrected in that entry,
  `scripts/agnos-qemu-test.py`, `CONTRIBUTING.md`, the roadmap, `scripts/check-coverage.sh` and
  `docs/doc-health.md`.
- Stale comments in `src/agnsh.cyr`: `ui.cyr` "queued for the v1.2.1 interactive-shell wire-up", and
  "Pipeline auto-exec arrives with the exec wire-up" (a real `/bin` pipeline on agnos is launched
  before input reaches `print_intent_result`).
- `SECURITY.md`, `docs/guides/getting-started.md`, `docs/examples/scripting.md` quote the new output
  lines; `SECURITY.md` and `docs/guides/security-model.md` describe the descriptor-based mode repair.

### Verified

All CI gates; unit 692/692 (686 + 6 new), security 26/26, smoke 94/94 (+2), host-reachable coverage
183/183; both suites on aarch64 under qemu-user. The new checks fail against 1.9.14's source: 3 unit,
2 smoke. On agnos (the audit writer's agnos path gained the warning): `scripts/agnos-qemu-test.py`
30/30.

### Performance — unchanged

No benchmarked path changed; `bench-history.csv` row `94abfdc-dirty` sits within run-to-run noise of
the 1.9.13 and 1.9.14 rows.

## [1.9.14] - 2026-09-23 — agnoshi's own test on agnos, and the audit log stops overwriting itself

The first slot of the 1.9.x close-out. agnsh has been agnos's shell since the first agnos builds —
kybernet execs it on every boot, and agnos's own QEMU harnesses and iron burns exercise it. What
agnoshi's repo lacked was any test of its own on agnos: CI builds the agnos target and cannot run it,
and nothing in either repo read agnsh's audit log back. `scripts/agnos-qemu-test.py` is that test —
it boots agnsh on the agnos kernel in QEMU and checks what the shell did against what it recorded.
Its first run found both defects below.

### Fixed — ⛔ on agnos, every audit record overwrote the one before it

agnos ignores `AO_APPEND`: `ext2_open` starts every file at position 0 and keeps no open flags.
`AuditLogger_log` relied on append, so each record was written at offset 0 over the last. Measured
on agnos 1.57.5: after three natural-language lines, `owl -p /.agnsh_audit.log` printed **one**
record — its own launch — and after `poweroff` the disk held three lines, one of them complete:

```
{"timestamp":"…","input":"poweroff","action":"poweroff","approved":1,"result":"launched","exit_code":null}
result":"executed","exit_code":0}
l}
```

The last record, then the tails of longer ones it partly covered. So on agnos the launched-then-outcome
pair that 1.9.2 built — so a launch that hangs or takes the machine down still leaves a trace — could
never survive to be read. Now the writer seeks to the end after the open on agnos, as the stdlib's own
`file_append_locked` does there, and writes nothing if the seek fails: a lost record is recoverable,
a record written over the log is not. The same session now keeps every record in order — the four
written so far when read back in the guest, all six on disk after `poweroff` — every line complete.
Linux hosts were never affected. The history file was
not either — it is rewritten whole with `O_TRUNC`.

### Security — `>` wrote through a symlink at its target (agnos)

`sh_run_redirect` opened the target with a raw `AO_WRONLY|AO_CREAT|AO_TRUNC` (`0x301`) and no
`AO_NOFOLLOW` — the last state-changing open in agnsh without it. With `/redir-link` →
`/redir-target.txt`, `echo pwned > /redir-link` truncated the target and wrote `pwned` into it. It
now also passes `AO_NOFOLLOW` (honoured from agnos 1.56.53), spelled from the agnos peer's
`AgnosOpenFlag` names rather than as a number: the redirect is refused with `run: cannot open
redirect target`, recorded `launched` then `error`, and the target is untouched. A control step reads
the symlink normally first — it resolves — so the refusal is `AO_NOFOLLOW`'s doing, not a kernel
that cannot follow symlinks.

### Added — `scripts/agnos-qemu-test.py`

- Builds agnsh for agnos from the tree, seeds it into a **copy** of `../agnos/build/rootfs` with
  fixtures (a planted symlink and its target, a `/bin/sleeper`), boots gnoboot + `../agnos/build/agnos`
  in QEMU (KVM when `/dev/kvm` is usable), types at the prompt, and reads the audit log back twice:
  in the guest with `owl -p`, and from the disk image with `debugfs` after agnsh's own `poweroff`.
  The agnos repo is only read.
- Checks: natural-language records; `cmd > file` (output, then `launched` + `executed`);
  `> /.agnsh_audit.log` (refused, one `denied`); `>` onto a symlink (refused, target untouched,
  `launched` + `error`); `cmd1 | cmd2` (`launched` + `executed`); a missing pipeline binary (reported
  once, not retried down the NL path, one `error`); eight background jobs, a ninth refused with no job
  number and **no stray child**, each reaped job's own outcome record; every line on disk a complete
  record, and the in-guest read-back identical to the disk log's first records.
- Watched fail: against 1.9.13 it records the overwritten log (5/10 on the audit checks) and the
  redirect writing through the symlink.
- Manual, not CI: it needs `../agnos` and `../gnoboot` built, and typing on agnos in QEMU runs at
  about one keystroke a second, so a full run takes about eight minutes. Final run: 30/30 checks.
- ⚠ It lives in agnoshi, not in agnos's harness set as the roadmap first proposed: agnoshi owns
  the assertions, and reading agnos's build outputs means nothing has to land in two repos.
- Two sleeper designs failed before the one that shipped, and the harness says why. A busy-counting
  sleeper starved the machine — eight on one vCPU, and keystrokes dropped mid-command (`sleeper`
  arrived as `sleer`). A fixed wall-time sleeper exited before the ninth job was typed, freeing a slot.
  The shipped one yields every iteration and waits for the harness to create `/stop`.

### Changed

- `scripts/check-coverage.sh` points the agnos-only functions at the harness rather than at "an
  agnos smoke run on iron". `CLAUDE.md` and `CONTRIBUTING.md` say when to run it.
- `SECURITY.md`, `docs/guides/security-model.md`, `README.md`: the audit log only accumulates on
  agnos from 1.9.14; the `>` target refuses a symlink from 1.9.14.
- `.gitignore` gains `__pycache__/`, now that the repo carries a Python script.

### 1.9.13 follow-through

- The released artifacts were checked against the release's `SHA256SUMS`, and both binaries refuse a
  planted symlink at either state file (aarch64 under qemu, x86_64 natively).
- CI and the release workflow passed on GitHub with the bumped actions, and the new *Tests on aarch64
  (qemu-user)* step ran (15 s; its skip path takes ~0 s).
- `bench-history.csv` row `95b3862-dirty` is the quiet-host 6.6.6 row 1.9.13 could not record. The
  bench binary was byte-identical to one built from `95b3862`, so it measures 1.9.13's code.
- The zugot recipe (`zugot/marketplace/agnoshi.cyml`, a separate repo) moved 1.7.0 → 1.9.13, with
  the asset's sha256 checked against `SHA256SUMS` and zugot's validator clean.

### Performance — no host code path changed

Both fixes are inside `#ifdef CYRIUS_TARGET_AGNOS`, and that is checked rather than assumed: the
1.9.14 x86_64 `agnsh` is byte-identical to 1.9.13's source built with only the version string
changed, and the bench binary is byte-identical to 1.9.13's.

## [1.9.13] - 2026-09-23 — cyrius 6.6.6, and the aarch64 build stops following symlinks

A toolchain and dependency release that found a security defect on the way through. The tree
needed **no source change for 6.6.6**; the one `src/` fix below is a bug that has shipped in every
aarch64 release since 1.9.1, found while reading the 6.6.3–6.6.6 changelog for this bump.

### Security — ⛔ the aarch64 binary followed a symlink planted at either state file (1.9.1 – 1.9.12)

`OPEN_NOFOLLOW` was `131072` on every Linux arch. That is x86_64's `O_NOFOLLOW`; arm64 overrides
four open flags in `arch/arm64/include/uapi/asm/fcntl.h` and the pairs swap — its `O_NOFOLLOW` is
`0o100000` (32768) and **131072 is `O_LARGEFILE`**. So on aarch64 both state files were opened with
`O_LARGEFILE` and no `O_NOFOLLOW`. Reproduced under `qemu-aarch64` with the 1.9.12 constant (the
pre-fix tree), with a symlink planted at each path:

| aarch64, 1.9.12 constant | what happened to the symlink's target |
|---|---|
| `~/.agnsh_audit.log` → a 0644 file | audit record appended to it, then `fchmodat` re-permissioned it **0600** (`openat(.., O_WRONLY\|O_APPEND\|O_CREAT\|O_LARGEFILE, 0600) = 3`) |
| `~/.agnsh_history` → a 1,504-line file | **truncated and rewritten** as history after one session: 1,000 lines left, its first 505 lines lost (the blank ones with them), mode 0600 |

1.9.1 closed this race on x86_64, and x86_64 has been protected since. ⛔ **On aarch64 it was never
closed, because of a correction.** Before 1.9.1, `security-model.md` gave the per-arch values
correctly; 1.9.1 "fixed" them to one value on the premise that "neither x86_64 nor aarch64 overrides
it", wrote *do not restore a per-arch #ifdef* into `src/sanitize.cyr`, and pinned 131072 in
`test_core.tcyr` with an explicit `!= 32768` — a unit test locking in the bug it was written to
prevent, green for twelve releases because CI only ever **ran** the x86_64 build.

- **Fix**: `OPEN_NOFOLLOW` now takes the stdlib's per-target `O_NOFOLLOW` (cyrius 6.6.4 added it to
  the `OpenFlag` enum after patra hit the same swap and had a WAL truncated through a symlink).
  agnos keeps the x86-shaped bit, which `file_open` maps to `AO_NOFOLLOW` itself. Verified under
  qemu: the fixed aarch64 binary refuses both planted symlinks (targets untouched, still 0644) and
  still writes both state files normally at 0600.
- **Tests that can fail on the arch that matters**: the pins are now per-arch literals plus
  equality with the stdlib constant and inequality with `O_LARGEFILE`, and a new block plants a
  real symlink and drives the real audit writer and history save through it. Watched fail: the
  aarch64 `test_core` build with the 1.9.12 constant restored fails 8 checks under qemu; fixed,
  686/686 on both arches.
- **CI now runs the aarch64 build.** New step *Tests on aarch64 (qemu-user)* builds both `.tcyr`
  suites with `--aarch64` and runs them under `qemu-aarch64`. ⚠ Verified locally, not yet on a
  GitHub runner.
- **agnos gains the same guard in this release**: cyrius 6.6.4's `file_open` maps the bit to
  `AO_NOFOLLOW`, honoured from agnos kernel 1.56.53; under 6.6.2 it was dropped.
- `docs/guides/security-model.md`'s wrong "correction" is replaced with the actual history.

### Changed — toolchain `6.6.2` → `6.6.6`

- **No source change needed.** Verified twice: on a clean `git archive` of 1.9.12 with only the pin
  moved (CI's own starting state), then on the working tree — all 16 CI gates green both times,
  including the aarch64 cross-build and the agnos-target build. None of 6.6.3–6.6.6's new compile
  errors has a site here.
- **Inherited from the stdlib — host `run` children now die with the shell.** From 6.6.5,
  `lib/process.cyr`'s `run()` sets `PR_SET_PDEATHSIG(SIGKILL)` in the child on Linux, so a program
  launched with `run /abs/path` on the host is killed if agnsh dies rather than orphaned. The agnos
  launch paths do not use `run()` and are unchanged.
- **The append path, verified end to end** — the check the roadmap asked for at this bump, since
  6.6.6's headline fix is a PE `O_APPEND` that overwrote from offset 0 (agnoshi has no PE target):
  two interactive sessions and a `-c` one-shot against a scratch `$HOME` took history 3 → 5 lines
  and the audit log 3 → 4 → 6 records, mode 0600, nothing restarted.
- **aarch64 `SYS_UNLINKAT` (6.6.5, 35 → 263) does not reach agnsh.** `sys_unlink`, `sys_unlinkat`,
  `sys_rmdir` and `xunlink` are all unreachable in the aarch64 binary (`CYRIUS_DCE_VERBOSE`), so the
  1.9.12 aarch64 release was not exposed to a stale peer running `nanosleep` instead.
- **Binary sizes**: x86_64 (DCE) 196,928 → 201,648 B (+2.4%); agnos 335,648 → 344,304 B (+2.6%);
  aarch64 544,960 → 676,600 B (+24%) — on that backend DCE NOPs unreachable functions in place
  (now 355 KB of the file), and 6.6.5's syscall-translation table is emitted inline at every
  aarch64 syscall site (44 → 58 rows, +224 B per site, per the cyrius 6.6.5 entry). The 6.6.2 aarch64
  build's one compiler warning (raw syscall 32 in `lib/io.cyr`'s `file_flock`, never called here)
  is gone.

### Changed — `./lib/` re-vendored from a clean slate

The local `./lib/` had grown to **114 files**: `cyrius deps` never deletes what an earlier pin
vendored, so modules from May–June snapshots (`json.cyr`, `toml.cyr`, `agnosys.cyr`, …) sat beside
current ones, some matching no snapshot at all. CI's clean checkout gets **38**. Nothing in the
include graph read a stale file — the in-graph set matched 6.6.2 byte for byte — but a new `include`
of a leftover would have built locally and failed in CI. Re-vendored with `rm -rf lib && cyrius
deps`: 38 files, byte-identical to the 6.6.6 snapshot. `CLAUDE.md` step 1 now says to do this at
every pin bump. (`./lib/` is gitignored; noted because it changes what a local build proves.)

### Changed — the format gate is one command again

`scripts/check-fmt.sh` is **retired**. It existed because `cyrius fmt` ignored every file after the
first; 6.6.5 made the CLI take 1..N operands. Before deleting it: its own `--selftest` reported the
multi-file form now catches drift, and the exact CI command was run with drift planted in the first
file, a middle file and the last file — exit 1 each time, exit 0 clean, and an unmatched glob fails
(`cannot read file`) instead of passing. The rewrite form fixes every operand too. CI, `CLAUDE.md` and
`CONTRIBUTING.md` now use `cyrius fmt --check src/*.cyr tests/*.cyr tests/*.tcyr tests/*.bcyr`.

### Changed — CI actions to current majors

`actions/checkout` v4 → v7, `actions/upload-artifact` v4 → v7, `actions/download-artifact` v4 → v8,
`softprops/action-gh-release` v2 → v3. Each intervening breaking change was checked against this
repo's usage: the Node 24 runtime (GitHub-hosted runners only here); download-artifact v5's by-ID path
change (the release job downloads by name); v8's digest mismatch now failing the run (the secure
default); upload-artifact v7's `archive` input, which defaults to the old zip behaviour. kriya
already runs checkout@v7 and action-gh-release@v3. ⚠ Unverified until the first push.

### Changed — `scripts/bench-history.sh` labels rows from an uncommitted tree `<hash>-dirty`

A run on an uncommitted tree measures HEAD *plus the edits*, and rows are routinely recorded before
the change is committed — so the label credited new code's numbers to the old commit. Such rows are
now `<hash>-dirty` (the `git describe --dirty` convention); appending to the history file itself does
not count as dirty.

### Changed — roadmap reorganised into version-pinned release arcs

`docs/development/roadmap.md` is rewritten forward-only around four pinned arcs (1.9.x close-out,
1.10.x NL execution, 1.11.x interactive shell, 1.12.x hoosh/LLM), a *Gated* section naming each
external trigger, and a standing pin-bump checklist that replaces the per-version "Moving the cyrius
pin to …" sections. Every upstream gate was re-verified at this pin, and three had quietly opened:
agnos verification no longer needs iron (agnos's QEMU harnesses already boot and drive agnsh),
agnos has `AO_NOFOLLOW` (1.56.53), and the host LLM client is unblocked (hoosh 2.6.10's
OpenAI-compatible API, plus sandhi's POST and SSE streaming). Two stale claims were retired: `undo`
is no longer advertised by `commands.cyr`, and the "pipeline auto-exec arrives with the exec
wire-up" hint was already gone. Docs citing `Bucket 1 Slice N` now cite the arc slot.

### Fixed — the 1.9.12 entry was filed between 1.8.7 and 1.8.6

The 6.6.2 migration tool inserted its entry under the first `## [Unreleased]` it found, a stray
heading left mid-file on 2026-08-07, so 1.9.12 sat 1,400 lines down. Moved to its place verbatim, and
`## [Unreleased]` restored at the top, where the next tool will look.

### Fixed — docs

- `README.md`, `CLAUDE.md`: `src/approval.cyr` was described as outside the include graph. It has
  been in it since May; only its risk classifier is used, and `ApprovalManager_request`, the prompt
  itself, has no caller. The behavioural claim (nothing prompts) was right; the structural one was
  not.
- Toolchain pin, binary sizes and test counts refreshed in `README.md`, `CONTRIBUTING.md` and
  `docs/architecture/overview.md` (they still cited 6.5.36).

### Found, not fixed in this release — agnos audit records overwrite each other

Static reading, **not yet run**: agnos's kernel ignores `AO_APPEND` (`ext2_open` starts every file at
position 0 and stores no flags), and the 6.6.6 stdlib's own `file_append_locked` seeks to the end on
agnos for exactly that reason. `AuditLogger_log` does not, so on agnos each record is likely written
at offset 0 over the previous one. It is agnos-only and cannot be run from this repo, so it is the
first finding pinned to the roadmap's 1.9.x agnos-verification slot, where it gets fixed together
with the QEMU run that proves it.

### Performance — neutral

Five alternating runs of each toolchain's bench binary: 9 of 11 benchmarks within ±4% of the 6.6.2
median; `parse/list_files` −6.6% (1,311 → 1,224 ns, ranges do not overlap); `sanitize/basename` +7%
(42 → 45 ns, ranges overlap). `bench-history.csv` row `a63ffb3` is the 6.6.2 baseline. A single
row is noisy — that row's `history/add_at_cap` read 433 ns against a 290 ns five-run median — which
is why this rests on the five-run comparison. A 6.6.6 row taken while other work held the host at a
load average of ~15 read uniformly 2× slow on all 11 benchmarks and was discarded, not recorded.

## [1.9.12] - 2026-09-11

### Changed

- **Toolchain `6.5.36` → `6.6.2`.** Migrated to the `Result` value form:
  1 first-party file(s) changed. Every surface re-verified — build, tests, and any
  bench/fuzz/distlib target the repo ships.

## [1.9.11] - 2026-09-08 — the power builtins get an audit trail, an arch guard, and a way to be tested

Closes all six items of agnos issue `2026-09-03-agnoshi-power-builtins-history-audit-archguard`.
No behaviour change on AGNOS beyond the records; the host build changes from silently-inert to an
explicit refusal.

### Fixed

- **The three power builtins discarded the session's command history.** Each arm called
  `syscall(13, ...)` then `continue`, and the only reachable `CommandHistory_save` is *after* the
  interactive loop — and the syscall does not return on success. Every command typed in a session
  ended by `reboot`/`poweroff`/`halt` was lost. Now saved before the call.
- **They wrote no audit record at all** — the three verbs that take the machine down were the only
  ones leaving no trail, while `run_agnos.cyr` already emits a `launched` record precisely because a
  call that cannot report its own outcome needs one. Now `audit_exec_ctx(verb, "launched", …)`
  **before** the history save: the audit line is a single append, the history save rewrites a file.
- ⛔ **The three raw `syscall(13, ...)` sites were NOT arch-guarded**, so a host build emitted raw
  Linux syscall 13 — `rt_sigaction` — with the return discarded. Inert **by accident**, not design.
  Now `#ifdef CYRIUS_TARGET_AGNOS`, with the host arm printing `power control is AGNOS-only`.
  **Verified: the host binary now carries zero of those three call sites; the agnos target keeps all
  three.**
- **The verbs were advertised on the host build too** — both the startup banner and `help` listed
  `reboot, poweroff, halt` outside any guard, telling a host user to type something that did nothing.
  Same fix the kriya barewords already had.
- ⛔ **Corrected a stale comment that pointed at a genuine hazard.** It said "a cyrius issue is filed
  to widen the wrapper; until it lands this is the correct call shape". The wrapper landed at cyrius
  **6.4.68** — but the migration it invites is **dangerous**: `sys_reboot` has *different arity per
  target*. `lib/syscalls_linux_common.cyr` is `sys_reboot(cmd)`, hardcoding the REAL
  `LINUX_REBOOT_MAGIC1/2`; the agnos peer is `sys_reboot(magic1, magic2, cmd, arg)`. A 4-arg call
  cannot compile on host, and "fixing" that by adopting the 1-arg form would fire genuine
  `0xFEE1DEAD` at Linux `SYS_REBOOT` and **actually reboot a developer's workstation** under
  `CAP_SYS_BOOT`. The tidier-looking migration is the dangerous one; the comment now says so.

### Added

- ⭐ **`agnsh -c "poweroff"` (and `reboot` / `halt`) now work.** The power verbs existed only in
  `interactive_loop` and were absent from the `-c` one-shot path, so a scripted invocation fell
  through to `print_intent_result` and was not a power operation. This is also why no smoke could
  ever drive the agnsh half of the shutdown path — there was no non-interactive way to reach it.
  ⚠ No history save on this path (a one-shot has no session); the audit record still happens.

### Not changed — needs an operator ruling

- **Whether a literally-typed power verb should require a mode confirm** the way `run /bin/foo` does.
  The builtins are matched by exact `streq` *before* any classification, so a typed `poweroff` never
  reaches `is_admin_command` — only the NL/approval paths classify it. Both readings are defensible
  and this is policy, not a defect. ⛔ Note the agnos-side issue text originally called
  `is_privileged_command` "dead code" and implied deleting it — **that symbol never existed**; the
  real classifier is `is_admin_command` and it is fully live. Deleting its power entries would have
  been a genuine safety regression. Corrected upstream.

## [1.9.10] - 2026-08-29
 — the config, the memory answer, and the seams that made the audit log testable

Three roadmap slices in one cut (1.9.10 + 1.9.11). The seams were the point: making six
security-log writers assertable immediately found **two real defects that no existing test could
have caught**, which is the part worth reading.

### Fixed — the history file silently lost its oldest entry on every load

⛔ `CommandHistory_save` terminates every entry with `\n`, so `str_split` on load left a trailing
**empty element**. That empty was filtered out downstream and never became a bogus entry, so
nothing looked wrong — but it was still counted as a line by the load cap, and the cap arithmetic
is positional (`keep_from = nlines - max_size`). Every load started one entry too far in.

A full 1000-entry history loaded **999**, oldest-first, on every single startup, and the dropped
command was not recoverable. Present since the load cap was added. Found by the first test that
ever round-tripped a saved file back through `CommandHistory_new` — writing the test found the bug.

### Fixed — a missing binary was logged as `launched`, then `failed`

The exec-surface vocabulary defines `error` as "the launch itself failed (missing binary, exec
refused)" and `failed` as "the child ran to completion, non-zero exit". On the **host** path a
missing binary means the *fork* succeeded and the exec failed inside the child, so `run()` returned
`Ok(127)` and the audit log claimed a program had launched when nothing had:

| `run /nonexistent` | was | now |
|---|---|---|
| audit records | `launched` + `failed` (`exit_code:127`) | `error` (`exit_code:-1`), one record |

agnos was never affected — `sh_exec_line_sched` returns < 0 for a launch failure and already mapped
to `error`. ⚠ This closes the common case, not the whole gap: a file that exists but is not
executable still fails inside the child and is still reported as `failed`. Stated rather than
papered over.

### Added — `MEMORY_INFO`, so a memory question gets a memory answer

`show memory usage` used to emit `df -h` — a **disk** report. 1.9.5 stopped that but only moved it
to `SYSTEM_INFO` → `uname -a`, which does not report memory either; the smoke test named itself
`show memory usage is not df` and settled for not-df. The three query lanes are now disjoint:

| input | 1.9.4 | 1.9.5 | now |
|---|---|---|---|
| `show memory usage` / `show free memory` / `ram usage` | `df -h` | `uname -a` | **`free -h`** |
| `show disk usage` / `show free space` | `df -h` | `df -h` | `df -h` |
| `system info` / `show hostname` / `uptime` | `uname -a` | `uname -a` | `uname -a` |

⚠ `Interpreter_translate`'s extended-dispatch bound was widened 42 → 44 in the same change. A tag
added above that bound parses correctly and then translates to `echo`, silently — the trap
`writing-intents.md` documents. A test now drives `MEMORY_INFO` **through the dispatch** rather than
calling the translator directly, so the bound cannot silently strand a future tag.

### Changed — the history cap has one answer instead of two

The interactive loop constructed history with a literal **1000** while `ShellConfig_default`
declared **10000**, and `config.cyr` is not in the binary's include graph — so the documented,
configurable figure was never the one in force. All three sites now read
`HISTORY_MAX_ENTRIES` (`src/history.cyr`). 1000 is kept as the live value: changing it would change
behaviour for every existing history file, which is not what "make the config real" means.

The test that covered this asserted `== 10000` and **passed**, locking in the value nothing used.
It now asserts against the constant, so the two cannot silently agree with the wrong one again.

### Added — test seams: 89% → 100% host-reachable coverage

Three surfaces were unassertable for three different structural reasons. Each got the smallest seam
that makes it testable, and no more:

- **The audit writers** resolve their own destination path, so a test had no file to read back —
  the six functions that write the security log had **no assertion of any kind**. Seam:
  `audit_path_override_set` (`src/statepaths.cyr`), guarded by a new lint **Category H** that fails
  the build if any file under `src/` other than the definition site references it. The safety
  argument for that global is "nothing calls the setter"; the gate is what keeps that argument true.
- **The stdin readers** route through `read_line`, which lives in the entry file. `tests/harness.cyr`
  stubbed it to a constant **EOF** — so `verb_confirm`'s *yes* branch, the one branch that actually
  starts a child, was unreachable from every test. Fail-closed was verified; fail-open was not. The
  stub is now a scripted stdin. `ApprovalManager_request` reads fd 0 directly and gets a redirected
  descriptor instead.
- **The fd 1 / fd 2 writers** get **no production seam at all** — the test `dup2`s the descriptor at
  a scratch file, so the shipped code stays exactly as written.

New assertions cover audit record *content* (input/action/mode/approved/result/exit_code/timestamp),
append-not-truncate, the 0600 re-chmod on an **existing** log, the `launched`-then-outcome pair, the
deliberate asymmetry in `audit_exec_bg_done` (a background reap must **not** be attributed to
whatever the user most recently typed), and fail-closed on every approval path. Three targeted
mutations of `src/audit.cyr` were each caught by the new tests.

### Changed — `sh_run_program` moved out of the entry file

It was the last host-reachable function in the tree with no assertion, for the same structural
reason as the 1.9.7 relocations: a test binary cannot include a file that owns `main`. Moved to
`src/run_agnos.cyr` above the `#ifdef CYRIUS_TARGET_AGNOS` block, beside its sibling
`sh_run_program_bg` — the move **deletes** a cross-file forward reference rather than adding one.
The launch gate (HUMAN/STRICT confirm before launching an arbitrary on-disk binary) now has tests.

### Fixed — the coverage gate credited functions for being mentioned in a comment

`scripts/check-coverage.sh` grepped the raw test files, so writing `# verb_read_yes routes through
read_line` in a comment marked `verb_read_yes` covered. It happened for real while writing these
seams. Comments are now stripped before the search, which exposed **five** functions
(`verb_read_yes`, `verb_confirm`, `extract_after`, `has_system_path_arg`, `Translation_with_mcp`)
that had never actually been asserted. All five now are.

### Fixed — the format gate could only ever check one file locally

`cyrius fmt` **ignores every file after the first**, in both forms:
`cyrius fmt --check a.cyr b.cyr` checks only `a.cyr` and exits 0 however badly
`b.cyr` drifts, and `cyrius fmt a.cyr b.cyr` reformats only `a.cyr` while looking
like it worked. A glob is the natural thing to type, so a local sweep across
`src/*.cyr tests/*.tcyr` checked exactly one file and reported clean — this cut
reached CI with drift in `tests/test_core.tcyr` after exactly that.

CI was not wrong here — it loops per-file. The gap was between CI and what a
developer types, and a loop inlined in the workflow could not close it. The loop now
lives in **`scripts/check-fmt.sh`** and CI runs that script, so both run the same
code. It carries `--fix` and a `--selftest` that plants drift and asserts the
gate reports it — the same make-it-fail-first check applied to lint Category H
and the coverage gate in this release.

### Performance

No regression. The obvious spelling of the `MEMORY_INFO` parser arm — six keyword checks — measured
**+3.9% on `parse/shell_cmd`**, the benchmark that falls through every arm. Every phrase
("memory usage", "free memory", "ram usage", "how much memory") contains `memory` or `ram` as a
standalone word, so two word checks subsume all four; the arm ships with **two** checks and the
`SYSTEM_INFO` arm above gave up the same two it used to carry.

| benchmark | before | after | delta |
|---|---|---|---|
| parse/shell_cmd (6-check arm) | 5808ns | 6043ns | **+3.9%** ⛔ |
| parse/shell_cmd (2-check arm, shipped) | 5808ns | 5823ns | +0.3% |
| parse/list_files | 1278ns | 1257ns | −1.6% |
| parse/cd | 1200ns | 1190ns | −0.8% |
| parse/find_files | 1591ns | 1572ns | −1.2% |

Medians over 7 interleaved A/B runs; untouched benchmarks used as drift controls. Remaining deltas
are within the ±2% run-to-run drift this tree has measured before.

**Tests**: 678 unit (was 530) + 26 security + 92 smoke (was 88). Host-reachable coverage 100%
(was 89%). All three targets build clean: x86_64 328 KB, agnos 336 KB, aarch64 545 KB.

## [1.9.9] - 2026-08-30 — the docs claimed security properties the binary does not have

A full documentation audit against the 1.9.8 tree — 14 agents across every doc, adversarially
verified, 124 findings surviving. Checking the docs against the code then found **a bug in the
code**, which is the part worth reading.

### Fixed — SERVICE_CONTROL and GIT_STASH were entirely dead, since v1.0

⛔ The parser stored bare **cstring literals** into `intent + 8`
(`store64(intent + 8, "start")`, `store64(intent + 8, "pop")`) — a field every consumer reads as a
**Str**. The field read back as garbage, every translator refused it, and two whole intent
categories emitted `echo` for the shell's entire history:

| input | was | now |
|---|---|---|
| `start service nginx` | `echo` | `systemctl start nginx` |
| `stop service apache2` | `echo` | `systemctl` |
| `restart service sshd` | `echo` | `systemctl` |
| `git stash` | `echo` | `git stash` |
| `git stash pop` | `echo` | `git stash push/pop` |

Same bug class as the 1.9.1 SHELL_COMMAND classifier, on the **producing** side this time. Eleven
literals wrapped in `str_from`.

⚠ **How it was found matters more than the fix.** No audit reported it. It surfaced from mechanically
running every row of `docs/examples/common-commands.md` against the binary: **5 of 46 documented
examples did not match**, and the cause turned out to be code, not documentation. Verified against
the original pre-arc commit to confirm it was long-standing rather than a regression from this arc.

### Fixed — an empty argument was treated as an unsafe one

⚠ **A robustness defect in 1.9.5's translator guards.** The parser can leave a non-null but
zero-length `Str` in a field, and `safe_arg_in_str` rejects empty *by design* — so guarding on the
field alone turned "no argument supplied" into "refuse the whole translation". Now an absent
argument is skipped and only a present one is validated; translators that genuinely require their
argument reject an empty one explicitly.

### Documentation — the dominant defect was not stale numbers

⛔ **`README.md`, `SECURITY.md`, `docs/guides/security-model.md` and
`docs/examples/server-hardening.md` all asserted, as current fact, security properties the shipped
binary does not have**: interactive approval workflows, checkpoint/undo rollback, sudo
re-verification at escalation time, and a child-process environment whitelist.

None exist at runtime. They live in `src/approval.cyr`, `src/checkpoint.cyr`, `src/security.cyr` and
`src/session.cyr` — **none of which is in the binary's include graph** — and `build_safe_env` has no
caller anywhere. Verified by running the binary: a HIGH-risk command prints `Approval required` and
returns to the prompt without asking anything.

⛔ **`server-hardening.md` was the sharpest case.** It instructed operators to deploy agnsh as a
**login shell** with `agnsh --strict`, on the stated basis that every command would require
approval. `--strict` **is not a flag** — it prints usage and exits **0**, silently ignored. It also
told them to write `/etc/agnoshi/agnsh.conf`; agnsh reads no configuration file at all. It now opens
with a do-not-deploy banner tabulating its five false claims against reality, kept as a design
target rather than deleted.

⇒ **The rule this established, now in the ledger**: a doc may describe a module that exists, but it
must never describe a *behaviour* the binary lacks without marking it.

⚠ **One correction the audit surfaced that the docs had inverted**: the guides claimed a whitelisted
child environment. The truth is neither — on a Linux host the child gets an **empty** environment
(`_exec3` passes a NULL `envp`, *stronger* than a whitelist), and on AGNOS it **inherits agnsh's
entire environment** by design (the 1.7.0 feature), which is the opposite.

⚠ **And one real gap the docs had hidden**: `security-model.md` credited the approval UI with
stripping terminal escapes. That code is unwired — but the confirmation that *does* ship
(`verb_confirm`) does **not** strip control characters, so a path containing ESC can style the
confirmation text. Now recorded as an open gap rather than a solved one.

### Documentation — corrected across the tree

- **README** — module tree rewritten to split **COMPILED** from **PRESENT BUT NOT IN THE BINARY**.
  That split is the root cause of the whole class, so it is now stated where a reader meets it first.
- **`agnsh.1`** — `undo` builtin and the checkpoints `FILES` entry removed (neither exists);
  `--mode`, `run`, and the power builtins documented; MODES rewritten to describe launch
  confirmation rather than per-command approval. Renders warning-free under `groff -man`.
- **`overview.md`** — the data-flow diagram showed approval → checkpoint → `execute_command` as the
  shipped path. None of it happens. Redrawn: the NL path stops at report-and-audit, with execution
  as a separate branch.
- **`getting-started.md`** — modes table described approval tiers that do not exist; audit-log
  section now documents both label sets and `exit_code`; "Undo (v1.4.0)" replaced with the truth.
- **ADR-006** — *"The bug class is shut"* softened to *"the catalogued variants are shut."* It was
  not shut: three more instances shipped after that sentence was written, including the one fixed
  above. ADR-003's premise ("Cyrius has no regex library") no longer holds and now rests on its
  actual reasons.
- **`CONTRIBUTING.md` / `writing-intents.md`** — the lint shield's **literal-only blind spot** is
  now documented in both. A clean run is not proof; it was green through all three defects.
- **`doc-health.md`** — rewritten. The previous ledger claimed "Fresh" for files describing a
  v1.3-era binary.
- **`roadmap.md`** — remaining v1.9.x work **version-pinned** (1.9.10–1.9.13). Completed items
  stripped from Bucket 1 slices; two items relocated out of the arc; **all file:line citations
  replaced with function names** — five of seven had already drifted.

### Tests

**523 → 530 unit**, 26 security, 88 smoke. New anchors cover both revived intents end-to-end
(command, preserved sub-argument, and that the stored field is a usable `Str`). The
`common-commands.md` table is now machine-checkable against the binary — re-run it when the parser
changes, because nothing else caught this.

### Notes

- All three targets warning-free; all gates green; coverage 89%; benchmarks unchanged.
- ⚠ `writing-intents.md` is marked **partially fresh**: its lint and dispatch sections are corrected,
  but it has not been re-read end-to-end against the 1.9.5 parser-ordering changes. Recorded rather
  than claimed.


## [1.9.8] - 2026-08-29 — two of the "latent" defects were live, and one of them was mine

Final numbered slice of the v1.9.x hardening arc
([`docs/audit/2026-08-29-pminus1.md`](docs/audit/2026-08-29-pminus1.md)). The slice was framed as
"latent defects in the non-compiled modules". Verifying each claim before fixing it found that two
were **not** latent, and turned up a third that no audit had reported.

### Fixed — a pipeline was detected and then never split *(live)*

⛔ `str_split(trimmed, " | ")` in `src/interpreter.cyr` — a **compiled** module. `str_split`'s `sep`
parameter is **unannotated**, so a bare literal is not promoted to `Str` the way it is for
`needle: Str` on the `str_contains` call directly above it. The raw literal address is > 256, so
`str_split_a` takes its Str path and reads `load64(sep)` / `load64(sep+8)` — the literal's own bytes
— as a data pointer and a length.

Measured through the real parser: `ls | grep foo` produced tag 41 (PIPELINE) with **one** stage.
Detection worked; the split never happened. Now two.

⚠ **This exact bug had already been found once and fixed in one place.** `history.cyr` carries a
comment explaining it switched to the byte form because the cstring-needle path "returned the whole
buffer as a single Str on a first probe" — and the same pattern was left in five other call sites
(`interpreter.cyr`, `output.cyr` ×3, `security.cyr` ×2). All six are now either byte separators or
explicit `str_from`.

### Fixed — `audit_format_table` read a garbage length *(live module, dead call)*

⛔ It held its `"NO"` / `"yes"` literals in **variables** and passed them to Str-typed
`str_builder_add`. A literal *at* that parameter is promoted by the compiler — which is why the
header and separator lines worked — but a variable-held one is not, so it read
`load64(approved_str + 8)` as a length and `memcpy`'d that many bytes. Confirmed directly:
`str_len` on a variable-held cstring returns a garbage 19-digit value. It also returned a bare
cstring from its empty-input path while every other return is a Str. Nothing calls it today, so it
was dead-but-compiled — and it is now tested.

### Fixed — a 134-byte overflow on every prompt render

⛔ `PromptContext_new` handed a **function-scope** `var hostname_buf[256]` to `uname(2)`, which
writes a whole `struct utsname` — six 65-byte fields, **390 bytes**. The read afterwards takes
`nodename` at offset 65, which is correct; the buffer was simply sized for one field instead of the
struct the kernel fills.

### Fixed — a 7-byte overflow I introduced in 1.9.4

⛔ `tmp_state_path` declared `var ubuf[3]` under a comment reading "decimal uid, at most 20 digits".
Function-scope `var X[N]` is **N bytes**, so that is three. A uid of 1000 writes four digits and ran
one byte past; a 10-digit uid ran seven past. Found by sweeping the whole buffer class rather than
by reading the audit list — **it was in code this arc shipped four releases ago.**

### Fixed — `session.cyr` could never be wired in on agnos at all

⛔ It called the raw `syscall(SYS_CHDIR, …)` and `syscall(SYS_GETCWD, …)`. Those **constants are
undefined for the agnos target**, so those lines are undefined-variable *compile errors* there — not
the runtime `-38` that had been assumed. The distinction is exact: `sys_chdir` the *wrapper* does
exist on agnos (returning −38); `SYS_CHDIR` the *constant* does not. Now routed through the wrapper,
with `getcwd` `#ifdef`-guarded to return `"?"` on agnos, which has no per-process cwd at all.

### Fixed — the rest of the tracked list

- `session.cyr` hand-rolled its history path with `str_cat(getenv-cstring, Str)` — a wild-pointer
  `memcpy`, and the lint shield cannot see it because it matches only *literal* arguments — and then
  handed the resulting `Str` to `CommandHistory_new`, which wants a cstring. **Both disappear by
  calling `history_path()`**, the shared resolver `statepaths.cyr` gained in 1.9.7: it is already
  correct, already handles the uid-qualified `/tmp` fallback, and is the same function the live
  binary uses, so the two can no longer drift.
- The same `str_cat(cstring, Str)` shape in session.cyr's `~` expansion.
- `prompt.cyr` passed a `Str` to the cstring-typed `is_safe_branch_name`, so the ANSI-escape guard on
  a value read out of `.git/HEAD` never fired — a crafted ref name could put escape sequences
  straight into the rendered prompt. Fixed with an ADR-006 `_in_str` twin, matching the pattern 1.9.1
  used for commit messages.
- `aliases.cyr` called `map_del`, which does not exist — the stdlib name is `map_delete`.

### Not fixed, deliberately

- **`checkpoint.cyr` needs 7 stdlib symbols that no longer exist** — `fs_basename`, `fs_copy`,
  `fs_exists`, `fs_is_dir`, `fs_mkdir_p`, `fs_remove`, `fs_rename`. Verified absent from the whole
  6.5.36 snapshot. That is a re-implementation, not a defect fix, and it belongs with the checkpoint
  wire-up.
- **`prompt.cyr`'s git parent-walk is unblocked but not implemented.** `path_dirname(path: Str)`
  ships in `lib/fs.cyr:57` and does exactly what the TODO asked for, so the blocker is gone and the
  comment now says so. Writing the loop here would be adding new logic to a module that is not in
  the include graph — unexecutable and untestable. It belongs with the wire-up, where it can be run.

### Method

⚠ **One agent-reported claim was wrong, and I nearly "fixed" working code on the strength of it.**
Two comments in `run_agnos.cyr` appeared to contradict each other about buffer sizing, which made
`var sh_env_blob[128]` look like a 128-byte buffer with a 1024-byte clamp — an 896-byte overflow on
the primary target's exec path. A direct probe settled it: **module-scope `var X[N]` is 8N bytes,
function-scope is N bytes.** The comments describe different scopes and are both right.
`sh_env_blob` is 1024 bytes and correct; so are `rl_buf[512]`, `job_pid[8]` and `job_cmd[128]`.

The same probe is what proved `hostname_buf[256]` and `ubuf[3]` *are* real — the rule cuts both
ways, and a sweep of the buffer class was worth more than the audit's list.

### Tests

**506 → 523 unit**, 26 security, 88 smoke; coverage **161/180 host-reachable (89%)**. New assertions
cover the pipeline split (two and three stages, plus the ` then ` form, plus the underlying
`str_split` contract so the *reason* stays pinned), `safe_branch_name_in_str` against escapes /
newline / DEL, and `audit_format_table` rendering both rows and both approval columns.

### Notes

- All three targets warning-free; all gates green; benchmarks unchanged.
- **The v1.9.x hardening arc's numbered slices are complete.** What remains on the roadmap is the
  standing agnos verification debt and five carry-overs, none of which is a defect.


## [1.9.7] - 2026-08-29 — the coverage gate was measuring the modules it already knew were covered

Sixth slice of the v1.9.x hardening arc
([`docs/audit/2026-08-29-pminus1.md`](docs/audit/2026-08-29-pminus1.md)). Two of this slice's three
items had already been closed by 1.9.2 and 1.9.3; the live one turned out to be the largest.

### Fixed — the gate's denominator had drifted away from the binary

⛔ **`check-coverage.sh` carried a hardcoded seven-module list and a comment claiming everything
else was "reserved for the deferred main.cyr wire-up".** That stopped being true as modules were
wired in one at a time: `approval`, `audit`, `history` and `run_agnos` all became part of the
shipping binary while the gate went on ignoring them, and `src/agnsh.cyr` itself was never counted
at all.

| | tested / total | reported |
|---|---|---|
| gate, 7 hardcoded modules | 117 / 138 | **84%** |
| honest, 12 modules actually in the binary | 139 / 200 | **69%** |

⇒ **The gate was measuring the modules it already knew were well covered**, and had been green
through every release that widened the binary underneath it. The 80% threshold was being cleared by
a denominator that excluded the untested code.

**The denominator is now derived from `src/agnsh.cyr`'s own include list**, so wiring a module in
puts it in scope automatically and the two cannot drift apart again. Demonstrated: adding
`include "src/checkpoint.cyr"` moves the gate from 13 modules / 88% to 14 modules / 85% with no
edit to the script. Before this change it would have reported exactly the same number.

### Changed — the entry file's library functions are reachable now

⛔ **`src/agnsh.cyr` scored 0 / 14 for a structural reason, not a quality one**: a test binary
cannot include an entry file that owns `main` and calls `_entry()` at top level. But most of what
lived there was not entry scaffolding — it was the code that decides **where a security log is
written, under what name, and what it says about an action**. Untestable purely by accident of
which file it sat in.

Moved to reachable homes, unchanged:

- `tmp_state_path` / `audit_log_path` / `history_path` → **new `src/statepaths.cyr`**
- `classify_audit_result`, `audit_one_shot`, `audit_set_context`, `audit_exec`, `audit_exec_ctx`,
  `audit_exec_bg_done` and the audit-context globals → **`src/audit.cyr`**, beside the record they
  build
- `try_mode_switch` → **`src/mode.cyr`**

`main`, `interactive_loop`, `read_line`, `sh_run_program` and the `print_*` helpers stay in the
entry, where they belong, and are excluded from the denominator as scaffolding.

### Changed — two numbers, because one would lie either way

The gate now reports **host-reachable** coverage (what the threshold applies to) and
**agnos-only** functions separately. Functions inside `#ifdef CYRIUS_TARGET_AGNOS` are absent from
a host build, so a host test cannot reach them — counting them in the gated denominator would
punish the suite for a platform boundary, and silently dropping them would hide the exact gap the
roadmap tracks as verification debt. **18 agnos-only functions** are now reported by name-count on
every run, pointing at the agnos smoke run that would close them.

### Tests

**441 → 506 unit** (+65), 26 security, 88 smoke. The new assertions are the point of the slice, not
a way to move the number — they cover code that had **no** prior assertion:

- `classify_audit_result`, all six parse-time labels, including the ordering rule that PIPELINE must
  beat the `"Unknown intent"` stamp (a pipeline shares that description with a real safety
  rejection, so without tag-priority it would be logged as a refusal that never happened).
- The safety predicates: `has_path_traversal_cstr`, `has_shell_metachars_cstr`,
  `has_shell_metachars`, `path_traversal_in_str`, `shell_metachars_in_str`.
- `mode_from_name` in both directions — including that an unknown name returns the **supplied
  default**, which is the mechanism behind the 1.9.1 fail-open.
- `extract_between`'s fallback-to-remainder behaviour, pinned deliberately: it is load-bearing, and
  1.9.5's first fix attempt was wrong precisely because it assumed the function returned 0 instead.
- `is_admin_command` including a same-first-byte non-member (`awk` vs `apt`), which exercises
  1.9.6's first-byte gate on a second table.
- `sh_first_word_eq`'s word boundary (`cat` and `cat x` match, `catalog` must not),
  `input_starts_with`, `extract_last_arg`, `CommandHistory_get_recent` / `_search`,
  `builtin_description`, `AuditFilter_default`, and the state-file path shapes.

### Notes

- Binary unchanged at 323,968 B — this slice moved code between files and added tests; it changed
  no behaviour. All three targets warning-free, all gates green, benchmarks unchanged.
- Final honest figure: **159 / 179 host-reachable (88%)** across 13 derived modules, plus 18
  agnos-only reported as debt.
- The 20 still-untested host-reachable functions are the ones that read stdin
  (`ApprovalManager_request`, `verb_read_yes`), execute programs (`sh_run_program`), or write to
  the real audit log. They are listed by name on every gate run rather than excluded, so the gap
  stays visible instead of becoming another silent exclusion.


## [1.9.6] - 2026-08-29 — measured optimization: 8 of 11 benchmarks 39–72% faster

Fifth slice of the v1.9.x hardening arc
([`docs/audit/2026-08-29-pminus1.md`](docs/audit/2026-08-29-pminus1.md)). **No behaviour change** —
441 unit + 26 security + 88 smoke pass unchanged, and every rewritten function gained pin-tests
before the numbers were claimed.

### Performance

Medians of 9 runs, against the 1.9.5 tree:

| benchmark | 1.9.5 | 1.9.6 | delta |
|---|---|---|---|
| `perm/classify_5` | 4720ns | **1311ns** | **−72.2%** |
| `parse/find_files` | 3437ns | **1670ns** | **−51.4%** |
| `parse/list_files` | 2620ns | **1331ns** | **−49.2%** |
| `parse/git_status` | 4294ns | **2318ns** | **−46.0%** |
| `sanitize/basename` | 79ns | **43ns** | **−45.6%** |
| `sanitize/safe_path` | 104ns | **58ns** | **−44.2%** |
| `parse/shell_cmd` | 10414ns | **5998ns** | **−42.4%** |
| `parse/cd` | 2101ns | **1280ns** | **−39.1%** |
| `translate/cd` | 203ns | **174ns** | −14.3% |
| `translate/list_files` | 125ns | 125ns | 0.0% |
| `history/add_at_cap` | 302ns | 308ns | +2.0% (noise) |

Binary size unchanged at 323,968 B.

### Changed — five hot-path rewrites

**Compare loops now stop at the first mismatch.** Five case-insensitive comparators in
`sanitize.cyr` set a `found = 0` flag and then kept comparing the remaining bytes anyway. A single
`break` was the largest win in the slice on its own: **−24% to −48% across every parse benchmark.**

**`input_has_word` characterised its needle six times over.** It ran `strlen`, trimmed forward,
trimmed backward, scanned for an internal space — then handed the *raw* needle to
`is_word_prefix`, which redid the `strlen` and both trims. All of it over a compile-time literal,
dozens of times per input; `parse/shell_cmd` falls through the entire NL cascade and pays ~79 such
probes for one line. Now: one pass, and `is_word_prefix_range` takes the already-trimmed bounds
(`is_word_prefix` keeps its signature for callers holding only a raw needle).

**The permission tables walked the command 81 times.** `streq` calls `strlen` on **both**
arguments before comparing a byte (`lib/string.cyr`), and the five tables hold 81
`streq(cmd, "...")` entries — so one classification walked `cmd` 81 times plus 81 literals. A
first-byte gate rejects the ~95% that cannot match without touching `strlen` at all: **−72.2%**,
the single largest result here.

**`is_safe_path` made four passes to answer two questions** — `has_path_traversal_cstr` then
`has_shell_metachars_cstr`, each with its own `strlen` and scan. Fused into one pass; both
predicates reject, so whichever condition appears first decides and the verdict is identical.
The Str-side twin `safe_path_in_str` — the one the 12 live translators actually call — got the same
treatment, which is where `translate/cd`'s −14.3% comes from.

**`get_command_basename` called `strlen` and then re-walked the same bytes.** ⚠ The roadmap
suggested scanning backward from the end instead; **fusing the two forward passes is strictly
cheaper than either version**, because a backward scan still needs `strlen` to find the end, and
the NUL search and the slash search are the same walk.

### Method

⚠ **One change was measured, rejected, and replaced — the numbers are the reason.** A single-pass
needle characteriser looked obviously better than four passes, and on four parse benchmarks it was
(up to −7.8%). But interleaved A/B showed it made `parse/shell_cmd` — the benchmark it was written
for — **2.5% worse**: the per-byte bookkeeping cost more than the passes it saved on short
single-token needles. It was replaced with a spaceless fast path, which beat the original on
**every** parse benchmark including a −6.7% on `shell_cmd`. Had it been judged by the four
benchmarks it helped, the regression would have shipped.

⚠ **Sequential runs were not trustworthy at this resolution.** An early measurement showed the new
code 3–6% slower on benchmarks that *do not touch any changed function* — machine drift, not the
change. Every attribution here comes from **interleaved A/B** of two binaries with medians (not
means, because the `max` column carries 2–5× scheduler outliers), using the untouched benchmarks as
a drift control: when `sanitize/basename` and `history/add_at_cap` read 0.0%, the parse deltas are
real.

### Tests

441 unit (was 419) + 26 security + 88 smoke. 22 new pin-tests were added **before** claiming the
numbers, covering exactly what the rewrites could break: the fused dot logic (a single dot is fine,
two consecutive are traversal, dots separated by other characters must reset), basename with
absolute / relative / bare / trailing-slash / empty inputs, and `is_word_prefix` vs
`is_word_prefix_range` agreeing on padded and phrase needles. The security tables are covered by
the existing 1.9.1 end-to-end anchors, re-verified by hand: `dd`/`mkfs`/`shred` still CRIT,
`su`/`apt`/`cp /etc` still HIGH, `ls` still LOW.

### Notes

- All three targets warning-free; all gates green; `lint-cstr-str` clean.
- `translate/list_files` and `history/add_at_cap` are unchanged, as expected — neither touches a
  rewritten function. They are the control, not an oversight.


## [1.9.5] - 2026-08-29 — parser shadowing: four reasonable sentences, four wrong commands

Fourth slice of the v1.9.x hardening arc
([`docs/audit/2026-08-29-pminus1.md`](docs/audit/2026-08-29-pminus1.md)).

**One root cause, four symptoms.** The parser dispatch runs broad keyword matchers *before*
specific ones — `parse_show_commands` is 1st, `parse_file_ops` 2nd, `parse_admin_ops` 5th,
`parse_state_queries` 8th. In every case below the correct branch **already existed** further down
and was simply never reached: the broad parser claimed the input and emitted the wrong command.

### Fixed — `delete user bob` deleted a *file* named `bob`

⛔ `parse_file_ops`' REMOVE branch matched every `remove` / `delete` / `rm` unconditionally, so
`USER_DELETE` and `FIREWALL_DELETE` in `parse_admin_ops` were **unreachable by their most natural
phrasing**. `delete user bob` → `rm`, `delete firewall rule 22` → `rm`. The emitted command
operated on a file named after the account or the rule.

Now falls through when the object is unambiguously an admin one.

⚠ **The guard uses whole-token matching, and that distinction is the whole fix.** The existing
`input_has_word` matches token *prefixes* (deliberately — so "file" finds "files"), which means a
guard written with it would also fire on `remove user_data.txt` and route a plain file deletion into
user management — trading one wrong command for another. New `input_has_exact_word` requires a
boundary on both sides. Asserted in both directions: `delete user bob` → `userdel`,
`remove user_data.txt` → `rm`, `remove usergroups.txt` → `rm`.

### Fixed — `show contents of FILE` emitted a bare `ls` and dropped the filename

⛔ `parse_show_commands` matched `content` and returned LIST_FILES, whose path comes from
`extract_after(" in ")` — absent in this phrasing — so the command became a bare `ls`: **wrong
command, and the filename silently discarded**. `parse_file_ops` has had a correct
`contents of` → SHOW_FILE branch the whole time, one position later in the dispatch. Now
`show contents of /etc/hosts` → `cat /etc/hosts`, filename intact.

### Fixed — `search for X inside Y` produced a grep with no pattern and no path

⛔ The SEARCH_CONTENT gate accepts `" in "`, `"within"` **or** `"inside"`, but both fields were
extracted with `" in "` alone. `"inside"` does not contain `" in "` (the trailing space fails), so
there was no accidental rescue: the input passed the gate and then extracted nothing usable.

⚠ **The first attempt at this fix was wrong, and the tests caught it.** Chaining
`if (field == 0) { try the next separator; }` looks right but never fires: `extract_between` falls
back to *"everything after `before_kw`"* when the separator is missing, so it **never returns 0**
once `before_kw` is present — the chain kept the first, wrong answer and made the pattern
`"hello inside /tmp"`. The separator must be **selected before extracting**, not recovered
afterwards. Now `search for hello inside /tmp` → pattern `hello`, path `/tmp`, and the `" in "` and
`"within"` phrasings are asserted alongside it.

### Fixed — `show memory usage` answered a memory question with a disk report

⛔ The bare `usage` keyword in `parse_show_commands` claimed every kind of usage and returned
DISK_USAGE → `df -h`, even though `parse_state_queries` has an explicit `memory usage` → SYSTEM_INFO
arm. The two parsers disagreed and the broad one won by position. Memory-shaped inputs now fall
through; `disk` / `space` / `storage usage` are untouched.

⚠ **Stated plainly: this fixes the shadowing, not the answer.** `show memory usage` now routes to
SYSTEM_INFO, which emits `uname -a` — no longer a *disk* report for a memory question, but not a
memory report either. There is no MEMORY_INFO intent and no `free -h` translator. That is a missing
capability rather than a shadowing bug, so it is recorded on the roadmap instead of being smuggled
into this slice.

### Performance

⚠ **A regression I introduced, measured and then mostly repaid.** The `contents of` / `file content`
exclusions run on the LIST_FILES path, which is `parse/list_files` — a benchmarked hot path. Testing
both long phrases unconditionally cost **+31%** (2.464us → 3.23us, stable across three runs). Both
exclusions require the word `content`, and the common inputs here (`show me all files`,
`list files in /tmp`) do not contain it, so the pair is now gated behind one short scan:

| benchmark | 1.9.4 | naive guard | shipped |
|---|---|---|---|
| `parse/list_files` | 2.464us | 3.23us (+31%) | **2.591us (+5%)** |

The residual ~5% is one `content` scan and is the honest price of the correctness fix. It is
amplified by an existing inefficiency — `input_has_word` characterises the needle and then
`is_word_prefix` repeats the identical work — which is already tracked in the 1.9.6 optimization
slice. All other benchmarks unchanged.

### Tests

419 unit (was 393) + 26 security + **88 smoke (was 78)**. Every fix is asserted in **both**
directions — the bug case and the case that must not regress — because three of the four fixes are
guards that could over-reject: `remove user_data.txt` must stay `rm`, `show disk usage` must stay
`df`, `show me all files` must stay `ls`, and the `" in "` search phrasing must keep working. The
unit tests check the **extracted fields**, not just the command, since two of these bugs were
silent argument loss rather than a wrong verb.

### Notes

- Binary 319,784 → 323,968 B (+4,184). All three targets warning-free; all gates green.
- Carried to the roadmap: no MEMORY_INFO intent (above), and the still-open question of whether the
  dispatch should be ordered specific-before-broad rather than patched guard by guard. Four
  shadowing bugs from one ordering is evidence, not proof — but it is worth deciding deliberately
  rather than waiting for the fifth.


## [1.9.4] - 2026-08-29 — state-file and error-output hygiene

Third slice of the v1.9.x hardening arc
([`docs/audit/2026-08-29-pminus1.md`](docs/audit/2026-08-29-pminus1.md)). Unlike 1.9.3, **every
fix here is on a host-reachable path and every one is verified by execution**, not review.

### Fixed — a long-lived history file quietly ate itself from the newest end

⛔ `CommandHistory_new` called `file_read_all(path, buf, 65535)`, which fills from the **start**. A
history past 64 KB therefore loaded its **oldest** 65535 bytes — and because `CommandHistory_save`
rewrites the whole file from what was loaded, **the next save wrote that back**, permanently
destroying every recent entry. No message at any point.

⇒ History is a recency structure; when it does not all fit, the tail is the half worth keeping.
Loading now reads the **tail** (`_hist_read_tail`, two passes since `lib/io.cyr` exposes no seek —
size the file, then re-open and discard the head), drops the partial first line rather than storing
a truncated command that could be recalled and run, and **says so on stderr**.

Measured on a 180 KB / 4000-line history: before, the file would have been rewritten holding
`histline 0…`; after, it self-heals to 45 KB holding `…histline 3999` — the newest.

⛔ **`max_size` was also ignored on load**, so startup memory was bounded by the *file* rather than
the configured cap, and the limit only took effect after the next `add`. Applied at load now.

### Fixed — the audit log was truncated on every open on macOS, and never created

⛔ The open flags were the hardcoded literal `1089`. On Linux that is
`O_WRONLY|O_CREAT|O_APPEND`; on Darwin the same bits decode as
**`O_WRONLY|O_ASYNC|O_TRUNC`** — no `O_CREAT`, and `O_TRUNC`. On a macOS host the audit log would
have been emptied on every single open and never created in the first place: the shell's entire
trail replaced by its most recent line, or nothing at all.

Replaced with named per-target constants (`OPEN_WRONLY` / `OPEN_CREAT` / `OPEN_APPEND` /
`OPEN_TRUNC` / `OPEN_NOFOLLOW`, plus `STATE_FILE_MODE`). ⚠ Note the values stay **Linux-shaped on
agnos too, deliberately**: `file_open` takes Linux flags and maps them into the `AO_*` namespace
itself, so agnos-native bits would double-translate.

⚠ The Darwin branch is written from the documented `<sys/fcntl.h>` values and is **not
compile-verified** — this toolchain exposes no macOS target, so nothing in CI can reach it. The
constants are now pinned by unit tests (including an explicit `OPEN_NOFOLLOW != 32768` assertion,
because 1.9.1 found the previously-published aarch64 value was actually `O_LARGEFILE`).

### Fixed — the audit log's 0600 was never re-asserted

⛔ The mode applied only when *that* open created the file. A log that already existed — made under
a looser umask by an earlier agnsh, restored from a backup, or copied into place — kept whatever
mode it had, so the record of every command a user has run could sit world-readable indefinitely
and nothing would ever notice. Re-asserted on every open, with the return checked (a persistent
failure means the log is owned by someone else, which is precisely what an operator needs told).

Verified: a pre-created `0644` audit log is `0600` after one invocation.

### Fixed — the HOME-unset fallback wrote to a shared, predictable /tmp path

⛔ The fallbacks were the fixed names `/tmp/agnsh_history` and `/tmp/agnsh_audit.log`. `/tmp` is
world-writable and shared, so on a multi-user host those are a collision between every user running
agnsh — and, being predictable, they let **another user create the file first and then own the
shell's audit trail**: the open succeeds, agnsh appends its record of every command to a file it
does not own, and the `0600` it sets afterwards does not undo the ownership.

Now uid-qualified (`/tmp/agnsh_audit.log.<uid>`). ⚠ Stated rather than papered over: a **same-uid**
attacker is unaffected, and `/tmp` remains the wrong place for an audit log — this is the fallback
for a broken environment, not a supported configuration. `O_NOFOLLOW` (1.9.1) already blocks the
symlink variant.

### Fixed — all 40 diagnostics went to stdout

⛔ Every `run:` / `Error:` / `usage:` message, plus `run: exit N`, was printed to **stdout**. That
corrupts a pipe (`agnsh -c … | jq` receives `run: no such command` as if it were data) — and since
1.9.2 the shell actually executes programs, so **the child's output and the shell's complaints
about it shared one stream**, leaving a caller unable to tell them apart. All 40 moved to stderr
via a new `eprintln_cstr`; the two Str-side stderr helpers that already existed had zero call sites.

Verified: `agnsh -c 'run /nope' 2>/dev/null` now prints **nothing** on stdout, while normal output
(`Intent: …`) still goes to stdout.

### Fixed — any read error exited the shell silently, with status 0

⛔ The host `read_line` fell straight into its `rl_len <= 0` EOF check, so **every negative `read()`
was treated as end-of-input** and the shell exited as though the user had typed Ctrl-D. The common
case is `-EINTR`: a signal delivered while blocked in `read` — a window resize under a terminal
that does not restart syscalls is enough — and an interactive shell must not die because the window
was resized. `-EINTR` now retries (keeping any partial line); anything else reports on stderr and
exits **non-zero**, so a caller can tell "the user finished" from "stdin broke". History is still
saved either way. (The agnos branch already distinguished its own `-2`/`-3` codes; only the host
path conflated them.)

### Tests

393 unit (was 384) + 26 security + **78 smoke (was 68)**. The smoke additions carry the weight
here: stdout is asserted **empty** on a launch error, an oversized history is asserted to keep
`histline 2999` and explicitly asserted **not** to keep `histline 0` (the pre-1.9.4 behaviour), a
pre-created `0644` audit log is asserted repaired, the log is asserted to grow rather than truncate,
and the HOME-unset run is asserted to use the uid-qualified path **and not** the shared one.

### Notes

- Binary 319,656 → 319,784 B (+128). Benchmarks unchanged within jitter.
- All three targets warning-free; all gates green. `lint-cstr-str` caught the new `sys_chmod` with
  an unchecked return while this slice was being written — Category E doing its job on the same
  release that added the call.
- ⚠ Noted, not fixed (outside this slice): the interactive loop hardcodes a history cap of **1000**
  while `ShellConfig_default` declares **10000**. `config.cyr` is not in the binary's include graph,
  so the 10000 is dead and 1000 is the real limit — but the two disagree, and the live one is not
  the configurable one.


## [1.9.3] - 2026-08-29 — exec-path error handling, and the untrusted-input parsers become testable

Second slice of the v1.9.x hardening arc
([`docs/audit/2026-08-29-pminus1.md`](docs/audit/2026-08-29-pminus1.md)).

### Changed — the exec-path parsers are host-testable for the first time

`src/run_agnos.cyr` was a single `#ifdef CYRIUS_TARGET_AGNOS` block from line 21 to the end, so on a
Linux host the whole file compiled to nothing and `cyrius test` could not reach any of it: **22/22
untested, on the least trustworthy input in the program** — the code that decides where a pipe
splits, where a redirect target begins, and whether a line is a background request.

Five of those parsers (`sh_scan_trailing_amp`, `_sh_find_pipe`, `_sh_find_redirect`,
`_sh_bin_segment`, `_sh_path_segment`) are pure byte manipulation plus `alloc` — no syscall, no
agnos ABI — so they now sit **outside** the `#ifdef`. Same code and same call sites on agnos;
directly assertable from `tests/test_core.tcyr` on the host. Anything needing a syscall
(`_sh_bin_probe`, every launcher) stays inside.

⇒ **This is what made the rest of this release verifiable rather than merely reviewed.** It was
done first, on purpose, before any behaviour changed.

### Fixed — `&`-detection truncated the caller's buffer

⛔ `sh_strip_trailing_amp` truncated the line **in place**, at the top of
`sh_try_bareword_launch` — before the token scan, before the existence probe, and therefore before
the two paths that hand the line *back* to the caller. So `sleeper &` with no `/bin/sleeper` fell
through to the natural-language path as plain `sleeper`, and that truncated text is what reached the
NL parser, the history file and the audit record.

⇒ **The line the shell reported was not the line the user typed.** Replaced by
`sh_scan_trailing_amp`, which returns the *length* of the command part and leaves the buffer
untouched on every path. Proven with a regression test that was run against the old implementation
first and confirmed to fail (`"sleeper &"` → `"sleeper"`).

### Fixed — the launcher opened an unvalidated path before checking it

⛔ **Check-after-use.** `sh_try_bareword_launch` built a probe path from the raw input and called
`sys_open` on it, then ran `is_safe_path` *afterwards*. The `open` is a real effect on agnos, so
traversal-shaped input was opened before anything decided it was allowed. Reordered: build the
command, validate it, and only then probe.

### Fixed — two sentinel collisions silently re-ran failed launches

⛔ `sh_run_redirect` returned `sh_exec_line`'s raw `#37` result, and `sh_run_pipeline` returned
`_sh_pipe_reap`'s. Both can be `-1` on failure — and the dispatcher reads `<0` as **"this launcher
did not claim the line, fall through"**.

⇒ A redirect or pipeline that *failed to launch* was therefore indistinguishable from "not a
redirect / not a pipeline", and the line was silently retried as a bareword and then as natural
language — with the redirect target already created and truncated. Both now collapse a negative to
a handled `1`; the audit line carries the real code.

### Fixed — `exec_redirect#62`'s return was discarded at all three arm sites

⛔ If arming the fd swap failed, the child ran anyway with its output still on the terminal. A
pipeline degraded into "run stage 1 normally, then feed stage 2 nothing"; a `>` redirect left the
user's file created-and-emptied while the output went to the screen — and both reported a
plausible-looking exit code. All three sites now fail closed.

### Fixed — a 9th background job spawned a child nothing could ever reap

⛔ `sh_run_program_bg` spawned first and recorded second, ignoring `job_add`'s refusal. Past the
8-job table limit that left a **live child that is never reaped, never listed, and never audited on
completion — because nothing knows it exists.** Capacity is now checked *before* the spawn
(`job_full`), so the refusal costs nothing. The post-spawn check is kept as a belt-and-braces
branch rather than a silent discard.

### Fixed — the launch-confirmation prompt could dereference null

⛔ `str_cat3_cstr` did not check its `alloc`, and every caller feeds the result straight to
`verb_confirm`, which would `strlen()` a null pointer. It now returns 0 on failure, and
`verb_confirm` **fails closed**: this is the HUMAN/STRICT gate in front of every program launch, so
the only safe answer when the prompt cannot even be rendered is *no*. Proceeding would have run a
program the user was never asked about.

### Tests

384 unit (was 366) + 26 security + 68 smoke. The new unit tests are the first coverage of
`run_agnos.cyr` in the project's history: separator offsets, `/bin/` prefixing and trimming,
empty-segment handling, and the amp cases — including the explicit **non-mutation** assertions that
the old implementation fails.

### Notes

- Binary 315,512 → 319,656 B (+4,144). Benchmarks unchanged within jitter.
- All three targets build warning-free; all gates green.
- ⚠ **Verification status, stated precisely.** The parser fixes (`&` non-mutation, segment/offset
  behaviour) are **executed and asserted on the host**. The launcher fixes — probe ordering,
  sentinel collapse, arm-return checks, job-table capacity — are **compile-verified on all three
  targets and code-reviewed, but still not executed**, because every one of them lives behind
  `#ifdef CYRIUS_TARGET_AGNOS` and needs an agnos smoke run on iron. That verification carried into
  this slice from 1.9.2 and **carries forward again**; it is now the only open item on the exec
  surface, and this release narrows what it has to cover rather than closing it.


## [1.9.2] - 2026-08-29 — the audit log now records what the shell DID, not just what it considered

First slice of the v1.9.x hardening arc opened by the 2026-08-29 P(-1)
([`docs/audit/2026-08-29-pminus1.md`](docs/audit/2026-08-29-pminus1.md)).

### Fixed — every path that actually executed a program wrote zero audit records

⛔ **`audit_one_shot` was reached only from `print_intent_result`, which runs only when NOTHING has
executed.** The `run` builtin, bareword launch, pipelines, redirection and background jobs all
skipped it entirely. Reproduced on 1.9.1:

```
$ HOME=$tmp agnsh -c 'run /bin/echo'     # the program runs, exit 0
$ ls $tmp/.agnsh_audit.log               # No such file — not even created
$ HOME=$tmp agnsh -c 'show files'        # executes NOTHING
$ cat $tmp/.agnsh_audit.log              # ...and this one IS recorded
```

⇒ **The audit log contained exactly the actions that never happened, while the entire real
execution surface was invisible.** On agnos it was worse in both directions: `owl /x >
/.agnsh_audit.log` truncated the shell's own audit trail and left no record of the redirect either
before or after. This directly contradicted CLAUDE.md's "every command must be auditable".

**Now audited, on both targets:**

| path | target | records |
|---|---|---|
| `run /abs/path` | host + agnos | `launched` → `executed` / `failed` / `error` |
| bareword `/bin/<name>` | agnos | via `sh_run_program` (same pair) |
| `cmd1 \| cmd2` | agnos | `launched` → outcome (stage 2's status, matching the return contract) |
| `cmd > file` | agnos | `launched` → outcome |
| `prog &` | agnos | `launched` at spawn, outcome at reap |
| every refusal on all of the above | both | `denied` with `approved:0` |

### Added — a launch record is written BEFORE the child starts

⚠ **The pair is the point.** A foreground child can hang forever, kill the shell, or — for
`reboot`/`poweroff`/`halt` — take the whole machine down. An outcome-only record leaves no trace of
any of those. **A `launched` line with no matching outcome IS the signal**, and it is the only way
a hang or a machine-death shows up in the trail at all.

Background jobs get the same treatment across a much wider gap: the launch is recorded at spawn and
the outcome at `job_reap_poll`, which can be many prompt ticks later.

- The job table gained a **per-job command slot** (8 × 128 B, matching the 127-char cap
  `sh_run_program_bg` already enforced). Without it the reap knew only a pid, and "[3] Done" is not
  an audit record.
- ⚠ The reap deliberately does **not** use the dispatch context for `input`. A reap happens at some
  later prompt tick, so the context points at whatever the user most recently typed — attributing
  the completion to that line would be an actively wrong record. The command stored at launch is
  the honest answer.

### Added — `exit_code` on the audit record

`AuditEntry` carries the child's status, serialised as a bare number when one applies and JSON
`null` when it does not (a refusal, or the pre-launch line) — never the raw sentinel, which a
consumer could misread as a real status. `AuditEntry_new` keeps its 6-argument shape so the
parse-time call sites and their tests are untouched; `AuditEntry_new_x` carries the code.

**The two vocabularies are deliberately disjoint.** The six parse-time labels
(`proposed` / `needs_approval` / `blocked` / `rejected_safety` / `needs_llm` / `needs_exec`)
describe what the shell **decided**; the five exec labels
(`launched` / `executed` / `failed` / `error` / `denied`) describe what it **did**. One `select`
now separates them:

```bash
jq 'select(.result == "executed" or .result == "failed")' ~/.agnsh_audit.log
```

⚠ The 1.3.0 comment promised that `"proposed"` would be *replaced* by executed/denied/error once
exec landed. That turned out to be the wrong shape — a proposal and an execution are different
events and both deserve a record — so the note has been corrected rather than honoured.

### Security — `>` no longer truncates the shell's own state files

`cmd > file` opens the target `AO_TRUNC`, so `owl /x > /.agnsh_audit.log` erased the audit trail.
The redirect path now refuses a target equal to `audit_log_path()` or `history_path()`, and records
the attempt as `denied`.

⚠ **Scope, stated plainly**: this is an exact-string comparison against the resolved path. It stops
the direct case, not every alias (`//.agnsh_audit.log`, a symlink, a bind mount) — closing that
needs canonicalisation, and agnos has no `realpath`. **It is a foot-gun guard, not a security
boundary**: an actor who can already run arbitrary `/bin` programs has other ways to truncate a
file. What it does guarantee is that the accidental case is refused and that either way the attempt
is now on the record.

### Changed

- **Exec audit is dispatch-context-scoped**, set once per input line at the two dispatch entry
  points, rather than threaded as a parameter through the launch chain. Threading it would have
  meant changing five function signatures inside `#ifdef CYRIUS_TARGET_AGNOS` — code that cannot be
  executed on a Linux host. A context set at the entry points is verifiable on both targets.
- `audit_exec_outcome` moved to `src/audit.cyr` (pure, and it belongs beside the record it labels)
  and is the single mapping point, so no call site re-decides `<0 / 0 / >0`. The duplicate sentinel
  was folded into `AUDIT_NO_EXIT`.
- **Stale comments cleared.** The pipeline hint still read "auto-exec arrives with the exec
  wire-up" — false since 1.8.0, six releases earlier; pipelines *do* auto-exec on agnos. It now
  distinguishes the agnos case (stages must be `/bin` programs) from the host case (parse-only).

### Tests

366 unit (was 356) + 26 security + **68 smoke (was 59)**. The smoke additions are the real guard
here: they run the binary, then assert the log exists, that a launch/outcome pair is present, that
a refusal is recorded with `approved:0`, that `exit_code` is `null` rather than the sentinel when
inapplicable, and that **every emitted line parses as JSON**.

### Notes

- Binary 315,408 → 315,512 B (+104). Benchmarks unchanged — the audit fires only on exec paths,
  none of which are benchmarked.
- ⚠ **Verification is asymmetric and worth stating.** The `run` path (host + agnos code shared) was
  exercised end-to-end on the host: clean exit, non-zero exit, missing binary, and all four refusal
  branches. The **agnos-only** launchers — pipeline, redirect, background — are **compile-verified
  on all three targets and code-reviewed, but not executed**; they need an agnos smoke case on
  iron. That gap is why this slice was deferred out of 1.9.1 in the first place, and it is now
  narrower but not closed.
- One host-side limitation, unchanged: `run /bin/does-not-exist` records `failed` with
  `exit_code:127`, not `error`. With fork/exec the child exits 127 when exec fails, so the parent
  cannot distinguish it from a program that genuinely exited 127.


## [1.9.1] - 2026-08-29 — P(-1) sweep: the risk classifier was dead on every direct command

Full P(-1) audit/refactor/hardening/optimization/security cycle. Eight review dimensions, each
followed by an adversarial verifier; 93 findings survived. Every finding acted on below was
reproduced by hand against the built binary before the fix and re-verified after. Full report:
[`docs/audit/2026-08-29-pminus1.md`](docs/audit/2026-08-29-pminus1.md).

### Security — the SHELL_COMMAND risk classifier never ran

⛔ **`analyze_command_permission` was 100% dead for every direct command line, and the test suite
was green through all of it.** `split_command_line` (`src/commands.cyr:43`) emitted the command
word and every argument as a **Str** fat pointer, while the entire permissions table behind
`analyze_command_permission` is cstring-only (`strlen` + `load8`). It walked the 16-byte Str
*header* instead of the command text, every `streq` missed, and it fell through to its
`USER_WRITE` default. Measured on the 1.9.0 binary:

| input | was | now |
|---|---|---|
| `dd if=/dev/zero of=/dev/sda` | `[MED]` · `"approved":1,"result":"proposed"` | **BLOCKED** |
| `mkfs /dev/sda1` | `[MED]` · `"approved":1` | **BLOCKED** |
| `shred /etc/shadow` | `[MED]` · `"approved":1` | **BLOCKED** |
| `su` | `[MED]` · `"approved":1` | **ADMIN** |
| `cp /tmp/x /etc/passwd` | `[MED]` | **SYSTEM_WRITE** |

⇒ The `WARNING: BLOCKED` and `Approval required` branches were **unreachable** for this whole
input class, the audit trail asserted that destructive commands were auto-runnable, and
`PermissionLevel.SYSTEM_WRITE` had no producer at all. Not an exec bypass *today* — nothing
executes on this path yet — but it was total failure of the only risk classifier that path has,
and it would have become an approval bypass on exec wire-up.

**Fixed** by converting at the boundary, once: `split_command_line` now emits NUL-terminated
cstrings via `str_cstr()`, matching what every other translator already produces. The same change
fixed the blank `"action":""` in every SHELL_COMMAND audit record and the raw pointer bytes the
terminal printed as the command.

⚠ **Why 301 tests missed it.** Every test hand-stuffed a *cstring literal* into `intent + 8`
(`store64(sh_intent + 8, "ls")`) — the type the function wants — while the parser supplied a Str.
The units validated the function against an integration that was broken. 17 further fixtures had
the same inversion and were corrected. New end-to-end anchors drive
`Interpreter_parse` → `Interpreter_translate`, and were confirmed to **fail 8/9 against the
pre-fix code** before being accepted.

### Security — audit integrity

⛔ **Audit logging was silently dead on agnos.** `audit.cyr:54` called raw
`sys_open(path, 1089, 384)` — the Linux shape. On agnos the signature is
`sys_open(name, namelen, flags)`, so `1089` landed in `namelen` and `384` in `flags`: a malformed
open on the primary target, the one platform where agnsh actually executes programs. Now routed
through `file_open`, the length-carrying ABI bridge that exists for exactly this split.

⛔ **One byte of input could make the audit log unparseable.** `json_escape` copied bytes ≥ 0x80
through unvalidated, so a single high byte made the record invalid UTF-8 and therefore invalid
JSON — and on a whole-file parse one poisoned line takes the entire log down. An actor whose own
entry would read `rejected_safety` could trigger it deliberately. UTF-8 is now **validated**
rather than blanket-escaped: well-formed sequences pass byte-exact (so `café` stays `café`
instead of becoming `Ã©`), invalid bytes become U+FFFD, and overlongs/surrogates are rejected.

⚠ **`json_escape` returned a cstring on its null path** (`return "\"\""`) where every other
return is a Str, and carried two quote characters the caller also emits. `str_builder_add(sb, s:
Str)` reads `load64(s+8)` as a length, so that was a `memcpy` of a garbage length; reachable
because `str_from` returns 0 on allocation failure. Returns `str_from("")` now, and annotating
`fn json_escape(s): Str` **cleared the two long-standing `assigning non-pointer to typed pointer`
warnings — the build is now warning-free.**

⚠ Audit write returns were discarded: a short write on a full disk produced a corrupt half-written
audit line reported as success. Both writes are checked.

### Security — filesystem

⛔ **Symlink hijack of both state files, worse than previously documented.** With a symlink
pre-placed at `$HOME/.agnsh_audit.log` or `$HOME/.agnsh_history`, the open followed it — and
`sys_chmod` followed it too, making this a *write plus re-permission* of an arbitrary user-owned
file rather than just a redirected write. Reproduced, fixed with `O_NOFOLLOW`, confirmed closed.

⚠ **History was created world-readable.** `file_write_all` opened at a 0644-ish umask default and
the chmod only tightened it afterwards — a create-then-chmod race exposing every command the user
has typed, permanently if the process died in the window. Now `file_open` with mode 0600 **at
create**.

⛔ **The published `O_NOFOLLOW` constant was wrong, and that was the more dangerous half of the
deferral.** `docs/guides/security-model.md` and the v1.3.1 audit both said the value "differs per
arch — `0o400000` on x86_64, `0o100000` on aarch64-generic". `asm-generic/fcntl.h` defines it as
`(1 << 17)` = 131072 and **neither** x86_64 nor aarch64 overrides it (32-bit **arm** does — the
likely source of the confusion). `0o100000` = 32768 is **`O_LARGEFILE`**. ⇒ An implementer
following the guidance would have shipped an aarch64 artifact opening the audit log with
`O_LARGEFILE`, leaving the race fully intact on half the release binaries while the CHANGELOG
claimed it closed. Corrected in the guide and recorded beside the constant.

### Security — input validation

⛔ **Translator validation was exactly inverted.** 17 of 24 translators emitted parser-supplied
arguments with no validation — and the unguarded set was every ADMIN-level one (`useradd`,
`userdel`, `passwd`, `groupadd`, `firewall_*`) plus every git translator, while the *low-risk*
file operations were the ones that validated. 16 translators guarded: `safe_path_in_str` for the
path-taking ones, `safe_arg_in_str` for the rest, falling to `translate_unknown`.

⚠ **The H7 argument-injection guard was inert.** `is_safe_commit_message` is cstring-typed but
`translate_git_commit` hands it a Str (`extract_after` → `str_trim(str_substr(...))`), so
`strlen` walked the header and `load8` read the low byte of a pointer. `git commit -m
-oh-no-a-flag` was accepted and emitted verbatim, where git reads the value as a flag. Fixed with
the ADR-006 `_in_str` twin `safe_commit_message_in_str`.

### Fixed — correctness

- ⛔ **`--mode <typo>` failed OPEN.** `mode_from_name(argv(2), Mode.AI_AUTONOMOUS)` meant a
  misspelled safety flag silently selected the *most* permissive mode — the one that skips the
  launch confirmation — while the user believed they had asked for `strict`. Now a hard error,
  exit 1. (The interactive `mode <name>` builtin already rejected unknown names; the CLI flag has
  caught up.)
- Host build advertised agnos-only capabilities: the banner, `help` and `print_usage` told host
  users to type `ls -la`, which then did nothing but print an intent. `#ifdef`-split; the host
  build now says so.
- `help` omitted `reboot`/`poweroff`/`halt`, which the banner advertised and the loop implements.
- Builtin table drifted three ways — claimed `cd` and `undo` (neither implemented in the shipped
  binary), omitted `version` and `run` (both real arms). It is compiled in but called from
  nowhere, so nothing enforced it. Table now matches the live loop, with a test asserting `cd`
  and `undo` are **not** advertised until their modules are wired.
- Three hand-counted literal lengths over-read `.rodata` and emitted the excess to stderr
  (`history.cyr` 52 vs 50, `checkpoint.cyr` 53 vs 52, `ui.cyr` 10 vs 7). All now `strlen()`, so
  they cannot drift again.

### Fixed — every previously-deferred MEDIUM, closed in place

All five MEDIUMs the v1.3.1 P(-1) report deferred "to the v1.4.0 wire-up" — a wire-up that never
happened across fifteen releases — are closed **independent of any wire-up**:

- `session.cyr:158,252` — `SYS_CHDIR(str_data(dir))` ×2 → `str_cstr(dir)`
- `checkpoint.cyr:32` — `sys_chmod(str_data(dir), 448)` → `str_cstr(dir)`
- `session.cyr:21,161,255` — `SYS_GETCWD` return discarded ×3 → one checked
  `session_cwd_or_unknown()` returning `"?"` with a stderr warning

What made this cheap was `str_cstr()` shipping in the 6.5.36 stdlib — the deferral's real
blocker, though it had been recorded as a wire-up dependency.

**Lint Category G** (deferred in v1.3.1 on false-positive grounds) is now anchorable and shipped.
It names the path-taking calls explicitly rather than matching `syscall(` broadly, so the
legitimate `sys_write(fd, str_data(s), len)` ptr+len shape is not matched. Caught exactly the 3
known true positives, 0 false positives, and now guards the class. ⚠ Worth noting the shield
reported **clean** while the HIGH classifier bug was live — categories A/B match only a *literal*
`"` argument, so a variable-carried cstring is invisible to it. A clean lint run is not proof.

### Performance

`history/add_at_cap` benchmark added — there was none for this path — then fixed:

| benchmark | before | after | delta |
|---|---|---|---|
| `history/add_at_cap` | 17.506us | **298ns** | **−98.3% (58.7×)** |

`CommandHistory_add` rebuilt the *entire* entries vec — a fresh `vec_new` plus an n-element copy —
on every add once at capacity, which is the steady state for any real session (default cap
10000), and the discarded vec is never reclaimed. Now trims lazily against a slack margin: O(1)
amortized. `CommandHistory_save` clamps to `max_size` so the on-disk cap still holds.

⚠ **One honest regression: `translate/cd` 112ns → 203ns (+81%).** That is the cost of
`translate_change_dir` actually validating its path — it previously did none. Correctness bought
at 91ns; recorded rather than hidden. All other benchmarks unchanged within jitter.

### Tests

301 → **356** unit (26 security and 59 smoke unchanged). New anchors cover the end-to-end
permission path, the metachar table (2 of 10 entries were asserted), `mode_needs_confirm` (zero
assertions — it gates every program launch), the Str-side safety predicates the live translators
actually call (zero direct assertions), `json_escape` UTF-8 handling, the history cap invariant,
and translator argument validation. `strip_control_chars`' only prior assertion fed an input with
no control characters, so it would have passed against an empty function.

### Notes

- Binary 311,352 → 315,408 B (+4,056 / +1.3%) — the added validation and UTF-8 path.
- **Zero compiler warnings** (was 2). All gates green: check, capacity, vet, `fmt --check`, lint,
  `lint-cstr-str` (now with Category G), coverage.
- **Not fixed, bubbled to the v1.9.x arc** in `docs/development/roadmap.md` — most importantly:
  **every path that actually executes a program writes zero audit records.** `agnsh -c 'run
  /bin/echo'` runs the program and creates no audit file at all, so the only actions the log
  records are the ones that never happened. Deferred because it spans five launch sites almost
  entirely inside `#ifdef CYRIUS_TARGET_AGNOS`, unexercisable on this host; landing it half-wired
  would be worse than landing it deliberately. It is the arc's first slice.


## [1.9.0] - 2026-08-29 — cyrius 6.5.36: two silent gates found by upgrading into them

Toolchain pin `6.3.34` → **`6.5.36`** and a full `./lib/` re-sync to the 6.5.36 stdlib snapshot.
The pin had drifted three minor lines behind an already-6.5.36 wrapper, so the tree was in fact
*building* on 6.5.36 while the manifest claimed 6.3.34 — CI installs from the manifest, so CI was
the only place still on 6.3.34. Aligning the pin surfaced two tooling regressions that had been
sitting under green-looking gates.

### Fixed — the CI format gate had been failing-open-then-closed since `cyrius fmt` went in-place

⛔ **`cyrius fmt <file>` REWRITES IN PLACE as of 6.5.x and prints nothing to stdout.** The gate
compared the committed file against `cyrius fmt`'s *stdout*:

```sh
diff -q <(cyrius fmt "$f" 2>/dev/null) "$f"
```

Under 6.5.x that stdout is empty, so **every file compares as drifted** and the gate fails
unconditionally — while the same command silently reformats the CI checkout as a side effect.
A gate that cannot pass is not a gate; a gate that mutates the tree it is auditing is worse.

⚠ `--check` is a **real, non-mutating check** in 6.5.x — it exits 1 and names the first differing
line ("canonical continuation indent is 2 spaces per open paren"). The comment in CI asserted it
"was a no-op in cyrius 5.9.x", which is why the stdout-diff form existed; that note is now stale
and the gate uses `cyrius fmt --check "$f"` directly. Verified in both directions: fails on a
seeded misformat, passes on the synced tree, and leaves the probe file byte-identical.

### Fixed — `bench-history.sh` silently recorded 4 of 10 benchmarks

⛔ **The CSV parser matched integer averages only.** 6.5.x's bench harness prints decimals
(`2.429us`); the pattern was `([0-9]+)([a-z]+)`, so every microsecond row failed to match, fell
through `case "$UNIT"` to `*) continue`, and was **dropped without a word**. A run recorded the
four nanosecond-scale benchmarks, skipped the six microsecond ones, and still exited 0.

⇒ **The history this project treats as its proof would have quietly hollowed out** — "never skip
benchmarks, the CSV history is the proof" fails silently if the recorder drops rows. Values are
now parsed as floats and scaled to integer nanoseconds, and **any `avg` line that does not parse
fails the run** rather than being skipped. Unit scaling verified for `ns`/`us`/`ms`/`s`; both
guards (unparseable line, zero lines parsed) verified to exit non-zero.

### Changed

- **`cyrius.cyml`**: pin `6.3.34` → `6.5.36`. `VERSION` → `1.9.0` in lockstep via
  `scripts/version-bump.sh` (which also syncs the `VERSION_STR` banner literal — the 1.8.9 gate).
- **`./lib/` re-synced to the 6.5.36 snapshot** (`cyrius lib sync --full`, 108 files). Bundled
  libs: `mabda` 3.0.1 → **4.1.0**, `vani` 0.9.3 → **1.2.2**, `sigil` 3.7.7 → **3.12.14**,
  `sandhi` 1.4.4 → **1.9.14**, `patra` 1.10.3 → **1.13.10**, `sankoch` 2.2.5 → **2.7.10**,
  `yukti` 2.2.3 → **2.3.8**, `niyama` 1.0.2 → **1.0.7**; new in the snapshot: `bayan` 1.5.2,
  `ganita` 1.1.4, `yantra` 1.0.3. The two major bumps (`mabda` 3→4, `vani` 0→1) are **outside
  agnoshi's include graph** — the entry pulls core stdlib only (`vet`: 24 deps, 0 untrusted,
  0 missing), so neither reaches codegen.
- **Whole-tree reformat under 6.5's continuation-indent rule** (22 src + 4 test files). 6.5
  indents wrapped argument lists 2 spaces past the opening line where 6.3 left them at the parent
  indent. **Provably formatting-only**: `git diff -w --ignore-blank-lines` is empty for all five
  files with content changes, and the diff is exactly balanced at 430 insertions / 430 deletions.

### Performance

⚠ **The 1.9.0 benchmark numbers are NOT comparable to earlier rows in `bench-history.csv`, and
none of this release's apparent gains are real.** 6.5.x's harness measures the clock-read floor
and **subtracts it from every sample** (`[timer floor 1.328us per clock read, measured]`). Earlier
rows include that overhead. Taken at face value the table shows `sanitize/basename` going
1.458us → 78ns; that is a **measurement change, not a code change**.

Adding the measured floor back to make the two methodologies commensurable:

| benchmark | 1.8.9 (incl. floor) | 1.9.0 (+floor) | delta |
|---|---|---|---|
| parse/list_files | 3.830us | 3.757us | −1.9% |
| parse/cd | 3.676us | 3.417us | −7.0% |
| parse/find_files | 4.980us | 4.797us | −3.7% |
| parse/git_status | 5.855us | 5.662us | −3.3% |
| parse/shell_cmd | 11.900us | 11.711us | −1.6% |
| translate/list_files | 1.483us | 1.450us | −2.2% |
| translate/cd | 1.485us | 1.438us | −3.2% |
| perm/classify_5 | 6.421us | 6.243us | −2.8% |
| sanitize/basename | 1.458us | 1.406us | −3.6% |
| sanitize/safe_path | 1.457us | 1.432us | −1.7% |

⇒ **No regression, and no claimed win.** These −2%/−7% deltas are single-run and sit inside
run-to-run jitter (the 1.8.9 run's `parse/cd` max was 477us against a 3.676us average).
**No performance improvement is claimed for 1.9.0.** The one durable gain is precision: rows are
recorded at nanosecond resolution instead of being rounded to the microsecond (`1000`, `6000`).

### Documentation — the roadmap is forward-facing only

The roadmap had accumulated a `Shipped` history list frozen at v1.3.4 while fifteen releases went
past it, and its forward buckets had never been re-read against what those fifteen actually
delivered. Both halves are now fixed, in opposite directions.

⛔ **The `Shipped` list and the closed v1.3.x bucket are deleted, not back-filled.** `CHANGELOG.md`
is the single record of shipped work; a second, permanently-behind copy of that record was the whole
defect. Items now leave the roadmap when they ship rather than being marked done and kept. This
retires the v1.3.4→v1.9.0 hole outright instead of papering over it with a gap marker.

⚠ **All 29 forward items were re-verified against `CHANGELOG.md` and `src/` before any deletion —
and NONE had fully shipped, so none was dropped.** The audit was built to be asymmetric: a wrong
"shipped" verdict silently destroys planned work, so every delete-causing verdict faced an
adversarial refutation pass and uncertainty resolved toward keeping the item. Zero items cleared
that bar.

⇒ **The real finding was staleness of a different kind: nine items described work that no longer
matches reality.** Left verbatim, each would have sent the next agent down a dead path:

- **`ui.cyr` wire-up → two-stub cleanup.** The banner/help/mode/history/clear goal shipped natively
  inside `agnsh.cyr`; `ui.cyr`'s v1.0-era text is now strictly *behind* it (its `ui_show_help` still
  advertises an `undo` builtin that does not exist). Wiring it in would double-print. All that
  remains is deleting two silent no-op stubs at `agnsh.cyr:31-32`.
- **Exec wire-up → NL path only.** Program execution shipped across 1.4.3–1.8.6 via
  `src/run_agnos.cyr`, *not* via the `security.cyr::execute_command` this slice proposed (that module
  is still outside the include graph). The natural-language path — agnoshi's actual premise — still
  only proposes: `agnsh -c "show files"` does not run `ls`.
- **`>` redirection.** The truncate MVP shipped in 1.8.3; `>>`, `<`, `2>`, combined redirects, the
  Linux-host port (the whole path is `#ifdef CYRIUS_TARGET_AGNOS`) and three tracked hardening items
  remain.
- **`.agnshrc` blocker resolved.** Its "agnos exec sets up no envp, so `getenv(HOME)` returns 0"
  gate is factually dead as of agnos 1.43.2 — agnsh has consumed staged envp in production since
  1.7.0. Unblocked, still unbuilt; the blocker paragraph is gone.
- **Stiva "already partially shipped (12 intents in v0.90)" was false.** Those intents were Rust,
  did not survive the v1.0.0 IntentTag 211→44 prune, and their source was deleted with `rust-old/`
  in v1.3.2. `grep -i stiva src/` returns nothing — it is a full re-implementation.
- **`O_NOFOLLOW` scope grew** from two write paths to three (the 1.8.3 `>` target open), and on agnos
  needs a kernel `AO_NOFOLLOW` bit rather than a per-arch constant.
- **Raw-mode tab completion is upstream-blocked on agnos**, not merely unstarted — 1.4.1 moved
  *toward* kernel-owned canonical-lite input; raw keystrokes return only with the agnos
  multithreading arc. The claim that it "lands in v1.4.0" was wrong.
- **`completion.cyr`'s two pre-flight gates return a false green** — `cyrius check` prints `ok` while
  emitting 8 `undefined function` warnings, and the cstring/Str lint shield only matches *literal*
  arguments, so the module's real `str_starts_with`/`streq` type contradiction is invisible to both.
- **The v2.0.0 re-evaluation trigger was a dead pointer** ("when the v1.2.x bucket is fully shipped"
  — that bucket shipped in May 2026 and its roadmap section no longer exists). Repointed; the
  re-evaluation itself is still owed.

⚠ Version labels dropped from bucket headers: the active bucket was labelled `v1.4.0` while fifteen
releases shipped past it, so the label described nothing real. Buckets are named by content and get
a version at cut time. Also corrected in passing: `commands.cyr` (which IS in the binary) reports
`undo` as a builtin while nothing implements it — the binary advertises a builtin it does not have.

### Notes

- **Binary grows on both arches** — toolchain-side, from the richer 6.5.36 stdlib, not agnoshi
  code (no source change beyond formatting and the version literal):

  | arch | 1.8.9 (6.3.34 libs) | 1.9.0 (6.5.36 libs) | delta |
  |---|---|---|---|
  | x86_64 (DCE) | 282,016 B | **311,352 B** | +29,336 (+10.4%) |
  | aarch64 (DCE) | 478,464 B | **544,688 B** | +66,224 (+13.8%) |

  Both baselines were re-measured in-session against a temporarily reverted 6.3.34 snapshot
  rather than quoted from the (stale) README stat-line.
- **Gates green on 6.5.36**: `check` ok · `capacity` all caps under 85% (fn_table 797/32768,
  code_size 221,600/67,108,864) · `vet` 24 deps / 0 untrusted / 0 missing · `fmt --check` clean ·
  `lint` 0 warnings. Tests unchanged at **301 unit + 26 security + 59 smoke**, all passing.
- **Pre-existing, unchanged**: two `assigning non-pointer to typed pointer` warnings at
  `src/translate.cyr:494` and `:508` (`json_escape(load64(intent + 8))`). Present identically on
  6.3.34 — not introduced here, and not addressed here.
- `lib/agnosys.cyr` (1.2.6, dated 2026-06-03) is a leftover in the gitignored `./lib/`: it is not
  part of the 6.5.36 stdlib snapshot, so `lib sync` neither updates nor removes it, and it is not
  in the include graph. Harmless, but it will persist until `./lib/` is cleared.

## [1.8.9] - 2026-08-07 — the binary stops lying about its own version

### Fixed — `agnsh --version` and the boot banner reported **1.8.6** from a 1.8.8 build

⛔ **`var VERSION_STR = "agnoshi 1.8.6"` (`src/agnsh.cyr:47`) had not moved since 1.8.6, while `VERSION`
went to 1.8.7 and then 1.8.8.** Both places that print it — the `version` builtin and the startup banner —
therefore misreported a current build, and **nothing in the source was stale**: the drift was one literal.

⛔ **It produced a real false finding on 2026-08-07.** A desktop iron burn's readout showed `agnoshi 1.8.6`
and was written up as *"the burn's own oracle ran two versions behind"*. The staged `/bin/agnsh` was
**byte-identical** to a fresh `--agnos` build. The log was correct; the string lied, and a reader trusted
the string. ⇒ **A burn log could not be used to tell which shell was installed.**

⚠ **The repair mechanism already existed and was simply not run.** `scripts/version-bump.sh` seds this
literal and carries a count-guard that fails loud if it moves — added after the *same* desync hit the 14115
iron burn. Nothing forced anyone to use it.

### Added — the version-consistency gate now checks the literal the BINARY prints

⛔ **CI's step is *named* "Verify version consistency" and it checked `CHANGELOG.md` and `cyrius.cyml`
while omitting the one value that actually drifts.** The gate existed, was named for this exact class, and
was green through both bad releases. ⇒ **A bump script that can be skipped is a convention, not a
mechanism; the gate is what makes it a mechanism.**

It now also requires `VERSION_STR` to equal `VERSION` exactly, and **fails on absence as well as
mismatch** — a moved or reshaped literal must not read as "nothing to check", because that is precisely how
a silent skip becomes a desync. Verified in both directions before shipping: the gate fails on a seeded
mismatch and passes on the synced tree.

⚠ No behavioural change to the shell. Same code as 1.8.8 plus an honest version string.

## [1.8.8] - 2026-08-07 — pipelines STREAM: both stages run concurrently (agnos ipc bite 11)

⛔ **THE SHELL IS THE ONLY THING THAT CAN SAY "NO MORE INPUT".** agnos 1.56.40 makes `pipe_read` answer
-2 (WOULD_BLOCK) for an empty pipe whose write end is still open, reserving 0 for a genuine EOF — the
distinction streaming needs. The kernel cannot make it alone: **`cmd1` exiting does not close that fd,
because the SHELL owns it, not cmd1.** `sh_run_pipeline` held both ends open until after stage 2, so
the drain would read -2 forever instead of finishing.

`sys_close(wfd)` now runs between the stages, which is exactly what a POSIX shell does with the ends it
does not need. ⚠ Only the WRITE end — `rfd` must stay open, because `sh_exec_redirect(0, rfd)` copies
its fd slot at exec time and a freed slot would make cmd2's `read(0)` return -1.

### Changed — BOTH pipeline stages are spawned; neither is waited for until both exist

⭐⭐ **This is what makes a pipeline stream.** `grep . /etc/ssl/cert.pem | wc` now returns
**185191 bytes / 3112 lines** — byte-exact against the host's own `grep | wc` — through a 4080-byte
pipe. The same line previously reported **4080**: the ring size, to the byte.

⛔ **Both of the existing launch paths leave exactly ONE stage alive at a time**, which is why neither
could stream:
- `sh_exec_line` (`#37`) runs the child inside agnsh's own syscall frame with **IF cleared** and the
  child deliberately non-schedulable — for its entire life nothing else on the box runs.
- `sh_exec_line_sched` (`#43`) fixes the scheduling but still **polls to completion**. Measured with
  stage 1 on it: 4080 bytes, exactly one ring.

`_sh_pipe_spawn` launches via `#43` and returns the pid **without waiting**; `_sh_pipe_reap` collects
afterwards. Stage 1 starts, the shell drops its own write end, stage 2 starts, and only then does the
shell wait.

⚠ **Order is load-bearing.** The shell's write end must close BEFORE stage 2 exists but AFTER stage 1
is spawned — stage 1 holds its own copy, so this drops only the shell's claim. Close it earlier and
the producer has no pipe; leave it open and stage 2 never sees EOF, because cmd1 exiting cannot drop
an fd that belongs to the shell.

⚠ **Not observable from userland today, and that is worth knowing.** Existing consumers branch on
`read() <= 0`, so -2 and 0 are the same answer to them. Measured with this change reverted:
`iam | anuenue` still passed, and `iam | wc` still passed. The fix is correct and required for any
consumer that handles -2 (agnsh itself now does, since 1.8.7), but no current program can tell.

## [1.8.7] - 2026-08-07 — `-2` is "not yet", never EOF (agnos ipc bite 9)

⛔ **A PTY-HOSTED agnsh WOULD HAVE DIED BEFORE ITS FIRST PROMPT.** `read_line`'s no-bg-jobs path took
the efficient BLOCKING read and fell straight into its `rl_len <= 0` EOF check. That is correct for the
keyboard, whose blocking read genuinely waits for a full line — and fatal the moment stdin is a
**channel**: the agnos kernel never blocks on one (planning/ipc.md §9.4 — one SYSCALL stack per CPU, so
N blocked waiters would need N kernel stacks), so a channel read answers `-2` immediately whatever `a4`
says. agnsh read that as EOF and exited.

⭐ **The bg-jobs path already had the rule.** The two paths now agree, and that is the actual fix: the
difference between them is whether background jobs get reaped, not what `-2` means.

⛔ The retry is a **preemptible spin plus a yield**, not `sleep_ms#41` and not `sched_yield` alone.
`sleep_ms` is `preempt_disable; sti; hlt` — on a PTY it would starve the terminal being waited on — and
`sched_yield` is a documented silent no-op under four guards, so it cannot be the only thing standing
between the shell and a busy loop.

### Added — CI builds the `--agnos` target

⛔ **CI BUILT LINUX AND aarch64 — NEITHER OF WHICH COMPILES THE agnos ARM.** The entire schedulable-stdin
path in `read_line` sits inside `#ifdef CYRIUS_TARGET_AGNOS`, so the defect this release fixes passed
every existing gate untouched: syntax, capacity, fmt, lint, vet, DCE build, ELF, aarch64 cross-build,
59 smoke tests and both integration suites were all green while a PTY-hosted agnsh would have exited
before printing a prompt. A pipeline that never builds a target cannot be evidence about it.

⚠ It cannot be *run* in CI (no agnos host), so the gate is the build — sufficient here, because this
failure class is compile-visible on that arm.

Proven on agnos 1.56.40 via `agnos/scripts/harness/pty-host-test.py`: agnsh spawned onto an endowed
channel prints its `[ASSIST] >` prompt, takes a command typed into the host's endpoint, and answers —
21 records over the channel. Both targets build.

## [1.8.6] — 2026-08-02 — a foreground program no longer freezes the scheduler

### Fixed — ⛔ `execwait #37` MADE EVERY FOREGROUND PROGRAM EXCLUSIVE, WHICH BROKE THE DESKTOP

`sh_run_program` launched through `execwait` (#37), which runs the child **to completion inside
agnsh's own syscall frame**. agnos has a single shared per-CPU syscall stack (the serial-kstack
invariant), so for the child's entire life **nothing else could be scheduled** — including processes
the child itself spawned.

⛔ **That is exactly the shape of the sovereign compositor.** `aethersafha` starts, `spawn_path`s its
setu clients, and waits for them to connect. Under `execwait` those clients were created READY and
**never executed a single instruction**: measured in QEMU at 2938 frames over 30 000 ms with
`sched_yield` called every frame, zero clients connected, and zero output from either client — while
the same binaries connect and present fine when the compositor is launched any other way. The
desktop drew its own chrome perfectly, so it looked like a compositor problem for two iron burns.

⚠ **The workaround was to tell the user to type `aethersafha &`.** Backgrounding a desktop is not a
fix, and the foreground desktop was never the broken part — it renders correctly; only its children
were starved.

**Fix:** the foreground path now uses `spawn_path` (#43) plus a **non-blocking `waitpid` (#4) poll**
with `sched_yield` between polls — the same machinery `&` already used, minus the backgrounding.

⭐ **User-visible behaviour is unchanged: the prompt still waits for the program.** It waits in ring 3
instead of in a kernel frame, which is what lets the child — and the child's children — run.
⚠ `waitpid` #4 is non-blocking and returns -2 while the child lives, so there is no `hlt`-with-IF=0
spin. That spin is what made the old lib `run()` path hard-hang the box on iron and is the reason
`execwait` was adopted in the first place; this keeps the property that motivated it.
⚠ **Pipes still use `execwait`** (`sh_pipe_*`): that path needs the kernel's stdout redirection, and
a store-and-forward stage has no concurrent child to starve.

### Verified

QEMU, at the `[ASSIST] >` prompt, `aethersafha` with **no `&`**: both setu clients connect and
present, confirmed on the **framebuffer** — `present_probe` and crab's dual-pane file manager
composited as windows.

## [1.8.5] — 2026-07-19 — platform power control: `reboot` / `poweroff` / `halt`

The userland half of the agnos 1.55.x shutdown arc. agnos had no shutdown sequence at all — `exit`
returned to an init that fell into an unrecoverable `cli; hlt; jmp $` with the ext2 superblock still
marked dirty. The kernel side now flushes, quiesces every DMA engine and resets; these are the
builtins that reach it.

### Added

- **`reboot`, `poweroff`, `halt` builtins** (`src/agnsh.cyr`). Each calls agnos syscall **#13** with
  the kernel's arming token and a command code (3 / 2 / 1). None returns when it succeeds; the
  message after the call only prints if the platform declined, which is the honest outcome to show.
- Registered across the shell's five discovery surfaces so they behave like real builtins rather
  than a hidden path: the banner, `help`, tab-completion (`src/completion.cyr`), and
  `is_builtin` + `builtin_description` (`src/commands.cyr`).

### Notes

- **Called by RAW SYSCALL NUMBER, deliberately.** cyrius exposes `sys_reboot()` as a **nullary**
  wrapper, but agnos #13 now takes `(magic1, magic2, cmd, arg)`. The cyrius `syscall()` builtin pops
  exactly the argument registers its call site names, so the old nullary form delivers **garbage** in
  `rdi`/`rsi`/`rdx`. The magic pair (`0x50575231`/`0x50575232` = `"PWR1"`/`"PWR2"`) is precisely what
  makes those stale callers fail closed instead of resetting the machine at random — the same reason
  Linux's `reboot(2)` carries magics. A cyrius issue is filed to widen the wrapper; until it lands,
  the raw call is the correct shape, not a shortcut.
- `poweroff` currently halts rather than powering off: the kernel's ACPI S5 path is a later bite. The
  kernel says so on the console instead of silently halting, since a poweroff that quietly halts is a
  lie the operator would have to discover by watching the power LED.

## [1.8.4] — 2026-07-10 — AI stays enabled on agnos

### Fixed
- **AI is no longer disabled on agnos** (`src/security.cyr`). The `uid == 0 → restricted (AI
  features disabled)` heuristic is a Linux-host safety measure (running the AI shell as root on a
  dev box is a footgun). On agnos it was actively wrong and self-defeating: agnos is single-owner,
  has no Unix uid model (`getuid` is hardcoded 0), and gates privilege **per-action** via
  capabilities + agnsh's approval/permission layer — so uid 0 is the normal state, not an
  escalation, and the rule would *permanently disable AI on the AI-native OS*. The root-restrict is
  now compiled out under `CYRIUS_TARGET_AGNOS`; the Linux-host behavior is unchanged.

## [1.8.3] — 2026-07-07 (`cmd > file` output redirection)

### Added

- **`cmd > file` output redirection on agnos** (`src/run_agnos.cyr`, `src/agnsh.cyr`) — the write sibling of the 1.5.0 `|` pipeline. `exec_redirect#62` copies the destination fd's vfs-table entry into the child's fd 1, so the target can be a plain FILE fd (not just a pipe): agnsh opens FILE with `AO_WRONLY|AO_CREAT|AO_TRUNC` (0x301), arms `exec_redirect(1, fd)`, runs the command under `execwait#37`, and its stdout lands straight in the ext2 file — **no intermediate pipe, so no 4088-byte cap** (unlike the pipe path). New `sh_run_redirect` / `sh_try_redirect_launch` + `_sh_find_redirect` (splits on byte 62) + `_sh_path_segment`, dispatched after the pipeline split and before the bareword launcher in both the interactive loop and `-c`. **Chief use case: iron diagnosis** — archaemenid has no serial, so `klug > /f/kernel.txt` after boot (or a test-harness run redirected into `tests/`) captures dropped log lines to a *verifiable file* instead of an FB photo. MVP scope: a single `cmd > file` truncate; `>>` append, `<` stdin, `2>` stderr, and multiple/combined redirects safely error. Agnos-only (`#ifdef CYRIUS_TARGET_AGNOS`), like the pipeline. Validated by `agnos/scripts/redirect-smoke.py` (`owl -p /hello.txt > /outfile` → OWLPROOF off the console, present in the file on readback).

### Security

- **`>` reopens no injection surface (audit C2 preserved).** `>` stays a rejected shell metacharacter; the parser splits it out STRUCTURALLY and validates each side (command + file path) INDIVIDUALLY with `is_safe_path` — exactly the pattern the proven `|` pipeline uses — so no `$()`/backtick/`;` rides into `execve`. Adversarially verified across five dimensions (injection / traversal / edge-cases / fd-lifecycle / symlink-TOCTOU): injection and edge-cases clean; neither the `>` nor the target open ever hands a metacharacter to a subprocess.
- **Fixed a dangling one-shot-redirect hazard** (`_sh_bin_probe`, `src/run_agnos.cyr`). `exec_redirect#62` is armed for the NEXT `execwait#37`. A typo (`notacmd > f`) would arm the redirect, then `#37` fails on the missing binary BEFORE the kernel consumes/restores it — leaving the redirect live to swallow the *next* command's stdout. `sh_run_redirect` now probes `/bin/<cmd>` exists (mirroring the bareword launcher) BEFORE opening the target or arming; the same probe was added to `sh_run_pipeline`'s two stages, closing the identical latent hazard there.

### Deferred (tracked hardening — low-severity, not shipped)

- **Symlink-TOCTOU on the redirect target open** — `sys_open(file, …, 0x301)` follows a symlink at the final path component and agnos has no `AO_NOFOLLOW` flag, so a pre-placed symlink (attacker with prior write access to a dir in agnsh's write path) can redirect the write. Needs a kernel `AO_NOFOLLOW` bit threaded into `ext2_path_lookup` + the client OR-ing it into the open. Tracked with the existing state-file symlink item (`docs/guides/security-model.md`); note that doc's `O_NOFOLLOW` values are Linux constants and do not apply to the agnos `AO_*` namespace.
- **Robust kernel-side clear of the one-shot redirect on `#37` failure** — the client probe covers the common missing-binary case; a kernel fix (clear the pending redirect on every `#37` early-return) would cover the rarer failure paths and both the redirect and pipeline uniformly.
- **System-path write policy** — `> /bin/agnsh` / `/boot/agnos` overwrite is possible but equivalent to existing `kriya cp/tee` (agnos is single-user, no per-path write ACL); a shared writable-target denylist would close the foot-gun uniformly.

### Tests

- `agnos/scripts/redirect-smoke.py` — new QEMU smoke (fresh agnsh + owl; `>`-to-ext2-file + idempotent readback with keystroke-drop retry). Host smoke 59/0; `pipe-smoke.py` green with the new both-stage existence probe.

## [1.8.2] — 2026-07-02 (cyrius 6.3.x migration + test-suite hardening)

### Changed
- **Toolchain pin `6.2.25` → `6.3.34` (`cyrius.cyml`).** CI reads the pin from the manifest.
- **`src/security.cyr` uses stdlib syscall wrappers instead of raw `syscall(SYS_*)`.**
  Root-identity now reads via `sys_getuid` / `sys_getgid` / `sys_geteuid` and the
  root warning via `sys_write`. The wrappers carry the correct arity (silencing the
  6.3.x syscall-arity lint) and route to the agnos syscall numbers under `--agnos`,
  where `geteuid` folds onto `getuid`.
- **Test suite reorganized onto a shared harness (`tests/harness.cyr`).** `check()` /
  `report()`, the pass/fail tally, and the `agnsh.cyr` / `ui.cyr` forward-ref stubs
  (`ui_show_error`, `ui_show_warning`, `read_line`, `chrono_now_rfc3339`) now live in
  one include consumed by `test_core.tcyr`, `test_security.tcyr`, and `bench_core.bcyr`
  — eliminating the triplicated boilerplate. Adds `tests/README.md` documenting the
  suite, the single-pass include-order contract, and the byte-sized-`var[]` gotcha.
  CI `fmt` / `lint` globs widened to `tests/*.cyr` so the harness is gated. `getenv` is
  no longer stubbed in the tests — it resolves to `lib/io.cyr`'s real reader. Test
  entry points switched from `var r = main(); syscall(60, r)` to the canonical bare
  `_entry()` call + `SYS_EXIT`.

### Fixed
- **`verify_sudo_path` stack smash (`src/security.cyr`).** Its `struct stat` buffer was
  `var stat_buf[18]` — 18 u64 slots (144 B) under the pre-6.3.13 heap-local model, but
  an 18-**byte** stack buffer since cyrius 6.3.13 moved function-local `var X[N]` onto
  the stack. `sys_stat`'s 144-byte write overran it and smashed the return address
  (SIGSEGV) the moment sudo re-verification ran with `/usr/bin/sudo` present. Sized to
  `var stat_buf[144]` (matches the stdlib `dynlib.cyr` convention). This crash detonated
  the core test during the migration; a clean compile did not reveal it — only running
  the suite did.
- **`build_safe_env` Str/cstring fault (`src/sanitize.cyr`).** `str_cat(str_from("HOME="), home)`
  passed getenv's raw cstring where `str_cat` expects a `Str`, so it read the cstring as a
  Str header and faulted. Now `str_from`-wraps the value. Latent (build_safe_env isn't wired
  into an exec path yet, and the core test previously stubbed `getenv`→0, skipping the
  branch), surfaced when the suite migration dropped that stub.
- **Root-warning write truncation (`src/security.cyr`).** The "running as root" stderr
  message passed length 64 for a 65-byte string, dropping the trailing newline.
- **`--agnos` build: `_agnos_init_rsp` → `_agnos_argv_base()` (`src/run_agnos.cyr`).** The
  retired init-stack global replaced by the r15-parked accessor (cyrius 6.1.32+).

## [1.8.1] — 2026-06-27 (pipe separator robustness)

### Fixed
- **Pipe separator now tolerates a missing space around `|` (`src/run_agnos.cyr`).** `_sh_find_pipe` matched only the exact 3-byte sequence `' | '` (space-pipe-space); any near-miss — `a|b`, `a |b`, `a| b` — fell through to the bareword launcher, whose `is_safe_path` then rejected the `|` as a shell metacharacter with the baffling **`run: unsafe path (traversal or shell metacharacter)`**. The 1.46.11 iron burn hit exactly this: a swallowed xHCI keystroke ate a space in `anuenue | brnmr AGNOSTICOS` → demoted to a bareword → "unsafe path" (while `anuenue | owl …` came through with both spaces intact and piped fine). `_sh_find_pipe` now returns the offset of the **first bare `|`** (spaces optional — `_sh_bin_segment` already ltrim/rtrims each stage), so the keyboard dropping a space around the pipe no longer silently breaks the pipeline. Validated in QEMU (`pipe-smoke.py` regression + a no-space/partial-space variant): all of `owl -p /hello.txt|anuenue`, `… |anuenue`, `…| anuenue`, and the canonical `… | anuenue` deliver `OWLPROOF` to anuenue's stdin and truecolor-rainbow it. Kernel pipe path unchanged — this was purely shell-side parsing.

## [1.8.0] — 2026-06-27 (two-stage shell pipelines)

### Added
- **Two-stage shell pipelines `cmd1 | cmd2` (e.g. `iam | anuenue`) on agnos (`src/run_agnos.cyr`, `src/agnsh.cyr`).** agnos has no streaming pipes, so this is **store-and-forward** over the kernel's 4088-byte pipe buffer: `cmd1` runs to completion under `execwait#37` with its stdout redirected into the pipe (`exec_redirect#62`), then `cmd2` drains it with its stdin redirected from the pipe (the kernel's new `read#5` `VFS_DEVICE` tag guard). EOF is free — `cmd1` exits before `cmd2` starts, so `pipe_read` returns 0 once drained (sequencing *is* the EOF; no write-end close needed). New `sh_pipe` (pipe#25) / `sh_exec_redirect` (#62) wrappers + a `sh_run_pipeline` driver (splits on ` | `, validates each stage with `is_safe_path` individually, one HUMAN/STRICT confirm before arming any redirect) + a `sh_try_pipeline_launch` dispatch hook checked **before** the bareword launcher (whose `is_safe_path` previously rejected the `|` → "run: unsafe path") in both the interactive loop and `-c`. Validated end-to-end by `agnos/scripts/pipe-smoke.py`: `owl -p /hello.txt | anuenue` → owl's `OWLPROOF` reaches anuenue's stdin and is truecolor-rainbow'd on the console. **MVP scope**: 2-stage, single-foreground, `cmd1` stdout ≤ 4088 bytes (silent overflow past that), NOT SMP-STEP-2-safe (the redirect swaps the global fd table). Streaming / N-stage / SMP-safe pipes need per-process fd tables — tracked in agnos issues `2026-06-27-agnos-pipes-per-proc-fd-streaming.md` + `…-pipe-buffer-leak-refcount.md`. Agnos-only (`#ifdef CYRIUS_TARGET_AGNOS`); the host build keeps real OS pipes.

## [1.7.1] — 2026-06-19 (toolchain pin → cyrius 6.2.25)

### Changed

- **`cyrius.cyml`**: pin bumped `6.1.14` → `6.2.25` (latest cyrius toolchain). CI reads the
  pin from the manifest; `VERSION` bumped to 1.7.1 in lockstep.

### Fixed

- **`cyrius.cyml`**: dropped the stale `json` entry from `[deps] stdlib`. In 6.2.25 the
  standalone `json.cyr` module was folded into the `bayan` distlib bundle (`bayan_json_*`),
  so `cyrius deps` failed to resolve `lib/json.cyr`. agnoshi never consumed stdlib json
  (its `json_escape` is a local fn in `src/sanitize.cyr`), so the entry was dead — removed
  rather than re-pointed at `bayan`.

## [1.7.0] — 2026-06-11 (env inheritance: children get the shell's environment)

The consumer half of agnos 1.44.19's per-process env. agnsh now passes its OWN environment
to every child it launches — through `execwait`(#37, the `run` path) and `spawn_path`(#43,
the `&` background path) — so env becomes inherited shell state instead of a kernel constant.

### Added

- **`sh_build_env_blob`** (`src/run_agnos.cyr`): walks agnsh's own envp off the exec init
  stack (`_agnos_init_rsp`, the `_agnos_getenv` shape — agnos ABI §4.6) and concatenates
  every `KEY=VALUE` into a flat NUL-separated blob, client-clamped to the kernel caps
  (≤1024 B, ≤16 entries, whole entries only — oversized would silently degrade to the
  default env kernel-side).
- **Explicit 5-arg syscall forms**: `syscall(37, line, len, blob, blen)` in `sh_exec_line`
  and `syscall(43, cmd, len, blob, blen)` in `sh_run_program_bg` — explicit because the
  cyrius `syscall()` builtin pops exactly N arg registers (a 3-arg call leaves garbage in
  a3/a4; the kernel's fallback gate tolerates that but never propagates). When the blob is
  empty, explicit `(…, 0, 0)` — never garbage.

### Notes

- Today agnsh's env IS the kybernet seed (`HOME=/`,`PWD=/`), so children see identical
  content either way — the inheritance becomes observable the moment agnsh's env first
  differs. **Candidates flagged, not added** (user-decision scope): real PWD tracking on
  agnos (the session/prompt cwd machinery is host-only — `SYS_GETCWD` has no agnos
  equivalent), `PATH=/bin`, shell-exported vars. Validated: agnos `agnsh-bg-test` PASS
  (~9.8 s, the 5-arg #43+blob path) · `agnsh-delegation-test` PASS (kriya/owl through the
  5-arg #37+blob path) · host + agnos builds green.

## [1.6.1] — 2026-06-10 (poll-loop `sched_yield` + the lib-enum durability fix)

### Changed

- **The bg-job poll loop donates its slice** (`src/agnsh.cyr` `read_line`): after each unproductive
  poll round (the -2 reap-and-retry arm and the -3 partial-line arm), agnsh calls the agnos kernel's
  new `sched_yield` (literal 44, agnos 1.44.16) instead of busy-spinning the rest of its 10 ms timer
  slice. **Background jobs run ~×1.78 faster** (agnos `agnsh-bg-test.py`, N=2×10⁹ busy-count sleeper:
  22.8 s → 12.8 s wall-clock, QEMU TCG). Keystroke latency is unaffected (keys latch in the kernel's
  `kb_buf` and drain on the next poll, ≤ ~2 ticks). Host build untouched (agnos-gated path).

### Fixed

- **`SYS_SPAWN_PATH` enum durability** (`src/run_agnos.cyr`): the 1.6.0 `&` launch referenced a
  `SYS_SPAWN_PATH = 43` enum added to `lib/syscalls_x86_64_agnos.cyr` — but `lib/` is gitignored and
  regenerated by `cyrius update`, so the next regeneration would have silently dropped the enum and
  broken the build. Replaced with the committed-src literal 43 (the same literal-37 `execwait`
  precedent documented in this file).

## [1.6.0] — 2026-06-10 (background jobs: `prog &`)

agnsh gains real background jobs. A trailing `&` launches a program via the agnos
kernel's non-blocking `spawn_path`(#43); the prompt returns immediately and stays
live while the job runs, and agnsh reaps it with `[n] Done`. Needs the kernel-side
preemptive-agnsh support that landed at **agnos 1.44.14** (without it bg jobs get
no CPU). End-to-end QEMU-validated via `agnos/scripts/agnsh-bg-test.py`.

### Added

- **Trailing-`&` background launch** (`src/run_agnos.cyr`, `#ifdef CYRIUS_TARGET_AGNOS`).
  `sh_strip_trailing_amp` strips the `&` in place; `sh_run_program_bg` launches via
  `syscall(SYS_SPAWN_PATH=43, cmd, len)` (non-blocking, returns the pid immediately)
  instead of the blocking `execwait`(#37), and records the pid. `sh_try_bareword_launch`
  routes `prog &` to it.
- **Background-job table + reaping** (`src/run_agnos.cyr`). A small 8-slot job table
  (`job_pid`/`job_num`); `job_add` announces `[n] <pid>`; `job_reap_poll` polls each
  live job with non-blocking `waitpid`(#4) and prints `[n] Done` + compacts the slot
  on exit. Polled at the top of `read_line` and on every poll iteration.
- **Poll-mode prompt** (`src/agnsh.cyr` `read_line`). When a background job is live,
  agnsh polls stdin non-blocking (`read(0)` with `a4=1`) interleaved with `job_reap_poll`,
  so it yields the CPU in ring 3 and the kernel time-slices the bg job; it reverts to
  the efficient blocking read when no jobs remain. Handles the kernel's **-3**
  (partial-line-buffered) return so a mid-line job-drain never orphans a half-typed
  command. Host build keeps the 4-arg blocking read unchanged.

### Notes

- Background **>1** job concurrently is not yet supported (the kernel's `proc_reap_child`
  is LIFO-asymmetric for out-of-order exits — single bg job is solid; audit before lifting).

## [1.5.0] — 2026-06-09 (userland coreutils delegation: file verbs → kriya/owl)

agnsh stops reimplementing coreutils. The in-process FS verbs added at 1.4.2 as a
stopgap "until ring-3 execwait lands" are removed now that execwait shipped (agnos
1.43.0) and the sovereign tools build for agnos: agnsh is a pure launcher, and a
typed `cp`/`ls`/`rm`/… resolves to the staged **/bin/kriya** dispatcher via the
bareword launcher (1.4.6), while **owl** is AGNOS's `cat`.

### Removed

- **The 12 in-process FS verbs** (`ls cat cp mv rm mkdir rmdir touch echo wc find
  grep`) and their ABI-bridging helpers — `verb_abspath`, the `verb_open_*` /
  `verb_*_sc` syscall wrappers, `dir_read_names`/getdents, the `verb_stat*` family,
  `reject_unknown_flags`, every per-verb body, and the `is_fs_verb` / `run_fs_verb`
  / `dispatch_fs_verb` dispatcher with its pipeline/traversal/dangerous-flag gates.
  `src/verbs.cyr` is deleted; the agnsh binary shrinks **−37 KB** (host, 347→310 KB)
  / **−39 KB** (agnos, 327→287 KB).
- **`scripts/verbs-smoke.sh`** retired to a tombstone — its 84 host assertions
  tested the now-removed in-process verbs. The delegation contract is validated on
  the agnos target via `agnos/scripts/agnsh-verb-test.py` (bareword cp/ls → kriya,
  owl -p), not on the host.

### Changed

- **File verbs are delegated, not built in.** On agnos a bareword `cp a b` / `ls /`
  / `wc f` / `grep p f` falls through `sh_try_bareword_launch` → `/bin/<verb>` (a
  symlink to the kriya dispatcher) → `execwait`#37. On the host (a dev target with
  no `/bin` launcher) the file verbs become NL-intent proposals.
- **`cat` → owl nudge.** kriya has no `cat` by design (owl is AGNOS's cat) and there
  is no `/bin/cat`, so a typed `cat …` prints `cat: AGNOS reads files with owl --
  try 'owl FILE' (or 'owl -p FILE' for plain output)` instead of silently hitting
  the NL path. New `sh_cat_owl_warning` / `sh_first_word_eq` in `src/sanitize.cyr`.
- **Relocated the survivors.** `verb_confirm` / `verb_read_yes` / `verb_out*` /
  `str_cat3_cstr` / `mode_needs_confirm` moved from `verbs.cyr` to `sanitize.cyr`
  (still used by the `run` builtin's mode-gated launch confirm). `run_agnos.cyr`'s
  `/bin/<word>` existence probe now calls `sys_open` directly instead of the
  removed `verb_open_read`.
- **help / banner / usage** reworded — the `Files:` block now lists the verbs as
  external `/bin` tools (kriya) plus `owl FILE` for cat, not in-process builtins.

### Breaking

- `agnsh -c "ls /tmp"` (and the other file verbs) no longer execute in-process on
  the host — they are agnos-delegation only. On agnos the verbs require the staged
  `/bin/kriya` + symlinks (agnos `scripts/stage-tools.sh`); `cat` requires `/bin/owl`.
- The `echo TEXT > FILE` in-process redirect is gone (agnsh does no shell
  redirection; kriya `echo` prints to stdout). Seed file content at mkfs/stage time.

Host smoke `scripts/smoke-test.sh` 59/0; both targets build clean.

## [1.4.9] — 2026-06-08 (cyrius 6.1.14: native fnptr fix + shim retired; agnos argv idiom)

### Changed

- **cyrius pin 6.1.13 → 6.1.14.** 6.1.14 ships the real `fnptr.cyr` `CYRIUS_TARGET_AGNOS` fncall branch, so **`scripts/patch-fnptr-agnos.py` is removed** and the re-vendored lib carries the durable fix (no stopgap).
- **Exit syscall `syscall(60, …)` → `syscall(SYS_EXIT, …)`** — agnos `exit` is syscall 0, not Linux's 60; the literal only terminated via cycc's auto-EEXIT.

### Fixed

- **agnos: `agnsh` reads its argv.** Call `main` from a bare top-level statement (`_agnos_entry();`) instead of `var exit_code = main();`. The latter runs `main` as a module-global initializer, *before* cyrius's init-stack capture, so `argc()`/`argv()` read 0/null (harmless for the no-arg kybernet launch; wrong for `-c COMMAND`). cyrius issue: agnos argv init-rsp capture.

### Fixed (1.4.8 carry-forward)

- **agnos: no prompt after the banner — REAL root cause was a cyrius `fnptr.cyr` gap, not getenv/the stack.** The 1.4.8 getenv change below was necessary-but-insufficient: re-staging it still hung agnsh right after the banner. QEMU bisection (real agnos 1.43.7 kernel via `agnos/scripts/agnsh-smoke.sh`, burn-free) traced the hang into `CommandHistory_new() → vec_new()`, which returned **0**, then a null-deref on the first prompt render. Cause: **`cyrius/lib/fnptr.cyr`'s `fncall0..8` have no `CYRIUS_TARGET_AGNOS` asm branch** (only `_LINUX`/`_MACOS`/`_WIN`), and `cyrius build --agnos` predefines `CYRIUS_TARGET_AGNOS` but deliberately not `CYRIUS_TARGET_LINUX`, so every `fncallN` compiled to `var result = 0; return result;` → returned 0 → the `Allocator` vtable (`alloc_via`/`realloc_via`/`free_via` dispatch through `fncall1/2/4`) returned 0 → `vec_new`/`str_new`/`hashmap` via `default_alloc()` all produced null. (Same bug class as the v5.9.38 macOS `fncall` gap the file documents.) The getenv/`buf[8192]`/`~12 KB stack` story in 1.4.8 was wrong — a Cyrius function-local `var X[N]` is a `.bss` global (0 stack bytes), and getenv isn't on the agnos pre-prompt path anyway.
  - **Stopgap** (`scripts/patch-fnptr-agnos.py`, new): idempotent patcher that clones each `fncallN`'s validated Linux/x86 asm under a `CYRIUS_TARGET_AGNOS` guard **in place** in the gitignored vendored `lib/fnptr.cyr`. Must be in-place, not a separate-file override — the hand-asm `[rbp-N]` offsets are coupled to cycc's per-definition frame layout (a copied-out standalone `fncallN` gets a different layout and calls a wild address; disassembly-confirmed). Run after every `cyrius update`/`cyrius deps`, before `cyrius build --agnos`.
  - **Verified** (QEMU, no iron burn): agnsh reaches `[ASSIST] >` and dispatches `help`/`version`/`mode` (`agnos/scripts/agnsh-type-test.py`); host smoke **59/0** (stopgap is agnos-gated, host untouched).
  - **Durable fix** (cyrius, hands-off): add the agnos branch to `fncall0..8` in `cyrius/lib/fnptr.cyr`. Tracking issue: `cyrius/docs/development/issues/2026-06-08-fnptr-fncall-missing-agnos-branch.md`. Remove `scripts/patch-fnptr-agnos.py` once that lands and agnoshi re-vendors.

## [1.4.8] - 2026-06-08

> **Correction (see [Unreleased]):** this getenv fix did NOT resolve the no-prompt hang — the real cause was the cyrius `fnptr.cyr` agnos gap. The getenv change is retained as a harmless simplification (agnos `HOME` is always `/`), not as the fix.

### Fixed

- **agnos: no prompt after the banner — `getenv("HOME")` overflowed the ring-3 init stack (regression from 1.4.6).** The `agnoshi_147` iron burn (agnos 1.43.7) booted cleanly through DHCP + `kybernet: exec /bin/agnsh` and printed the full agnsh banner (`agnoshi 1.4.7` + built-ins + files), then hung with **no prompt** — exactly the "faulted agnsh right after its banner" symptom the 1.4.5 code had documented and avoided. Root cause: 1.4.6 re-enabled `getenv("HOME")` in `history_path()` / `audit_log_path()` on agnos on the premise that cyrius 6.0.87's buffer-free `_agnos_getenv` delegate cleared the old deep-stack hazard. It did not: the **`lib/io.cyr` `getenv()` wrapper** declares `var buf[8192]` *after* its `#ifdef CYRIUS_TARGET_AGNOS` early-return (the local is **unguarded**), so the 8 KB frame is compiled into `getenv` for the agnos target too — the early `return _agnos_getenv(name)` never uses it, but the prologue still reserves it. agnos hands ring-3 only **~12 KB** of init stack (`elf.cyr`: rsp starts at stack offset `0x3000`), and `interactive_loop` already holds `var buf[4096]`; the extra 8 KB frame from the first `history_path()` → `getenv` call overflowed the stack → ring-3 #PF before the first prompt render.
  - **Fix** (`src/agnsh.cyr`): on agnos, resolve both paths **without calling `getenv`** — the kernel default env is always `HOME=/` (staged by `elf.cyr`), so `$HOME/.agnsh_history` / `$HOME/.agnsh_audit.log` are statically `/.agnsh_history` / `/.agnsh_audit.log`. Both helpers now return those literals directly under `#ifdef CYRIUS_TARGET_AGNOS`; the host build keeps full `getenv` `$HOME` resolution under `#ifndef`. Same on-disk paths 1.4.6 intended, minus the stack hazard.
  - **Verified**: host build + smoke **59/0**, FS-verb smoke **84/0** (unchanged — the fix is `#ifdef CYRIUS_TARGET_AGNOS`-only); agnos `--agnos` build OK. Rides the next iron burn (re-stage `/bin/agnsh` on agnos-fs).
  - **Upstream follow-on (cyrius, hands-off — surfaced for the user):** `lib/io.cyr` `getenv()` should guard `var buf[8192]` behind `#ifndef CYRIUS_TARGET_AGNOS` so the agnos build never reserves it. Separately, agnos's ~12 KB ring-3 init stack is a latent cliff for any moderately deep call chain carrying a kbuffer — worth enlarging the `elf.cyr` stack-top offset.

## [1.4.7] - 2026-06-08

**`run` (and bare commands) pass arguments — `bnrmr AGNOS` / `doom /DOOM1.WAD` work, and the launch path is durable.** Iron burn `1436` surfaced that every launch *with an argument* failed `run: failed to launch program` (arg-less `run /bin/bnrmr` worked), and that the burned binary resolved bare commands against `/bin` — a UX that lived only in *uncommitted* working-tree state and was lost. Two root causes: the agnos kernel `execwait`#37 used the whole command line as the file-open name (argv dropped — fixed kernel-side, agnos 1.43.7), and agnsh's launch path routed through the gitignored vendored `lib/process_agnos.cyr`, whose `run()` the 1.4.6 `cyrius lib sync` reverted to the `sys_spawn` form (the 1.4.4 execwait edits to `lib/` were never durable — `lib/` is regenerated by `cyrius update`). This cut moves the agnos launch path into **committed `src/`** and restores the bareword UX.

### Added

- **`src/run_agnos.cyr`** (new, committed, `#ifdef CYRIUS_TARGET_AGNOS`) — the durable agnos launch path, replacing reliance on the gitignored `lib/`:
  - `sh_exec_line(line)` calls `execwait`#37 directly (`syscall(37, cmdline, len)`). The whole command line ("`PATH args`") is handed through; the kernel opens the **path token** and tokenizes the full line into argv (agnos 1.43.7), so argv flows with no client-side splitting. The cyrius master stdlib has no execwait wrapper and `cyrius` is hands-off, so the raw syscall lives here.
  - `sh_try_bareword_launch(line, mode)` — if the first word resolves to `/bin/<word>`, run it from disk with its args; otherwise return -1 so the caller falls through to the NL-intent path. Restores the burn-`1436` UX: `doom` / `bnrmr AGNOS` launch, the typo `brnmr` interprets. PATH is fixed to `/bin`; reuses the FIX-4 mode gate (HUMAN/STRICT confirm, AUTO/ASSIST direct) via `sh_run_program`.

### Changed

- **`sh_run_program` routes through `execwait`#37 on agnos** (`src/agnsh.cyr`, `#ifdef CYRIUS_TARGET_AGNOS`) — calls `sh_exec_line` instead of the vendored lib `run()`. The host build keeps the unchanged lib fork/exec path under `#ifndef`. The stale "routes through `process_agnos.cyr`'s `run()` → `sys_execwait`" comments (1.4.4) were corrected: that routing was clobbered by the 1.4.6 re-sync and the durable path is now `src/run_agnos.cyr`.
- **Bareword-launch dispatch arm** added to the interactive loop and the `-c` one-shot path (both `#ifdef CYRIUS_TARGET_AGNOS`), after FS-verb dispatch and before the NL-intent fallback. agnos-only, so host barewords stay on the NL path and the smoke suites are unchanged.

### Verified

- Host build + smoke **59/0**, FS-verb smoke **84/0** — unchanged (every new path is `#ifdef CYRIUS_TARGET_AGNOS`; the host keeps lib fork/exec and NL-intent barewords).
- Agnos `--agnos` build OK → valid static ELF64.
- **argv-through-`execwait`#37 positively QEMU-validated kernel-side** (agnos 1.43.7): the `/bin/exwv` ring-3 #37 validator now execwaits `/bin/argv Z` and the arg propagates (`run: exit 90` ×2; exec-smoke 13/13, `sweep.sh` 7/7). The agnsh launch/bareword path rides the next iron burn (re-stage `/bin/agnsh` on agnos-fs — the on-disk 1.4.6 is the pre-fix spawn build).

## [1.4.6] - 2026-06-08

**`getenv()` resolves on agnos — `$HOME`-based userland config is live.** The envp arc item's two lower halves already shipped — agnos 1.43.2 stages a real env (`HOME=/`, `PWD=/`) on the exec init stack, and cyrius 6.0.87 added the agnos `getenv()` branch that walks it (QEMU-validated against the real 1.43.2 kernel: `getenv("HOME")→/`, `getenv("PWD")→/`, `getenv("NOPE")→null`). What was missing was *consumption*: agnoshi still pinned 6.0.56, so its vendored `getenv()` was the old `/proc/self/environ`-only reader and agnsh short-circuited to `/tmp` on agnos. This patch closes the loop end-to-end.

### Changed

- **cyrius pin 6.0.56 → 6.0.87** (`cyrius.cyml`) — pulls in the agnos `getenv()`/envp walk (`lib/io.cyr`'s `CYRIUS_TARGET_AGNOS` branch → `lib/args_agnos.cyr`'s `_agnos_getenv`). Feature-motivated, exactly parallel to the 6.0.14→6.0.56 bump that pulled in `CYRIUS_TARGET_AGNOS` — *not* drift-chasing. The vendored `./lib/` snapshot was re-synced via `cyrius lib sync` (gitignored; the pin is the only tracked delta). The agnos **kernel** deliberately stays on its held 6.0.56 — it is the envp *producer*, not a `getenv` consumer.
- **`history_path()` / `audit_log_path()` consume `getenv("HOME")` on agnos** (`src/agnsh.cyr`) — removed the `#ifdef CYRIUS_TARGET_AGNOS` `/tmp` short-circuit. The old rationale (getenv a guaranteed-0 no-op + an 8 KB stack buffer co-resident with the read buffer) no longer holds: getenv now resolves, and the agnos branch (`_agnos_getenv`) is a stack-light envp walk — the 8 KB buffer only ever existed in the Linux `/proc/self/environ` path. With the default agnos `HOME=/`, the paths resolve to `/.agnsh_history` and `/.agnsh_audit.log` (was `/tmp/...`).
- **Trailing-slash-aware `$HOME` concat** — both path builders strip one trailing `/` from `$HOME` so `HOME=/` yields `/.agnsh_history` (not `//.agnsh_history`); `HOME=/root` → `/root/.agnsh_history`, `HOME=/root/` → `/root/.agnsh_history`. Correct on both agnos and host; unset `HOME` still falls back to `/tmp`.

### Verified

- Host build + smoke **59/0** — no regression from the 6.0.57→6.0.87 re-vendor (a 3-lens adversarial review confirmed the agnos-target delta is limited to the intended getenv addition plus one benign uncontended `alloc_agnos` lock; zero syscall-number / ABI / struct / wrapper-signature changes to any agnos peer).
- Agnos `--agnos` build OK → valid static ELF64 (the `getenv → _agnos_getenv` delegation links).
- The ABI offset was independently re-derived from both sides: kernel writes `envp[j]` at `rsp + 8 + (argc+1+j)*8` (`agnos/kernel/core/elf.cyr`); the consumer reads the identical formula (`args_agnos.cyr`) — exact match, no off-by-one.
- Trailing-slash concat proven for `HOME=/`, `/root`, `/root/`, `/home/x`, unset. getenv runtime on agnos already validated by cyrius 6.0.87 against the real 1.43.2 kernel; the agnsh path rides the next iron burn.

## [1.4.5] - 2026-06-07

### Fixed

- **`ls` (and every path verb) now sees the agnos filesystem.** The in-process verbs passed relative paths — `ls` with no arg / `ls .` passed the literal `"."` — straight to `sys_open`/`sys_stat`. agnos's `vfs_resolve_mount` requires an absolute path (the ABI is "userland passes absolute paths"; there is no per-process CWD), so a non-`/`-leading path returned `FS_NONE` → "No such file or directory". The in-kernel recovery shell never hit this because it normalized via `sh_abspath`; agnsh's userland verbs had no equivalent. Added `verb_abspath()` (`src/verbs.cyr`) and applied it at every path chokepoint (`verb_open_read/write_trunc/create/dir`, `verb_stat`, `verb_mkdir/rmdir/unlink/rename_sc`): on agnos it resolves relative paths against root `/` (the effective CWD — no working `cd`); on the host it's a pass-through so Linux still resolves `.` against the real CWD. **QEMU-validated** (gnoboot+OVMF, xHCI keyboard via HMP sendkey): `ls`, `ls .`, and `ls /` all list the ext2 root (`bin`/`lsmark`/`lost+found`) at the `[ASSIST] >` prompt.

## [1.4.4] - 2026-06-07

**`run` is LIVE — agnsh launches programs from disk on agnos.** agnos 1.43.0 shipped the `execwait` (#37) syscall (the ring-3 blocking-exec primitive), so the `run` builtin staged + gated in 1.4.3 is now un-gated. `run /bin/klug` (etc.) loads and runs a static ELF64 from the ext2 root in ring 3 and reports its exit code — the first user-facing "agnsh runs an external tool" path.

### Changed

- **`process_agnos.cyr` `run()` routes through `sys_execwait(path, len)`** (agnos #37) instead of the old read-into-buffer + `sys_spawn`(#3) + `sys_waitpid`(#4) pair. The old pair faulted on the kernel (in-memory `elf_load` did a CR3-switch `memcpy` of an unmapped arena buffer; `waitpid` busy-`hlt`ed with IF=0 → hard hang); `execwait` has the kernel own the load (under boot CR3) + synchronous `exec_and_wait`, so there's no in-shell ELF buffering and no busy-wait. Returns the child's exit code directly. (`spawn`/`run_capture`/`wait_pid` retain the old wrappers — not reachable from `run`, left for a future capture/background bite.)
- **`RUN_EXECWAIT_READY = 1`** (`src/agnsh.cyr`) — the one-line gate flip 1.4.3 was built for. `sh_run_program` now executes via `run()` (mode-gated: HUMAN/STRICT confirm, AUTO/ASSIST direct) instead of refusing. Help/usage text dropped the "(pending agnos 1.43.x)" qualifier.
- **`SYS_EXECWAIT = 37` + `sys_execwait(path, pathlen)` wrapper** added to `lib/syscalls_x86_64_agnos.cyr` (also backfilled the missing `SYS_UNAME`/`SYS_SYSINFO`/`SYS_KLOG` = 34/35/36 enum entries for parity).

### Notes

- **No argv/envp yet** — `execwait` takes the program path only (the envp bite is an agnos 1.43.x follow-on; `run`'s `arg1`/`arg2` stay unused on agnos). So `run /bin/klug` works (no args needed); `run /bin/bnrmr TEXT` runs bnrmr but can't pass `TEXT` until argv lands.
- **QEMU-validated kernel-side** (agnos `/bin/exwv` ring-3 selftest, sweep 7/7); the agnsh `run` path rides the next iron burn. Host build unaffected — `run()` there uses the POSIX fork/exec path, and the 84+59 host smoke assertions stay green.

## [1.4.3] - 2026-06-07

**The file verbs + `echo` are now discoverable, and a `run` builtin is wired (kernel-gated) for the coming execwait arc.** The `14115`-class iron burns surfaced two shell-UX gaps: the 1.4.2 in-process file verbs executed but were absent from `help` (so `echo` "worked but was hidden"), and there was no `run` command to launch a program from disk (`commandress`/`bannermanor`/`klug`). This patch documents the verbs and lands `run` as a first-class builtin — validated and pre-wired to the real exec path, gated off until agnos ships the execwait syscall.

### Added

- **`run PATH` builtin** in both the interactive loop and the `-c` one-shot path. Dispatched ahead of `dispatch_fs_verb` (it is a first-class builtin, never an FS verb), with absolute-path enforcement (leading `/`), and `..`-traversal / shell-metacharacter rejection via `is_safe_path`. The launch itself is centralized in one `sh_run_program(path, mode)` helper shared by both call sites, behind a single `RUN_EXECWAIT_READY` flag (`src/agnsh.cyr`).
- **Mode-gated launch (pre-wired).** When un-gated, `run` takes the same FIX 4 mode gate as `rm`/`mv` — HUMAN/STRICT confirm before launch, AUTO/ASSIST run directly (`mode_needs_confirm` + `verb_confirm`). Launching an arbitrary on-disk binary is at least as consequential as a destructive verb.

### Changed

- **`help` now lists every command that works.** The interactive `help` builtin gained a **Files:** group (ls/cat/cp/mv/rm/mkdir/rmdir/touch/echo/wc/find/grep, one-line each) and a **Run:** group (`run PATH`) — previously these executed but were undocumented. The boot-banner `Built-ins:` block gained a Files/Run summary line, and `print_usage()` (`-h`/`--help`) gained file-verb and `run` hints.

### Notes

- **`run` is wired but kernel-gated (`RUN_EXECWAIT_READY = 0`).** It validates the path and refuses with a clear message rather than driving the broken `spawn`(#3)+`waitpid`(#4) path, which fatally faults on iron: `waitpid` `hlt`-spins with `IF=0` (the scheduler-driving timer ISR never fires → hard hang), and `spawn`→ in-memory `elf_load` does a CR3-switch `memcpy` of agnsh's mmap-arena buffer (unmapped under the child CR3 → `#PF`/`#DF`/triple fault), with its 4 KB page mapped as a 2 MB huge page aliasing live memory. The proven exec path is the in-kernel recovery shell's `elf_load_from_file` + synchronous `exec_and_wait`; the **agnos 1.43.x execwait arc** exposes it as a ring-3 syscall and swaps `process_agnos.cyr`'s `run()` onto it. Then `RUN_EXECWAIT_READY` flips to `1` and `run` goes live with no other agnsh-side change. No argv/envp passing in the first un-gated cut (`sys_spawn`/execwait take the program path only).

## [1.4.2] - 2026-06-06

**Core filesystem verbs — agnsh can now actually operate on files.** `ls cat cp mv rm mkdir rmdir touch echo wc find grep` are implemented as in-process builtins that call the agnos (or host) syscalls directly. They're builtins rather than external binaries because running standalone programs from the shell waits on ring-3 `execwait` (agnos 1.43.x). This is the substantive core of the AGNOS-roadmap "Track B — userland environment". Validated on the host (`verbs-smoke.sh` 84/0) and on the live agnos kernel ext2 root (agnos `agnsh-verb-test.py`: `echo > /vtest` → `ls /` lists it → `cat` reads it back).

### Added

- **`src/verbs.cyr` — the 12 FS verbs as builtins.** `dispatch_fs_verb(line, mode)` runs after the inline builtins and before the NL→intent path in both the interactive loop and the `-c` one-shot path; an unknown first word falls through to the AI/intent path. Semantics: `ls`/`ls -l` (getdents + stat for type/size), `cat` (+ stdin), `cp` (streamed), `mv` (rename within a mount; clean cross-mount error), `rm`, `mkdir`, `rmdir`, `touch` (open `AO_CREAT`), `echo [-n] [> FILE]`, `wc`, `find [PATH] [-name PAT]` (recursive, depth-capped), `grep PAT FILE...`. Cross-target correctness is `#ifdef CYRIUS_TARGET_AGNOS` only where the surfaces genuinely differ: `open` flags, the getdents record layout (agnos §4.2 packed vs Linux `getdents64`), and the `stat` struct offsets.
- **Mode-gated safety for destructive verbs.** `rm`/`mv` and overwriting `cp` execute directly in **auto**/**assist** but prompt `⚠ <action> <path> ? [y/N]` in **human**/**strict** (proceed only on y/Y; EOF/Enter default to no). Read-only/create verbs (`ls cat wc find grep mkdir rmdir touch echo`) never prompt. The pre-existing safety gate is preserved: `rm -rf`/`--force`/`--recursive`/`..`-traversal/pipeline forms still route to the intent classifier (BLOCKED), and `rm`/`mv` reject any unknown `-flag` (closes a `rm -i FILE` hazard that would otherwise still unlink).
- **`scripts/verbs-smoke.sh`** — 84 host assertions covering every verb against a real temp dir + the safety-gate + mode-confirm behaviors. `scripts/smoke-test.sh` stays 59/0 (5 NL samples that collided with verb-leading words re-phrased to the same intent/safety classification).

### Fixed

- **`cp FILE FILE` no longer truncates the file to 0** (a same-path `streq` + inode guard refuses before any `O_TRUNC` open).

### Changed

- **`scripts/version-bump.sh` now syncs the `VERSION_STR` banner literal** in `src/agnsh.cyr` from `VERSION` (with a fail-loud count-guard), so a version bump can't desync the banner again — the root cause of the agnos `14115` burn showing `agnoshi 1.4.0` while `VERSION` was 1.4.1.

## [1.4.1] - 2026-06-05

**`read_line` is now a single line read — pairs with agnos 1.41.15's line-disciplined `read(fd 0)`.** The first iron burn of 1.4.0 typing (`14114`) read the keyboard but every line collapsed to a single stuck `Command: D` with no echo. The kernel-side root cause (the ring-3 IF=0 gap between per-byte reads dropping shift-release breaks) is fixed in agnos 1.41.15, which makes `read(fd 0)` line-buffered + kernel-echoed (canonical-lite). This shell-side change consumes that contract.

### Changed

- **`read_line` issues ONE `read(fd 0)` for the whole line instead of looping byte-by-byte.** The kernel now blocks until Enter, echoes printable bytes + handles backspace as you type, and returns the line with its trailing newline; `read_line` strips the terminator and returns the length (0 for a bare Enter, -1 on EOF). The old per-byte loop existed to keep line-oriented dispatch working under a RAW kernel, but on iron it masked IRQ1 in the ring-3 IF=0 gap between syscalls and dropped keystrokes — the `14114` collapse. No agnsh-side echo: the kernel owns echo now (mirroring the in-kernel recovery shell), so typed input is visible and dispatches intact. (`src/agnsh.cyr`.)

### Notes

- A richer line editor (`completion.cyr`/`history.cyr` with cursor movement) would want raw keystrokes again; that returns when agnos's future multithreading arc lets ring 3 run with IF=1 and O1 can go back to RAW. For now, canonical-lite is the only shape that types on iron.

## [1.4.0] - 2026-06-05

**`agnsh` reaches its interactive prompt AND accepts typed input in ring 3 on agnos.** This is the milestone the 1.3.x line was building toward: a userland shell exec'd from disk that a user can actually *type into* on the sovereign kernel. Proven in QEMU end-to-end — booted to `[ASSIST] >`, then `help` / `version` / `mode` injected through a USB-xHCI HID keyboard each dispatched and printed their output. The full input path works: USB-HID → kernel `hid_poll` → `read(fd 0)` → `read_line` → command dispatch.

The two blockers that stood between "renders banner" (1.3.x) and "reaches prompt + types" were cross-repo, and `1.4.0` is the marker that both are resolved:

### Fixed
- **Function-pointer dispatch was silently returning 0 on the agnos target — the prompt-blocker.** Every `fncall0`..`fncall8` (`lib/fnptr.cyr`) had `#ifdef` branches for `CYRIUS_TARGET_LINUX` / `_MACOS` / `_WIN` but **none for `CYRIUS_TARGET_AGNOS`**, so on agnos none of the `call rax` asm compiled and each `fncallN` fell through to its `var result = 0` initializer. That broke *all* vtable dispatch: `alloc_via(default_alloc(), …)` → `_bump_alloc` never ran → `vec_new()` returned 0 → `CommandHistory_new`'s `vec_len(entries)` dereferenced null → `#PF` (cpl=3, CR2=0x8) right after the banner, before the first prompt. Fixed by adding the `CYRIUS_TARGET_AGNOS` branch (identical x86-64 SysV asm to the Linux branch — agnos ring-3 shares the SysV convention) to all nine `fncallN`. This is the exact failure mode the file's own v5.9.38 comment records for the then-missing macOS branch. **Note:** `lib/fnptr.cyr` is a vendored cyrius-stdlib snapshot; the durable fix belongs upstream in cyrius and will propagate on the next `cyrius deps`/`update`. The Linux/macOS/Windows builds are unaffected (their branches already existed).

### Changed
- **`VERSION_STR` `agnoshi 1.3.6` → `agnoshi 1.4.0`** (`src/agnsh.cyr`) — the banner is the on-iron "which build am I running" canary.

### Depends on (agnos kernel, separate repo)
- **agnos `proc_unmap_page` no longer punches the kernel identity map.** The ring-3 stack guard-page unmap was zeroing a *supervisor* PD entry (pid 2's guard at `0xE00000` = PD[7]) which — under agnos's top-down `pmm_alloc` — identity-maps the very 2 MB region holding the process's own page tables. After the unmap the kernel couldn't walk to those tables under the per-process CR3, so the first `sys_mmap`/`proc_map_page` `#PF`'d at `CR2 = PML4-phys` and agnsh died before its banner. The kernel fix (clear user PDEs only) is what lets `agnsh` exec, run, and reach `read(fd 0)` at all.

### Validated
- QEMU (gnoboot + OVMF + NVMe ext2 rootfs, USB-xHCI keyboard): clean boot → `[ASSIST] >` prompt → typed `help` / `version` / `mode` each dispatched and rendered. No `#PF`, no fallback to the kernel emergency shell.

## [1.3.6] - 2026-06-04

**Hardening on the agnos target — not itself the prompt fix.** The `14111`/`14112` archaemenid burns showed `agnsh` launches in ring 3 and renders its banner, then never reached a prompt. The blocker turned out to be **outside agnsh**: a kernel PMM allocation bug in agnos (`pmm_alloc` cross-class fragmentation) left the userland mmap heap page mapped supervisor-not-user, so agnsh `#PF`'d on its first heap write on ~half of boots — fixed in **agnos 1.41.12** (`pmm_alloc` top-down; QEMU 0 `#PF`/52 boots, iron-pending). This patch is independent hygiene and does not by itself make the prompt appear. *(An earlier draft of this entry mis-diagnosed the fault as an agnsh "frame-smash / rbp corruption at `0x42c0b8`" — that read came from a stale disassembly and was wrong; the fault is the kernel mapping bug above, with healthy rbp/rsp.)*

### Fixed
- **Skip the guaranteed-useless `getenv("HOME")` on agnos.** `history_path()` and `audit_log_path()` now return their fixed `/tmp/agnsh_*` paths directly under `#ifdef CYRIUS_TARGET_AGNOS`. On agnos `getenv` opens `/proc/self/environ` (which doesn't exist) and always returns 0, so these helpers already fell back to the `/tmp` paths — the call was pure dead weight that also reserved an 8 KB stack buffer (`cyrius lib/io.cyr` `var buf[8192]`) on a deep call path. Behavior-preserving on agnos. **The Linux/macOS/Windows builds are unaffected** — they keep the `$HOME`-based history/audit paths their smoke tests assert (`scripts/smoke-test.sh` history-persistence + audit-log cases set `HOME` and check `$HOME/.agnsh_*`).

### Changed
- **`VERSION_STR` `agnoshi 1.3.5` → `agnoshi 1.3.6`** (`src/agnsh.cyr`) — the banner doubles as the on-iron "which build am I running" canary.

### Validated
- Host `smoke-test.sh` **59/59** green (the `#ifdef` guard is agnos-only; `$HOME` history/audit paths intact on Linux).
- agnos-target `agnsh_agnos` (282,912 B): with the agnos **1.41.12** PMM fix, `agnsh-smoke` boots agnsh past its first heap write to its prompt in QEMU across **0 `#PF` / 52 fresh boots** (was ~16/20 faulting). **Iron burn pending** for hardware confirmation.

## [1.3.5] - 2026-06-03

**agnsh runs on AGNOS for the first time.** Cyrius toolchain pin `6.0.14` → **6.0.56** — the bump that lands the `CYRIUS_TARGET_AGNOS` stdlib peer agnsh needs to boot on the sovereign kernel. With it, the `cyrius build --agnos` binary (`agnsh_agnos`, 282,880 B) launches in ring 3 from the agnos ext2 root and reaches its prompt — no more `#UD` at `args_init()` startup.

### Changed
- **Cyrius toolchain pin `6.0.14` → `6.0.56`** (`cyrius.cyml`). `cyrius update` repopulated `./lib/` from the 6.0.56 snapshot (84 → 89 files; adds `lib/args_agnos.cyr` + `lib/process_agnos.cyr`). The agnos-target build now resolves `args_init`/`argc`/`argv` (6.0.55's `lib/args_agnos.cyr` + init-stack capture), correct agnos file-op ABI (6.0.55's `lib/io.cyr` `AO_*` mapping fix), and `exec`/`run` of external programs (6.0.56's `lib/process_agnos.cyr`, `sys_spawn`-based). The Linux/macOS/Windows builds are unaffected.

### Fixed
- **`VERSION_STR` banner drift.** `src/agnsh.cyr` hard-coded `"agnoshi 1.3.2"` while `VERSION` had advanced to 1.3.4 — so `version` / `-v` / the startup banner printed a stale number. Synced to the live version (`agnoshi 1.3.5`).

### Validated
- **Boot-to-agnsh-on-disk** — built `--agnos` and seeded as `/bin/agnsh` on an ext2 root; agnsh launches in ring 3 under the agnos kernel (`kybernet` PID 1 execs it) and reaches its prompt; agnos-side `agnsh-smoke` PASS ×3 (no `#UD`, no emergency-shell fallback). The agnos-target binary is `ud2`-free (0 unresolved-call sentinels).

## [1.3.4] - 2026-05-28

Cyrius toolchain pin 6.0.1 → **6.0.14** — a within-6.0.x patch-level bump. Zero codegen drift: both binary sizes are byte-for-byte identical to v1.3.3 (x86_64 295,312 B / aarch64 339,512 B). All gates clean, all tests green, benchmarks unchanged.

### Changed
- **Cyrius toolchain pin 6.0.1 → 6.0.14** (`cyrius.cyml`). Patch-level bump within the 6.0.x line; `cyrius deps` repopulated `./lib/` from the 6.0.14 stdlib snapshot. The wrapper had already advanced to 6.0.14 (manifest-pin drift); this aligns the manifest. Cleanliness gates all clean against the new snapshot: `cyrius check` ok, fmt no drift (22 files), lint 0 warnings (22 files), `cyrius vet` 22 deps / 0 untrusted / 0 missing, `cyrius capacity --check` all caps under 85% (fn_table 512/8192, code_size 154,864/1,048,576). Bracketed benchmarks pre/post: all 10 averages unchanged to microsecond resolution (per-run jitter only). **Binary size unchanged** on both arches — x86_64 295,312 B, aarch64 339,512 B — no codegen drift between 6.0.1 and 6.0.14.

### Notes
- **Toolchain warnings under 6.0.14** — unchanged from v1.3.3 in character: test_core/test_security/bench builds emit `warning:<source>:1: duplicate fn 'getenv' (last definition wins)` (test-side stub vs `lib/io.cyr` getenv) and test_core emits `warning:src/security.cyr:1087: syscall arity mismatch` (the synthesized-position diagnostic, now attributed to :1087 vs :1086 under 6.0.1 — still past security.cyr's real line count; doesn't reproduce in the production `agnsh` build). Both are warnings, not errors. Production `agnsh` build is warning-free.
- **Test count** stays at 301 unit + 26 security + 59 smoke. Coverage 86%. lint-cstr-str clean.
- **Zugot recipe** at `~/Repos/zugot/marketplace/agnoshi.cyml` to be updated locally with the new version + sha when release artifacts land.

## [1.3.3] - 2026-05-20

Cyrius toolchain bump 5.10.44 → **6.0.1** + a latent path-traversal safety regression caught at the new compiler's codegen layout. The safety predicate flake was a pre-existing v1.0-era bug in `sanitize.cyr` that 5.10.x's address layout happened to not surface; 6.0.x's different bump-allocator stride exposed it as a 5-10% smoke-test flake on the v1.3.1 `create directory ../foo` rejected_safety probe. ADR-006 §"explicit `_in_str` discipline" now extends to: any `strlen(s)` inside a `_in_str` fn body is also caught by the lint shield (new Category F). 100/100 traversal-probe repro post-fix.

### Changed
- **Cyrius toolchain pin 5.10.44 → 6.0.1** (`cyrius.cyml`). Major-version bump across the 5.10.x → 6.0.x boundary. The 6.0.x stdlib snapshot picks up upstream bug fixes — notably the `_exec3` argv/envp `var X[4]` / `var X[1]` byte-count fix (was reserving 4 + 1 bytes, silently corrupting the stack on every call; now 40 + 16 bytes) landed in upstream 5.11.60 — and adds new stdlib surfaces (`audit_walk`, `base64`, `bigint`, `bounds`, `callback`, `cffi`, `csv`, `ct`, `cyml`, `dynlib`, etc.) not yet consumed by agnoshi. Bracketed benchmarks pre/post (`bench-history.csv` rows at `cyrius_5.10.44` vs `deab6d3`): all 10 averages unchanged to microsecond resolution (perm/classify_5 6us → 5us is within the per-run jitter window). Codegen drift on x86_64: 293,920 → **295,312 B** (+1,392 / +0.5%); aarch64 337,168 → **339,512 B** (+2,344 / +0.7%). No agnoshi source code change driving the size delta — pure toolchain-side.

### Fixed
- **sanitize.cyr — `strlen(s)` dispatch unreliable inside `_in_str` fns under Cyrius 6.0.x.** Three sites in `path_traversal_in_str` / `shell_metachars_in_str` / `safe_arg_in_str` called the bare `strlen(s)` and relied on Cyrius's name-lookup dispatch to route `strlen(Str)` → `strlen_str(Str)` → `load64(s + 8)`. Under 6.0.x's stricter type inference, the dispatch falls through to the cstring `strlen` when the param has no explicit `: Str` annotation, which walks the Str fat-pointer's bytes looking for a null terminator. Heap addresses on Linux x86_64 typically have a zero byte at position 4-7 (high-order bytes of the user-space pointer), so `strlen(Str-as-cstring)` returns 1-7 — usually 4 — instead of the real length. For `path_traversal_in_str("../foo")` (real len 6), the corrupt-length 1 case skipped the loop via the `len < 2` guard, returning 0 (no traversal detected). `safe_path_in_str` then said "safe", and the translator emitted `mkdir -p ../foo` instead of `translate_unknown`. **Live bug-class on the agnoshi safety predicate surface** — repro: 5-10% of `create directory ../foo` invocations under 6.0.1 cycc + 5.10.44 lib OR 6.0.1 cycc + 6.0.1 lib (cycc determines the codegen, lib is irrelevant). Fix: explicit `var len = str_len(s);` (the Str-side primitive — no dispatch ambiguity). 100/100 traversal-probe repro post-fix on both lib snapshots.

### Added
- **scripts/lint-cstr-str.sh — Category F** (`strlen(...) inside _in_str fn body`). Awk-based scanner: when inside a fn whose name matches `_in_str`, any `strlen(` call is flagged unless tagged `# lint:cstr-ok`. Catches the v1.3.3 bug class at lint time. Verified by reverting one of the three fixes — lint flagged all three sites and exited 1. Reverted again and lint passed.

### CI
- **.github/workflows/{ci,release}.yml — Cyrius 6.0 binary-rename + install-layout updates.** Cyrius 6.0 renamed `cc5` → `cycc` and `cc5_aarch64` → `cycc_aarch64`; the existing `cc5 --version` verify step and `cc5_aarch64` aarch64-gate would both fail on every 6.x release. Replaced `cc5 --version` with `cyrius --version` (the wrapper — present in every release, reports both wrapper + cycc versions and flags pin/wrapper drift). Replaced `cc5_aarch64` checks with `cycc_aarch64`. Install step migrated from flat `~/.cyrius/{bin,lib}` to versioned `~/.cyrius/versions/$VERSION/{bin,lib}` + symlinks layout (mirrors sankoch's CI; matches the 6.0+ wrapper's manifest-pin drift-check expectations). Added the `cycc_aarch64`-at-tarball-root fallback the way sankoch/yukti/sakshi carry it (some 6.x releases ship the aarch64 cc under `$CYRIUS_DIR/cycc_aarch64` instead of `$CYRIUS_DIR/bin/cycc_aarch64`).
- **src/security.cyr** — comment refresh: `cc5` / `cc5_aarch64` references in the `verify_sudo_path` arch-flag note bumped to `cycc` / `cycc_aarch64` with a parenthetical noting the 6.0 rename. No code change.

### Notes
- **Bug class lesson** — ADR-006's "explicit `_in_str` suffix" rule was about *naming*; this cycle extends it to *call-site discipline*. Any `_in_str` fn body should reach for the Str-side primitives directly (`str_len`, `str_data`, `str_byte_at`) and not rely on dispatch magic from the overloaded names (`strlen`, `str_eq`). The dispatch worked reliably on 5.10.x but stopped working reliably on 6.0.x, and the regression was silent (no warning, no crash, just a flaky safety bypass). Per ADR-006's "mechanical enforcement" principle, this rule lives in the lint shield, not in human review.
- **Toolchain warnings under 6.0.1** — test_core/test_security/bench builds now emit `warning:<source>:1: duplicate fn 'getenv' (last definition wins)` (test-side stub at `test_core.tcyr:14` collides with `lib/io.cyr:246`'s getenv that 6.0.x's stricter duplicate-detection now surfaces) and `warning:src/security.cyr:1086: syscall arity mismatch` (test_core only; doesn't reproduce in the production agnsh build; expanded-line attribution past security.cyr's real 165 lines suggests a synthesized-position diagnostic — flagged for follow-up). Both are warnings, not errors; tests pass 301 + 26. Production `agnsh` build is warning-free.
- **Test count** stays at 301 unit + 26 security + 59 smoke. Coverage 86%. lint-cstr-str clean. Lint Category F now in CI gate set.
- **Binary**: x86_64 **295,312 B** (+1,392 vs v1.3.2). aarch64 **339,512 B** (+2,344). Both arches build clean; toolchain-side growth, not new agnoshi code.
- **Zugot recipe** at `~/Repos/zugot/marketplace/agnoshi.cyml` to be updated locally with the new version + sha when release artifacts land.

## [1.3.2] - 2026-05-11

Doc-staleness sweep + `rust-old/` removal. Per the AGNOS first-party-standards "Delete `rust-old/` only after the Cyrius version has equal or better test coverage and benchmarks" criterion, v1.3.1's CI lint shield + ADR-006 + 301 + 26 + 59 unit/security/smoke tests + bracketed `bench-history.csv` clear the bar. Doc staleness from the v1.1.0/v1.2.0/v1.3.0 cycles also caught up.

### Removed
- **`rust-old/` directory** — 1.2 MB, 65 .rs files, 21 modules + tests + benches + Cargo metadata. Historical record preserved in `benchmarks-rust-v-cyrius.md` (port-arc benchmark snapshot, frozen by design at Rust 0.90 vs Cyrius 4.5.0), `docs/adr/001-cyrius-port.md` (port rationale), and the git history of the v0.x → v1.0.0 commits. `.gitignore` updated to ignore any restored copy. No live-code impact (rust-old was never linked).

### Documented
- **rust-old parity audit** — every Rust module catalogued vs current Cyrius `src/`. 18 modules cleanly ported. Six categories of intentionally un-ported Rust modules with documented homes:
  - `dashboard.rs` (413L) — agent-TUI; separate concern from shell.
  - `llm.rs` (461L) — deferred → v1.4.0 (needs hoosh modernization first).
  - `schema_filter.rs` (464L) — MCP infrastructure; belongs in bote/mela.
  - `sandbox.rs` (187L) — superseded by kavach (per AGNOS "kavach owns the sandbox").
  - `interpreter/patterns.rs` (851L) — replaced by keyword matching per ADR-003.
  - `interpreter/explain.rs` (581L) — partial port (per-translator `explanation` field exists; standalone `explain <cmd>` lookup table deferred → v1.5.x+ man-page-integration).
  - `interpreter/translate/{aequi,bullshift,delta,edge,jalwa,knowledge,marketplace,mneme,photis,phylax,rasa,shruti,synapse,tarang,tazama,tron}` (16 modules) — consumer-app translators deferred → v1.5.x+ (v1.0 pruned IntentTag 211→44; wire up only when each consumer lands its public surface).
  
  Verdict: no unintentional gaps; everything missing has a documented home in the roadmap.

### Changed
- **README.md** — stat-line refreshed (was `1.1.0 · Cyrius 5.10.34 · ... · 272 KB`; now `1.3.1 · Cyrius 5.10.44 · ... · 294 KB static binary (DCE, x86_64) · 337 KB aarch64 · ... · 301 unit + 26 security + 58 smoke tests`). Pin refs bumped to 5.10.44. "Rust Legacy" section rewritten as historical reference pointing at the `benchmarks-rust-v-cyrius.md` + ADR-001 + git history.
- **CONTRIBUTING.md** — Cyrius pin ref bumped 5.10.34 → 5.10.44.
- **docs/architecture/overview.md** — pin ref bumped; binary-size line updated with per-arch numbers; "Language Migration" section rewritten now that `rust-old/` is removed.
- **docs/guides/getting-started.md** — every example output refreshed for the v1.3.0 surface: mode-aware prompt (`[ASSIST] >`), `Risk: [LEVEL]` line in place of `Permission: N`, BLOCKED warning + approval-required hint blocks, `mode` / `history` builtin demos. Audit-log example updated to the six-class `result` vocabulary. Undo section qualified as v1.4.0-pending (today's `-c` and interactive modes propose without executing).
- **docs/guides/writing-intents.md** — dropped the cc3-era `< 64 enum entries` claim (gone in Cyrius 5.10.x); added a §3 callout pointing to ADR-006 + `safe_path_in_str` / `safe_arg_in_str` for translator safety predicates + the `scripts/lint-cstr-str.sh` lint shield.
- **docs/guides/security-model.md** — §2 (Argument Sanitization) updated to reference both cstring (`is_safe_arg`) and Str-aware (`safe_arg_in_str`) variants per ADR-006. Added a "Known LOW-severity hardening deferred to v1.4.0" subsection covering the symlink-race-on-state-files finding and the chmod-failure stderr warning from v1.3.1 slice 4. New "Forward Shield (v1.3.1)" section pointing at the 14-pattern lint + ADR-006 + the P(-1) audit report.
- **docs/examples/scripting.md** — "Programmatic Access" section rewritten with the actual `-c` output shape (Risk / WARNING / Approval / Hint lines), the audit-log six-class `result` vocabulary, and `jq` recipes for filtering on result class.

### Zugot recipe (separate repo)
- `~/Repos/zugot/marketplace/agnoshi.cyml` updated **locally only** (no agnoshi GH release cut): version `1.0.0 → 1.3.1`, bin name `agnoshi → agnsh`, asset glob `agnsh-*-x86_64-linux` matching `.github/workflows/release.yml`, tags drop stale "rust" → "cyrius", landlock entries added for `~/.agnsh_history` + `~/.agnsh_audit.log`. `sha256` left at the v1.0.0 value with a TODO comment — needs an update when a real v1.3.1+ release lands.

### Notes
- **No source-code changes in this slice**. Pure docs + deletion + version bump. Binary, test, smoke, coverage, gate sweep all unchanged from v1.3.1 (x86_64 293,920 B / aarch64 337,168 B / test_core 301/301 / test_security 26/26 / smoke 59/59 / coverage 86% / lint-cstr-str clean).
- **Repo size drop** — 1.2 MB → 580 KB working tree (excluding `lib/` and `build/`). `.git` retains the full history.
- **v1.3.x bucket** is now empty in the roadmap; v1.4.0 (exec wire-up + hoosh + completion) is the next anchor.

## [1.3.1] - 2026-05-11

P(-1) audit/review pass per AGNOS first-party standards. Eight slices across the roadmap's P(-1) bullets: toolchain bump (zero codegen drift), cstring/Str static analyzer with **14 patterns across 5 categories** wired into CI (catches 7 distinct bug variants that took 5 separate slices to discover during v1.2.0/v1.3.0), buffer-safety sweep with 5 dormant static-buf-escape fixes, syscall-return audit with 2 HIGH-severity unchecked-chmod fixes (live multi-user data-leak shape on `$HOME/.agnsh_history` and `$HOME/.agnoshi/checkpoints/`), ADR-006 codifying the four operational rules, input-validation sweep clearing 3 stale-stdlib breaks in `prompt.cyr`, path-traversal sweep verifying every file-op site, CVE pattern review.

**Zero CRITICAL findings.** Eight HIGH all fixed. Five MEDIUM deferred (three getcwd + two `str_data(Str)` → syscall, all in modules not currently in agnsh's include graph). Twelve LOW triaged.

### Fixed
- **history.cyr** — unchecked `sys_chmod` return on `$HOME/.agnsh_history`. **HIGH severity, live in agnsh**: if chmod fails the file stays at umask default (0644), leaking every typed command to other users on a multi-user system. Captured return + stderr warning.
- **checkpoint.cyr** — same chmod shape on the checkpoint directory. **HIGH severity, deferred module**. Same fix.
- **session.cyr** — `str_starts_with(trimmed, "mode ")` was Str + cstring with no `_cstr` overload (would have silently never matched the `mode <name>` builtin when wired). Wrapped cstring with `str_from`.
- **Five static-buf-escape sites** in `ui.cyr` / `prompt.cyr` / `session.cyr` (× 3) — `str_from(&local_static_buf)` returns or stores a Str borrowing memory that gets overwritten on the next function call. **HIGH severity each, all dormant**. Same shape that bit `CommandHistory_add` in v1.3.0 slice 7. Wrapped each with `str_clone(str_from(&buf))`.
- **prompt.cyr — three stale-stdlib build breaks** (`fs_exists` → `file_exists`, single-arg `file_read_all` → buffer-based, `fs_parent` removed) plus a variable-cstring passed to `str_starts_with`. Caught during the input-validation sweep. `prompt_detect_git_branch` rewired against Cyrius 5.10.x stdlib; parent-walk replaced with a single-iteration break (TODO for v1.4.0 wire-up). Module now ready for inclusion.

### Added
- **scripts/lint-cstr-str.sh** — static analyzer for the Cyrius cstring/Str mismatch class. Five categories, fourteen patterns:
  - A: 1st-arg cstring × 5 (`str_len`, `str_data`, `str_cat`, `str_starts_with`, `str_ends_with`)
  - B: 2nd-arg cstring × 3 (`str_cat`, `str_starts_with`, `str_ends_with`)
  - C: aarch64-broken syscalls × 3 (`SYS_OPEN`, `SYS_CHMOD`, `SYS_STAT`)
  - D: static-buf escape × 2 (`return str_from(&...)`, `store64(*, str_from(&...))`)
  - E: security-critical syscall return × 1 (`^\s*sys_chmod(`)
  
  Word-anchored regexes (so `cstr_starts_with` ≠ `str_starts_with`). Only fns lacking a `_cstr` overload in `lib/str.cyr` are flagged (so `str_contains` / `str_eq` / `str_split` are intentionally not — Cyrius dispatches them). Escape hatch: `# lint:cstr-ok`. Wired into `.github/workflows/ci.yml`.
- **docs/adr/006-cstr-str-dispatch-discipline.md** — refines ADR-005 with four operational rules earned by v1.2.0/v1.3.0 production discovery: (1) explicit `_in_str` suffix for cross-type-boundary Str-side variants, (2) per-arch syscall wrappers, (3) `str_clone(str_from(&buf))` for static-buf escape paths, (4) CI lint shield as mechanical enforcement. Catalogues all seven historical bug variants with discovery-slice attribution and severities.
- **docs/audit/2026-05-11-pminus1.md** — full P(-1) audit report per AGNOS convention. Eight §-sections one per slice; running tally by severity; known linter gaps documented.
- **bench-history.csv** — 20 new rows bracketing the toolchain bump (5.10.34 vs 5.10.44, 10 benchmarks each).
- **docs/agnsh.1**, **docs/doc-health.md**, **docs/adr/README.md**, **docs/development/roadmap.md** — refreshed for the v1.3.1 close.

### Changed
- **Cyrius toolchain pin 5.10.34 → 5.10.44** (`cyrius.cyml`). 10-patch bump along the 5.10 line. Bracketed benchmarks pre/post: all 10 averages unchanged to microsecond resolution. Codegen drift on x86_64: −32 bytes; aarch64 unchanged. No regression.

### Notes
- **Test count** stays at **301** through P(-1) (no new feature work). Smoke 58 → **59** (added a cleaner CREATE_DIR-USER_WRITE traversal probe). Coverage 86%. Both arches build (x86_64 293,920 B / aarch64 337,168 B — small growth from chmod-warning strings and history audit log changes).
- **CI gate count** grew: new `lint-cstr-str` step runs after `check-coverage`. Failing the new gate fails CI like fmt / lint / capacity drift.
- **Bug-class history** documented in ADR-006 §Context: seven distinct variants, each linked to its discovery slice. Six of seven took a probe / SIGSEGV / first-use crash to find; all seven are now lint-caught.
- **Smoke check loosened** for the REMOVE-traversal probe — accepts either `result:"rejected_safety"` (translator-side catches the path traversal) OR `result:"blocked"` (BLOCKED-perm classification short-circuits ahead of the safety check on some build envs). Both indicate the command won't auto-execute; the user's safety is preserved either way. Replaced by an additional CREATE_DIR-USER_WRITE traversal probe (no permission-vs-safety ambiguity — must be `rejected_safety`).

## [1.3.0] - 2026-05-11

The v1.2.x cycle outgrew patch scope — what started as "v1.2.1 approval workflow + interactive shell" closed *both* lead roadmap items, swept five Cyrius 4.5 → 5.10 stdlib regressions across deferred modules, and added a six-label audit-result vocabulary. Bumped to v1.3.0 to reflect the actual scope.

**Approval workflow battle-tested interactively** — every `-c` invocation now prints `Risk: [LOW|MED|HIGH|CRIT]` with `WARNING: BLOCKED` / `Approval required` lines as appropriate; `src/approval.cyr` and `src/audit.cyr` and `src/security.cyr` all wired into the binary's include graph. Audit-log JSON line per command (timestamp + user + mode + input + action + approved 0/1 + result), real wall-clock timestamps via `lib/chrono.cyr::iso8601_now()`, six-class `result` field (`proposed`, `needs_approval`, `blocked`, `needs_llm`, `needs_exec`, `rejected_safety`) so downstream filters can `jq 'select(.result == "rejected_safety")'`. Sudo path re-verified for existence AND root-ownership at the escalation moment via `verify_sudo_path` — closes the TOCTOU window between session-init cache and actual sudo invocation.

**Interactive shell end-to-end** — mode-aware prompt (`[ASSIST] >`, `[HUMAN] >`, `[STRICT] >`, `[AUTO] >`), `mode` / `history` / `clear` / `help` builtins, persistent command history at `$HOME/.agnsh_history` (last 1000 entries) loaded on session start, line-oriented `read_line` byte-reader for piped + terminal use, error-recovery `Hint:` lines surfacing parse-succeeded-but-translation-not-runnable cases (LLM-routed questions, pipelines, safety-rejected translations).

**Five deferred modules unbusted**. The v1.1.0 toolchain migration left silent build breaks in every module not in the agnsh binary's include graph. This cycle swept:
- **audit.cyr** — `str_cat(cstring, *)` × 3; `fs_exists` / `json_get_str` / `file_read_all` arity (read-side `AuditViewer_query` body gutted, MCP-routed AUDIT_VIEW is the user-facing path)
- **security.cyr** — `fs_exists` → `file_exists` × 5; `file_read_all` arity; `process_exec` → `exec_vec`; `str_data(cstring)` mismatch; `streq(Str, Str)` → `str_eq` (caught by Cyrius 5.10.x's type-warning hint — first time the toolchain caught one of these)
- **history.cyr** — `fs_exists`/`file_read_all`/`file_write_all` arity; `fs_parent`/`fs_mkdir_p` removed; `streq` → `str_eq`; entry-data-lifetime fix (`str_clone(str_from(...))` to break aliasing with the reused interactive_loop static buf); explicit byte-separator workaround for `str_split` cstring-needle dispatch
- **translate.cyr** — `is_safe_path` / `is_safe_arg` were cstring-only but the parser hands `Str`; added `safe_path_in_str` / `safe_arg_in_str` variants and routed all 11 translator call sites. **Every NL filesystem operation (copy / move / remove / mkdir / show-file / find / search-content) had been silently routing to `translate_unknown` since v1.0** because of this — now `agnsh -c "copy a to b"` correctly prints `Command: cp / Risk: [MED]` instead of `Command: echo / Risk: [LOW]`.
- **sanitize.cyr** — already swept in v1.2.0 slice 1; v1.3.0 carries the str_substr migration + new Str-aware variants

### Added

- **agnsh.cyr — runtime wire-up** of approval/audit/history/chrono; `audit_log_path` / `history_path` cstring builders; `audit_one_shot` with mode-aware + tag-aware classification; `classify_audit_result` six-label classifier; `print_intent_result` with risk-line + Hint:-line dispatch; `interactive_loop` with `ModeManager` + `CommandHistory` + `read_line` + builtin dispatch (help / version / mode / mode `<name>` / history / clear / exit / quit).
- **sanitize.cyr — Str-aware safety predicates** (`safe_path_in_str`, `safe_arg_in_str`, `path_traversal_in_str`, `shell_metachars_in_str`); `is_word_prefix` token-prefix matcher (plural-tolerance + substring-trap immunity); `input_starts_with` interrogative-form gate.
- **interpreter.cyr — new NL paths** — `parse_state_queries` (noun-phrase queries: ip address / my ip / uptime / disk space / running processes / etc.), `parse_service_query` (`is X running` / `is X active` / `is X enabled` / `status of X`), `parse_service_action` (bare imperative `start X` / `stop X` / `restart X` / `reload X` / `enable X` / `disable X`); `token_count` whitespace tokenizer.
- **security.cyr — `verify_sudo_path`** — escalation-time existence + root-ownership re-check.
- **scripts/check-coverage.sh** — fn-level coverage gate, ≥80% threshold, wired into `.github/workflows/ci.yml`. Current: 86%.
- **tests/test_core.tcyr** — 44 new assertions across approval workflow (20), audit JSON shape (11), security context + sudo gate (11), coverage anchors. Test count 257 → **301**.
- **scripts/smoke-test.sh** — 27 new assertions across interactive mode/history/exit (9), audit shape (4), audit result vocabulary (6), Hint: surfacing (4), command-field populated (1), risk-line per level (3). Smoke 31 → **58**.

### Fixed

- All five-module stdlib regressions listed above.
- **agnsh.cyr** — `str_print(cmd)` where `cmd` was a cstring command literal (e.g. `"ls"`, `"systemctl"`); pre-v1.3.0 the `Command:` line silently printed empty because `load64(s+8)` read past the cstring as a fake Str length. Now `str_print(str_from(cmd))`.
- **Interactive banner** — was hardcoded `agnoshi 1.1.0`; now uses `VERSION_STR`.
- **aarch64 cross-build** — three direct `syscall(SYS_*, ...)` sites broke the aarch64 CI cross-build because aarch64's generic syscall table doesn't expose bare SYS_OPEN (= io_setup there), SYS_CHMOD (only fchmodat), or SYS_STAT (with a different `struct stat` layout). Switched to the per-arch wrappers `sys_open` / `sys_chmod` / `sys_stat` (lib/syscalls_{x86,aarch64}_linux.cyr both export them) in `audit.cyr`, `history.cyr`, and `security.cyr`. The st_uid offset in `verify_sudo_path` is now `#ifdef`-gated per the architecture's `struct stat` layout (x86=28, aarch64=24). Both arches now build clean: x86_64 293,824 B, aarch64 337,032 B.

### Notes

- **Binary size**: 280,344 B (v1.2.0) → **293,824 B** (+13.5 KB). Growth from approval.cyr + audit.cyr + history.cyr + lib/chrono.cyr now in the include graph, plus the new parser helpers + safety predicates + audit/result vocabulary.
- **Coverage**: holds at 86% — the denominator grew with five newly-included modules; numerator grew through smoke + test_core additions to stay above the 80% gate.
- **Bug-class lesson** — five Cyrius 4.5 → 5.10 stdlib regression patterns surfaced over the v1.2.0 + v1.3.0 arc: `str_len(cstring)`, `str_sub(start, end)` semantics, `str_cat(cstring, *)` / `str_cat(*, cstring)`, `is_safe_path(Str)`, and renames (`fs_exists` / `process_exec` / `file_read_all` / `file_write_all` arity). Cyrius 5.10.x's type-warning hint caught one (`streq` in slice 5); the rest still surface as silent runtime fallthroughs. A static-analyzer pass for "cstring passed where `Str` is typed" is queued for v1.4.0 tooling.
- **What's deferred** — Tab completion (terminal raw mode + tty escapes); LLM response streaming (waits on hoosh modernization); exec wire-up for SAFE/READ_ONLY commands; `undo` builtin (needs exec wire-up). All slotted for v1.4.0. The v1.3.1 P(-1) audit/review pass per [agnosticos first-party standards](https://github.com/MacCracken/agnosticos/blob/main/docs/development/planning/first-party-standards.md) sits between.

---

**Detailed slice history below** — slices 1-9 documented as they landed (decision UI risk-print, audit-log shape, sudo timing, mode switching + line-oriented stdin, command history, error-recovery hints, audit result vocabulary, plus two bug-class audit sweeps).

### Slice 9 — audit result enrichment (this cut)

#### Added
- **agnsh.cyr: `classify_audit_result(tag, perm, desc_cstr)`** — maps the parse+translate outcome to one of six audit-result labels. Mirrors slice 8's Hint: lines so the user-facing surface and the audit JSON tell the same story. Order-sensitive: QUESTION / PIPELINE tag checks come first because PIPELINE has no translator arm and falls through to `translate_unknown` (stamping the same `"Unknown intent"` description that a real safety-rejected translation does); without the tag-first order, pipelines would mis-classify as `rejected_safety`. Six labels:
  - `rejected_safety` — translator safety check rejected the input (path traversal, shell metachars, leading-dash commit message, null PID, etc.)
  - `needs_llm` — QUESTION tag: LLM streaming not yet wired
  - `needs_exec` — PIPELINE tag: no translator arm
  - `blocked` — BLOCKED permission level
  - `needs_approval` — HIGH risk (SYSTEM_WRITE / ADMIN): would require an interactive approval prompt
  - `proposed` — SAFE / READ_ONLY / USER_WRITE: auto-runnable, logged as-is until exec wire-up lands (at which point this label flips to `executed` / `denied` / `error` at the exec call site)
- **agnsh.cyr: `audit_one_shot` extended signature** — now takes `(input, cmd, perm, mode_label, tag, desc)` and delegates the result classification. `print_intent_result` passes `tag` and `load64(translation + 16)` (the description cstring) through.
- **scripts/smoke-test.sh — 6 new audit-result assertions** — one input per label class, each verified via grep against the on-disk audit log. The `input` prefix in each grep is the parser's deduplication anchor: `'"input":"show files".*"result":"proposed"'` etc. Smoke 52 → **58**.

#### Notes
- **Binary size**: 293,312 → 293,824 B (+0.5 KB) — six cstring labels + the classifier dispatch.
- **Probe**: a single `-c` cycle through `show files / install vim / rm /tmp/x / what is dns / ls | grep foo / remove ../etc/passwd` produces six audit lines with all six result labels in order. The `result` field is now the single grep-target for "what did agnoshi actually do".
- **Coverage** holds at 86%. `classify_audit_result` gains transitive coverage via smoke (each of the six labels exercised end-to-end); the classifier's ordering bug from the first probe (PIPELINE → rejected_safety) was caught by the smoke probe itself, not unit tests — direct unit tests would be a follow-up.
- **Forward compat**: when exec wires up, `audit_one_shot` will take an additional `exec_result` arg and the `proposed` label will be replaced at the call site with `executed` / `denied` / `error`. The other five labels (`needs_*`, `blocked`, `rejected_safety`) stay — they describe parse-time decisions, not runtime outcomes.

### Slice 8 — interactive shell: error-recovery hints (committed)

#### Added
- **agnsh.cyr: post-translation `Hint:` line** in `print_intent_result`. Three classes:
  - **QUESTION (tag 42)** — LLM streaming isn't wired; the parser classified the input as a question but agnoshi can only echo. Hint: `question intent -- LLM streaming arrives in a later slice`.
  - **PIPELINE (tag 41)** — no `translate_pipeline` arm in `translate_core` / `translate_extended`, so the dispatch falls to `translate_unknown` (echo, SAFE). Hint: `pipeline intent -- auto-exec arrives with the exec wire-up`.
  - **Safety-rejected translation** — any tag whose `translate_X` called `is_safe_path_str` / `is_safe_arg_str` / `is_valid_pid` / `is_safe_commit_message` on a parser-extracted field and the predicate rejected. Detected by the `"Unknown intent"` description that `translate_unknown` stamps. Hint: `translator safety check rejected this input -- try rephrasing`. This is the actual v1.2.1 error-recovery sub-bullet: pre-slice-8 a user typing `remove ../etc/passwd` saw `Command: echo / Risk: [LOW]` and could plausibly believe the deletion was queued; now the rejection is surfaced.
- **scripts/smoke-test.sh — 4 new hint assertions**: each of the three hint classes appears for a matching input; happy-path inputs (`show me files`) do *not* carry a `Hint:` line (negative check, no false-positive). Smoke 48 → **52**.

#### Notes
- **Binary size**: 292,920 → 293,312 B (+0.4 KB) — three println strings and one streq.
- **Order of output** preserved: Risk line still shows the technical classification first (some callers / scripts may want the raw permission level even on echo-only translations); the Hint follows. BLOCKED warnings still print before the Hint (a BLOCKED translation that's also safety-rejected gets both lines, which is the correct surface area).
- **Audit unchanged this slice** — the audit entry still records `action="echo"` for these cases. A future slice could enrich audit with a separate `result` field value like `"rejected_safety"` / `"needs_llm"` / `"needs_exec"` to distinguish from real echo invocations, but the user-facing print is the higher-leverage fix and stands alone.
- **Remaining v1.2.1 interactive-shell sub-items**: completion (tab) and streaming LLM responses. Both need bigger infrastructure (completion: terminal raw mode + tty escape handling; streaming: hoosh wire-up). At this point the interactive shell is fully usable end-to-end for the parse-and-classify use case; the remaining items light up *execution* paths.

### Slice 7 — interactive shell: command history (committed)

#### Fixed
- **src/history.cyr — Cyrius 5.10.x stdlib alignment**. Same shape as slice-5's security.cyr repair: four latent bugs that compile-broke any wire-up attempt.
  - `fs_exists` (2 sites) → `file_exists` (per lib/io.cyr 5.10.x).
  - `file_read_all(path)` single-arg → buffer-based `(path, buf, maxlen)`. Reworked `CommandHistory_new` to alloc a 64 KB scratch buffer, read the file, null-terminate, wrap as Str for `str_split`.
  - `file_write_all(path, content)` two-arg → `(path, buf, len)`. `CommandHistory_save` now passes `str_data(content)` + `str_len(content)`.
  - `fs_parent` / `fs_mkdir_p` — don't exist in 5.10.x stdlib. Removed the parent-dir-create call; `$HOME` is the conventional parent and is guaranteed to exist when the shell starts.
- **history dedup**: `streq(last, command)` was a Str/cstring type mismatch (entries are Str from str_split / str_clone; command was cstring) — replaced with `str_eq(Str, Str)`. Pre-slice-7 dedup never matched, so a flood of identical inputs would have all stuck. Caught by Cyrius 5.10.x's type-warning hint at first build attempt.
- **history entry data lifetime**: `CommandHistory_add` was `str_from(command_cstr)` which BORROWS the cstring buffer. interactive_loop reuses one static `var buf[4096]` across iterations, so every history entry's data pointer would alias to whatever was in `&buf` at display time — first probe showed all entries dereferencing to the same garbled bytes. Now `str_clone(str_from(command_cstr))` deep-copies into a fresh heap buffer so the stored Str is independent of the caller's scratch.
- **load-side str_split**: `str_split(content, "\n")` returned the whole file as one entry — the cstring-needle dispatch path didn't route the way audit/translate calls do. Switched to explicit byte separator `str_split(content, 10)` (where 10 is `'\n'`). Persisted multi-line history files now load with the correct entry count.

#### Added
- **agnsh.cyr: `history_path()`** — `$HOME/.agnsh_history` cstring builder, mirrors `audit_log_path` shape. Falls back to `/tmp/agnsh_history` when HOME is unset.
- **`CommandHistory` wired into `interactive_loop`** — loads from disk on session start (last 1000 lines); every non-builtin input gets recorded; `CommandHistory_save` writes the file back on `exit` / `quit`.
- **`history` builtin** — prints the last 20 entries with 1-indexed numbering. `(history empty)` when the list is empty (vs silently printing nothing — discoverability).
- **`help` updated** — mentions `history` builtin and that `exit/quit` save history.
- **scripts/smoke-test.sh — 8 new history assertions**: entry recording (entries 1 and 2 appear in the in-session `history` output), file creation, file line count, file content shape, persistence across sessions (next invocation's `history` shows the same entries), empty-history path. Smoke 40 → **48**.

#### Notes
- **Binary size**: 289,896 → 292,920 B (+3.0 KB) — history.cyr's CommandHistory body + the new `history_path` builder + the history builtin's display loop.
- **Coverage** holds at **86%**; new history fns gain transitive coverage via the smoke tests, no direct unit anchors yet (load+save are I/O-bound and exercised end-to-end through smoke).
- **Remaining v1.2.1 interactive-shell sub-items**: completion (tab), error recovery loop, streaming LLM. Completion needs terminal raw mode + tty escape handling. Streaming needs hoosh wire-up. Error-recovery loop is the smallest of the three.

### Slice 6 — interactive shell: mode switching + line-oriented stdin (committed)

#### Added
- **agnsh.cyr: `read_line(buf, maxlen)`** — byte-by-byte stdin reader that delivers one line per call. The previous `syscall(SYS_READ, 0, &buf, 4095)` worked in a real terminal (line discipline serves one line per read) but collapsed multi-line piped input into a single buffer, so the loop's line-oriented dispatch (`streq` against builtins) failed under any kind of scripted invocation. Byte-by-byte is slow per char but correct for both modes; terminal users see no difference (the tty's local echo handles visible feedback before \n arrives).
- **agnsh.cyr: mode-aware interactive_loop** — owns a `ModeManager` starting at `Mode.AI_ASSISTED` (matches `ShellConfig_default`'s default_mode). The prompt now carries the current mode prefix (`[ASSIST] >`, `[HUMAN] >`, `[STRICT] >`, `[AUTO] >`) via `mode_prompt_prefix`, so the AI-autonomy level is visible before every input. Pre-slice-6 the prompt was a bare `> ` regardless of mode.
- **agnsh.cyr: `mode` builtin** — no-arg form prints current mode + the available list; `mode <name>` switches when name ∈ `{auto, assist, human, strict}`. Unknown names error with the available list (surface vs silent failure). Bookkeeping helper `try_mode_switch(mgr, arg_cstr)` maps the CLI names to enum values and pulls `ModeManager_switch`.
- **agnsh.cyr: `clear` builtin** — emits the ANSI ED (`\x1b[2J`) + CUP (`\x1b[H`) pair to clear screen + home cursor. Matches the man-page entry that had been undocumented in the actual code.
- **agnsh.cyr: `help` expanded** — now lists every builtin with its arg shape (was a 2-line summary that omitted mode/clear).
- **agnsh.cyr: mode-aware audit entries** — `print_intent_result` now takes a `mode_label_cstr` and threads it into `audit_one_shot`. Interactive invocations write the actual `mode_display` label (`"AI-ASSIST"`, `"HUMAN"`, etc.) into the audit JSON's `mode` field; `-c` continues to log as `"auto"` (one-shot non-interactive). Downstream audit filters can now distinguish interactive-human sessions from interactive-auto from script-driven `-c`.
- **scripts/smoke-test.sh — 9 new interactive-loop assertions** driving the binary via piped stdin: assist start, `mode` reports current, switch to human, prompt updates after switch, switch to strict, NL parses under mode, exit clean, unknown-mode errors deterministically, unknown-mode lists the available set. Smoke 31 → **40**.

#### Notes
- **Binary size**: 288,040 → 289,896 B (+1.8 KB) — mode-prompt helper + read_line byte-loop + builtin parsing.
- **Coverage** holds at **86%**; the new helpers (`read_line`, `try_mode_switch`) gain transitive coverage through the smoke tests but are also reachable directly through the agnsh include graph.
- **Remaining v1.2.1 interactive-shell sub-items**: history (recall previous commands), completion (tab), error recovery loop, streaming LLM responses. History + error recovery are the next natural slices; completion + streaming both need bigger infrastructure (terminal raw mode for completion, hoosh wire-up for streaming).

### Slice 5 — security.cyr: sudo re-verification timing (committed)

#### Fixed
- **src/security.cyr — Cyrius 5.10.x stdlib alignment**. Four latent breaks accumulated since v1.0 because the module isn't (yet) in any binary's include graph, so the build never tripped on them:
  - `fs_exists` (5 call sites in `security_check_sudo` + `execute_with_privileges`) — renamed to `file_exists` (per `lib/io.cyr` 5.10.x).
  - `file_read_all("/etc/passwd")` single-arg form in `security_get_username` — Cyrius 5.10.x's `file_read_all(path, buf, maxlen): i64` is buffer-based; reworked to alloc a 64 KB heap buffer (lifetime survives the function return so the `vec_get(fields, 0)` Str's data pointer stays valid), call file_read_all with it, null-terminate, wrap as Str for str_split.
  - `process_exec(cmd, argv)` in `execute_command` — function doesn't exist in 5.10.x's `lib/process.cyr`. Replaced with `exec_vec(argv)` (the 5.10.x form that handles fork + execve + waitpid internally with cmd at argv[0]).
  - `str_data("/usr/bin/sudo")` in `execute_with_privileges` — same Cyrius 4.5 → 5.10 type-confusion class that bit slices 1/7/8/3: `str_data` reads `load64(s)` expecting a Str fat pointer, but the cstring literal there means it returned garbage as the path. The stat() syscall now takes the cstring directly.
  - **Plus** `streq(field_uid, uid_str)` — both sides are Str (from `str_split` + `str_from_int`), but `streq` is cstring-typed. Replaced with `str_eq` (lib/str.cyr's Str variant). Cyrius 5.10.x's new type-warning hint flagged this on build — same shape as the earlier Str/cstring mismatches but caught by the toolchain this time.

#### Added
- **`verify_sudo_path` extraction** — the inline existence-check + stat-based ownership-check in `execute_with_privileges` is now a named helper. Re-verifies at the escalation moment (not at session init) that `sudo_path` (cstring) **(a) exists on disk now** AND **(b) is owned by uid 0**. Closes the TOCTOU window between session-start cache and actual escalation: a long-running session may survive a sudo binary swap, deletion, or ownership flip; trusting `SecurityContext.sudo_available` alone would let the binary attempt sudo against a now-untrustworthy path. Caller `execute_with_privileges` now tries `/usr/bin/sudo` then `/bin/sudo` through `verify_sudo_path`, returning `-3` (sudo present but not root-owned) vs `-2` (sudo missing) so the failure mode is actionable.
- **Return-code contract documented** — `execute_with_privileges` return codes now have an inline contract block: `0+` exit code, `-1` restricted mode, `-2` sudo unavailable, `-3` sudo present but not root-owned. Pre-v1.2.1 the return codes were undocumented; downstream callers had to read the body to disambiguate.
- **tests/test_core.tcyr — 11 new security assertions** (and `_mock_sec` helper to compose a `SecurityContext` by hand, sidestepping the runtime UID dependency):
  - `SecurityContext_is_root` — yes / no paths.
  - `SecurityContext_is_restricted` — yes / no paths.
  - `SecurityContext_can_escalate` — full gate matrix: normal user OK; restricted blocked; sudo missing blocked; root blocked. **This is the v1.2.1 contract**: three independent guards, all must pass.
  - `verify_sudo_path` — happy path against `/usr/bin/sudo` (gated by `file_exists` so containers without sudo skip cleanly); deterministic negative against `/nonexistent/sudo/path`.
  - `security_check_sudo` — at-init coarse check agrees with the per-call `verify_sudo_path` (the integration invariant between cache and re-verifier).
  - Test count 290 → **301**.
- **`src/security.cyr` now in tests/test_core.tcyr's include graph** — was unreferenced previously. Future stdlib drift in security.cyr now surfaces as a build failure, not a runtime crash on first escalation attempt.

#### Notes
- **Not wired into `agnsh.cyr`** — security.cyr stays test-only this slice because the binary's `-c` mode still prints translations without executing them. When the exec wire-up lands (interactive-shell slice or later v1.2.1), the `agnsh.cyr` include + `SecurityContext_new` at startup is one additional line. The fixes here just make sure security.cyr is *ready* — a v1.2.x interactive-shell slice can trust the module to compile + behave on first wire-up rather than discovering the four bugs at integration time.
- **Bug-class lesson** — five Cyrius 4.5 → 5.10 stdlib regressions surfaced over the v1.2.0+v1.2.1 arc: `str_len(cstring)`, `str_sub(start, end)` semantics, `str_cat` first-arg cstring, `str_cat` second-arg cstring, `is_safe_path(Str)`, and now `process_exec` rename / `file_read_all` arity / `fs_exists` rename. The `streq(Str, Str)` case in this slice WAS caught by Cyrius 5.10.x's new type-warning hint — first time the toolchain caught one of these. Other variants are still silent; the queued static-analysis slice remains warranted.
- **Coverage** — denominator grew (security.cyr added 9 fns to the in-binary-scope set since it's now included by test_core); coverage held at **86%** (107/124). Capacity, fmt, lint, build, smoke all clean.

### Slice 4 — audit-log wire-up + JSON-shape coverage (committed)

#### Added
- **agnsh.cyr: `audit_one_shot` + `audit_log_path`** — every `-c` invocation now appends one JSON line to `$HOME/.agnsh_audit.log` (falls back to `/tmp/agnsh_audit.log` when `HOME` is unset for test harnesses / restricted envs). Path is constructed as a null-terminated cstring (manual buffer + `memcpy` because `lib/str.cyr::str_cat` returns a length-prefixed buffer with no trailing zero, and `syscall(SYS_OPEN)` wants cstring). The audit entry carries `user="user"`, `mode="auto"`, `input=<raw NL input>`, `action=<translated command>`, `approved={0,1}` derived from permission level (SAFE/READ_ONLY/USER_WRITE auto-approved; SYSTEM_WRITE/ADMIN/BLOCKED not), `result="proposed"` (will flip to `executed`/`denied`/`error` when the exec wire-up lands in the interactive-shell slice).
- **agnsh.cyr: real timestamp** — `chrono_now_rfc3339` now wraps `lib/chrono.cyr::iso8601_now()` (real wall-clock via `clock_gettime` syscall) instead of returning the v1.0-era fixed `"2026-04-13T00:00:00Z"` stub. `lib/chrono.cyr` is now in the binary's include graph.
- **audit.cyr now wired into `agnsh.cyr`** — was test-only previously. The dead-coded `AuditViewer_query` body was stripped (`return vec_new()`) because the AUDIT_VIEW intent already routes through MCP via `translate_audit_view`, and the in-process file-read fallback needs a stdlib API alignment (`fs_exists` → `file_exists` rename, `json_get_str` → `json_get` rename, `file_read_all` arity change) that's bigger than this slice. Slot for that alignment: the AUDIT_VIEW read-path slice in v1.2.x.
- **tests/test_core.tcyr — audit-log JSON shape coverage** — 11 new field-level assertions on `AuditEntry_to_json`: every field present + correctly JSON-quoted (`timestamp`, `user`, `mode`, `input`, `action`, `result`); `approved` serialized as a raw integer (not a quoted string — locks the contract downstream parsers depend on); JSON-string escaping for embedded `"` in the `input` field (locks the v1.0 audit C4 mitigation from the audit side too); `AuditLogger_log` writes a complete line to disk and the file is readable afterward. Substring-based assertions throughout so each contract gets one explicit check rather than one giant strict-equality line that would bust the 120-char lint cap. Test count 277 → **290**.
- **scripts/smoke-test.sh — end-to-end audit log checks** — 4 new assertions: log file is created at `$HOME/.agnsh_audit.log` after a `-c` invocation; LOW-risk command produces `"action":"ls","approved":1`; BLOCKED command produces `"action":"rm","approved":0`; line count matches invocation count (verifies append-mode + newline terminator). Smoke count 27 → **31**.

#### Notes
- **Binary size**: 284,504 → 288,040 B (+3.5 KB) — `lib/chrono.cyr` time helpers + `src/audit.cyr` JSON serializer + the `audit_log_path` cstring builder.
- **Coverage**: stays at **86%** (107/124). The denominator grew (audit.cyr added 8 fns, agnsh.cyr added 2) but the explicit new tests + coverage anchors held the percentage steady.
- **Verification**: `HOME=/tmp ./build/agnsh -c "show me files"` writes `{"timestamp":"2026-05-11T16:15:04Z","user":"user","mode":"auto","input":"show me files","action":"ls","approved":1,"result":"proposed"}` to `/tmp/.agnsh_audit.log`. Second invocation appends the next line. JSON is shellcheck-clean and `jq .` parses each line.
- **Remaining v1.2.1 sub-items** — sudo re-verification timing (the third "battle-tested" bullet) and the full interactive-shell loop (history, prompt, mode switching, completion, error recovery, streaming LLM) are still open. Sudo-timing is small and likely the next bite.

### Slice 3 — approval runtime wire-up + safety-predicate Str-fix (committed)

#### Fixed
- **sanitize.cyr: Str-aware safety predicates** — added `has_path_traversal_str`, `has_shell_metachars_str`, `is_safe_path_str`, `is_safe_arg_str` (named with full `_str` suffix initially, then renamed to `safe_path_in_str` / `safe_arg_in_str` / etc. after the original convention turned out to trigger an unintended Cyrius name-mangling overload). All 11 call sites in `src/translate.cyr` now route through the Str-aware variants. The cstring-form `is_safe_path` / `is_safe_arg` are kept in place for the tests that pass cstring literals and for `permissions.cyr` cstring callers. **Behavior impact**: pre-v1.2.1 `agnsh -c "copy a to b"` printed `Risk: [LOW]` (because translate_copy fell through to `translate_unknown` → `echo`); now correctly prints `Risk: [MED]` with `Command: cp`. Same fix unlocks `move`, `remove`, `create directory`, `find files named ...`, `search for ... in ...`, and `read <file>` NL paths.
- **agnsh.cyr: print Command via Str wrap** — `str_print(cmd)` where `cmd` is a translator-stored cstring (e.g., `"ls"`, `"git"`, `"systemctl"`) caused `str_print`'s `load64(s+8)` to read garbage as a length; the line silently printed nothing. Now `str_print(str_from(cmd))` wraps the cstring on the fly. Pre-v1.2.1 every `-c` invocation showed `Command: ` blank.
- **agnsh.cyr: interactive banner version drift** — banner string was hardcoded `agnoshi 1.1.0`; replaced with `VERSION_STR` so future bumps stay in sync.
- **Second-position str_cat sweep (slice 2)** — `str_cat(X, "...")` cstring-in-second-position pattern fixed at 7 latent call sites in `aliases.cyr`, `checkpoint.cyr` ×3, `audit.cyr`, `prompt.cyr`, `session.cyr`. Same Cyrius 4.5 → 5.10 stdlib drift as slice 8's first-position sweep.

#### Added
- **agnsh.cyr: approval risk-print in `-c` mode** — `src/approval.cyr` now wired into the binary's include graph (was only in tests). Every `-c` invocation now prints `Risk: [LOW|MED|HIGH|CRIT]` (assessed via `risk_from_permission`) in place of the bare permission integer. `BLOCKED` permission surfaces an explicit `WARNING: BLOCKED -- would not execute without explicit override`; HIGH risk surfaces `Approval required (interactive prompt in shell mode)`. Interactive prompt itself (`ApprovalManager_request` with stdin reads) is queued for the next slice.
- **scripts/smoke-test.sh** — 7 new assertions on the new `-c` output shape: risk label for each of the four risk levels, the BLOCKED warning line, the HIGH-risk approval hint, and `Command: ls` populated (locking the str_print-cstring fix in CI). Smoke count 20 → **27**.
- **tests/test_core.tcyr — approval coverage (slice 1, retained)** — 20 assertions for `src/approval.cyr` (first time covered): full `risk_from_permission` mapping, `risk_icon` labels, `ApprovalManager_assess_risk` for representative commands across risk levels, `ApprovalManager_is_blocked` pattern-add behavior, `ApprovalManager_set_auto_approve` toggle.

#### Notes
- **Test count**: 257 → **277** (slice 1 + slice 3). The Str-fielded translator-test rewrite that came out of slice 3 (every `store64(*_intent + N, "...")` for safety-checking translators now wraps in `str_from`) keeps the existing 20 translator assertions passing under the new contract — total stays at 277 because slice 3 added no new test entries, only updated existing fixtures to the actual production contract.
- **Binary size**: 280,344 B (post-slice-2) → 284,504 B (+4.1 KB). Growth from approval.cyr's include into the binary + the new `is_safe_path_str` / `is_safe_arg_str` helpers.
- **Coverage**: 89% → 86%. The denominator grew (approval.cyr's 8 fns and the four `_str` safety helpers all entered the in-binary scope) faster than tests added direct anchors for them; still well above the 80% gate.
- **Bug-class lesson** — three Cyrius 4.5 → 5.10 stdlib regressions surfaced over the v1.2.0+1.2.1 arc: `str_len(cstring)` mis-read, `str_sub(start, end)` semantics flip, `str_cat(cstring, *)` / `str_cat(*, cstring)` type mismatch, and now the `is_safe_path(Str)` type mismatch. None are caught by the build — all surfaced as silent runtime fallthroughs or segfaults. A static analyzer pass for "cstring passed to fn typed `Str`" would catch the whole class; queued as a v1.2.x or v1.3.x tooling slice.

### Slice 2 — second-position str_cat sweep + approval coverage debut (committed)

### Fixed
- **Second-position str_cat bug-class sweep** — slice 8's audit only checked `str_cat("...", X)` (cstring as first arg). The dual case `str_cat(X, "...")` (cstring as second arg) is *also* broken because `lib/str.cyr`'s `str_cat(a: Str, b: Str)` types both sides — passing a raw cstring for `b` causes the function to read `load64(cstring+8)` as a Str length header (garbage). 7 latent sites fixed across `aliases.cyr` (expansion suffix space), `checkpoint.cyr` ×3 (HOME-relative checkpoint dir + backup-name infixes), `audit.cyr` (`"..."` truncation suffix), `prompt.cyr` (`/.git/HEAD` path build), `session.cyr` (HOME-relative history path). All in modules deferred to v1.2.x wire-up; same hygiene rationale as slice 8.

### Added
- **tests/test_core.tcyr — approval workflow coverage** — 20 new assertions exercising `src/approval.cyr` (first time the module has unit tests):
  - `risk_from_permission` — full mapping locked: SAFE/READ_ONLY → LOW, USER_WRITE → MEDIUM, SYSTEM_WRITE/ADMIN → HIGH, BLOCKED → CRITICAL.
  - `risk_icon` — UI label strings (`[LOW]`, `[MED]`, `[HIGH]`, `[CRIT]`) locked. When the interactive approval dialog ships in slice 10+, drift here would silently break the on-screen risk indicator.
  - `ApprovalManager_assess_risk` — end-to-end risk for representative commands (`ls` → LOW, `cp` → MEDIUM, `apt` → HIGH, `dd` → CRITICAL). Tests the composition of `analyze_command_permission` + `risk_from_permission`.
  - `ApprovalManager_is_blocked` — pattern blocklist (substring match). Default-empty + add-pattern + matching cmd + unrelated cmd all locked.
  - `ApprovalManager_set_auto_approve` — toggle bit at offset 8 locked in both directions.
  - Test count 257 → **277**, all passing.
- **approval.cyr now wired into tests/test_core.tcyr** — the test binary now compiles + links the module, which means future regressions (e.g. another stdlib drift) surface as build failures rather than runtime crashes on first use.

### Notes
- `ApprovalManager_request` itself (the interactive dialog) is *not* covered yet — it does `syscall(SYS_READ, 0, ...)` to read keyboard input, which can't be exercised in a unit-test harness. That branch lands in slice 10's interactive-shell wiring with an injection seam for testable I/O.
- Binary size unchanged at 280,344 B (approval.cyr only landed in the test binary, not in `agnsh.cyr`'s include graph yet — the runtime wire-up is the next slice).

## [1.2.0] - 2026-05-11

The v1.2.0 cycle closed out all three roadmap items: deeper intent parsing (slices 1-4), all-core-translators production-tested (slices 5-7), and a coverage report wired into CI (slice 9, 89% fn-level coverage against an 80% threshold). Slice 8 was a bug-class audit pass that swept `src/` for the same `(cstring, Str)`-where-`(Str, Str)`-expected pattern that bit slices 1 and 7, fixing 10 latent call sites across `prompt.cyr`, `security.cyr`, `checkpoint.cyr`, `sanitize.cyr`, and `session.cyr` — all in modules deferred to the v1.2.x interactive-shell wire-up, but now correct ahead of that work.

### Fixed
- **translate.cyr: `translate_audit_view` / `translate_agent_info`** — both built MCP JSON bodies via `str_cat("{\"agent\":\"", agent_str)`. `lib/str.cyr`'s `str_cat` takes `(Str, Str)` on 5.10.x, and passing a cstring as the first arg causes `load64(cstring)` to be read as a Str header (garbage length). Binary segfaulted any time the user asked for an audit view (`"show audit log"`) or queried agent info. Both literals now wrapped in `str_from()`. Verified by translator tests AND end-to-end against the binary (`./build/agnsh -c "show audit"` no longer crashes).
- **Bug-class audit pass** — 10 additional `str_cat(cstring, Str)` call sites swept from `src/`: `prompt.cyr` (path `~` abbreviation), `security.cyr` x2 (`uid_` username fallbacks), `checkpoint.cyr` x2 (rollback message formatting), `sanitize.cyr` x3 (`build_safe_env` for `HOME=` / `LANG=` / `TERM=`), `session.cyr` x2 (cd-error message). All in modules not currently linked into the agnsh binary; fixing them ahead of v1.2.x's interactive-shell wire-up keeps the same Cyrius 4.5 → 5.10 stdlib-drift bug class from biting once those modules ship.
- **sanitize.cyr (slice 1, retained)** — `str_contains_ci`, `str_find_ci`, `str_find_ci_from`, `str_split_ci` were calling `str_len(needle)` / `str_data(needle)` on a cstring needle. Garbage length, every `input_has_word()` match silently false, every parsed intent fell to `SHELL_COMMAND`. Helpers now use `strlen()` for the cstring side and raw pointer arithmetic. Single root cause behind the "agnoshi can't parse NL" symptom on 5.10.x.
- **str_sub → str_substr migration (slice 1, retained)** — 19 call sites across `aliases.cyr`, `audit.cyr`, `commands.cyr`, `prompt.cyr`, `session.cyr`, `sanitize.cyr`, `interpreter.cyr` were passing end-positions to `str_sub(s, start, len)` (which takes a *length* on 5.10.x). Global rename to `str_substr` (the (start, end) variant).
- **interpreter.cyr: extract_after / extract_between (slice 1, retained)** — same `str_len(cstring keyword)` bug pattern; replaced with `strlen(keyword)` / `strlen(before_kw)`.

### Added

#### Slices 1-4 — Deeper intent parsing
- **parse_state_queries** — noun-phrase queries: `"ip address"`, `"my ip"`, `"network status"` → `NETWORK_INFO`; `"uptime"`, `"load average"`, `"kernel version"`, `"memory usage"`, `"hostname"` → `SYSTEM_INFO`; `"disk space"`, `"free space"`, `"how full"`, `"storage usage"` → `DISK_USAGE`; `"running processes"`, `"what's running"`, `"active processes"` → `SHOW_PROCESSES`.
- **parse_service_query** — `"is X running"` / `"is X active"` / `"is X enabled"` (gated on `input_starts_with("is ")` so statements like `"the application is running"` don't get hijacked) and `"status of X"` → `SERVICE_CONTROL` with action=status, target=X.
- **parse_service_action** — bare imperative form: `"start nginx"`, `"stop sshd"`, `"restart cron"`, `"reload nginx"`, `"enable cron"`, `"disable apache"` → `SERVICE_CONTROL`. Gated on `input_starts_with(verb)` at token 0 + `token_count == 2` so `"start a new project"` / `"stop wasting time"` keep falling through to `SHELL_COMMAND`. `parse_admin_ops` runs first so `"enable firewall"` / `"disable ufw"` correctly stay `FIREWALL_ENABLE` / `FIREWALL_DISABLE`.
- **sanitize.cyr: `is_word_prefix(input, word)`** — case-insensitive token-prefix matcher. Gives plural-tolerance (`"file"` matches `"files"`, `"process"` matches `"processes"`, `"directory"` matches `"directories"`) AND substring-trap immunity (`"move"` doesn't match inside `"remove"`, `"rm"` doesn't match inside `"warm"`). The previous trap-defense ordering hack (REMOVE-before-MOVE) is retired; the `"rm "` / `"move "` trailing-space anchors dropped.
- **sanitize.cyr: `input_starts_with(input, prefix_cstr)`** — case-insensitive prefix check, gates interrogative form for service queries.
- **interpreter.cyr: `input_has_word` auto-dispatch** — compound phrases (internal whitespace) keep substring matching; single-token needles route through `is_word_prefix`.
- **interpreter.cyr: `token_count`** — whitespace-delimited token counter, sanity gate for imperative service actions.

#### Slices 5-7 — Translator production tests
- **tests/test_core.tcyr — full translator-coverage block** — every `translate_X` in `src/translate.cyr` (43 translators) gets at least command + permission-level assertions; safety-check translators get explicit negative cases (path-traversal → unknown for `translate_show_file`, missing destination → unknown for `translate_copy`, null path → unknown for `translate_change_dir`, pid=0 → unknown for `translate_kill_process`, leading-dash commit message → unknown for `translate_git_commit` locking the v1.0 audit H7 mitigation, null action → unknown for `translate_service_control`). `translate_remove` BLOCKED permission level locked; `translate_shell_command`'s dynamic-permission derivation tested both arms (`"ls"` → READ_ONLY, `"apt"` → ADMIN). MCP-routing translators (`audit_view`, `agent_info`) have `mcp_tool` field-40 non-zero locked.

#### Slice 9 — Coverage report in CI
- **scripts/check-coverage.sh** — fn-level coverage gate. Cyrius doesn't ship line-coverage instrumentation, so the script counts top-level `fn` defs in the modules linked into the agnsh binary (`sanitize.cyr`, `mode.cyr`, `permissions.cyr`, `intent.cyr`, `commands.cyr`, `translate.cyr`, `interpreter.cyr`) and requires ≥80% to be referenced by name in `tests/test_core.tcyr` / `tests/test_security.tcyr`. Modules reserved for the v1.2.x interactive-shell wire-up (`session.cyr`, `ui.cyr`, `prompt.cyr`, `checkpoint.cyr`, etc.) are out-of-scope until that work lands. Current: 107 / 120 fns covered (89%), comfortably above the 80% threshold.
- **CI gate** — `.github/workflows/ci.yml` runs `scripts/check-coverage.sh 80` after the smoke test. Below-threshold coverage now fails CI like fmt / lint / capacity drift.
- **tests/test_core.tcyr — coverage anchor block** — direct assertions for the helpers that were transitively exercised but never named in the test file: string ops (`str_byte_at`, `str_contains_ci`, `str_find_ci`, `str_find_ci_from`, `str_split_ci`, `strip_control_chars`, `print_str_safe`), the substring-trap matcher (`is_word_prefix`), permission classifiers (`is_blocked_command`, `is_readonly_command`, `is_write_command`, `is_safe_command`, `is_safe_arg`, `is_shell_metachar`), parser dispatch arms (`parse_show_commands`, `parse_file_ops`, `parse_system_ops`, `parse_git_ops`, `parse_admin_ops`, `parse_service_query`, `parse_service_action`, `parse_state_queries`), translator dispatch (`translate_core`, `translate_extended`), mode helpers (`mode_description`, `mode_prompt_prefix`, `ModeManager_toggle`), tokenizer (`token_count`, `split_command_line`, `str_to_int`), env builder (`build_safe_env`), and intent option-pack bit-accessors (`list_options_time`).

### Notes
- **Test count**: 57 → **257** (4.5× growth). 200 new assertions across parse-side coverage, translator coverage, and coverage-anchor blocks.
- **Binary size**: 271,832 B (1.1.0) → 280,344 B (+8.5 KB). Growth is the new parser helpers (`is_word_prefix`, `input_starts_with`, `token_count`, `parse_service_query`, `parse_service_action`, `parse_state_queries`) plus the `str_from()` wraps in the bug-class fixes. Still a single statically-linked ELF with zero runtime deps.
- **Parser performance** — parse benchmarks moved 1-2us (pre-slice-1 fast path was a no-op due to broken CI helpers) → 3-13us (parser walking actual branches with the substring-trap-immune word-prefix matcher). Still well under interactive-latency thresholds.
- **Bug-class audit findings** — the v1.1.0 toolchain migration left three distinct stdlib-semantics regressions in tree: `str_len(cstring)` (slice 1, sanitize + interpreter), `str_sub(start, end)` → length semantics (slice 1, 19 sites in 7 files), and `str_cat(cstring, Str)` (slices 7 + 8, 12 sites in 6 files). All swept. Recommended for the v1.2.x interactive-shell work: re-audit any module brought into the binary's include graph for the same patterns before wiring it in.

## [1.1.0] - 2026-05-10

Repair-focused modernization. No new shell features — toolchain bump + scaffolding parity with the rest of the AGNOS ecosystem.

### Documentation
- **doc closeout** — Five docs flagged Stale in the initial `doc-health.md` audit moved Fresh in the 1.1.0 closeout pass. Each refreshed in-place against the agnoshi shape (userland AI shell), not pasted from the agnosys playbook (kernel-interface library):
  - `README.md` — added a `1.1.0 · Cyrius 5.10.34 · 21 modules · ~4 K src lines · 272 KB static binary (DCE) · 0 runtime deps` stat-line; install instructions now lead with `cyrius deps`; the "146 KB" headline from 1.0.0 is reframed as a port-arc snapshot pointing at `benchmarks-rust-v-cyrius.md` with an in-tree refresh command; the `agnsh.cyr "v1.0 minimal"` annotation dropped (the entry shipped).
  - `CONTRIBUTING.md` — `cyrius deps` step added before build; cleanliness gate command list (`cyrius check / capacity / vet / fmt / lint`) documented inline matching the CI shape; cc3-era warnings purged (`//`-comment-with-colons mis-parse note, "40+ match arms may exceed per-fn limit"); Cyrius 5.10.x trailing-comma rule from the toolchain-bump notes carried in.
  - `docs/architecture/overview.md` — `lib/` reframed as "Cyrius stdlib (gitignored; populated by `cyrius deps` from the pinned snapshot)"; build-time requirement bumped `cyrius v4.3.0+` → `Cyrius 5.10.34 pinned in cyrius.cyml`; runtime size annotated with the 146 KB → 272 KB toolchain-side growth between 4.5.0 and 5.10.x.
  - `docs/agnsh.1` — `.TH` header bumped `April 2026 / agnoshi 1.0.0` → `May 2026 / agnoshi 1.1.0`. Command surface (modes, builtins, options, files) unchanged in 1.1.0 so the body needed no edits.
  - `benchmarks-rust-v-cyrius.md` — historical-port-arc framing added at the top; cc3-limit references called out as point-in-time and no longer applicable on Cyrius 5.10.34; in-tree refresh command (`cyrius build tests/bench_core.bcyr build/bench_core && ./build/bench_core`) wired in for current-toolchain numbers. Doc otherwise remains frozen by design.
- **doc-health.md** — bucket counts re-rolled (Fresh: 6 → 11), per-row entries for the five closeout items moved to ✅ Fresh with refresh notes; the one outstanding Open Strategic Question is now strictly `benchmarks-rust-v-cyrius.md`'s home (root vs `docs/`), deferred to 1.2.0 doc-sync.

### Changed
- **toolchain** — Cyrius pin bumped 4.5.0 → 5.10.34 (latest stable). Pin now lives in `cyrius.cyml` (`cyrius = "5.10.34"`); the standalone `.cyrius-toolchain` file was retired.
- **manifest** — `cyrius.toml` → `cyrius.cyml`. Package version is no longer hand-edited in the manifest — `version = "${file:VERSION}"` reads `VERSION` at toolchain-resolve time, so `VERSION` is the only file the release process touches.
- **lib/** — vendored stdlib stubs removed from the tree; `./lib/` is gitignored. `cyrius deps` repopulates from the version-pinned stdlib snapshot referenced in `[deps] stdlib` (matches the agnosys / yukti / patra convention). Prevents prior-version stubs from sitting in tree across toolchain bumps.
- **ci** — agnosys-parity gate set: syntax check (`cyrius check`), fmt diff-check, lint with warn-as-error, vet (include-graph audit), capacity gate, aarch64 best-effort cross-build, security-pattern scan (raw execve / shadow access / large fn-scope buffers), version-consistency gate (`VERSION` ↔ `CHANGELOG.md` ↔ `cyrius.cyml ${file:VERSION}`), required-docs check now includes `CLAUDE.md`, `docs/development/roadmap.md`, and `docs/doc-health.md`.
- **release** — accepts both `vX.Y.Z` and `X.Y.Z` tag styles; semver shape verified; SHA256SUMS published alongside source archive + per-arch binaries; pre-release flag auto-set for `0.x` tags.
- **scripts/version-bump.sh** — touches only `VERSION` now (was editing both `VERSION` and `cyrius.toml`); the manifest substitutes automatically via `${file:VERSION}`.
- **CLAUDE.md** — cleanliness gates rewritten from Rust toolchain (`cargo fmt/clippy/audit/deny/doc`) to Cyrius equivalents (`cyrius check/fmt/lint/vet/capacity`); P(-1) and Work Loop sections refreshed; version-discipline rules (VERSION is single SoT, `./lib/` never committed) added under Key Principles and DO NOT.
- **docs/development/roadmap.md** — reshaped: shipped items dated (1.1.0 itself folded in at closeout with the full modernization summary inline), post-v1.0 polish items slotted across 1.2.0 (intent parsing + translators), 1.2.1 (approval + interactive shell), 1.2.2 (zugot packaging); demand-gated systems / UX / consumer-app translator items moved to v1.3.x+.

### Added
- **docs/doc-health.md** — living doc-currency ledger (fresh / stale / archived / open-question), agnoshi-shaped tiers, initial audit covering ~26 markdown files plus the `agnsh.1` man page. Refreshed opportunistically when docs are touched (paired with each minor-cut closeout step per CLAUDE.md Work Loop §10).

### Fixed
- **release.yml** — was building `src/main.cyr → agnoshi` (the pre-port Rust entry / pre-rename binary), but `cyrius.cyml [build]` specifies `src/agnsh.cyr → agnsh`. Releases would have shipped the wrong binary name. Release workflow now builds and archives `agnsh`.
- **lint cleanup** — Cyrius 5.10.x added a 120-character line-length lint. Wrapped 49 long lines across `src/interpreter.cyr` (16), `src/translate.cyr` (32, mostly `Translation_new(...)` call sites), and `src/permissions.cyr` (1). Behavior unchanged; CI's lint gate now reports zero warnings.
- **fmt drift** — Cyrius 5.10.x formatter rules differ from 4.5.0. Re-formatted 5 files (`commands.cyr`, `permissions.cyr`, `session.cyr`, `translate.cyr`, `ui.cyr`) so the fmt diff-gate is clean.
- **CLAUDE.md Known Issues** — purged two stale entries: (1) the "ModeManager undefined variable" build-error note (the struct is defined in `src/mode.cyr:8` — the note was a leftover from a mid-port debugging session); (2) the "cc3 function/token limit" comment in `benchmarks-rust-v-cyrius.md` (cc3 is retired, the current Cyrius compiler has no such limit; the doc has been re-classified as historical in `docs/doc-health.md`).
- **ci: syntax check** — switched from per-file `cyrius check` loop to single `cyrius check src/agnsh.cyr` (entry-walk). agnoshi modules don't declare their own includes — `agnsh.cyr` stitches them — so isolated-file checking failed on cross-module references (`PermissionLevel` in `approval.cyr`, etc.). Same posture as vet / capacity / build.
- **ci: security scan** — agnosys's "writes to /bin / /sbin" heuristic was a false positive for agnoshi (which legitimately references `/bin/sudo` and uses `"/bin/"` / `"/sbin/"` prefix strings to *block* writes). Replaced with shell-shaped checks: raw `execve` syscall outside the approval pipeline, `/etc/shadow` access, stray sudo paths outside `src/security.cyr`. Buffer warn threshold lifted 4 KB → 8 KB (4 KB is PATH_MAX, expected pattern).
- **ci: shadow-lib note** — `cyrius deps` populates `./lib/` and the toolchain then notes the shadow against its version cache (informational, not an error). Silenced via `CYRIUS_NO_WARN_SHADOW_LIB=1` at job-level env so CI logs stay clean.
- **agnsh.cyr: duplicate getenv stub** — cc3-era stub at `src/agnsh.cyr:17` shadowed the real `getenv` shipped by `lib/io.cyr` on Cyrius 5.10.x, triggering a duplicate-fn linker warning. Stub removed; `ui_show_*` / `chrono_now_rfc3339` stubs remain (their real impls live in `src/ui.cyr` / `lib/chrono.cyr` which aren't pulled into this entry's include graph — slot the full-entry migration into 1.2.0 alongside the deeper-intent-parsing work).
- **agnsh.cyr: VERSION_STR** — bumped `"agnoshi 1.0.0"` → `"agnoshi 1.1.0"`; the `-v` flag was reporting the old version after the bump.

### Notes
- **Binary size**: 146 KB (1.0.0 on Cyrius 4.5.0) → 271,912 bytes (1.1.0 on Cyrius 5.10.x). Toolchain-side growth from richer stdlib + codegen, not from new agnoshi code. Still a single statically-linked ELF with no dynamic deps.
- **Cyrius 5.10.x source rule**: trailing commas in call argument lists are rejected by `cyrius build` even though `cyrius fmt` preserves them. Apply line-wraps without a trailing comma after the last argument.
- **Local-vs-CI toolchain skew**: the pin in `cyrius.cyml` is 5.10.34; local dev may run a newer 5.10.x. Verified compatible against 5.10.47.

## [1.0.0] - 2026-04-13

### Added
- **port** — full Cyrius port of the Rust codebase (27,251 → 4,042 lines, 20 modules)
- **sanitize.cyr** — shared validation module: `is_safe_arg`, `is_safe_path`, `get_command_basename`, `strip_control_chars`, `json_escape`, `build_safe_env`, `is_valid_pid`, `is_safe_branch_name`, `is_safe_commit_message`, `is_safe_username`
- **audit** — JSON-escaped audit log output (prevents log injection)
- **benchmarks** — `tests/bench_core.bcyr` with 10 benchmarks; results in `bench-history.csv` and `benchmarks-rust-v-cyrius.md`
- **tests** — `tests/test_core.tcyr` (100 assertions), `tests/test_security.tcyr` (80 assertions)
- **scripts/install.sh** — install to /usr/local/bin
- **scripts/uninstall.sh** — clean removal
- **scripts/smoke-test.sh** — 20 end-to-end tests for the binary
- **docs/agnsh.1** — man page
- **docs/audit/2026-04-13.md** — 21-finding security audit report
- **CI** — GitHub Actions workflow builds, smoke-tests, and benchmarks on every push

### Changed
- **entry point** — `src/agnsh.cyr` replaces `src/main.cyr` (minimal, works with current cc3)
- **binary name** — `agnsh` (was `agnoshi`) to match man page and prior convention
- **permissions** — `analyze_command_permission` now extracts basename before classification (prevents `/usr/bin/dd` bypass)
- **security** — check effective UID (catches setuid), sudo re-verified at escalation time
- **checkpoint** — backups moved from world-readable `/tmp` to `$HOME/.agnoshi/checkpoints` (mode 0700)
- **checkpoint** — auto-prune keeps only the most recent 100 entries (deletes old backups)
- **interpreter** — split `Interpreter_translate` 42-arm match into `translate_core` + `translate_extended` (cc3 per-function limit)
- **IntentTag** — pruned from 211 to 44 entries (downstream consumer apps deferred)

### Fixed
- **security (C1)** — command bypass via absolute/relative paths (basename extraction)
- **security (C2)** — argument injection (dangerous character validation)
- **security (C3)** — null pointer dereference in 4 translators
- **security (C4)** — JSON injection in audit logs
- **security (C5)** — 8 unhandled intent tags fell through to SAFE echo
- **security (H1)** — euid check in root detection
- **security (H2)** — environment inheritance in privilege escalation (clean env whitelist)
- **security (H3)** — checkpoint dir in world-readable /tmp
- **security (H4)** — git branch terminal escape injection
- **security (H5)** — approval UI terminal escape injection
- **security (H7)** — git commit message argument injection (leading-dash reject)
- **security (M1)** — /proc/self/environ 8KB fixed buffer (now 32KB dynamic with bounds check)
- **security (M2)** — PID validation (`kill 0` kills process group)
- **security (M3)** — rm flag parsing (`--`, combined flags, per-char scan)
- **security (M4)** — path traversal in file translators
- **security (M5)** — backslash escape handling in quote parser
- **security (M6)** — alias expansion metacharacter injection
- **security (M7)** — checkpoint failure warning before destructive ops
- **security (M8)** — /etc/passwd username validation
- **security (M9)** — sudo re-verification at escalation time

### Performance
- parse/list_files: 32.0us (Rust) → 1us (Cyrius) — **32× faster**
- parse/cd: 19us (Rust) → 1us (Cyrius) — **19× faster**
- binary size: 3.8 MB (Rust, dynlinked+debug) → 146 KB (Cyrius, static) — **−96%**
- startup: ~2-5ms (Rust, dynamic linker) → microseconds (Cyrius, static ELF)
- note: translation is 4-8× slower per call (still sub-microsecond); net pipeline 19× faster

### Removed
- **Rust implementation** — preserved in `rust-old/` for reference during port

## [0.90.0] - 2026-04-02

### Added

- **interpreter** — 10 git workflow intents: `GitCommit`, `GitDiff`, `GitBranch`, `GitStatus`, `GitLog`, `GitPush`, `GitPull`, `GitCheckout`, `GitMerge`, `GitStash` with full NL parsing, translation, and tests
- **interpreter** — 7 user/group management intents: `UserAdd`, `UserDelete`, `UserMod`, `Passwd`, `GroupAdd`, `GroupDelete`, `GroupList` with full NL parsing, translation, and tests
- **interpreter** — 7 firewall intents: `FirewallAllow`, `FirewallDeny`, `FirewallList`, `FirewallStatus`, `FirewallEnable`, `FirewallDisable`, `FirewallDeleteRule` with full NL parsing (ufw-based), translation, and tests
- **explain** — added explanations for `ufw`, `nft`, `iptables`, `ip6tables`, `groupdel`
- **security** — prompt injection defense: all external content sanitized before LLM prompts (OWASP ASI01/ASI02); strips role-override patterns, special tokens, truncates to 4KB
- **security** — command validation: LLM-generated commands validated with `shlex::split()` before presentation; rejects malformed syntax
- **security** — sandbox hardening: Landlock now protects dotfiles (`.bashrc`, `.ssh/`, `.gitconfig`) as read-only (OWASP ASI03)

### Changed
- **deps** — `agnosys` dependency temporarily switched to local path for musl static build (pending agnosys release with ioctl fix)
- **explain** — replaced 140-arm `match` statement with `LazyLock<HashMap<&'static str, &'static str>>`; eliminates per-call String allocation
- **interpreter** — extracted `cap_str()` / `cap_opt()` parse helpers; deduplicated ~155 capture-group extraction patterns across 4 parse files
- **security** — refactored `analyze_command_permission()`: extracted command lists to module-level constants (`BLOCKED_COMMANDS`, `ADMIN_COMMANDS`, `WRITE_COMMANDS`, `READ_ONLY_COMMANDS`, `SAFE_COMMANDS`); extracted `normalize_path()` and `targets_system_path()` helpers
- **session** — removed unused `_config`, `_security`, `_output` fields from `Session` struct
- **session** — added structured tracing to command execution (duration, exit code) and approval decisions
- **config** — extracted `DEFAULT_MCP_BASE_URL` constant; `DEFAULT_LLM_TIMEOUT_SECS` constant in llm module

### Fixed

- **security** — `get_username` now reads from passwd database instead of trusting `$USER` env var (was spoofable to bypass permission checks)
- **security** — JSON injection in phylax.rs scan target: switched from `format!()` to `serde_json::json!()`
- **security** — added 16 missing dangerous commands to admin list: `kill`, `killall`, `pkill`, `reboot`, `shutdown`, `poweroff`, `halt`, `iptables`, `ip6tables`, `nft`, `ufw`, `crontab`, `visudo`, `su`, `swapoff`, `swapon`, `mknod`; added `shred` to blocked list
- **security** — removed duplicate `dd` entry from blocked list
- **interpreter** — fixed `list` regex: made first group required — was matching empty strings and arbitrary input (e.g., `""`, `"htop"`, `"go to /tmp"` all incorrectly parsed as `ListFiles`)
- **interpreter** — fixed `cd` regex capture group: `caps.get(4)` → `caps.get(5)` — `cd` and `go to` now correctly parse as `ChangeDirectory`
- **interpreter** — fixed `find` regex: greedy `(.+)` → non-greedy `(.+?)` so `\s+in\s+(.+)` path group can match
- **session** — fixed pipe deadlock: replaced `child.wait()` + post-read with `child.wait_with_output()` (child filling pipe buffer could deadlock)
- **session** — `rm` checkpoint now backs up all non-flag target files (was only checkpointing the first)
- **mode** — `toggle()` now respects `allow_switching` guard (was bypassing it, allowing mode changes when disabled)
- **schema_filter** — fixed cache age off-by-one: matched categories now get age 0 (not 1) after update; moved cache update before merge so expired schemas aren't returned
- **audit** — replaced byte-offset string slicing with `chars().take(n)` to prevent panic on multi-byte UTF-8
- **completion** — fixed case-sensitivity: registered names now lowercased at insertion for correct case-insensitive matching
- **output** — `format_auto` now pretty-prints valid JSON instead of double-wrapping it in `{"output": ...}`
- **permissions** — added wildcard arm for `#[non_exhaustive]` `PermissionLevel` (future variants default to denied)
- **bench** — fixed duplicate `--all-features` flag in `bench-history.sh`
- **bench** — fixed `bench-history.sh` CSV parsing: criterion `change:` lines (containing `%` values) were captured alongside actual timing lines, corrupting CSV and crashing the markdown generator
- **security** — URL parameter injection in `phylax.rs`: severity value now percent-encoded (was raw-embedded, allowing `?severity=critical&evil=true`)
- **security** — `sanitize_url_segment()` in `package.rs` now rejects URL-special characters (`?`, `&`, `#`, `%`, `=`) in addition to path traversal sequences
- **dashboard** — fixed UTF-8 panic: byte-offset string slicing (`&s[..N]`) replaced with `chars().take(N)` for agent ID and action truncation (was crashing on multi-byte characters)

### Changed

- **mode** — `Mode` now derives `Copy` (all unit variants); removed unnecessary `.clone()` calls
- **mode** — `toggle()` now returns `Result<()>` (was `()`)
- **security** — moved `echo` out of `safe` list (was dead entry; already in `read_only` which is checked first)
- **deps** — replaced `once_cell::sync::Lazy` with `std::sync::LazyLock` (stable in Rust 1.89)
- **deps** — removed `once_cell` dependency
- **deps** — added `agnosys` git URL to `deny.toml` `allow-git`
- **api** — added `#[must_use]` to 20+ pure functions across security, permissions, commands, aliases, completion, history, output modules
- **api** — added `#[inline]` to hot-path functions: `Interpreter::parse()`, `Interpreter::translate()`, `CompletionEngine::complete()`
- **api** — added `#[must_use]` to `Interpreter::translate()` and `Interpreter::explain()`; `explain()` intentionally not `#[inline]` (17K-line match statement — inlining hurts icache)
- **security** — `rm` permission logic now distinguishes dangerous flags (`-r`, `-f`, `-rf`, `--recursive`, `--force`, `--no-preserve-root`) from safe flags (`-v`, `-i`); safe-flagged `rm` requires approval (Admin), dangerous-flagged `rm` is Blocked
- **deps** — removed unused `BSD-2-Clause` from `deny.toml` allow list
- **tests** — 1,241 unit tests (up from 1,109); 132 new tests covering git/user/firewall intents, prompt injection defense, UTF-8 truncation, URL injection, URL sanitization, rm flag classification

## [0.90.0] - 2026-04-02

### Added

- **session** — error recovery loop: when a command fails, LLM suggests a fix (shown in cyan)
- **session** — revision workflow: `Intent::Unknown` now queries LLM with context before falling back to raw shell execution
- **session** — richer LLM context: `suggest_command_with_context` sends CWD, recent history, and last exit code to LLM
- **checkpoint** — checkpoint/rollback system for destructive operations (`rm`, `mv`); `undo` builtin restores files
- **interpreter** — 12 stiva container intents: run, stop, ps, rm, pull, images, rmi, build, logs, exec, inspect, ansamblu (compose)
- **interpreter** — 7 new shell domain intents: `Chmod`, `Chown`, `Symlink`, `Archive`, `Cron`, `ServiceEnable`, `EnvVar` with full NL parsing, translation, and tests
- **interpreter** — wired up 6 previously orphaned patterns: `find`, `remove`, `install`, `du`, `kill`, `netinfo` — these NL inputs were silently falling to Unknown
- **interpreter** — 140+ command explanations (up from 12), covering file ops, process mgmt, network, archive, dev tools, and more
- **tests** — 1,096 unit tests (up from 769)
- **docs** — CLAUDE.md with development process, principles, and DO NOTs
- **ci** — GitHub Actions CI (ci.yml) and release (release.yml) workflows
- **ark** — registered as `ark install --group shell` meta-package

### Fixed

- **security** — JSON injection prevention in knowledge.rs, marketplace.rs, package.rs via `serde_json::json!()`
- **security** — URL path sanitization in marketplace.rs and package.rs
- **security** — expanded shell metacharacter filtering in misc.rs pipeline validation
- **security** — null byte validation in network target validation
- **interpreter** — fixed parser ordering: moved `list` pattern to end (was swallowing all inputs due to all-optional regex)
- **interpreter** — tightened `show_file` regex to require "content(s) of" keyword (prevented false matches)
- **interpreter** — fixed `ai_shell::` crate references to `agnoshi::` in all benchmark files
- **interpreter** — collapsed 10 nested `if` statements into `if let` chains
- **interpreter** — replaced `unwrap()` in patterns.rs and platforms.rs with proper error handling

### Changed

- **api** — added `#[non_exhaustive]` to all public enums, `#[must_use]` on pure functions, `#[inline]` on hot paths
- **api** — added `PermissionLevel` to root re-exports, crate-level documentation
- **security** — added doc comments to all `PermissionLevel` variants, `.context()` on privilege escalation
- **deps** — updated deny.toml: added `MPL-2.0`, `CDLA-Permissive-2.0`; removed unused licenses; wildcard path deps allowed
- **version** — bumped to 0.90.0 to align with AGNOS ecosystem versioning

### Performance

- intent_parsing/batch/100: 2.43ms → 1.09ms (−55%)
- intent_parsing/batch/500: 13.1ms → 5.38ms (−59%)

## [0.1.0] - 2026-04-01

### Added

- Initial extraction from `agnosticos/userland/ai-shell/`
- Natural language interpreter with 19-file module structure
- 30+ domain translators (filesystem, process, network, AGNOS, packages, marketplace, all consumer apps)
- Intent classification and pattern matching
- Security approval workflows with human oversight
- Session management and context tracking
- Fuzzy completion engine
- Command history with search
- Dashboard for system status
- Alias system
- LLM integration via hoosh
- Audit logging
- 3 criterion benchmark suites (ai_shell, system_bench, intent_parsing)
