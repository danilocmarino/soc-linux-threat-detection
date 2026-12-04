# Linux Process Execution & Discovery Investigation

## 1. Executive Summary

This investigation focuses on identifying and analysing
Linux process execution using Auditd in an authorised
cybersecurity training environment.

The scenario involves a simulated SIEM alert triggered
by an increase in system discovery activity.

## 2. Investigation Environment

- Platform: TryHackMe
- Room: Linux Threat Detection 2
- Operating System: Ubuntu Linux
- Tools: Auditd, Ausearch and Bash
- Framework: MITRE ATT&CK

## 3. Initial Process Investigation

### Objective

Identify the execution of the hostname command and
determine its associated process information.

### Command

```bash
sudo ausearch -i -x hostname
```

### Evidence

![Hostname Execution](../evidence/screenshots/Hostname.png)

### Analysis

The audit logs confirmed successful execution of
the hostname command.

| Field | Observed Value |
|---|---|
| Executable | /usr/bin/hostname |
| PID | 3772 |
| PPID | 3771 |
| System Call | execve |
| Execution Status | Successful |

The parent process ID provided a starting point
for further investigation.

## 4. Parent Process Analysis

### Objective

Identify the process responsible for launching
the hostname command.

### Command

```bash
sudo ausearch -p 3771 -i
```

### Evidence

![Parent Process Analysis](../evidence/screenshots/02-parent-process.png)

### Analysis

The audit records identified a Bash process
executing a shell script.

This established a relationship between the
script and the observed discovery activity.

## 5. Child Process Analysis

### Objective

Identify additional commands executed by the
same parent process.

### Command

```bash
sudo ausearch -pp 3771 -i
```

### Evidence

![Child Process Analysis](../evidence/screenshots/03-child-processes.png)

### Analysis

Multiple system information gathering commands
were associated with the same parent process.

Observed commands included:

- hostname
- uname -a
- lscpu

The shared PPID allowed the events to be
correlated into a partial process tree.

## 6. Process Tree

```mermaid
graph TD
    A["Parent Process - PID 3759"]
    B["Bash Script - PID 3771"]
    C["hostname - PID 3772"]
    D["uname -a - PID 3773"]
    E["lscpu - PID 3774"]
    A --> B
    B --> C
    B --> D
    B --> E
```

This diagram represents the partial process tree
observed in the available audit records.

## 7. MITRE ATT&CK Mapping

| Tactic | Technique | ID |
|---|---|---|
| Discovery | System Information Discovery | T1082 |
| Execution | Unix Shell | T1059.004 |

The observed behaviour is consistent with these
techniques. However, the commands alone do not
establish malicious intent.

## 8. Key Findings

- Successful process execution was identified.
- Parent-child process relationships were established.
- Multiple discovery commands shared the same PPID.
- Auditd provided visibility into process activity.
- Additional context is required to determine intent.

## 9. Security Recommendations

- Monitor unusual shell script execution.
- Correlate process activity with authentication logs.
- Investigate unexpected discovery command sequences.
- Establish a baseline of legitimate administrative activity.
- Review suspicious parent-child process relationships.

## 10. Conclusion

This investigation demonstrates how Linux audit logs
can support SOC investigations through process
correlation and behavioural analysis.

The investigation strengthened practical skills in
Linux security monitoring, threat detection,
process analysis and MITRE ATT&CK mapping.

## References

- [MITRE ATT&CK - T1082](https://attack.mitre.org/techniques/T1082/)
- [MITRE ATT&CK - T1059.004](https://attack.mitre.org/techniques/T1059/004/)
- [Linux Ausearch Documentation](https://man7.org/linux/man-pages/man8/ausearch.8.html)

## Disclaimer

This project is intended for educational and defensive
cybersecurity purposes. All activities were performed
in an authorised training environment.
