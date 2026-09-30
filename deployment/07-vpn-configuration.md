# 07 - VPN Server Configuration

## Objective
Configure the Pritunl VPN server, create organizations, and provision user accounts to establish secure remote connections.

## Prerequisites
- Pritunl service running on AlmaLinux.
- Administrative access to the Pritunl Web UI.

## Implementation Steps

1. **Access the Web Console:**
   - Open a web browser and navigate to the server's IP address and HTTPS port.
   - Log in using the initial administrative credentials.

2. **Create a VPN Server:**
   - Navigate to the **Servers** tab and click **Add Server**.
   - Define the server name, port (e.g., `4444`), protocol, and virtual network subnet.
   - Attach the server to the configuration.

3. **Create Organizations & Users:**
   - Navigate to the **Users** tab and create an **Organization** (e.g., `ATI-Team`).
   - Add user profiles within the organization, specifying usernames and optional PIN codes for enhanced security.

4. **Attach Server to Organization:**
   - Link the created organization to the active VPN server so that users are granted permissions.
   - Start the VPN server from the dashboard.

## Verification
- Check that the server status indicator turns green (running) in the Pritunl dashboard.
- Verify that user profiles are successfully generated and ready for configuration.

## Result
The VPN server is fully operational, organized, and ready to handle incoming client connections.

## Evidence
![VPN Server](../screenshots/07-vpn-server.png)
