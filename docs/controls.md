# Controls

This table lists every control the role applies, the check in `verify.yml`
that covers it, and the section of the CIS Ubuntu Linux Benchmark that
inspired it.

Read this before relying on the table:

- The role is **inspired by** the CIS benchmark. It implements a small subset
  of it, sometimes with different values. It is not a CIS implementation and
  running it does not make a server CIS compliant or certified.
- Section **names** are given instead of numbers because numbering changes
  between benchmark versions and between Ubuntu releases. The names follow
  the CIS Ubuntu Linux 22.04/24.04 LTS benchmarks and may not match your
  version word for word; check them against your own copy of the benchmark
  (free download from cisecurity.org after registration).
- Two topics (fail2ban, unattended upgrades) have no direct equivalent in the
  benchmark. They are marked as such.

## Mapping

| Check IDs | Topic (tag) | What the role does | Inspired by (CIS Ubuntu Linux Benchmark section) |
|---|---|---|---|
| PKG-01 | `packages` | Removes telnet, rsh, NIS, talk, tftp and xinetd packages | "Configure Server Services" and "Configure Client Services" |
| BAN-01 | `banner` | Writes a warning banner to `/etc/issue` and `/etc/issue.net`, shown by sshd before login | "Configure Command Line Warning Banners"; "Ensure sshd Banner is configured" |
| SSH-01 | `ssh` | `PermitRootLogin no` | "Configure SSH Server" - "Ensure sshd PermitRootLogin is disabled" |
| SSH-02 | `ssh` | `PasswordAuthentication no`, `KbdInteractiveAuthentication no` (key-only logins) | No direct equivalent: the benchmark hardens password logins rather than removing them. Common practice for internet-facing SSH. |
| SSH-03 | `ssh` | `PermitEmptyPasswords no`, `HostbasedAuthentication no`, `IgnoreRhosts yes` | "Configure SSH Server" - PermitEmptyPasswords, HostbasedAuthentication, IgnoreRhosts |
| SSH-04 | `ssh` | `MaxAuthTries 4`, `LoginGraceTime 60` | "Configure SSH Server" - MaxAuthTries, LoginGraceTime |
| SSH-05 | `ssh` | `ClientAliveInterval 300`, `ClientAliveCountMax 2` | "Configure SSH Server" - "Ensure sshd ClientAliveInterval and ClientAliveCountMax are configured" |
| SSH-06 | `ssh` | `X11Forwarding no` | "Configure SSH Server" (X11 forwarding control in the 22.04 benchmark) |
| SSH-07 | `ssh` | Restricts ciphers, MACs and key exchange algorithms to a modern list | "Configure SSH Server" - Ciphers, MACs, KexAlgorithms |
| SSH-08 | `ssh` | Makes sure the ssh service is running after the change | Not a CIS control (safety check) |
| FW-01 to FW-04 | `firewall` | Installs UFW, default deny incoming, allow outgoing, allows SSH and a configurable list of ports, enables it | "Configure a single firewall utility" / "Configure UncomplicatedFirewall" |
| UPG-01 to UPG-03 | `upgrades` | Installs and switches on unattended security upgrades | No automated control. Closest: "Configure Package Updates" - "Ensure updates, patches, and additional security software are installed" |
| SYS-01, SYS-02 | `sysctl` | Network parameters: reverse path filtering, SYN cookies, no ICMP redirects, no source routing, martian logging, ignore broadcast pings | "Configure Network Kernel Parameters" |
| SYS-01, SYS-02 | `sysctl` | Kernel parameters: full ASLR, ptrace restricted to children, no setuid core dumps | "Configure Additional Process Hardening" |
| SYS-01, SYS-02 | `sysctl` | `kernel.kptr_restrict`, `kernel.dmesg_restrict`, protected hard links and symlinks | Not in the benchmark (kernel self-protection settings, already the default on recent Ubuntu) |
| AUTH-01 | `login` | `PASS_MAX_DAYS`, `PASS_MIN_DAYS`, `PASS_WARN_AGE`, `UMASK` in `/etc/login.defs` | "Configure shadow password suite parameters"; "Configure user default environment" (umask) |
| AUTH-02, AUTH-03 | `login` | Installs `pam_pwquality` and sets minimum length, character classes, repeat limit, dictionary check | "Configure pam_pwquality module" |
| AUTH-04 | `login` | Idle shell timeout (`TMOUT`) in `/etc/profile.d` | "Configure user default environment" - "Ensure default user shell timeout is configured" |
| PERM-01 | `permissions` | Owner, group and mode of `/etc/passwd`, `/etc/group`, `/etc/shadow`, `/etc/gshadow` | "System File Permissions" |
| PERM-01 | `permissions` | Mode 0600 on `/etc/ssh/sshd_config` | "Configure SSH Server" - "Ensure permissions on /etc/ssh/sshd_config are configured" |
| PERM-01 | `permissions` | Mode 0600/0700 on `/etc/crontab` and the `/etc/cron.*` directories | "Configure cron" |
| MOD-01, MOD-02 | `modules` | Blocks loading of cramfs, freevxfs, hfs, hfsplus, jffs2 | "Configure Filesystem Kernel Modules" |
| MOD-01, MOD-02 | `modules` | Blocks loading of dccp, sctp, rds, tipc | "Configure Network Kernel Modules" |
| AUD-01, AUD-03 | `auditd` | Installs, enables and starts auditd | "Configure auditd Service" |
| AUD-02, AUD-04 | `auditd` | Rules for identity files, sudoers, sshd configuration, time changes, hostname changes, kernel module loading | "Configure auditd Rules" (a small subset of the rules listed there) |
| F2B-01, F2B-02 | `fail2ban` | fail2ban with an sshd jail | Not in the benchmark. The benchmark's control against password guessing is "Configure pam_faillock module", which this role does not implement. |

## What is in the benchmark and not in this role

A non-exhaustive list, so that the gap is clear:

- Disk partitioning and mount options (`/tmp`, `/var`, `nodev`, `nosuid`, `noexec`)
- Bootloader password and permissions, AppArmor profiles
- Account lockout with `pam_faillock`, password history with `pam_pwhistory`
- `sudo` configuration (log file, `use_pty`, timeout), restricting `su`
- Time synchronisation, journald and rsyslog configuration, log file permissions
- AIDE file integrity monitoring
- The full auditd rule set, audit log retention, immutable audit configuration
- Review of world-writable files, unowned files and SUID/SGID binaries
- Per-user checks (home directory permissions, dot files, duplicate UIDs)
