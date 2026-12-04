# SSH Authentication and Post-Login Activity Investigation

## 1. Investigation Overview

This investigation demonstrates how a SOC analyst can identify repeated SSH authentication failures, investigate successful authentication events and correlate subsequent process execution using Linux security telemetry.

The scenario was simulated within a personal SOC home lab using an authorised Ubuntu virtual machine.

Three unsuccessful password authentication attempts were manually generated, followed by a successful SSH login and controlled system discovery activities.

## 2. Lab Environment

| Component | Details |
|---|---|
| Operating System | Ubuntu 24.04.5 LTS |
| Virtualisation | Oracle VirtualBox |
| Hostname | danilo-VirtualBox |
| User Account | danilo |
| SSH Server | OpenSSH |
| Source IP Address | 127.0.0.1 |
| Destination Port | 22 |
| Monitoring Tools | auditd and systemd journal |
| Investigation Tools | ausearch and journalctl |
| Investigation Date | 4 December 2026 |
| Environment | Personal SOC Home Lab |

## 3. SSH Environment Configuration

The OpenSSH Server was installed and configured to accept local connections.

The SSH socket was restricted to the loopback address to prevent unnecessary network exposure.

```ini
[Socket]
ListenStream=
ListenStream=127.0.0.1:22
```

The SSH socket was verified as active and listening on 127.0.0.1:22.

Password authentication was enabled for the controlled simulation.

## 4. Failed SSH Authentication Analysis

Three unsuccessful password authentication attempts were generated manually.

The following command was used to investigate authentication failures:

```bash
sudo journalctl -u ssh.service --since "10 minutes ago" --no-pager | grep "Failed password"
```

![Failed SSH Authentication](../evidence/screenshots/04-ssh-failed-authentication.png)

### Findings

| Timestamp | Username | Source IP | Source Port | SSH PID | Result |
|---|---|---|---|---|---|
| 13:33:39 | danilo | 127.0.0.1 | 59434 | 4740 | Failed |
| 13:34:03 | danilo | 127.0.0.1 | 59434 | 4740 | Failed |
| 13:34:13 | danilo | 127.0.0.1 | 59434 | 4740 | Failed |

Three authentication failures were recorded within a 34-second period.

The matching username, source IP address, source port and SSH process ID indicate that the three authentication failures were associated with the same SSH connection.

This activity represents a controlled password guessing simulation rather than an automated brute-force attack.

## 5. Successful SSH Authentication Analysis

Following the failed authentication attempts, a successful SSH login was recorded.

![Successful SSH Authentication](../evidence/screenshots/05-ssh-successful-login.png)

### Findings

| Field | Value |
|---|---|
| Successful Authentication | 13:36:27 |
| Username | danilo |
| Source IP Address | 127.0.0.1 |
| Time Since Last Failure | 2 minutes and 14 seconds |
| Authentication Result | Success |

The successful authentication occurred shortly after the three failed password attempts.

In a production environment, this sequence could warrant further investigation to determine whether the authentication was legitimate or associated with unauthorised access.

## 6. Post-Login Process Execution Analysis

Linux audit telemetry was examined to identify process execution associated with the authenticated SSH session.

The investigation identified audit session 10.

![SSH Post-Login Process Execution](../evidence/screenshots/06-ssh-post-login-execution.webp.png)

### Identified Commands

| Command | Purpose | Audit Session |
|---|---|---|
| whoami | Current user identification | 10 |
| hostname | Host identification | 10 |
| uname -a | Operating system and kernel discovery | 10 |
| id | User and group identification | 10 |

Four external commands were correlated with audit session 10.

The pwd command was also identified during the Bash history investigation. As a Bash builtin, it does not normally generate a separate execve event.

These commands represent legitimate system discovery activities performed within the authorised laboratory.

## 7. Investigation Timeline

| Timestamp | Event |
|---|---|
| 13:33:39 | First failed SSH authentication |
| 13:34:03 | Second failed SSH authentication |
| 13:34:13 | Third failed SSH authentication |
| 13:36:27 | Successful SSH authentication |
| Following authentication | System discovery commands associated with audit session 10 |

## 8. Evidence Correlation

```mermaid
graph TD
    A["Three Failed SSH Authentication Attempts"]
    A --> B["Successful SSH Authentication"]
    B --> C["Audit Session 10"]
    C --> D["whoami"]
    C --> E["hostname"]
    C --> F["uname -a"]
    C --> G["id"]
    D --> H["Controlled System Discovery"]
    E --> H
    F --> H
    G --> H
    H --> I["Authorised Laboratory Activity"]
```

Authentication logs and Linux audit telemetry provided complementary evidence for reconstructing the simulated activity.

Bash history provided additional context for the commands entered during the investigation.

Related investigation:

- [Bash History and Script Analysis](bash-history-analysis.md)

## 9. MITRE ATT&CK Mapping

| Technique ID | Technique | Observed or Simulated Behaviour |
|---|---|---|
| T1110 | Brute Force | Repeated authentication failures |
| T1110.001 | Password Guessing | Manual incorrect password attempts |
| T1078 | Valid Accounts | Successful authentication using valid credentials |
| T1059.004 | Unix Shell | Bash command execution |
| T1082 | System Information Discovery | Host and operating system identification |
| T1033 | System Owner/User Discovery | User and group identification |

These mappings describe behaviours reproduced within a controlled laboratory and do not establish malicious intent.

## 10. SOC Analyst Assessment

| Assessment Field | Result |
|---|---|
| Activity | Simulated SSH password guessing and system discovery |
| Classification | Authorised security simulation |
| Source | Local loopback interface |
| Unauthorised Access | Not established |
| Confirmed Compromise | None |
| Disposition | Closed — authorised laboratory activity |

In a production environment, a SOC analyst should investigate the surrounding authentication events, source reputation, account ownership and subsequent endpoint activity before determining the severity of a potential incident.

## 11. Detection and Response Recommendations

Recommended defensive measures include:

- Monitoring repeated SSH authentication failures.
- Correlating successful authentication with preceding failures.
- Reviewing unusual post-authentication process execution.
- Restricting SSH access to authorised networks.
- Using SSH key-based authentication where appropriate.
- Disabling password authentication where operationally feasible.
- Maintaining centralised authentication and endpoint logging.
- Investigating unexpected account activity.

These recommendations are proposed defensive measures rather than controls validated during this investigation.

## 12. Investigation Limitations

- The investigation was conducted within a controlled virtual machine.
- Only three manual password authentication failures were generated.
- No automated brute-force attack was performed.
- All SSH connections originated from the local loopback interface.
- The audit configuration monitored 64-bit execve system calls.
- Bash builtin commands may not generate separate execve events.
- Bash history may be incomplete or modified.
- Selected screenshots do not represent a complete forensic acquisition.
- Temporal correlation alone does not establish malicious intent or prove that separate connections originated from the same actor.

## 13. Investigation Conclusion

This investigation demonstrated the practical analysis of SSH authentication failures, successful authentication events and post-login process execution using Linux security telemetry.

By correlating authentication logs, audit session information and Bash history artefacts, the investigation reconstructed a controlled sequence of security-relevant activity.

The observed activity was classified as an authorised laboratory simulation.

No malicious compromise or unauthorised access was established.

**Investigation Status: Completed**

## 14. References

- [MITRE ATT&CK — T1110: Brute Force](https://attack.mitre.org/techniques/T1110/)
- [MITRE ATT&CK — T1110.001: Password Guessing](https://attack.mitre.org/techniques/T1110/001/)
- [MITRE ATT&CK — T1078: Valid Accounts](https://attack.mitre.org/techniques/T1078/)
- [MITRE ATT&CK — T1059.004: Unix Shell](https://attack.mitre.org/techniques/T1059/004/)
- [MITRE ATT&CK — T1082: System Information Discovery](https://attack.mitre.org/techniques/T1082/)
- [MITRE ATT&CK — T1033: System Owner/User Discovery](https://attack.mitre.org/techniques/T1033/)
- [Ubuntu — OpenSSH Server](https://documentation.ubuntu.com/server/how-to/security/openssh-server/)
- [Ubuntu — Journalctl Manual](https://manpages.ubuntu.com/manpages/noble/en/man1/journalctl.1.html)
- [Ubuntu — Ausearch Manual](https://manpages.ubuntu.com/manpages/noble/en/man8/ausearch.8.html)
- [GNU Bash — History Facilities](https://www.gnu.org/software/bash/manual/html_node/Bash-History-Facilities.html)

