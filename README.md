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

Potential techniques to investigate:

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

Pending further evidence collection and analysis.

## Evidence

Screenshots and sanitised log extracts will be added as the investigation progresses.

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
