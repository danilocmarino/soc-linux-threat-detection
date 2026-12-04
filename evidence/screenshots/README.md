# Investigation Evidence

## Overview

This directory contains original screenshots collected during three Linux security investigations conducted within a personal SOC home lab.

All evidence was generated within an authorised Ubuntu virtual machine using controlled security simulations and legitimate system diagnostic commands.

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
| 01 | [Hostname.png](Hostname.png) | Initial hostname process execution identified through audit telemetry. |
| 02 | [02-parent-process.png](02-parent-process.png) | Bash parent process, PID 3622, executing the diagnostic script. |
| 03 | [03-child-processes.png](03-child-processes.png) | Seven child processes associated with the same Bash parent process. |

[View Full Investigation](../../investigations/process-analysis.md)

### Investigation 2 — SSH Authentication and Post-Login Activity

| ID | Evidence | Description |
|---|---|---|
| 04 | [04-ssh-failed-authentication.png](04-ssh-failed-authentication.png) | Three failed SSH password authentication attempts within 34 seconds. |
| 05 | [05-ssh-successful-login.png](05-ssh-successful-login.png) | Successful SSH authentication at 13:36:27 following the simulated failures. |
| 06 | [06-ssh-post-login-execution.png](06-ssh-post-login-execution.png) | Four external commands correlated with audit session 10. |

[View Full Investigation](../../investigations/ssh-brute-force.md)

### Investigation 3 — Bash History and Script Analysis

| ID | Evidence | Description |
|---|---|---|
| 07 | [07-bash-history-discovery.png](07-bash-history-discovery.png) | Bash history file discovery, ownership and permissions. |
| 08 | [08-bash-history-analysis.png](08-bash-history-analysis.png) | Filtered Bash history containing relevant system discovery commands. |
| 09 | [09-bash-script-analysis.png](09-bash-script-analysis.png) | Inspection of the custom diagnostic Bash script. |

[View Full Investigation](../../investigations/bash-history-analysis.md)

## Evidence Collection Methodology

Evidence was collected using the following Linux tools:

- auditd — process execution monitoring.
- ausearch — audit event retrieval and filtering.
- journalctl — SSH authentication log analysis.
- grep — relevant event and command history filtering.
- ls — file metadata and permission inspection.
- cat — script content inspection.

Screenshots were selected to present relevant investigative findings clearly. Where necessary, command output was filtered to reduce unrelated information and avoid exposing sensitive command history.

## Evidence Integrity and Limitations

All screenshots originate from the personal Ubuntu laboratory.

Images were converted to PNG format without altering their investigative content.

The screenshots represent selected investigative artefacts rather than complete forensic acquisitions.

The evidence demonstrates controlled security simulations and does not establish a real security compromise.

## Ethical Statement

All activities were performed within a personally controlled and authorised virtual machine.

SSH authentication testing was restricted to the local loopback address, 127.0.0.1.

No external systems or third-party accounts were targeted.

## References

- [Ubuntu — Auditctl Manual](https://manpages.ubuntu.com/manpages/noble/en/man8/auditctl.8.html)
- [Ubuntu — Ausearch Manual](https://manpages.ubuntu.com/manpages/noble/en/man8/ausearch.8.html)
- [Ubuntu — Journalctl Manual](https://manpages.ubuntu.com/manpages/noble/en/man1/journalctl.1.html)
- [GNU Bash — History Facilities](https://www.gnu.org/software/bash/manual/html_node/Bash-History-Facilities.html)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)

---

[Return to Project Overview](../../README.md)
