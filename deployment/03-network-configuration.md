# 03 - Network Configuration (Dual-Stack IPv4 & IPv6)

## Objective
Configure persistent static IP addressing for both IPv4 and IPv6 protocols on the primary network interface (`ens192`) of the AlmaLinux server.

## Prerequisites
- AlmaLinux 8.10 installed and running[cite: 2].
- Assigned static IP parameters (IPv4/IPv6 addresses, subnet masks, gateways, and DNS servers) provided by the network administrator.

## Implementation Steps

1. **Identify the Network Interface:**
   - Run the command to list available network devices:
```bash
     nmcli device status
```
   - Locate the target interface name (e.g., `ens192`)[cite: 2].

2. **Configure Static IPv4 and IPv6 Parameters:**
   - Edit or create the NetworkManager configuration file matching the sanitized template (`configuration/network/ifcfg-ens192.example`).
   - Set parameters for static IPv4 addressing (IP address, netmask, gateway, DNS)[cite: 2].
   - Configure dual-stack IPv6 parameters (static IPv6 address, prefix length, and IPv6 gateway)[cite: 2].

3. **Apply Network Changes:**
   - Restart the NetworkManager service or reload the interface connection to apply the settings:
```bash
     nmcli connection reload
     nmcli connection up <connection_name>
```

## Verification
- Verify network connectivity and active addresses using:
```bash
  ip a
  ping -c 4 8.8.8.8
  ping6 -c 4 ipv6.google.com
```
## Result
The server successfully operates in a dual-stack environment, capable of routing both IPv4 and IPv6 traffic[cite: 2].

## Evidence
![Network Configuration](../screenshots/03-network-configuration.png)