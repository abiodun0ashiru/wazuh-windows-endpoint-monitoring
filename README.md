# Phase 02 – VMware Network Configuration

## Objective

Establish reliable and isolated communication between the Wazuh server, Windows endpoint and physical analyst workstation.

## Initial Configuration

The Wazuh virtual machine initially used a bridged network adapter.

The networking configuration was redesigned to separate internet access from internal security monitoring traffic.

## Step 1 – Configure VMware Network Adapters

The primary adapter was changed from Bridged to NAT.

A second network adapter was configured as Host-only.

<img width="757" height="734" alt="01-vmware-network-settings" src="https://github.com/user-attachments/assets/1402c992-177e-4053-88b5-37270be89176" />

| Adapter | Connection | Purpose |
|---|---|---|
| Adapter 1 | NAT | Internet access and updates |
| Adapter 2 | Host-only | Internal lab communication |

The Windows endpoint was also prepared with NAT and host-only networking.

## Step 2 – Configure Static IP Addressing

The Wazuh server was configured with the following network settings:

| Parameter | Value |
|---|---|
| NAT interface | eth0 |
| Observed NAT IP | 192.168.77.131 |
| Host-only interface | eth1 |
| Static host-only IP | 192.168.168.10 |
| Host-only network | 192.168.168.0/24 |
| Subnet mask | 255.255.255.0 |
| Windows host VMnet1 | 192.168.168.1 |

The host-only interface does not require its own default gateway for communication within the subnet.

## Step 3 – Verify Linux Network Configuration

```bash
ip addr
ip route
ip -4 addr show eth1
```

These commands provide visibility into configured interfaces, IP addresses and routing information.

## Step 4 – Verify Windows Network Configuration

From the Windows endpoint:

```powershell
ipconfig /all
```

From the physical Windows host:

```powershell
Get-NetIPAddress -InterfaceAlias "VMware Network Adapter VMnet1" -AddressFamily IPv4
```

The network configuration was reviewed to ensure compatible IP addressing.

## Step 5 – Verify Connectivity

```powershell
ping 192.168.168.10
```

Agent communication test:

```powershell
Test-NetConnection 192.168.168.10 -Port 1514
```

Agent enrollment test:

```powershell
Test-NetConnection 192.168.168.10 -Port 1515
```

<img width="565" height="376" alt="14-tcp-connectivity-tests" src="https://github.com/user-attachments/assets/a008e6eb-3e6e-4835-b0d9-1f761968d656" />

Both TCP connectivity tests were reported as successful.

## Static IP Address Selection

An alternative static IP address, 150.1.7.99, was considered.

However, this address was unsuitable for the configured host-only subnet because it belongs to a different network and falls outside RFC 1918 private address ranges.

The selected address, 192.168.168.10, belongs to the same subnet as the Windows host adapter.

This allows direct communication without requiring additional routing.

## Security Considerations

- Host-only networking limits direct exposure to the physical network.
- NAT provides outbound connectivity.
- Static IP addressing provides a consistent Wazuh Manager destination.
- Firewall restrictions should be reviewed separately.
- Host-only endpoint addresses should not conflict with other devices or DHCP allocations.

## Project Evidence

Add screenshots of:

- VMware network adapter configuration
- Virtual Network Editor
- Linux interface configuration
- Windows ipconfig results
- Successful TCP connectivity tests

## Outcome

A functional virtual network was established, allowing Windows endpoints to communicate with the Wazuh Manager through an isolated host-only network.

## Lessons Learned

A valid static IP address must be compatible with the configured network subnet. Successful connectivity also depends on routing, firewall policies and the availability of the destination service.

[Previous: Wazuh Server Setup](01-wazuh-server-setup.md) | [Next: SSL/TLS Remediation](03-ssl-tls-remediation.md)
