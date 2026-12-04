# Linux Threat Detection Rules

## 1. Overview

This document presents proposed detection logic based on security telemetry collected during the Linux SOC home lab investigations.

The objective is to translate observed security-relevant behaviours into practical detection use cases that could support SOC monitoring, alert triage and incident investigation.

The detection logic is based on Linux audit records, SSH authentication logs and process execution telemetry.

These detections are documented prototypes rather than production-ready or independently validated detection rules.

## 2. Detection Catalogue

| Rule ID | Detection Name | Proposed Severity |
|---|---|---|
| LINUX-001 | Repeated SSH Authentication Failures | Medium |
| LINUX-002 | Successful SSH Login Following Authentication Failures | High |
| LINUX-003 | System Discovery Following SSH Authentication | Medium |
| LINUX-004 | Multiple System Discovery Commands from a Bash Parent Process | Low |

Severity levels are provisional and must be adjusted according to environmental context.

## 3. Detection LINUX-001

### Repeated SSH Authentication Failures

**Objective:** Identify repeated failed SSH password authentication attempts.

**Data Source:** OpenSSH authentication logs collected through systemd journal.

**MITRE ATT&CK:**

- T1110 — Brute Force
- T1110.001 — Password Guessing

**Proposed Severity:** Medium

### Detection Logic

Generate an alert when:

- Three or more failed SSH password authentication events occur within 60 seconds.
- Events originate from the same source IP address.
- Events target the same user account and host.

### Investigation Query

```bash
sudo journalctl -u ssh.service --since "10 minutes ago" --no-pager | grep "Failed password"
```

### Laboratory Evidence

The original investigation documented:

- Three failed authentication attempts.
- A 34-second observation window.
- Source IP address: 127.0.0.1.
- Target account: danilo.

### Potential False Positives

- Incorrect passwords entered by legitimate users.
- Expired or recently changed credentials.
- Misconfigured authentication clients.

### Recommended Analyst Actions

- Review the source IP address.
- Identify the targeted account.
- Examine authentication frequency.
- Search for subsequent successful authentication.
- Determine whether the activity was authorised.

## 4. Detection LINUX-002

### Successful SSH Login Following Authentication Failures

**Objective:** Identify successful authentication following repeated failed login attempts.

**Data Source:** OpenSSH authentication logs.

**MITRE ATT&CK:**

- T1110.001 — Password Guessing
- T1078 — Valid Accounts

**Proposed Severity:** High

### Detection Logic

Generate an alert when:

- The conditions of LINUX-001 are satisfied.
- A successful SSH authentication occurs within five minutes of the final failure.
- The source IP address, target account and destination host match.

### Investigation Query

```bash
sudo journalctl -u ssh.service --since "10 minutes ago" --no-pager | grep -E "Failed password|Accepted password"
```

### Laboratory Evidence

The original investigation documented:

- Three failed SSH authentication attempts.
- Successful authentication at 13:36:27.
- Successful authentication two minutes and fourteen seconds after the final failure.
- Source IP address: 127.0.0.1.

### Potential False Positives

- Legitimate users correcting mistyped passwords.
- Administrative authentication testing.
- Authorised security simulations.

### Recommended Analyst Actions

- Confirm the identity of the authenticated user.
- Review previous authentication failures.
- Investigate the authenticated session.
- Examine subsequent process execution.
- Escalate according to organisational procedures when unauthorised access is suspected.

A successful login following authentication failures does not independently establish account compromise.

## 5. Detection LINUX-003

### System Discovery Following SSH Authentication

**Objective:** Identify system discovery activity following successful SSH authentication.

**Data Sources:**

- OpenSSH authentication logs.
- Linux Audit Framework process execution records.

**MITRE ATT&CK:**

- T1082 — System Information Discovery
- T1033 — System Owner/User Discovery

**Proposed Severity:** Medium

### Detection Logic

Generate an alert when:

- A successful SSH authentication event is identified.
- Three or more distinct system discovery commands are executed within five minutes.
- Process execution records can be reliably associated with the authenticated session.

Example monitored commands:

- whoami
- hostname
- uname
- id

### Investigation Query

```bash
sudo ausearch --session 10 -i
```

Session 10 represents the audit session identified during the original investigation. Replace this value with the relevant session identifier when investigating new activity.

### Laboratory Evidence

Four external commands were correlated with audit session 10:

- whoami
- hostname
- uname
- id

The pwd command was also present in the Bash history investigation. As a shell builtin, it may execute without generating a separate execve event.

### Potential False Positives

- Routine system administration.
- Troubleshooting activities.
- Inventory collection.
- Authorised security testing.

### Recommended Analyst Actions

- Identify the authenticated account.
- Review the audit session identifier.
- Examine command arguments.
- Investigate additional process execution.
- Determine whether the activity is consistent with the user's expected responsibilities.

## 6. Detection LINUX-004

### Multiple System Discovery Commands from a Bash Parent Process

**Objective:** Identify clustered system discovery commands executed by a common Bash parent process.

**Data Source:** Linux Audit Framework.

**MITRE ATT&CK:**

- T1059.004 — Unix Shell
- T1082 — System Information Discovery
- T1057 — Process Discovery

**Proposed Severity:** Low

### Detection Logic

Generate an alert when:

- A Bash parent process is identified.
- Five or more distinct monitored discovery commands execute within 60 seconds.
- The processes share the same parent process ID on the same host.

Example monitored commands:

- hostname
- uname
- lscpu
- uptime
- free
- df
- ps

### Investigation Query

```bash
sudo ausearch -pp 3622 -i
```

Parent process ID 3622 represents the Bash process identified during the original investigation.

Replace this value with the relevant parent process ID when investigating new activity.

### Laboratory Evidence

The original investigation identified seven child processes associated with the diagnostic Bash script.

### Potential False Positives

- System health monitoring scripts.
- Administrative diagnostics.
- Automated inventory collection.
- Performance monitoring tools.

### Recommended Analyst Actions

- Identify the parent process.
- Review the associated executable and command arguments.
- Examine the script contents where available.
- Determine the execution context.
- Compare the activity with established administrative baselines.

## 7. Detection Correlation Workflow

```mermaid
graph TD
    A["SSH Authentication Failures"] --> B["LINUX-001"]
    B --> C["Successful SSH Authentication"]
    C --> D["LINUX-002"]
    D --> E["Authenticated Session Investigation"]
    E --> F["System Discovery Activity"]
    F --> G["LINUX-003"]
    H["Linux Process Execution Telemetry"] --> I["Bash Parent-Child Correlation"]
    I --> J["LINUX-004"]
    G --> K["SOC Analyst Triage"]
    J --> K
    K --> L["Context and Evidence Review"]
    L --> M["Investigation or Closure"]
```

## 8. Detection Validation Plan

| Rule ID | Proposed Test Scenario | Expected Result | Validation Status |
|---|---|---|---|
| LINUX-001 | Three failed SSH authentications within 60 seconds | Alert generated | Pending |
| LINUX-002 | Successful login within five minutes of repeated failures | Correlation alert generated | Pending |
| LINUX-003 | Multiple discovery commands following SSH authentication | Session-based alert generated | Pending |
| LINUX-004 | Multiple discovery commands from a common Bash parent | Process-based alert generated | Pending |

Additional negative test cases should include:

- A single failed SSH authentication.
- Successful authentication without preceding failures.
- Discovery commands outside the configured time window.
- Commands executed by unrelated parent processes.
- Legitimate administrative diagnostic scripts.

The original investigations provide supporting evidence for these detection concepts. Automated alert generation and negative test cases have not yet been validated.

## 9. Detection Limitations

- Detection thresholds are proposed laboratory values.
- Authentication events require reliable parsing and normalisation.
- Process IDs may be reused.
- Session correlation depends on available audit metadata.
- Bash builtin commands may not generate separate execve records.
- The original audit rule monitored 64-bit execve system calls.
- Legitimate administrative activity may trigger detections.
- No production SIEM integration has been implemented.
- Investigation queries do not independently implement automated alert generation.
- MITRE ATT&CK mappings describe relevant behaviours rather than proof of malicious intent.

## 10. Future Improvements

- Implement automated event correlation.
- Develop structured Sigma detection rules.
- Integrate Linux security telemetry with a SIEM platform.
- Validate detection thresholds.
- Perform positive and negative detection testing.
- Measure false-positive rates.
- Establish administrative activity baselines.
- Improve process and authentication session correlation.
- Document alert triage and escalation procedures.

## 11. Related Investigations

- [Linux Process Execution Analysis](../investigations/process-analysis.md)
- [SSH Authentication and Post-Login Activity](../investigations/ssh-brute-force.md)
- [Bash History and Script Analysis](../investigations/bash-history-analysis.md)
- [Laboratory Setup Guide](../lab-setup/README.md)
- [Investigation Evidence](../evidence/screenshots/README.md)

## 12. References

- [MITRE ATT&CK — Brute Force](https://attack.mitre.org/techniques/T1110/)
- [MITRE ATT&CK — Password Guessing](https://attack.mitre.org/techniques/T1110/001/)
- [MITRE ATT&CK — Valid Accounts](https://attack.mitre.org/techniques/T1078/)
- [MITRE ATT&CK — Unix Shell](https://attack.mitre.org/techniques/T1059/004/)
- [MITRE ATT&CK — System Information Discovery](https://attack.mitre.org/techniques/T1082/)
- [MITRE ATT&CK — System Owner/User Discovery](https://attack.mitre.org/techniques/T1033/)
- [MITRE ATT&CK — Process Discovery](https://attack.mitre.org/techniques/T1057/)
- [Sigma Detection Rules Documentation](https://sigmahq.io/docs/)
- [Ubuntu — Ausearch Manual](https://manpages.ubuntu.com/manpages/noble/en/man8/ausearch.8.html)
- [Ubuntu — Journalctl Manual](https://manpages.ubuntu.com/manpages/noble/en/man1/journalctl.1.html)

---

[Return to Main Project](../README.md)
