# linux-hardening-ansible

An Ansible role and playbook that apply a baseline security configuration to
Ubuntu 22.04, Ubuntu 24.04 and Debian 12 servers, plus a second playbook that
checks the result.

This is a personal learning project. Its goal is to understand what a Linux
hardening baseline actually changes on a system and how to automate it in a
way that is safe to re-run. It is small on purpose, so that every task can be
read and explained. It is not a replacement for a maintained hardening
collection; try it on a disposable virtual machine first.

## What it changes on a server

| Topic (tag) | What changes | Main files touched |
|---|---|---|
| `packages` | Removes telnet, rsh, NIS, talk, tftp and xinetd packages if present | - |
| `banner` | Installs a warning banner | `/etc/issue`, `/etc/issue.net` |
| `ssh` | No root login, key-only authentication, limited auth attempts, dead-connection timeout, no X11 forwarding, modern ciphers/MACs/key exchange. Configuration is validated with `sshd -t` before the service is restarted | `/etc/ssh/sshd_config.d/00-hardening.conf` |
| `firewall` | UFW: deny incoming by default, allow outgoing, allow SSH and a configurable list of ports | UFW rules |
| `upgrades` | Daily unattended installation of security updates | `/etc/apt/apt.conf.d/20auto-upgrades`, `52unattended-upgrades-hardening` |
| `sysctl` | Network and kernel parameters: reverse path filter, SYN cookies, no ICMP redirects, no source routing, ASLR, ptrace restriction and others | `/etc/sysctl.d/60-hardening.conf` |
| `login` | Password ageing and default umask, password quality rules (`pam_pwquality`), idle shell timeout | `/etc/login.defs`, `/etc/security/pwquality.conf`, `/etc/profile.d/99-hardening-tmout.sh` |
| `permissions` | Owner and mode of `passwd`, `shadow`, `group`, `gshadow`, `sshd_config`, `crontab` and the cron directories | - |
| `modules` | Blocks loading of unused filesystem and network protocol kernel modules | `/etc/modprobe.d/hardening-blacklist.conf` |
| `auditd` | Installs auditd with a small rule set (identity files, sudoers, sshd configuration, time, hostname, kernel modules) | `/etc/audit/rules.d/50-hardening.rules` |
| `fail2ban` | Bans addresses that repeatedly fail SSH authentication | `/etc/fail2ban/jail.d/hardening.local` |

Each topic can be switched off with a variable and selected with its tag.
`docs/controls.md` lists every control with the check that verifies it and the
CIS Ubuntu benchmark section that inspired it. The role is inspired by that
benchmark; it does not implement all of it and makes no compliance claim.

## Requirements

- Control machine: `ansible-core` 2.16 or newer (the lint job uses 2.22).
- Target: Ubuntu 22.04, Ubuntu 24.04 or Debian 12 with systemd, reachable over
  SSH with an account that can use `sudo`.
- One collection, pinned in `requirements.yml`:

```sh
ansible-galaxy collection install -r requirements.yml
```

## How to run it safely

Use a virtual machine you can afford to break the first time. The role changes
SSH and firewall settings, which are the two classic ways to lose access to a
remote server.

1. Make sure you can log in **with an SSH key** as a personal account that has
   sudo rights (not root):

   ```sh
   ssh-copy-id admin@192.0.2.10
   ssh admin@192.0.2.10 sudo true
   ```

2. Create the inventory:

   ```sh
   cp inventory.example.ini inventory.ini
   # edit the address and ansible_user
   ```

3. Dry run. Nothing is changed; `--diff` shows what would be written:

   ```sh
   ansible-playbook -i inventory.ini playbook.yml --check --diff
   ```

   On a server where a package (for example `auditd`) is not installed yet,
   the configuration tasks of that topic are skipped in check mode, because
   the directories they write to do not exist yet.

4. Apply, keeping your current SSH session open in another terminal until you
   have confirmed that a new login still works:

   ```sh
   ansible-playbook -i inventory.ini playbook.yml --diff
   ```

5. Run it a second time. Every task should report `ok` and the recap should
   show `changed=0`.

To apply only some topics: `ansible-playbook -i inventory.ini playbook.yml --tags ssh,firewall`.

### The SSH lock-out guard

Disabling password logins on a server where you have no working key locks you
out. Before the role changes anything about SSH it therefore checks, read-only:

- that the account used for the run is not root while `PermitRootLogin no` is
  about to be set;
- that this account has at least one public key in `~/.ssh/authorized_keys`.

If either check fails the play stops with an explanation and SSH is left as it
was. The account checked is `hardening_ssh_key_check_user` (by default the
account that ran `sudo`). The guard can be turned off with
`hardening_ssh_lockout_guard: false`, which you should only do if keys are
managed somewhere the guard cannot see (for example `AuthorizedKeysCommand`).

Three more precautions:

- The SSH settings are written to a drop-in file that is validated with
  `sshd -t` before it replaces the previous version, and the full
  configuration is validated again before the restart. A broken configuration
  stops the play; the running sshd is not restarted.
- The firewall rule that allows SSH is added before the default policy is set
  to deny and before UFW is enabled.
- The role does not change the SSH port.

## Verifying

```sh
ansible-playbook -i inventory.ini verify.yml
```

`verify.yml` changes nothing. It reads the live state (the effective sshd
configuration from `sshd -T`, `ufw status`, running kernel values, loaded
audit rules, the fail2ban jail, ...) and prints one line per check, then a
total. The play fails if any check fails.

```text
[PASS] SSH-01 sshd: PermitRootLogin is no
[PASS] SSH-02 sshd: PasswordAuthentication and KbdInteractiveAuthentication are no
[PASS] FW-02 UFW is active
...
vm1: 32 passed, 0 failed, 0 skipped (of 32 checks)
```

It reads the same variables as the role, so if you override a value in the
inventory, the check expects the overridden value.

## Variables

All variables are documented in `roles/hardening/defaults/main.yml`. The ones
most likely to be changed:

| Variable | Default | Meaning |
|---|---|---|
| `hardening_<topic>_enabled` | `true` | Switch a topic off (`ssh`, `firewall`, `unattended_upgrades`, `sysctl`, `login_policy`, `file_permissions`, `kernel_modules`, `auditd`, `fail2ban`, `packages`, `banner`) |
| `hardening_ssh_port` | `22` | Port sshd listens on. Used by the firewall and fail2ban; the role does not move the port |
| `hardening_ssh_permit_root_login` | `"no"` | `no`, `prohibit-password` or `yes` |
| `hardening_ssh_password_authentication` | `false` | `true` keeps password logins |
| `hardening_ssh_lockout_guard` | `true` | The safety check described above |
| `hardening_ssh_key_check_user` | account that ran sudo | Account whose `authorized_keys` the guard checks |
| `hardening_firewall_allowed_ports` | `[]` | Extra inbound ports: `{ port: 443, proto: tcp, from: 10.0.0.0/8, comment: HTTPS }` (`proto`, `from`, `comment` optional) |
| `hardening_firewall_ssh_rule` | `allow` | `limit` makes UFW rate-limit new SSH connections |
| `hardening_unattended_automatic_reboot` | `false` | Reboot automatically when an update needs it |
| `hardening_sysctl_settings` | see defaults | Dictionary of kernel parameters |
| `hardening_login_defs` | see defaults | Password ageing and umask |
| `hardening_pwquality_minlen` | `14` | Minimum password length |
| `hardening_shell_timeout` | `900` | Idle shell timeout in seconds, `0` to disable |
| `hardening_kernel_modules_disabled` | see defaults | Modules that must not be loadable |
| `hardening_fail2ban_maxretry` / `_findtime` / `_bantime` | `5` / `10m` / `1h` | fail2ban thresholds for the sshd jail |
| `hardening_container_mode` | detected | See below |

### Container mode

A container shares the kernel of its host. The role cannot enable a firewall,
load kernel parameters or start auditd from inside one, and should not try.
When `hardening_container_mode` is true (detected from Ansible facts, or set
explicitly) the role still installs the packages and writes the configuration
files but skips those three actions, and `verify.yml` reports the matching
checks as `SKIP` instead of `PASS`. Everything else behaves as on a real
machine. This is what makes the CI test below possible; on a virtual machine
or physical server the mode is off and nothing is skipped.

## Tests

`.github/workflows/ci.yml` runs on every push:

1. `yamllint`, `ansible-lint` (production profile, no rule skipped),
   `ansible-playbook --syntax-check` on both playbooks, and a render of every
   template with the default variables.
2. For Ubuntu 24.04, Ubuntu 22.04 and Debian 12, in a container running
   systemd:
   - the role is run against an account with no SSH key and must fail on the
     lock-out guard;
   - the role is applied;
   - it is applied a second time and must report `changed=0`;
   - `verify.yml` must pass;
   - a real SSH login with the key must succeed and a login without it must be
     refused.

The lint steps can be run locally:

```sh
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements-dev.txt
ansible-galaxy collection install -r requirements.yml
yamllint . && ansible-lint
ansible-playbook -i inventory.example.ini playbook.yml --syntax-check
ansible-playbook tests/render_templates.yml -e render_dir=/tmp/rendered
```

## Limitations

- Not a CIS implementation and not a compliance tool. It covers a small part
  of the benchmark; `docs/controls.md` lists what is missing.
- Debian family only (apt, UFW, Debian paths). No RHEL, no Alpine.
- The CI runs in containers, so the firewall activation, the live kernel
  parameters and the auditd service are **not** exercised by CI. Those parts
  have to be checked on a virtual machine with `verify.yml`.
- The lock-out guard only looks at `~/.ssh/authorized_keys`. It does not know
  about keys served by `AuthorizedKeysCommand`, a custom `AuthorizedKeysFile`,
  or SSH certificates, and it cannot tell whether you still own the private
  key.
- `ClientAliveInterval` drops connections whose client has stopped answering.
  It is not an idle timeout; that part is handled by `TMOUT`, which a user can
  unset in their own shell.
- Kernel parameters are loaded when the file changes and at boot. A value
  changed by hand at runtime is reported by `verify.yml` but only corrected at
  the next change or reboot.
- Blocked kernel modules that are already loaded stay loaded until reboot.
- `net.ipv4.ip_forward` is not set, because disabling it breaks routers and
  container hosts. On a Docker host, also note that Docker publishes ports
  with its own firewall rules, which bypass UFW.
- Password ageing in `login.defs` applies to accounts created afterwards, not
  to existing ones. There is no account lockout (`pam_faillock`); fail2ban
  only protects SSH.
- The audit rule set is short and the audit configuration is not made
  immutable.
- Unattended upgrades rely on the origins configured by the distribution
  package (security updates only); the role does not manage that list.

## Licence

MIT, see [LICENSE](LICENSE).
