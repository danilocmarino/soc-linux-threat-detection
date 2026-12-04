# SSH Brute Force Detection & Authentication Investigation

## 1. Executive Summary

This investigation focuses on detecting suspicious SSH
authentication activity using Linux Auditd.

Four failed authentication attempts were identified,
followed by a successful SSH login involving the same
source IP address and target account.

The objective was to investigate potential password
guessing activity and examine the subsequent session.

## 2. Investigation Environment

- Platform: TryHackMe
- Room: Linux Threat Detection 2
- Operating System: Ubuntu Linux
- Tools: Auditd, Ausearch and Bash
- Framework: MITRE ATT&CK

## 3. Failed Authentication Analysis

### Command

```bash
sudo ausearch -m USER_AUTH -sv no -i
```

### Evidence

![Failed SSH Authentication](../evidence/screenshots/04-ssh-failed-authentication.webp.png)

### Findings

| Field | Observed Value |
|---|---|
| Event Type | USER_AUTH |
| Target Account | ubuntu |
| Source IP | 10.14.105.255 |
| Service | SSH |
| Executable | /usr/sbin/sshd |
| Failed Attempts | 4 |
| Result | Failed |

Four authentication failures were recorded within
approximately 87 seconds.

This pattern warrants further investigation for
potential password guessing activity.

## 4. Successful Login Analysis

### Commands

```bash
sudo ausearch -m USER_AUTH -sv yes -i
sudo ausearch -m USER_LOGIN -i
```

### Evidence

![Successful SSH Login](../evidence/screenshots/05-ssh-successful-login.webp.png)

### Findings

A successful SSH login was recorded for the ubuntu
account following four failed login attempts.

| Field | Observed Value |
|---|---|
| Account | ubuntu |
| Source IP | 10.14.105.255 |
| Session ID | 174 |
| Process ID | 3851 |
| Login Result | Successful |

The successful login occurred approximately 18 seconds
after the final failed login event.

## 5. Incident Timeline

| Time | Account | Event |
|---|---|---|
| 18:29:37 | itsupport | Successful login |
| 18:43:52 | ubuntu | Failed login |
| 18:43:58 | ubuntu | Failed login |
| 18:44:02 | ubuntu | Failed login |
| 18:45:19 | ubuntu | Failed login |
| 18:45:37 | ubuntu | Successful login |

```mermaid
graph TD
    A["SSH Authentication Activity"]
    B["Four Failed Login Attempts"]
    C["Successful Login"]
    D["Session 174"]
    E["Process Execution Analysis"]
    F["Further Investigation Required"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
```

## 6. Post-Login Investigation

### Commands

```bash
sudo ausearch --session 174 -i
sudo ausearch --session 174 -m EXECVE -i
```

### Evidence

![Post-Login Execution](../evidence/screenshots/06-ssh-post-login-execution.webp.png)

### Findings

The audit records showed processes associated with
session initialisation, including:

- /usr/bin/dash
- /usr/bin/env
- /etc/update-motd.d

The visible activity was consistent with normal Linux
session initialisation.

No confirmed malicious execution was identified in
the available screenshot. A complete session review
would be required to assess further activity.

## 7. MITRE ATT&CK Mapping

| Tactic | Technique | ID | Assessment |
|---|---|---|---|
| Credential Access | Brute Force | T1110 | Potential |
| Credential Access | Password Guessing | T1110.001 | Potential |
| Initial Access | Valid Accounts | T1078 | Requires validation |

These mappings represent investigation hypotheses,
not confirmed adversarial techniques.

## 8. Incident Classification

| Category | Assessment |
|---|---|
| Incident Type | Suspicious SSH Authentication |
| Preliminary Severity | Medium |
| Successful Login | Confirmed |
| Malicious Intent | Unconfirmed |
| Account Compromise | Unconfirmed |
| Investigation Status | Initial Triage Completed |

## 9. Security Recommendations

- Monitor repeated SSH authentication failures.
- Correlate failed and successful login events.
- Implement SSH key-based authentication.
- Disable password authentication where appropriate.
- Consider rate limiting and Fail2ban.
- Restrict SSH access to authorised networks.
- Forward authentication logs to a SIEM.
- Investigate unusual post-login process execution.
- Establish normal authentication behaviour baselines.

## 10. Conclusion

This investigation demonstrates how Linux audit logs
can support the detection and investigation of
suspicious SSH authentication activity.

The correlation of failed authentication attempts,
successful login events and session identifiers
provided useful context for initial incident triage.

However, the available evidence does not establish
that the account was compromised or that the login
was performed by an attacker.

## 11. Skills Demonstrated

- Linux Security Monitoring
- Authentication Log Analysis
- SSH Security
- Threat Detection
- Incident Triage
- Timeline Reconstruction
- Event Correlation
- Post-Login Investigation
- MITRE ATT&CK Mapping
- Technical Report Writing

## References

- [MITRE ATT&CK - Brute Force](https://attack.mitre.org/techniques/T1110/)
- [MITRE ATT&CK - Password Guessing](https://attack.mitre.org/techniques/T1110/001/)
- [MITRE ATT&CK - Valid Accounts](https://attack.mitre.org/techniques/T1078/)
- [Linux Ausearch Documentation](https://man7.org/linux/man-pages/man8/ausearch.8.html)
- [Ubuntu SSH Documentation](https://documentation.ubuntu.com/server/how-to/security/openssh-server/)

## Disclaimer

This investigation was conducted in an authorised
training environment for educational and defensive
cybersecurity purposes.
