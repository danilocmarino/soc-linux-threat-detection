# Investigation Evidence

## Overview

This directory contains nine original screenshots collected during three Linux security investigations conducted within a personal SOC home lab.

All evidence was generated within an authorised Ubuntu virtual machine.

## Lab Environment

| Component | Details |
|---|---|
| Operating System | Ubuntu 24.04.5 LTS |
| Virtualisation | Oracle VirtualBox |
| Hostname | danilo-VirtualBox |
| Monitoring Tools | auditd and systemd journal |
| Investigation Date | 4 December 2026 |
| Evidence Format | PNG |
| Total Screenshots | 9 |

## Evidence Index

### Investigation 1 — Linux Process Execution Analysis

| ID | Evidence | Description |
|---|---|---|
| 01 | [01-hostname.png](01-hostname.png) | Initial hostname process execution identified through audit telemetry. |
| 02 | [02-parent-process.png](02-parent-process.png) | Bash parent process, PID 3622, executing the diagnostic script. |
| 03 | [03-child-processes.png](03-child-processes.png) | Seven child processes associated with the same Bash parent process. |

[View Full Investigation](../../investigations/process-analysis.md)

### Investigation 2 — SSH Authentication and Post-Login Activity

| ID | Evidence | Description |
|---|---|---|
| 04 | [04-ssh-failed-authentication.png](04-ssh-failed-authentication.png) | Three failed SSH password authentication attempts within 34 seconds. |
| 05 | [05-ssh-successful-login.png](05-ssh-successful-login.png) | Successful SSH authentication at 13:36:27 following the simulated failures. |
| 06 | [06-ssh-post-login-execution.webp.png](06-ssh-post-login-execution.webp.png) | Four external commands correlated with audit session 10. |

[View Full Investigation](../../investigations/ssh-brute-force.md)

### Investigation 3 — Bash History and Script Analysis

| ID | Evidence | Description |
|---|---|---|
| 07 | [07-bash-history-discovery.png](07-bash-history-discovery.png) | Bash history file discovery, ownership and permissions. |
| 08 | [08-bash-history-analysis.png](08-bash-history-analysis.png) | Filtered Bash history containing relevant system discovery commands. |
| 09 | [09-bash-script-analysis.png](09-bash-script-analysis.png) | Inspection of the custom diagnostic Bash script. |

[View Full Investigation](../../investigations/bash-history-analysis.md)

## Evidence Collection Methodology

- auditd — process execution monitoring.
- ausearch — audit event retrieval, filtering and process correlation.
- journalctl — SSH authentication log investigation.
- grep — filtering relevant authentication events and Bash history entries.
- ls — file metadata, ownership and permission inspection.
- cat — diagnostic script content inspection.

Screenshots were collected to document relevant findings during each investigation.

The evidence was organised into three investigation categories to support traceability between technical findings and supporting artefacts.

## Evidence Correlation Summary

| Investigation | Evidence IDs | Primary Findings |
|---|---|---|
| Linux Process Execution Analysis | 01–03 | Bash parent process and seven associated child processes |
| SSH Authentication and Post-Login Activity | 04–06 | Three failed authentication attempts, successful login and four external commands associated with audit session 10 |
| Bash History and Script Analysis | 07–09 | Command history artefacts, script inspection and correlation with Linux audit telemetry |

## Evidence Handling and Integrity

The screenshots were retained as supporting visual artefacts for the documented laboratory investigations.

The following evidence handling principles are relevant to this project:

- Preserve original evidence files.
- Maintain consistent evidence naming conventions.
- Associate each screenshot with its corresponding investigation.
- Document relevant timestamps and technical findings.
- Avoid unnecessary disclosure of sensitive information.
- Distinguish observed evidence from analytical conclusions.
- Document evidence collection limitations.

Cryptographic hash verification and formal chain-of-custody procedures are not documented for this laboratory investigation.

The screenshots should therefore be treated as supporting laboratory evidence rather than independently verified forensic acquisitions.

## Evidence Limitations

- All evidence was generated within a controlled Ubuntu virtual machine.
- Screenshots represent selected observations rather than complete log exports.
- Raw audit and authentication logs are not included in this evidence directory.
- Bash history may be incomplete or modified.
- The audit configuration monitored 64-bit execve system calls.
- Successful execve events do not establish successful program completion.
- The SSH activity originated from the local loopback interface.
- The observed activity does not establish malicious intent or unauthorised access.

## Investigation Classification

| Assessment Field | Result |
|---|---|
| Environment | Personal SOC Home Lab |
| Total Investigations | 3 |
| Total Evidence Artefacts | 9 |
| Evidence Type | Screenshots |
| Activity Classification | Authorised laboratory activity |
| Confirmed Compromise | None identified |
| Investigation Status | Completed |

## Future Evidence Collection Improvements

Potential improvements for future investigations include:

- Exporting relevant raw audit logs.
- Exporting SSH authentication events.
- Generating SHA-256 hashes for evidence files.
- Maintaining an evidence manifest.
- Recording collection timestamps and time zones.
- Documenting evidence acquisition procedures.
- Maintaining a formal chain-of-custody record where appropriate.

These improvements are proposed for future laboratory investigations and have not been implemented as part of the documented evidence collection.

## References

- [NIST SP 800-86 — Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final)
- [Ubuntu — Ausearch Manual](https://manpages.ubuntu.com/manpages/noble/en/man8/ausearch.8.html)
- [Ubuntu — Auditctl Manual](https://manpages.ubuntu.com/manpages/noble/en/man8/auditctl.8.html)
- [Ubuntu — Journalctl Manual](https://manpages.ubuntu.com/manpages/noble/en/man1/journalctl.1.html)
- [GNU Bash — History Facilities](https://www.gnu.org/software/bash/manual/html_node/Bash-History-Facilities.html)

---

[Return to Main Project](../../README.md)

