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
| T1082 | System Information Discovery | Host, operating system, CPU and resource information |
| T1033 | System Owner/User Discovery | User and group identification through whoami and id |
| T1057 | Process Discovery | Running process enumeration through ps aux |

The MITRE ATT&CK mappings describe behaviours that may be associated with adversarial discovery activities.

However, all observed commands were intentionally executed within an authorised laboratory. The presence of these commands alone does not establish malicious intent.

## 9. Evidence Assessment

| Evidence Source | Finding | Limitation |
|---|---|---|
| Bash History | Relevant system discovery commands | May be incomplete or modified |
| Script Contents | Seven diagnostic commands | Does not independently prove execution |
| Linux Audit Records | Seven child processes associated with PID 3622 | Limited to configured audit rules |
| SSH Audit Session | Four external commands associated with session 10 | Bash builtins may not generate execve events |

The correlation of multiple evidence sources provided a stronger basis for reconstructing the laboratory activity than relying on Bash history alone.

The absence of bash debug.sh from the filtered history output did not invalidate the independent process execution evidence recorded by auditd.

A successful execve event confirms successful executable invocation, but does not establish that the invoked program completed successfully.

## 10. SOC Analyst Assessment

| Assessment Field | Result |
|---|---|
| Activity | System discovery and diagnostic script execution |
| Classification | Authorised laboratory activity |
| Script | /home/danilo/debug.sh |
| Parent Process | Bash |
| Parent PID | 3622 |
| Associated Child Processes | 7 |
| SSH Audit Session | 10 |
| Malicious Activity | Not established |
| Confirmed Compromise | None identified |
| Disposition | Closed — authorised laboratory activity |

Although system discovery commands are commonly used for legitimate administration, similar behaviour may warrant investigation when associated with unexpected authentication events, unusual parent processes or unauthorised accounts.

The diagnostic script and the SSH session represent separate activity sequences correlated through their respective evidence sources.

## 11. Detection and Response Recommendations

Recommended defensive measures include:

- Monitoring unexpected Bash script execution.
- Correlating shell activity with authentication events.
- Investigating unusual parent-child process relationships.
- Identifying clusters of system discovery commands within short time periods.
- Reviewing suspicious script contents, ownership and permissions.
- Maintaining centralised Linux audit logging.
- Preserving relevant command history and audit records during incident investigations.
- Establishing baselines for legitimate administrative activities.

In a production environment, detection logic should consider execution context, account privileges, process ancestry and expected administrative behaviour to reduce false positives.

These recommendations represent proposed defensive measures and were not independently validated during this investigation.

## 12. Investigation Limitations

- Bash history is not a tamper-resistant forensic evidence source.
- Commands may be excluded from history depending on shell configuration.
- History entries may not be written to disk immediately.
- History line numbers do not independently establish execution timestamps.
- File modification timestamps do not establish when individual commands were executed.
- Bash builtin commands may not generate separate execve events.
- The audit configuration monitored 64-bit execve system calls.
- Script contents alone do not prove that every command was executed.
- Successful execve events do not establish successful program completion.
- Selected screenshots do not represent a complete forensic acquisition.
- The investigation was limited to a controlled Ubuntu virtual machine.

## 13. Investigation Conclusion

This investigation demonstrated how Bash command history, script contents and Linux audit telemetry can be combined to reconstruct security-relevant endpoint activity.

The analysis identified system discovery commands associated with SSH audit session 10 and independently correlated seven child processes with the diagnostic Bash script executed by parent PID 3622.

The investigation also demonstrated the importance of understanding the limitations of individual evidence sources and validating findings through independent telemetry.

All observed activities were consistent with the authorised personal SOC home lab scenario.

No malicious compromise or unauthorised activity was established.

**Investigation Status: Completed**

## 14. Skills Demonstrated

- Linux endpoint investigation
- Bash history analysis
- Script inspection
- Process execution analysis
- Parent-child process correlation
- Linux audit telemetry analysis
- Cross-source evidence correlation
- MITRE ATT&CK mapping
- Security event triage
- False-positive assessment
- Technical investigation documentation

## 15. References

- [MITRE ATT&CK — T1059.004: Unix Shell](https://attack.mitre.org/techniques/T1059/004/)
- [MITRE ATT&CK — T1082: System Information Discovery](https://attack.mitre.org/techniques/T1082/)
- [MITRE ATT&CK — T1033: System Owner/User Discovery](https://attack.mitre.org/techniques/T1033/)
- [MITRE ATT&CK — T1057: Process Discovery](https://attack.mitre.org/techniques/T1057/)
- [GNU Bash — History Facilities](https://www.gnu.org/software/bash/manual/html_node/Bash-History-Facilities.html)
- [GNU Bash — Bash History Builtins](https://www.gnu.org/software/bash/manual/html_node/Bash-History-Builtins.html)
- [Ubuntu — Ausearch Manual](https://manpages.ubuntu.com/manpages/noble/en/man8/ausearch.8.html)
- [Ubuntu — Auditctl Manual](https://manpages.ubuntu.com/manpages/noble/en/man8/auditctl.8.html)
- [Linux — Execve Manual](https://man7.org/linux/man-pages/man2/execve.2.html)

