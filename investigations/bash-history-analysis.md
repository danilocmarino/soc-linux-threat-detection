# Bash History & Script Analysis

## 1. Executive Summary

This investigation examines Linux Bash history and shell
script content to identify potentially suspicious activity
and correlate findings with previously observed audit logs.

The objective is to distinguish legitimate administrative
activity from potentially malicious system discovery.

## 2. Investigation Environment

- Platform: TryHackMe
- Operating System: Ubuntu Linux
- Tools: Bash, Auditd, Ausearch, Find and Cat
- Framework: MITRE ATT&CK

## 3. Bash History Discovery

### Objective

Locate Bash history files within user home directories.

### Command

```bash
sudo find /home -type f -name ".bash_history" 2>/dev/null
```

### Evidence

![Bash History Discovery](../evidence/screenshots/07-bash-history-discovery.webp.png)

### Findings

A Bash history file was identified within a user home
directory, providing a source of evidence for further
command-line investigation.

## 4. Bash History Analysis

### Objective

Review historical commands and identify script-related
activity.

### Command

```bash
sudo cat /home/itsupport/.bash_history
```

### Evidence

![Bash History Analysis](../evidence/screenshots/08-bash-history-analysis.webp.png)

### Findings

The command history contained evidence of:

- Shell script editing.
- Bash script execution.
- Modification of file execution permissions.
- Session termination.

These findings were consistent with the previously
observed process execution activity.

Bash history alone does not establish whether every
recorded command completed successfully.

## 5. Static Script Analysis

### Objective

Inspect the script without executing it and determine
its apparent purpose.

### Evidence

![Bash Script Analysis](../evidence/screenshots/09-bash-script-analysis.webp.png)

### Findings

The script contained commands associated with system
diagnostics and information gathering.

| Command | Purpose |
|---|---|
| hostname | Host identification |
| uname -a | Operating system information |
| lscpu | CPU information |
| uptime | System uptime |
| free -h | Memory utilisation |
| df -hT | Filesystem information |
| ps | Process information |

The observed functionality was consistent with an
administrative system diagnostics script.

## 6. Evidence Correlation

```mermaid
graph TD
    A["Bash History Discovery"]
    B["Historical Command Analysis"]
    C["Static Script Analysis"]
    D["Auditd Process Correlation"]
    E["Behavioural Assessment"]
    F["Likely Administrative Activity"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
```

The Bash history and script content provided additional
context for the previously observed discovery commands.

[Related Process Investigation](process-analysis.md)

## 7. MITRE ATT&CK Mapping

| Tactic | Technique | ID |
|---|---|---|
| Discovery | System Information Discovery | T1082 |
| Discovery | Process Discovery | T1057 |
| Execution | Unix Shell | T1059.004 |

These mappings describe behaviours that may also be
used by adversaries. They do not establish malicious
intent.

## 8. Incident Assessment

| Category | Assessment |
|---|---|
| Activity | System diagnostics |
| Preliminary Risk | Low |
| Malicious Intent | Not established |
| Likely Explanation | Administrative activity |
| Confidence | Moderate |
| Investigation Status | Initial analysis completed |

## 9. Investigation Limitations

- Bash history can be modified or deleted.
- Historical commands do not prove successful execution.
- Static script content does not prove every command ran.
- The available evidence does not establish user intent.
- Additional contextual evidence may be required.

## 10. Security Recommendations

- Monitor unexpected shell script execution.
- Correlate Bash history with Linux audit records.
- Establish normal administrative activity baselines.
- Investigate unusual script permission changes.
- Monitor sensitive files and directories.
- Avoid classifying legitimate administrative commands
  as malicious without sufficient context.

## 11. Conclusion

This investigation demonstrates the importance of
correlating multiple sources of evidence before
classifying security events.

The observed script behaviour was consistent with
legitimate system diagnostics. No confirmed malicious
activity was established from the available evidence.

The investigation highlights the importance of
contextual analysis and false positive reduction
within Security Operations.

## 12. Skills Demonstrated

- Linux Security
- Bash History Analysis
- Static Script Analysis
- Audit Log Correlation
- Threat Detection
- False Positive Analysis
- Incident Triage
- MITRE ATT&CK Mapping
- Technical Documentation

## References

- [GNU Bash History Facilities](https://www.gnu.org/software/bash/manual/html_node/Bash-History-Facilities.html)
- [MITRE ATT&CK - System Information Discovery](https://attack.mitre.org/techniques/T1082/)
- [MITRE ATT&CK - Process Discovery](https://attack.mitre.org/techniques/T1057/)
- [MITRE ATT&CK - Unix Shell](https://attack.mitre.org/techniques/T1059/004/)
- [Linux Ausearch Documentation](https://man7.org/linux/man-pages/man8/ausearch.8.html)

## Disclaimer

This investigation was conducted in an authorised
training environment for educational and defensive
cybersecurity purposes.
