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

The matching
