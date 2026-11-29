# Phase 06 – Windows Authentication Monitoring

## Objective

Validate end-to-end security monitoring by generating, collecting and investigating a Windows failed authentication event.

## Detection Scenario

| Attribute | Description |
|---|---|
| Use case | Failed authentication monitoring |
| Endpoint | WIN11-HELPDESK |
| Log source | Windows Security Event Log |
| Event ID | 4625 |
| Event description | An account failed to log on |
| Monitoring platform | Wazuh SIEM/XDR |
| Environment | Authorized cybersecurity home lab |

## Security Monitoring Workflow

```mermaid
flowchart TD
    A["Failed Windows Authentication"]
    B["Windows Security Event ID 4625"]
    C["Wazuh Agent"]
    D["Wazuh Manager"]
    E["Detection Rule Evaluation"]
    F["Wazuh Indexer"]
    G["Wazuh Dashboard"]

    A --> B
    B --> C
    C --> D
    D --> E
    E -->|Alert-generating event| F
    F --> G
```

## Step 1 – Generate Initial Failed Authentication Attempt

The initial test used:

```powershell
runas /user:.\WazuhTestNonexistent cmd.exe
```

A dummy password was entered to generate an unsuccessful authentication attempt.

The expected failed authentication event was not initially observed.

## Step 2 – Investigate Windows Audit Policy

Windows authentication auditing was checked using:

```powershell
auditpol /get /subcategory:"Logon"
```

An initial command syntax error occurred:

```text
Error 0x00000057 occurred:
The parameter is incorrect.
```

The incorrect command contained an extra space after the subcategory parameter.

The syntax was corrected and the audit policy was queried again.

## Step 3 – Verify Failure Auditing

The expected Logon audit policy should include failure auditing.

If failure auditing is disabled, it can be enabled using:

```powershell
auditpol /set /subcategory:"Logon" /failure:enable
```

Verify the policy:

```powershell
auditpol /get /subcategory:"Logon"
```

The actual final audit policy output was not retained in the original evidence, so the precise policy change should be verified before claiming it was required.

## Step 4 – Generate a New Authentication Event

A controlled failed password authentication attempt can be performed against an authorized Windows lab account.

The procedure consists of locking the Windows VM, selecting password authentication and entering an incorrect password once before signing in correctly.

Repeated authentication failures should be avoided unless account lockout policies have been reviewed.

## Step 5 – Verify the Windows Security Event

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    ID=4625
} -MaxEvents 5 | Format-List TimeCreated,Id,Message
```

To display only recent events:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    ID=4625
    StartTime=(Get-Date).AddMinutes(-10)
} -MaxEvents 5 | Format-List TimeCreated,Id,Message
```

Event ID 4625 indicates a failed Windows logon.

## Step 6 – Verify Agent Connectivity

On the Wazuh server:

```bash
sudo /var/ossec/bin/agent_control -lc
```

The Windows endpoint should appear in the active agents list.

## Step 7 – Verify Alert Generation

```bash
sudo grep '"eventID":"4625"' /var/ossec/logs/alerts/alerts.json | tail -n 5
```

The alert timestamp and endpoint name should be compared with the Windows test event.

An absent alert does not necessarily indicate an absent event because Wazuh only generates alerts for events satisfying the configured detection and alerting conditions.

## Step 8 – Investigate the Event in Wazuh

Navigate to:

```text
Wazuh Dashboard → Threat hunting
```

Select an appropriate recent time range.

Search filter:

```text
data.win.system.eventID: "4625"
```

Endpoint-specific search:

```text
agent.name: "WIN11-HELPDESK" AND data.win.system.eventID: "4625"
```

Use the actual registered agent name if it differs from the intended deployment name.

## Step 9 – Analyze the Security Event

The following fields are useful during authentication investigations:

| Field | Investigation Purpose |
|---|---|
| Event timestamp | Establish incident timeline |
| Target username | Identify affected account |
| Source IP address | Identify remote source when available |
| Logon type | Determine authentication method |
| Failure reason | Understand why authentication failed |
| Endpoint name | Identify affected system |
| Wazuh rule ID | Identify triggered detection rule |
| Alert severity | Support investigation prioritization |

## SOC Analyst Assessment

A single failed authentication event does not automatically indicate malicious activity.

Possible explanations include an incorrect password, expired credentials, configuration issues or unauthorized access attempts.

Additional context and repeated activity should be examined before classifying an event as a security incident.

## MITRE ATT&CK Considerations

Repeated suspicious authentication failures may be associated with:

- T1110 – Brute Force
- T1110.001 – Password Guessing

The controlled single failed login test is a detection validation exercise rather than evidence of an actual brute-force attack.

## Test Result

Successful operation was reported after the authentication monitoring troubleshooting process.

The final Windows event and Wazuh alert screenshots should be included to substantiate the end-to-end detection result.

## Lessons Learned

- Endpoint monitoring depends on available operating system telemetry.
- Audit policies influence which security events are recorded.
- Active agent connectivity does not guarantee that every event generates an alert.
- Dashboard filters and timestamps affect alert visibility.
- Security alerts must be interpreted using contextual evidence.

## Project Evidence

Add screenshots of:

- Windows audit policy output
- Windows Security Event ID 4625
- Active Windows Wazuh agent
- Wazuh Threat hunting results
- Expanded alert details

## Future Detection Use Cases

- Repeated authentication failures
- New user account creation
- Administrative group membership changes
- Suspicious PowerShell execution
- Windows Defender security events
- Sysmon process creation events

[Previous: Agent Troubleshooting](05-agent-troubleshooting.md) | [Return to Project Overview](../README.md)
