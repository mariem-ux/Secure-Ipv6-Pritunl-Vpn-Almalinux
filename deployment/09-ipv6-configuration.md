# 09 - IPv6 Configuration & Dual-Stack Verification

## Objective
Configure, test, and validate dual-stack IPv6 network connectivity and routing on the AlmaLinux server to ensure modern protocol compatibility[cite: 2].

## Prerequisites
- AlmaLinux server with dual-stack network interface (`ens192`) provisioned[cite: 2].
- Valid IPv6 network parameters (IP address, prefix length, and IPv6 gateway) supplied by the network administrator[cite: 2].

## Implementation Steps

1. **Verify IPv6 Interface Parameters:**
   - Check the assigned IPv6 addresses on the network interface:
```bash
     ip -6 addr show dev ens192
```

2. **Check IPv6 Routing Table:**
   - Confirm that the IPv6 default gateway and routing paths are correctly established:
```bash
     ip -6 route show
```

3. **Test External IPv6 Connectivity:**
   - Ping an external IPv6-enabled address or domain to verify outward connectivity:
```bash
     ping6 -c 4 ipv6.google.com
```

## Verification
- Ensure that packet loss is 0% and response times are consistent over the IPv6 protocol layer.

## Result
Dual-stack connectivity is fully operational, allowing the server to communicate seamlessly over both IPv4 and IPv6 networks[cite: 2].

## Evidence
![IPv6 Configuration](../screenshots/09-ipv6-configuration.png)
