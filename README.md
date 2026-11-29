# Phase 05 – Wazuh Agent Troubleshooting and Root Cause Analysis

## Objective

Investigate and resolve Windows agent startup and enrollment failures using a structured troubleshooting methodology.

## Incident 01 – Windows Service Startup Failure

### Symptoms

Attempting to start the Wazuh agent returned:

```text
Start-Service : Service 'Wazuh (WazuhSvc)' cannot be started.

Cannot open WazuhSvc service on computer '.'.
```

### Investigation

The error suggested that PowerShell lacked sufficient privileges to access and start the Windows service.

Administrative privileges were checked using:

```powershell
([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
```

### Remediation

PowerShell was reopened using Run as administrator.

The service was started and verified:

```powershell
Start-Service -Name WazuhSvc
Get-Service -Name WazuhSvc
```

Subsequent service checks were reported as successful.

### Outcome

The service startup issue was resolved without reinstalling the Windows agent.

---

## Incident 02 – Windows Agent Enrollment Failure

### Symptoms

The Wazuh Manager displayed only its local agent.

```bash
sudo /var/ossec/bin/agent_control -l
```

Observed result:

```text
ID: 000, Name: wazuh-server (server),
IP: 127.0.0.1, Active/Local
```

The Windows endpoint was absent from the registered agents list.

### Initial Hypotheses

Potential causes included:

- Agent service failure
- Network connectivity failure
- Firewall restrictions
- Incorrect manager address
- Enrollment service failure
- Agent version incompatibility

### Investigation Step 1 – Verify Agent Service

```powershell
Get-Service -Name WazuhSvc
```

The Windows agent service was reported as running.

### Investigation Step 2 – Verify Connectivity

```powershell
Test-NetConnection 192.168.168.10 -Port 1514
Test-NetConnection 192.168.168.10 -Port 1515
```

Both tests were reported as successful.

This reduced the likelihood of a network connectivity or firewall issue involving the intended manager address.

### Investigation Step 3 – Verify Manager Listening Ports

```bash
sudo ss -lntp | grep -E ':(1514|1515)\b'
```

Observed results confirmed that wazuh-remoted and wazuh-authd were listening on their respective ports.

### Investigation Step 4 – Inspect Agent Configuration

```powershell
Select-String `
-Path "C:\Program Files (x86)\ossec-agent\ossec.conf" `
-Pattern "<client>" -Context 0,35
```

The following incorrect configuration was identified:

```xml
<server>
  <address>192.168.77.2</address>
  <port>1514</port>
  <protocol>tcp</protocol>
</server>
```

### Investigation Step 5 – Analyze Agent Logs

```powershell
Get-Content "C:\Program Files (x86)\ossec-agent\ossec.log" -Tail 50
```

Observed error:

```text
INFO: Requesting a key from server: 192.168.77.2

ERROR: (1208): Unable to connect to enrollment service at '[192.168.77.2]:1515'
```

The error occurred repeatedly.

## Root Cause

The Windows Wazuh agent was configured to communicate with 192.168.77.2 instead of the correct Wazuh Manager host-only IP address, 192.168.168.10.

The incorrect address was consistent with a VMware NAT gateway address.

Although connectivity tests to the correct server were successful, the agent was attempting enrollment against a different destination.

The exact reason the incorrect address was originally configured was not established.

## Remediation

### Step 1 – Stop Agent Service

```powershell
Stop-Service -Name WazuhSvc
```

### Step 2 – Back Up Configuration

```powershell
Copy-Item `
"C:\Program Files (x86)\ossec-agent\ossec.conf" `
"C:\Program Files (x86)\ossec-agent\ossec.conf.bak"
```

### Step 3 – Correct Manager Address

```powershell
notepad.exe "C:\Program Files (x86)\ossec-agent\ossec.conf"
```

The server address was changed from:

```text
192.168.77.2
```

To:

```text
192.168.168.10
```

Corrected configuration:

```xml
<server>
  <address>192.168.168.10</address>
  <port>1514</port>
  <protocol>tcp</protocol>
</server>
```

### Step 4 – Restart the Agent

```powershell
Start-Service -Name WazuhSvc
Get-Service -Name WazuhSvc
```

### Step 5 – Verify Enrollment

```powershell
Get-Content "C:\Program Files (x86)\ossec-agent\ossec.log" -Tail 30
```

From the Wazuh Manager:

```bash
sudo /var/ossec/bin/agent_control -l
sudo /var/ossec/bin/agent_control -lc
```

Successful monitoring operation was subsequently reported.

## Troubleshooting Summary

| Diagnostic Area | Finding |
|---|---|
| Windows agent service | Operational after elevated administration |
| TCP 1514 connectivity | Passed |
| TCP 1515 connectivity | Passed |
| Manager listening ports | Confirmed |
| Agent manager address | Incorrect |
| Agent logs | Enrollment Error 1208 |
| Root cause | Invalid manager destination |
| Remediation | Corrected IP address and restarted agent |

## Project Evidence

Include sanitized screenshots of:

- Windows service permission error
- Initial manager agent list
- Incorrect ossec.conf configuration
- Repeated enrollment Error 1208
- Manager listening ports
- Corrected configuration
- Successful active agent registration

## Outcome

The registration problem was resolved through targeted configuration remediation.

Agent reinstallation, disabling endpoint protection and unnecessary firewall changes were avoided.

## Lessons Learned

An application can fail to communicate even when its destination network is reachable.

Effective troubleshooting requires comparing the intended configuration against actual application settings and observed log messages.

This incident demonstrated structured diagnostics, elimination of hypotheses, root cause identification and controlled remediation.

[Previous: Windows Agent Installation](04-windows-agent-installation.md) | [Next: Authentication Monitoring](06-authentication-monitoring.md)
