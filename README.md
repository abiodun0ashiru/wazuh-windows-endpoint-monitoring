# Phase 04 – Windows Wazuh Agent Installation

## Objective

Integrate the Windows 11 virtual machine with the centralized Wazuh monitoring platform.

## Endpoint Information

| Attribute | Value |
|---|---|
| Virtual machine | WIN11-HELPDESK |
| Operating system | Windows 11 |
| Wazuh Manager | 192.168.168.10 |
| Manager version | v4.14.11 (rc2) |
| Communication port | TCP 1514 |
| Enrollment port | TCP 1515 |
| Intended agent group | default |

## Step 1 – Verify Network Connectivity

PowerShell was used to verify communication with the Wazuh Manager.

```powershell
Test-NetConnection 192.168.168.10 -Port 1514
Test-NetConnection 192.168.168.10 -Port 1515
```

Both TCP connectivity tests were reported as successful.

## Step 2 – Confirm Manager Version

On the Linux Wazuh server:

```bash
sudo /var/ossec/bin/wazuh-control info
```

Observed manager version:

```text
WAZUH_VERSION="v4.14.11"
WAZUH_REVISION="rc2"
```

The Windows agent should use a package version supported by the installed Wazuh Manager.

## Step 3 – Prepare the Agent Deployment

From the Wazuh Dashboard:

```text
Agents management → Summary → Deploy new agent
```

The intended deployment parameters were:

- Platform: Windows MSI
- Manager address: 192.168.168.10
- Registration server: 192.168.168.10
- Agent name: WIN11-HELPDESK
- Agent group: default

## Step 4 – Download the Windows Agent

The following command was prepared using the reported manager version.

```powershell
Invoke-WebRequest `
-Uri "https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.11-1.msi" `
-OutFile "$env:TEMP\wazuh-agent.msi"
```

The exact installer availability and installed Windows agent version were not independently retained in the project evidence.

For future deployments, use the verified compatible package supplied by the official Wazuh deployment wizard.

## Step 5 – Install the Agent

The intended installation command was:

```powershell
msiexec.exe /i "$env:TEMP\wazuh-agent.msi" /q WAZUH_MANAGER="192.168.168.10" WAZUH_REGISTRATION_SERVER="192.168.168.10" WAZUH_AGENT_NAME="WIN11-HELPDESK"
```

The Wazuh Windows agent service was subsequently confirmed to exist.

## Step 6 – Start and Configure the Agent Service

An elevated PowerShell session was used for service administration.

```powershell
Start-Service -Name WazuhSvc
```

Configure automatic startup:

```powershell
Set-Service -Name WazuhSvc -StartupType Automatic
```

Verify service status:

```powershell
Get-Service -Name WazuhSvc
```

Expected status:

```text
Running   WazuhSvc   Wazuh
```

## Step 7 – Inspect Agent Configuration

The Windows agent configuration is located at:

```text
C:\Program Files (x86)\ossec-agent\ossec.conf
```

Configuration verification:

```powershell
Select-String `
-Path "C:\Program Files (x86)\ossec-agent\ossec.conf" `
-Pattern "<client>" -Context 0,35
```

The intended manager configuration is:

<img width="1009" height="464" alt="06-corrected-agent-configuration" src="https://github.com/user-attachments/assets/2ba46db0-d52c-4b39-9515-986ea6b273b8" />

## Step 8 – Verify Agent Enrollment

On the Wazuh server:

```bash
sudo /var/ossec/bin/agent_control -l
sudo /var/ossec/bin/agent_control -lc
```

Agent status can also be verified through the Wazuh Dashboard.

An enrollment issue was encountered during installation and resolved through targeted configuration troubleshooting.

See [Agent Troubleshooting](05-agent-troubleshooting.md) for the complete investigation.

## Project Evidence

Add screenshots of:

- Agent deployment wizard
- Windows agent service status
- Corrected manager configuration
- Active agent registration
- Wazuh Dashboard endpoint summary

## Outcome

<img width="1366" height="680" alt="07-active-windows-agent" src="https://github.com/user-attachments/assets/7de4b23f-34e6-4959-8240-68c9faf59198" />

The Windows agent was installed and subsequently integrated with the centralized monitoring environment following remediation of the enrollment issue.

## Lessons Learned

Successful endpoint agent deployment requires administrator privileges, a compatible installer, correct manager configuration and working enrollment connectivity.

[Previous: SSL/TLS Remediation](03-ssl-tls-remediation.md) | [Next: Agent Troubleshooting](05-agent-troubleshooting.md)
