# 06 - Pritunl Installation

## Objective
Install and configure the Pritunl VPN server (based on OpenVPN) on the AlmaLinux system to ensure centralized remote access management.

## Prerequisites
- Operational AlmaLinux server with MongoDB installed as a backend[cite: 2].
- Root or sudo privileges.
- Active internet connectivity to download official repository packages.

## Implementation Steps

1. **Add Official Repositories:**
   - Configure and add the necessary repositories for Pritunl and its dependencies on AlmaLinux.
   - Import the required GPG keys if prompted by the package manager.

2. **Install Pritunl:**
   - Install the Pritunl VPN server package using the package manager:
```bash
     sudo dnf install -y pritunl
```

3. **Start and Enable the Service:**
   - Enable and start the Pritunl service so it launches automatically at system boot:
```bash
     sudo systemctl start pritunl
     sudo systemctl enable pritunl
```

## Verification
- Check the active status of the Pritunl service:
```bash
  sudo systemctl status pritunl
```

## Result

Pritunl is successfully installed and initialized on the AlmaLinux server, ready to be configured via its web administrative interface[cite: 2].


## Evidence

![Pritunl Installation](../screenshots/06-pritunl-installation.png)
