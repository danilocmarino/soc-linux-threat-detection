# Linux SOC Home Lab Setup

## 1. Overview

This document provides a reproducible laboratory setup for investigating Linux process execution, SSH authentication events and Bash command history using native Linux security telemetry.

The configuration is based on the documented project environment. The installation and verification steps are provided as reproduction guidance and have not been independently retested as a complete procedure.

## 2. Laboratory Architecture

```mermaid
graph TD
    A["Physical Host"] --> B["Oracle VirtualBox"]
    B --> C["Ubuntu Virtual Machine"]
    C --> D["Linux Audit Framework"]
    C --> E["OpenSSH Server"]
    C --> F["Bash Shell"]
    D --> G["Audit Logs"]
    E --> H["Authentication Logs"]
    F --> I["Bash History"]
    G --> J["SOC Investigation"]
    H --> J
    I --> J
```

## 3. Laboratory Requirements

| Component | Requirement |
|---|---|
| Virtualisation | Oracle VirtualBox |
| Operating System | Ubuntu 24.04 LTS |
| Suggested Memory | 4 GB RAM |
| Suggested CPU | 2 virtual CPUs |
| Suggested Storage | 25 GB |
| User Privileges | Local account with sudo access |
| SSH Scope | Local loopback interface |
| Monitoring | auditd and systemd journal |
| Shell | Bash |

The hardware allocations are suggested starting points rather than verified specifications of the original virtual machine.

## 4. Install Required Packages

Update the package index:

```bash
sudo apt update
```

Install the required security monitoring and SSH packages:

```bash
sudo apt install auditd audispd-plugins openssh-server
```

Verify the operating system:

```bash
cat /etc/os-release
```

Verify the hostname:

```bash
hostname
```

## 5. Configure Linux Audit Monitoring

Enable and start the audit service:

```bash
sudo systemctl enable --now auditd
```

Verify the service status:

```bash
sudo systemctl status auditd --no-pager
```

Check the audit subsystem status:

```bash
sudo auditctl -s
```

Configure the process execution audit rule used in the investigation:

```bash
sudo auditctl -a always,exit -F arch=b64 -S execve -k process_execution
```

Verify the active audit rules:

```bash
sudo auditctl -l
```

The rule records 64-bit execve system calls using the process_execution audit key.

This runtime rule is not automatically persistent across reboots.

The rule does not provide complete coverage of all process execution mechanisms or Bash builtin commands.

## 6. Configure Local SSH Access

The SSH service must remain restricted to the authorised laboratory environment.

On an Ubuntu installation using systemd SSH socket activation, create a socket override:

```bash
sudo systemctl edit ssh.socket
```

Add the following configuration:

```ini
[Socket]
ListenStream=
ListenStream=127.0.0.1:22
```

Reload the systemd configuration and restart the socket:

```bash
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
```

Verify the socket status:

```bash
sudo systemctl status ssh.socket --no-pager
```

Verify the listening address:

```bash
sudo ss -ltnp 'sport = :22'
```

The expected listening address is:

```text
127.0.0.1:22
```

Do not proceed if SSH is unexpectedly listening on an external network interface.

Password authentication was enabled in the original laboratory for the controlled authentication simulation. It is not recommended as a general production security configuration.

## 7. Create the Diagnostic Bash Script

Create the script:

```bash
nano ~/debug.sh
```

Add the following contents:

```bash
#!/bin/bash

# Personal SOC Home Lab
# System diagnostics script

hostname
uname -a
lscpu
uptime
free -h
df -h
ps aux
```

Execute the script:

```bash
bash ~/debug.sh
```

The script generates legitimate system discovery and process execution telemetry.

## 8. Verify Process Execution Telemetry

Search for events associated with the audit rule:

```bash
sudo ausearch -k process_execution -i
```

Investigate recent hostname execution:

```bash
sudo ausearch -i -x hostname -ts recent
```

After identifying the Bash parent process ID, investigate its associated child processes:

```bash
sudo ausearch -pp PARENT_PID -i
```

Replace PARENT_PID with the actual numeric process ID identified in the audit records.

Process IDs, event identifiers and timestamps will differ between laboratory runs.

## 9. Verify SSH Authentication Logging

Inspect recent SSH authentication events:

```bash
sudo journalctl -u ssh.service --since "10 minutes ago" --no-pager
```

Filter failed authentication events:

```bash
sudo journalctl -u ssh.service --since "10 minutes ago" --no-pager | grep "Failed password"
```

Filter successful password authentication events:

```bash
sudo journalctl -u ssh.service --since "10 minutes ago" --no-pager | grep "Accepted password"
```

These commands provide investigation queries rather than automated detection rules.

The original investigation involved three manually generated authentication failures followed by a successful local SSH login.

## 10. Investigate Bash History

Inspect Bash history file metadata:

```bash
ls -la ~/.bash_history
```

Filter relevant command history entries:

```bash
grep -nE '^(whoami|hostname|uname -a|id|pwd|bash debug\.sh)$' ~/.bash_history
```

Inspect the diagnostic script:

```bash
cat -n ~/debug.sh
```

Bash history may not immediately contain commands from active shell sessions and should not be treated as a complete or tamper-resistant audit trail.

## 11. Laboratory Validation Checklist

Use this checklist when reproducing the environment:

- [ ] Ubuntu virtual machine operational.
- [ ] auditd service active.
- [ ] Process execution audit rule loaded.
- [ ] SSH restricted to the loopback interface.
- [ ] Diagnostic script created.
- [ ] Process execution events generated.
- [ ] Parent-child process relationships identified.
- [ ] SSH authentication logging available.
- [ ] Bash history file identified.
- [ ] Relevant evidence collected and documented.

This checklist is intended for future reproduction and validation.

## 12. Security and Laboratory Cleanup

After completing the laboratory activities:

- Restore any temporary SSH authentication settings.
- Stop SSH services if they are no longer required.
- Remove temporary audit rules when appropriate.
- Preserve relevant investigation evidence.
- Review the virtual machine network configuration.
- Avoid exposing the laboratory to unauthorised networks.

To remove only the temporary audit rule created in this guide:

```bash
sudo auditctl -d always,exit -F arch=b64 -S execve -k process_execution
```

Verify the remaining audit rules:

```bash
sudo auditctl -l
```

## 13. Related Investigations

- [Linux Process Execution Analysis](../investigations/process-analysis.md)
- [SSH Authentication and Post-Login Activity](../investigations/ssh-brute-force.md)
- [Bash History and Script Analysis](../investigations/bash-history-analysis.md)
- [Investigation Evidence](../evidence/screenshots/README.md)

## 14. Ethical Statement

This laboratory is intended exclusively for authorised educational and defensive cybersecurity activities.

All testing must remain within personally controlled or explicitly authorised systems.

## 15. References

- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/)
- [Ubuntu — OpenSSH Server](https://documentation.ubuntu.com/server/how-to/security/openssh-server/)
- [Ubuntu — Auditctl Manual](https://manpages.ubuntu.com/manpages/noble/en/man8/auditctl.8.html)
- [Ubuntu — Ausearch Manual](https://manpages.ubuntu.com/manpages/noble/en/man8/ausearch.8.html)
- [Ubuntu — Journalctl Manual](https://manpages.ubuntu.com/manpages/noble/en/man1/journalctl.1.html)
- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/)
- [Oracle VirtualBox Documentation](https://www.virtualbox.org/manual/)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)

---

[Return to Main Project](../README.md)
