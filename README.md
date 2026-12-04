# Linux Threat Detection | SOC Investigation

## Project Overview

This project documents hands-on Linux security investigations inspired by the TryHackMe SOC Level 1 learning path.

The objective is to develop practical SOC Analyst skills through Linux audit log analysis, suspicious process investigation and threat detection.

**Project Status:** In Progress

## Investigation Objectives

- Analyse Linux audit logs.
- Investigate Bash command history.
- Identify suspicious process execution.
- Investigate SSH authentication failures.
- Analyse parent and child process relationships.
- Identify system and network discovery activities.
- Map observed behaviour to MITRE ATT&CK techniques.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Linux | Investigation environment |
| Auditd | System activity auditing |
| Ausearch | Audit log investigation |
| Bash | Command-line analysis |
| Grep | Log filtering |
| MITRE ATT&CK | Threat behaviour classification |

## Investigation Methodology

### 1. Bash History Analysis

Review command history to identify potentially suspicious activity.

```bash
ls -la /home
sudo find /home -name ".bash_history"
```

### 2. Audit Log Analysis

Investigate recorded process execution events.

```bash
sudo ausearch -m EXECVE -i
```

### 3. Process Tree Analysis

Identify relationships between parent and child processes using PID and PPID.

```bash
sudo ausearch -i -x hostname
sudo ausearch -p 3771 -i
sudo ausearch -pp 3771 -i
```

The process ID above was observed during a training lab and may differ in other environments.

### 4. SSH Authentication Analysis

Investigate failed authentication attempts.

```bash
sudo ausearch -m USER_AUTH -sv no -i
```

## MITRE ATT&CK Mapping

The following techniques were identified or considered
during the three Linux security investigations.

| Technique | ID | Assessment |
|---|---|---|
| [Brute Force](https://attack.mitre.org/techniques/T1110/) | T1110 | Potential |
| [Password Guessing](https://attack.mitre.org/techniques/T1110/001/) | T1110.001 | Potential |
| [Valid Accounts](https://attack.mitre.org/techniques/T1078/) | T1078 | Requires validation |
| [Unix Shell](https://attack.mitre.org/techniques/T1059/004/) | T1059.004 | Observed behaviour |
| [System Information Discovery](https://attack.mitre.org/techniques/T1082/) | T1082 | Observed behaviour |
| [Process Discovery](https://attack.mitre.org/techniques/T1057/) | T1057 | Identified in script |

These mappings describe observed behaviours and
investigation hypotheses. They do not establish
malicious intent or confirmed account compromise.

| Technique | ID |
|---|---|
| Brute Force | T1110 |
| Unix Shell | T1059.004 |
| System Information Discovery | T1082 |
| System Network Configuration Discovery | T1016 |
| Network Service Discovery | T1046 |
| Account Discovery | T1087 |

Technique mappings will be validated against investigation evidence.

## Investigation Findings

### Investigation 01 — Linux Process Execution & Discovery

**Status:** Initial analysis completed

The investigation identified multiple system discovery
commands executed by a common parent process.

Key findings:

- Successful execution of the hostname command.
- Identification of parent-child process relationships.
- Correlation of multiple system discovery commands.
- Analysis of Linux audit logs using Ausearch.
- Behavioural mapping to MITRE ATT&CK T1082.

The observed activity requires additional context
to determine whether it was malicious or legitimate.

[View Full Investigation Report](investigations/process-analysis.md)

### Investigation 02 — SSH Brute Force Detection

**Status:** Initial triage completed

This investigation focused on suspicious SSH authentication activity and post-login process analysis using Linux Auditd.

Key findings:

- Four failed SSH authentication attempts.
- Successful login following repeated authentication failures.
- Correlation of source IP and target account.
- Reconstruction of the authentication timeline.
- Investigation of SSH session 174.
- Potential MITRE ATT&CK T1110.001 activity.
- No confirmed account compromise in the available evidence.

[View Full SSH Investigation Report](investigations/ssh-brute-force.md)

### Investigation 03 — Bash History & Script Analysis

**Status:** Initial analysis completed

This investigation focused on Bash command history,
static shell script analysis and correlation with
previously observed Linux audit events.

Key findings:

- Identification of a user Bash history file.
- Analysis of historical command-line activity.
- Identification of shell script editing and execution.
- Static analysis of the debug.sh script.
- Correlation with previously observed process execution.
- Identification of system diagnostic commands.
- Behavioural mapping to MITRE ATT&CK T1082, T1057 and T1059.004.
- Differentiation between potentially suspicious behaviour and likely administrative activity.

The available evidence was consistent with administrative
system diagnostics. Malicious intent was not established.

[View Full Bash History Investigation Report](investigations/bash-history-analysis.md)

## Evidence

The following screenshots document the investigation
performed using Linux Auditd.

### Hostname Execution

![Hostname Execution](evidence/screenshots/Hostname.png)

### Parent Process Analysis

![Parent Process](evidence/screenshots/02-parent-process.png)

### Child Process Analysis

![Child Processes](evidence/screenshots/03-child-processes.png)

[View Evidence Directory](evidence/screenshots/)

## Skills Developed

- Linux security monitoring
- Audit log analysis
- Threat detection
- Process investigation
- Command-line analysis
- SOC investigation methodology

## References

- [MITRE ATT&CK](https://attack.mitre.org/)
- [Linux Ausearch Documentation](https://man7.org/linux/man-pages/man8/ausearch.8.html)
- [TryHackMe SOC Level 1](https://tryhackme.com/path/outline/soclevel1)

## Disclaimer

This project is intended for educational and defensive cybersecurity purposes. All investigations are conducted in authorised training environments.
