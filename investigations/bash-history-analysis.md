# Linux Bash History and Script Analysis

## 1. Investigation Overview

This investigation demonstrates how a SOC analyst can examine Bash command history, identify system discovery activities and correlate historical command entries with Linux audit telemetry.

The objective was to investigate command history artefacts and analyse a custom diagnostic Bash script within an authorised personal SOC home lab.

All activities and evidence were generated within a personally controlled Ubuntu virtual machine.

## 2. Lab Environment

| Component | Details |
|---|---|
| Operating System | Ubuntu 24.04.5 LTS |
| Virtualisation | Oracle VirtualBox |
| Hostname | danilo-VirtualBox |
| User Account | danilo |
| Shell | Bash |
| Monitoring Tool | auditd |
| Investigation Tools | ls, grep, cat and ausearch |
| Investigation Date | 4 December 2026 |
| Environment | Personal SOC Home Lab |

## 3. Bash History Discovery

The Bash history file was identified using the following command:

```bash
ls -la ~/.bash_history
```

![Bash History Discovery](../evidence/screenshots/07-bash-history-discovery.png)

### Findings

| Field | Value |
|---|---|
| File Name | .bash_history |
| File Path | /home/danilo/.bash_history |
| Owner | danilo |
| Group | danilo |
| File Size | 3794 bytes |
| Permissions | 600 (rw-------) |
| Last Modification | 4 December 2026, 13:45 |

The file permissions indicate that the owner has read and write access, while group members and other users have no access through standard file permission bits.

The Bash history file provides a useful artefact for investigating previously entered shell commands.

## 4. Bash History Analysis

The history file was filtered to identify relevant laboratory commands without unnecessarily exposing unrelated command history.

```bash
grep -nE '^(whoami|hostname|uname -a|id|pwd|bash debug\.sh)$' ~/.bash_history
```

![Bash History Analysis](../evidence/screenshots/08-bash-history-analysis.png)

### Findings

| Line Number | Command | Purpose |
|---|---|---|
| 18 | pwd | Current working directory identification |
| 97 | whoami | Current user identification |
| 98 | hostname | Host identification |
| 99 | uname -a | Operating system discovery |
| 100 | id | User and group identification |
| 101 | pwd | Current working directory identification |

The sequence recorded between lines 97 and 101 matches the commands intentionally entered during the SSH post-login investigation.

Four of these commands were independently identified in audit session 10 through Linux audit telemetry.

The pwd command was also present in the Bash history. As a Bash builtin, it does not normally generate a separate execve event.

The command bash debug.sh was not present in the filtered history output. Its execution was independently established through audit records during the process analysis investigation.

## 5. Bash Script Analysis

The custom diagnostic script was examined using the following command:

```bash
cat -n ~/debug.sh
```

![Bash Script Analysis](../evidence/screenshots/09-bash-script-analysis.png)

### Script Contents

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

The script was created specifically for this personal SOC home lab to generate controlled system discovery and process execution telemetry.

### Command Analysis

| Line | Command | Purpose |
|---|---|---|
| 6 | hostname | Host identification |
| 7 | uname -a | Operating system and kernel information |
| 8 | lscpu | CPU architecture and hardware information |
| 9 | uptime | System uptime and load information |
| 10 | free -h | Memory utilisation |
| 11 | df -h | Filesystem utilisation |
| 12 | ps aux | Running process enumeration |

The script contains legitimate diagnostic commands. Similar commands may also be observed during adversarial system reconnaissance, depending on the execution context.

## 6. Cross-Investigation Correlation

The script contents were correlated with the process execution events identified during the first investigation.

| Process | PID | PPID | Execve Result |
|---|---|---|---|
| hostname | 3623 | 3622 | Success |
| uname | 3624 | 3622 | Success |
| lscpu | 3625 | 3622 | Success |
| uptime | 3626 | 3622 | Success |
| free | 3627 | 3622 | Success |
| df | 3628 | 3622 | Success |
| ps | 3629 | 3622 | Success |

All seven processes were associated with the Bash parent process, PID 3622, which executed the diagnostic script.

The audit records provided independent evidence of executable invocation.

The Bash history was also correlated with the SSH post-login investigation, where four external commands were identified within audit session 10.

### Related Investigations

- [Linux Process Execution Analysis](process-analysis.md)
- [SSH Authentication and Post-Login Activity Investigation](ssh-brute-force.md)

## 7. Evidence Correlation Diagram

```mermaid
graph TD
    A["Linux Endpoint Investigation"]
    A --> B["Bash History"]
    A --> C["Diagnostic Script"]
    B --> D["System Discovery Commands"]
    D --> E["SSH Audit Session 10"]
    C --> F["bash debug.sh - PID 3622"]
    F --> G["Seven Child Processes"]
    E --> H["Linux Audit Telemetry"]
    G --> H
    H --> I["Authorised Laboratory Activity"]
```

## 8. MITRE ATT&CK Mapping

| Technique ID | Technique | Observed Behaviour |
|---|---|---|
| T1059.004 | Unix Shell | Bash command and script execution |
| T1082 | System Information Discovery | Hostname
