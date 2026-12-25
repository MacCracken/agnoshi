# Server Hardening with agnsh

> # ⛔ DO NOT DEPLOY THIS AS WRITTEN — IT DESCRIBES A SHELL THAT DOES NOT EXIST YET
>
> This guide was written against an intended design, not the shipped binary.
> Verified against **2.2.1**, the following load-bearing claims below are FALSE:
>
> | The guide says | Reality |
> |---|---|
> | `agnsh --strict` as a login shell | **`--strict` is not a flag.** It prints usage and exits **1**, so as a login shell the session ends at once. The flag is `--mode strict`. |
> | `/etc/agnoshi/agnsh.conf` configures it | **No config file is read at all** — no path, no parser, nothing in `src/`. |
> | Checkpoint makes destructive ops reversible | **Only the AI's.** Since 2.1.3 an approved natural-language remove or move is checkpointed first, and since 2.1.4 `undo` puts it back. A typed shell line (`rm`, `run …`) is never checkpointed, and neither is `cp` onto an existing file. |
> | Restricted mode blocks privilege escalation | **No `--restricted` flag** (it prints usage and exits 1). The one restriction that exists is automatic (2.0.2): agnsh running as root runs no natural-language line, so it never escalates. Escalation itself exists since 2.1.3: an approved ADMIN natural-language line runs as `sudo -n`. |
>
> **What IS true and useful today**:
> - permission classification with basename extraction, and argument and path sanitization;
> - `--mode strict`: every launch confirms (`[y/N]`, since 2.0.0), and since 2.1.3 every
>   natural-language line that changes something asks for approval;
> - a complete audit trail of every classification, approval, launch and refusal, JSON-escaped and
>   UTF-8 validated.
>
> It is still **not** a sandbox.
>
> Treat this document as a design target, not as deployment instructions.

This guide demonstrates using agnsh as the default shell on a hardened
Linux server.

## Deployment Model

```
[ops user via SSH]
     |
     v
/usr/local/bin/agnsh --strict   (set as login shell)
     |
     v
Every command -> Intent classified -> risk REPORTED -> Audit logged
                                      (strict confirms every launch; see the banner)
```

## Install as Login Shell

### 1. Install agnsh system-wide

```bash
sudo sh scripts/install.sh
```

### 2. Add to /etc/shells

```bash
echo /usr/local/bin/agnsh | sudo tee -a /etc/shells
```

### 3. Change login shell for the ops user

```bash
sudo chsh -s /usr/local/bin/agnsh opsuser
```

### 4. Configure strict mode by default — ⛔ NOT IMPLEMENTED

agnsh reads **no configuration file**. There is no `/etc/agnoshi/`, no parser,
and no path lookup anywhere in `src/`. Mode is selected per-invocation with
`--mode <name>` or interactively with `mode <name>`. The block below is a design
sketch for a future `.agnshrc`-style config (roadmap 2.2.x — `.agnshrc`):

```toml
default_mode = "strict"
auto_approve_low = false
approval_timeout = 300
audit_log = "/var/log/agnoshi/audit.log"
history_size = 10000
```

### 5. Set up centralized audit — ⛔ NOT IMPLEMENTED

The audit log is `~/.agnsh_audit.log`, and no setting moves it. The folder below, and the
review commands further down that read it, need the `audit_log` setting of step 4.

```bash
# Ensure audit dir exists and is writable only by authorized users
sudo mkdir -p /var/log/agnoshi
sudo chown opsuser:adm /var/log/agnoshi
sudo chmod 750 /var/log/agnoshi

# Rotate daily
cat > /etc/logrotate.d/agnoshi <<EOF
/var/log/agnoshi/audit.log {
    daily
    rotate 90
    compress
    delaycompress
    missingok
    notifempty
    create 0640 opsuser adm
}
EOF
```

## Approval Workflow

A natural-language line that changes something asks before it runs, in every mode, and
runs only on a `y` (2.1.3, [ADR-011](../adr/011-approval-gated-exec.md)). `strict` adds a
confirmation before **every other launch**: a typed program, `run`, or a natural-language
line that only reads. Each line asks once. From the 2.2.1 binary:

```
[ASSIST] > mode strict
Mode -> STRICT
[STRICT] > restart nginx
Intent: 18  Command: systemctl
  Risk: [HIGH]
  Approval required -- asks before it runs
  ⚠ [HIGH] approve: /usr/bin/sudo -n /usr/bin/systemctl restart nginx ? [y/N] n
  (declined)
[STRICT] > show disk usage
Intent: 13  Command: df
  Risk: [LOW]
  ⚠ run /usr/bin/df -h ? [y/N] n
  (aborted)
```

- **A `y` runs the line as shown.** `sudo -n` never asks for a password: where sudo needs
  one, the command fails and its audit record says `failed`.
- **A declined prompt** is recorded as `denied`, and one that nobody answers in 300 seconds
  as `timed_out`, both with `"approved":0`.

## Audit Review

Daily review with a shell helper:

```bash
#!/bin/sh
# ~/bin/agnsh-review
YESTERDAY=$(date -d yesterday +%Y-%m-%d)
echo "=== Actions on $YESTERDAY ==="
jq -c "select(.timestamp | startswith(\"$YESTERDAY\"))" /var/log/agnoshi/audit.log.1 | \
    jq -r '[.timestamp, .user, (.approved|tostring), .action, .input] | @tsv'
```

Weekly anomaly check:

```bash
# Any BLOCKED attempts?
jq -c 'select(.result | contains("blocked"))' /var/log/agnoshi/audit.log
# Any denials? (`approved` alone is 0 on every line that had to ask, approved or not)
jq -c 'select(.result == "denied" or .result == "timed_out")' /var/log/agnoshi/audit.log
```

## Restricted Mode for Untrusted Users

For users who should not have privilege escalation at all:

```bash
# Force restricted mode via login wrapper
cat > /usr/local/bin/agnsh-restricted <<'EOF'
#!/bin/sh
exec /usr/local/bin/agnsh --restricted --strict "$@"
EOF
sudo chmod 755 /usr/local/bin/agnsh-restricted
sudo chsh -s /usr/local/bin/agnsh-restricted contractor
```

⚠ `--restricted` is **not a flag**: the wrapper above prints usage and exits 1,
which as a login shell ends the session at once. What exists since 2.0.2 is
automatic and narrower: agnsh running as root on a Linux host is restricted — it
reports natural-language lines and runs none of them, while the user's own shell
lines still run (`src/security.cyr`, ADR-008 § 1). Nothing restricts an ordinary
user: since 2.1.3 an ADMIN natural-language line runs as `sudo -n` after that user's
own `y`, so what they can escalate is whatever sudo lets them run without asking
for a password. Intended:
- A flag that forces `restricted = 1` in `SecurityContext`
  (`SecurityContext_new(1)` does; nothing calls it that way yet)
- Blocks all sudo/privilege escalation
- Runs same classification, but ADMIN-level ops always deny

## Integration with auditd

For double-audit (agnsh log + kernel audit), configure auditd to watch
agnsh's process calls:

```
# /etc/audit/rules.d/agnoshi.rules
-a always,exit -F arch=b64 -S execve -F path=/usr/local/bin/agnsh -k agnsh_exec
```

Correlate agnsh's JSON log with auditd's records for full forensic view.

## Layered Defense Recap

| Layer | Protection |
|-------|-----------|
| SSH | Key-based auth, fail2ban, port forward restrictions |
| Login shell | ⛔ **Not an enforcement boundary today** — a user's own shell lines run whatever their tier (a BLOCKED one asks first, and `strict` asks for each) |
| Command classification | ✅ Accurate and useful: basename extraction, six tiers. It decides what a natural-language line may do: SAFE and READ_ONLY run (2.0.0), the tiers above ask first (2.1.3), BLOCKED never runs. A typed BLOCKED line confirms in every mode |
| Input sanitization | No shell injection via crafted NL input |
| Checkpoint | ✅ Approved natural-language removes and moves, with `undo` (2.1.4); ⛔ typed shell lines are not checkpointed |
| Audit | JSON log of every action, integrity-safe escaping |
| auditd | Kernel-level double-audit |
| Log shipping | Centralize to SIEM for offline review |

## Failure Modes and Recovery

**If agnsh is broken or misclassifies:**

Users with access can break glass by calling a known-safe shell directly:
```bash
/bin/sh
```

Keep `/etc/shells` containing at least one alternative so `chsh` can
recover if agnsh fails to start.

**If audit log rotation fails:**

Agnsh continues to write — it doesn't refuse-to-operate on log errors.
Monitor disk space for `/var/log/agnoshi/`.

**If a user authorizes a bad command:**

Audit log records the approval. `undo` puts back the newest approved
natural-language remove or move, in a later session too: its checkpoint is on
disk. Restore anything else from backup, a copy onto an existing file and a
typed command included.
