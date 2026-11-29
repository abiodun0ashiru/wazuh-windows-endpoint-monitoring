# Phase 01 – Wazuh Server Setup

## Objective

Deploy and validate a centralized Wazuh SIEM/XDR server within a virtualized cybersecurity home lab.

## Environment

- Hypervisor: VMware Workstation
- Deployment method: Wazuh OVA
- Operating environment: Linux
- Wazuh Manager version: v4.14.11
- Revision: rc2

## Wazuh Components

| Component | Function |
|---|---|
| Wazuh Manager | Receives and analyzes endpoint security events |
| Wazuh Indexer | Indexes and stores security information |
| Wazuh Dashboard | Provides centralized monitoring and investigation |
| Filebeat | Forwards alerts from the manager to the indexer |

## Step 1 – Deploy the Wazuh OVA

The Wazuh virtual appliance was imported into VMware Workstation and configured as the centralized monitoring platform.

Using the OVA allowed the core Wazuh components to be deployed together without manually installing each component.

## Step 2 – Verify Manager Version

The installed Wazuh version was verified using:

```bash
sudo /var/ossec/bin/wazuh-control info
```

Observed output:

<img width="550" height="65" alt="03-manager-version" src="https://github.com/user-attachments/assets/4aec3bdc-3ad8-4725-87cc-5de70e60afdd" />

The rc2 revision identifies the installed environment as a release-candidate build.

## Step 3 – Verify Wazuh Services

```bash
sudo systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard filebeat
```

The expected result is an active status for all four services.

Individual services can be investigated using:

```bash
sudo systemctl status wazuh-manager --no-pager
```

## Step 4 – Verify Listening Ports

```bash
sudo ss -lntp | grep -E ':(1514|1515)\b'
```

Observed results confirmed:

<img width="838" height="76" alt="13-manager-listening-ports" src="https://github.com/user-attachments/assets/25e2f516-6a5f-4b08-b240-bfa72e43e10a" />

- TCP 1514 listening through wazuh-remoted.
- TCP 1515 listening through wazuh-authd.

These services provide agent communication and automatic enrollment.

## Step 5 – Verify Initial Agent Registration

```bash
sudo /var/ossec/bin/agent_control -l
```

Initial observed result:

```text
ID: 000, Name: wazuh-server (server), IP: 127.0.0.1, Active/Local
```

At this stage, no external endpoint agents were registered.

## Step 6 – Establish a Recovery Baseline

After network configuration and certificate remediation, a VMware snapshot was created to preserve the working server configuration.

Snapshot name:

```text
WAZUH - Secure HTTPS Baseline
```

<img width="673" height="499" alt="11-vmware-snapshot" src="https://github.com/user-attachments/assets/06d30dd0-e558-411a-a7d0-bd8396d3da1a" />

This recovery point was established before further endpoint monitoring changes.

## Project Evidence

- Manager version verification
- Wazuh service validation
- Listening port verification
- VMware baseline snapshot

## Outcome

A functional Wazuh server was established and prepared for external Windows endpoint enrollment.

## Lessons Learned

Deploying a functioning SIEM requires validating not only the application installation but also its underlying services, network connectivity and communication ports.

The installed release-candidate version should also be considered when selecting compatible endpoint agent packages.

[Next: Network Configuration](02-network-configuration.md) | [Project Overview](../README.md)
