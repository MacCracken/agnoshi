# agnsh can hand its prompt to a program: `$AGNOSHI_PROMPT_CMD`, the contract commandress waits on

- **Filed**: 2026-12-21
- **Repo**: agnoshi
- **agnoshi**: 2.2.0 (`src/agnsh.cyr` `interactive_loop`, `src/run_host.cyr`, `src/run_agnos.cyr`)
- **Found by**: commandress 1.8.0's roadmap review
- **Status**: 🟡 OPEN. A feature request: nothing is broken. commandress is waiting on it. It was built to be agnsh's prompt
  and is used from zsh and bash today, and agnsh is the one shell it does not run in.
- **2026-12-24** (2.2.1): still waiting on commandress. 1.8.0 is its latest release, and no code in it reads
  `AGNOSHI_MODE`. The cyrius 6.7.24 pin changes nothing here: `exec_capture_status` still passes no environment, and
  `proc_set_timeout_ms` is still host-only.

## What it would give agnsh

agnsh prints its mode and ` > `. commandress (`cmdrs`) prints one configurable prompt from the environment: the
directory, the branch, the last exit status, the time, language versions. It holds no state, always exits 0 and starts
in about half a millisecond on Linux.

The contract is five points, written out in commandress's `adapters/agnoshi.sh`, and is commandress's alone until
agnoshi agrees to it. Nothing uses it yet, so if something in it does not suit agnsh, say so here and it can change.

## The ask

In `interactive_loop`, where the prompt is printed:

1. **Keep the status of the last line.** Everything the loop calls returns one already and the loop drops it: `sh_cd`,
   `sh_pwd`, `nl_undo`, `sh_run_program`, the pipeline, redirect and bareword launchers, and `nl_run_interactive`. A blank
   line should leave it alone.
2. **When `$AGNOSHI_PROMPT_CMD` is set and not empty, run it, and print what it writes to stdout as the whole prompt.** It
   is a program's name or path, with no arguments, looked up as a bareword is. Pass agnsh's own environment plus:
   - `AGNOSHI_LAST_EXIT=<status>`
   - `AGNOSHI_MODE=<mode>`: `auto`, `assist`, `human` or `strict`, the names `mode_from_name` takes. Read it fresh for
     each prompt, so that `mode strict` shows on the next one.
3. **Otherwise print today's prompt.** The same when the command is not found, exits non-zero, is killed, or prints
   nothing. A broken prompt command must not leave a shell with no prompt.
4. **On agnos, somewhere to set it.** By `sh_build_env_blob`'s comment agnsh starts there with only `HOME=/` and `PWD=/`.
   `.agnshrc` (roadmap 2.2.x) would do, if it may set an environment variable. Linux does not need this.

## Decided: agnsh passes the mode, and `cmdrs` shows it

The user's ruling, 2026-12-21. agnsh does not print its prefix when a prompt command is in charge. It says which mode it
is in, and `cmdrs` draws that as part of the prompt.

**So this has to wait for commandress.** No `cmdrs` released so far, 1.8.0 included, reads `AGNOSHI_MODE`. With one of those
the mode would be on no prompt at all, and the loop's own comment asks that the user "always knows the AI-autonomy level
before typing". It is on commandress's roadmap, as work it can do now. This issue will name the release that has it.

Today's prompt, the one agnsh falls back to, keeps the prefix as it is.

## Things to watch

- **Do not launch it through `sh_run_program`, or a bareword launcher.** Those ask for confirmation in HUMAN and STRICT
  mode, write `launched` and outcome records to the audit log, and print `run: exit N`. All of that would happen on every
  prompt. It needs its own path: the lookup, then the spawn.
- **Capture and environment together.** The stdlib's `exec_capture_status` captures but passes no environment, on Linux and
  on agnos, and `exec_env` passes one but does not capture. `host_exec` plus a pipe covers Linux. On agnos the parts are
  `sh_pipe`, `sh_exec_redirect` and the spawn that `sh_run_pipeline` already uses, with the read done before the reap.
- **agnos takes 16 environment entries and 1,024 bytes.** `sh_build_env_blob` keeps 14 for the inherited ones and 2 for
  `PWD` and `OLDPWD`, so `AGNOSHI_LAST_EXIT` and `AGNOSHI_MODE` need two of the 14. `PWD` matters: it is what seeds the child's directory.
- **Print the bytes as they are.** No expansion of any kind: they can hold a branch or directory name that a repository
  chose. commandress strips control bytes and bidi characters, and leaves only its own colour codes.
- **Give the child `/dev/null` as stdin**, so that no prompt command can swallow what the user is typing ahead. Leave stderr
  alone: `cmdrs` reports config mistakes there.
- **A time limit on Linux**, where `proc_set_timeout_ms` exists. `cmdrs` bounds what it runs itself, but the variable can
  name any program.
- **The line editor (roadmap 2.2.x) will have to measure this prompt**, not counting the colour codes, and it may hold a
  newline.
- **Roadmap 2.2.x, the git branch in the prompt, overlaps.** On Linux commandress's `vcs` segment shows the branch through
  `sit`. On agnos it shows nothing yet, so that slot is still worth having there.

## Self-proving check (Linux)

With a `cmdrs` that reads `AGNOSHI_MODE`. How it draws the mode is commandress's to choose; `[ASSIST]` stands in here.

```
$ AGNOSHI_PROMPT_CMD=cmdrs agnsh
[ASSIST] ~ $ false
run: exit 1            # or nothing, as the launcher does today
[ASSIST] ~ [1] $ true
[ASSIST] ~ $ mode strict
[STRICT] ~ $           # no "run cmdrs?" question, and nothing about cmdrs in the audit log
$ AGNOSHI_PROMPT_CMD=/nonexistent agnsh
[ASSIST] >
```

## On agnos

`cmdrs` has run there under agnsh 2.2.0 on kernel 1.58.2, typed by hand, through 1.8.0: commandress's
`scripts/agnos-boot-check.py` boots it and reads the prompt, 30 of 30 checks. The `cmdrs` in the agnos rootfs is 1.1.8,
which shows no directory and no mode. The image wants a rebuild from the commandress release that shows the mode
(`agnos/scripts/burn/stage-tools.sh` builds it).

## Related

- commandress `adapters/agnoshi.sh` (the contract), `docs/development/roadmap.md` (what waits on this).
- `archive/2026-11-08-agnos-cd-can-call-chdir-112.md`, here, closed in 2.2.1: not needed for this. commandress asks the kernel for the directory,
  which is seeded from the `PWD=` agnsh already passes.
