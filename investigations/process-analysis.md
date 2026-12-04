# Linux Process Execution Analysis

## 1. Investigation Overview

This investigation demonstrates Linux process execution analysis using the Linux Audit Framework (auditd) within a personal SOC home lab.

The objective was to identify process execution events, reconstruct parent-child process relationships and investigate system discovery activities through endpoint telemetry.

All activities were performed within an authorised, controlled virtual machine using a custom diagnostic Bash script.

## 2. Lab Environment

| Component | Details |
|---|---|
| Operating System | Ubuntu 24.04.5 LTS |
| Virtualisation | Oracle VirtualBox |
| Hostname | danilo-VirtualBox |
| User Account | danilo |
| Monitoring Tool | auditd |
| Investigation Tool | ausearch |
| Investigation Date | 4 December 2026 |
| Environment | Personal SOC Home Lab |

## 3. Audit Configuration

An audit rule was configured to monitor 64-bit process execution through the execve system call.

```bash
sudo auditctl -a always,exit -F arch=b64 -S execve -k process_execution
```

The process_execution key enabled relevant audit events to be retrieved during the investigation.

## 4. Initial Process Identification

The hostname process was identified using the following command:

```bash
sudo ausearch -i -x hostname -ts recent
```

![Hostname Process](../evidence/screenshots/01-hostname.png)

### Findings

| Field | Value |
|---|---|
| Timestamp | 13:16:25.381 |
| Audit Event ID | 242 |
| Process | hostname |
| Executable | /usr/bin/hostname |
| PID | 3623 |
| PPID | 3622 |
| User | danilo |
| Working Directory | /home/danilo |
| System Call | execve |
| Execution Result | success=yes |

The audit event confirmed that the hostname executable was successfully invoked.

## 5. Parent Process Analysis

The parent process was investigated using its process identifier.

```bash
sudo ausearch -p 3622 -i
```

![Parent Process Analysis](../evidence/screenshots/02-parent-process.png)

### Findings

| Field | Value |
|---|---|
| Timestamp | 13:16:25.374 |
| Audit Event ID | 241 |
| Parent Process | bash |
| PID | 3622 |
| PPID | 2521 |
| Executable | /usr/bin/bash |
| Command Line | bash debug.sh |
| Working Directory | /home/danilo |
| User | danilo |

The parent process was identified as a Bash interpreter executing a custom diagnostic script named debug.sh.

## 6. Child Process Analysis

Child processes were identified and filtered using the parent process identifier.

```bash
sudo ausearch -pp 3622 -i | grep '^type=SYSCALL' | grep -oE 'success=[^ ]+|ppid=[0-9]+|pid=[0-9]+|comm=[^ ]+' | paste - - - -
```

![Child Process Analysis](../evidence/screenshots/03-child-processes.png)

| Process | PID | PPID | Execve Result | Purpose |
|---|---|---|---|---|
| hostname | 3623 | 3622 | Success | Host identification |
| uname | 3624 | 3622 | Success | Operating system discovery |
| lscpu | 3625 | 3622 | Success | CPU information |
| uptime | 3626 | 3622 | Success | System uptime |
| free | 3627 | 3622 | Success | Memory information |
| df | 3628 | 3622 | Success | Filesystem utilisation |
| ps | 3629 | 3622 | Success | Process enumeration |

All seven child processes were associated with the same Bash parent process.

## 7. Process Execution Tree

```mermaid
graph TD
    A["bash debug.sh — PID 3622"]
    A --> B["hostname — PID 3623"]
    A --> C["uname — PID 3624"]
    A --> D["lscpu — PID 3625"]
    A --> E["uptime — PID 3626"]
    A --> F["free — PID 3627"]
    A --> G["df — PID 3628"]
    A --> H["ps — PID 3629"]
```

## 8. MITRE ATT&CK Mapping

| Technique ID | Technique | Observed Activity |
|---|---|---|
| T1059.004 | Unix Shell | Bash script execution |
| T1082 | System Information Discovery | Hostname, operating system and hardware enumeration |
| T1057 | Process Discovery | Process enumeration using ps |

These mappings represent simulated behaviours and do not establish malicious intent.

## 9. SOC Analyst Assessment

The investigation demonstrated how Linux audit telemetry can be used to reconstruct process execution chains and identify system discovery behaviours.

Although these commands may also be observed during adversarial reconnaissance, their execution in this investigation originated from an authorised diagnostic script.

A SOC analyst should consider the following contextual factors when assessing similar activity:

- Parent-child process relationships.
- User identity and execution context.
- Command-line arguments.
- Execution timestamps.
- Expected administrative behaviour.
- Correlation with additional security telemetry.

### Investigation Limitations

The audit rule monitored 64-bit execve system calls and did not provide complete visibility into all possible execution mechanisms.

The success=yes field confirms successful invocation of the executable rather than the final exit status of the programme.

The initial events contained unset audit login and session identifiers, limiting session-level attribution for this activity.

## 10. Investigation Conclusion

The investigation successfully identified the initial hostname process, its Bash parent process and seven associated child processes.

The activity was classified as authorised system discovery within a controlled personal SOC home lab.

No malicious compromise was established.

**Investigation Status: Completed**

## 11. References

- [Ubuntu — Auditctl Manual](https://manpages.ubuntu.com/manpages/noble/en/man8/auditctl.8.html)
- [Ubuntu — Ausearch Manual](https://manpages.ubuntu.com/manpages/noble/en/man8/ausearch.8.html)
- [MITRE ATT&CK — T1059.004: Unix Shell](https://attack.mitre.org/techniques/T1059/004/)
- [MITRE ATT&CK — T1082: System Information Discovery](https://attack.mitre.org/techniques/T1082/)
- [MITRE ATT&CK — T1057: Process Discovery](https://attack.mitre.org/techniques/T1057/)
