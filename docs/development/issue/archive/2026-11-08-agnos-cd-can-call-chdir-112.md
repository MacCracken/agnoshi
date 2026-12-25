# agnsh's `cd` can call the kernel's `chdir`#112 on agnos, and `cwd.cyr`'s trap note no longer holds

- **Filed**: 2026-11-08
- **Repo**: agnoshi
- **agnoshi**: 2.2.x (`src/cwd.cyr`, `src/run_agnos.cyr` `sh_build_env_blob`)
- **Found by**: agnos 1.57.18 (issue `2026-11-06-a-relative-path-has-no-working-directory`, operator ruling 2026-11-08)
- **Status**: ✅ **RESOLVED in agnoshi 2.2.1 (2026-12-24)** — all three points of the ask (§ Resolution), with cyrius 6.7.24,
  whose `sys_chdir` and `sys_getcwd` reach #112 and #113. It was not only a simplification: a program could run in `/`.

## What changed in agnos

agnos 1.57.18 keeps a **working directory per process** and resolves **every relative path every syscall takes**
from it (`open`, `stat`, `mkdir`, `rename`, `readdir`, …, and the program path of `spawn_path`#43 / `execwait`#37 —
as `execve` does, with no `PATH` search). Two new calls (agnos `docs/development/agnos-userland-abi.md` § 3.2):

- **`chdir`#112(path, pathlen) → 0 / -1** — the cwd becomes the cleaned absolute form of `path` (a relative one joined
  to the current cwd; `.`, `..`, `//` cleaned LEXICALLY, `..` never above `/`, no trailing `/`) when it names an
  existing directory. A final symlink is followed for the check and the link's path is kept — your `cwd_normalize`'s
  logical semantics exactly. -1 leaves the cwd unchanged.
- **`getcwd`#113(buf, cap) → length / -1** — the cwd and a NUL; the length does not count the NUL; `cap < length + 1`
  is -1 with nothing written.

A child **inherits** its creator's cwd (#3/#43/#37/#96), and a #43/#37 child is **seeded from a valid `PWD=`** in the
env blob it is given. `sh_build_env_blob` always exports `PWD=<cwd_get()>`, so **agnsh's children already start in
agnsh's directory on 1.57.18 with no agnsh change** — and kriya / owl, which do not read `$PWD`, now resolve a typed
`ls notes` against it (`/proj/notes`, not `/notes`).

## The ask

1. **`cd` on agnos calls `chdir`#112** after it has computed and checked its target (`cwd_join` → `syscall(112, t,
   strlen(t), 0, 0)`), and keeps `g_cwd` only as the logical spelling it prints (or drops it and asks `getcwd`#113).
   Then agnsh's OWN relative paths (a `>` target, a translation's paths, `cd -`) and its children's agree by
   construction, instead of by the PWD seed alone. A `cd` the kernel refuses (-1: missing, not a directory, over 4095
   bytes) should fail the builtin, as on Linux.
2. **`cwd.cyr`'s header** says "agnos: there is no cwd syscall, and none is to be added — 'CWD is userland-owned' …
   a relative name is rooted at /" and "kriya and owl do not read `$PWD` … a typed `ls notes` still means /notes".
   Both are false from agnos 1.57.18; the ABI paragraph they quote now states the reverse.
3. **Optional:** `cwd_get()` on agnos can seed from `getcwd`#113 rather than `$PWD` (the kernel seeded agnsh's cwd
   from the same `PWD=` kybernet passed, so the two agree at start).

## How to tell which kernel you are on

`syscall(113, buf, 4096, 0, 0)` answers ≥ 1 on agnos ≥ 1.57.18 and -1 before. On an older kernel keep today's
behaviour (track the cwd in userland, pass absolute paths).

## Self-proving check (agnos 1.57.18, agnsh as built today)

```
agnsh$ mkdir /proj && echo PROJ > /proj/f && echo ROOT > /f
agnsh$ cd /proj
agnsh$ cat f                # any program given a relative operand: PROJ on 1.57.18 (the seeded child resolves
                            # "f" from /proj), ROOT on 1.57.17 (the kernel rooted it at /)
```

With the ask applied, `agnsh -c 'cd /proj; pwd'` and a child's `getcwd`#113 print the same string.

## Related

- agnos `scripts/smoke/cwd-smoke.sh` (`tests/cwd/cwdx.cyr`) — the gate for #112/#113, the seed and the ingress.
- cyrius `docs/development/issues/2026-11-08-agnos-sys-chdir-getcwd-112-113-peer.md` — `sys_chdir` answers -38 on
  agnos until the peer maps it to #112 (agnsh can use the raw number meanwhile, as it does for #37 and #43).

## Resolution (agnoshi 2.2.1)

1. **`cd` is `sys_chdir`** (`sh_cd`, `src/cwd.cyr`), with the absolute target agnsh computed. `cwd_agnos_moves` reads its
   answer: 0 is a move, -38 is a kernel before 1.57.18, where agnsh checks the target itself as before, and anything else
   is a refusal, which fails the builtin and moves nothing. The raw number was not needed: cyrius 6.7.22 maps the wrapper.
2. **The header, and every other comment and doc that said it**, is corrected: `cwd.cyr`, `translate.cyr`, `checkpoint.cyr`,
   `run_agnos.cyr`, `session.cyr`, the man page, ADR-012 (amended), the roadmap.
3. **agnsh starts in `sys_getcwd`'s directory** (`cwd_agnos_start`), then `$PWD`, then `/`. `g_cwd` stays: it is what agnsh
   prints and resolves its own paths against, and all there is on an older kernel.

**What was wrong before.** agnsh's own kernel directory stayed at `/`, so a program was in the right place only while the
`PWD=` it was given named a directory. In QEMU, agnos 1.58.2:

| | 2.2.0 | 2.2.1 |
|---|---|---|
| `getcwd` in a child, after the working directory is removed | `/` | the removed directory |
| `owl -p inside.txt` there, with an `/inside.txt` on the disk | prints `/inside.txt` | finds nothing |
| `getcwd` in a child, from a working directory 1,205 bytes long | `/` | that directory |
| `owl -p inside.txt` there | prints `/inside.txt` | finds nothing |

**Gate.** `scripts/agnos-qemu-test.py` § 1c asks a child for its `getcwd` after a `cd`, after two refused ones and after the
working directory is removed, and types two programs with a relative operand. Against the 2.2.0 build it fails on the
removed directory, both ways. The 1,205-byte path was checked by hand. `tests/test_core.tcyr` holds the two helpers.
