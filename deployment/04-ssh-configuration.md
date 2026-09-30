# 04 - SSH Configuration and Hardening

## Objective
Configure and secure the SSH service on the AlmaLinux server to allow safe remote administration while mitigating unauthorized access risks.

## Prerequisites
- AlmaLinux server with network connectivity (dual-stack IPv4/IPv6).
- Root or sudo privileges.

## Implementation Steps

1. **Access SSH Configuration:**
   - Open the main SSH daemon configuration file using a text editor:
```bash
     sudo nano /etc/ssh/sshd_config
```

2. **Apply Security Hardening Parameters:**
   - Modify or ensure the following key security directives are set:
     - **Disable root login directly over SSH:** `PermitRootLogin no`
     - **Restrict authentication methods:** Enforce strong authentication (password or public key).
     - **Change or keep default port (if required):** Maintain default port or configure a custom port.

3. **Restart the SSH Service:**
   - Apply the changes by restarting the SSH service:
```bash
     sudo systemctl restart sshd
```

## Verification
- Test remote connection from a client machine using the standard SSH syntax:
```bash
  ssh username@server_ip
```
- Verify that direct root login is properly blocked and that administrative users connect securely.

## Result
The SSH service is successfully secured, mitigating unauthorized remote access risks while allowing reliable administrative management of the server.


## Evidence
![SSH Configuration](../screenshots/04-ssh-configuration.png)
