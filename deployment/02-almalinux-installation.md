# 02 - AlmaLinux 8.10 Installation

## Objective
Install and configure the **AlmaLinux 8.10 (Minimal)** operating system inside the provisioned virtual machine on VMware ESXi[cite: 2].

## Prerequisites
- The virtual machine created in ESXi with the AlmaLinux 8.10 ISO mounted[cite: 2].
- Console access via the ESXi web client.

## Implementation Steps

1. **Boot and Installer Launch:**
   - Power on the virtual machine and select **Install AlmaLinux 8.10** from the boot menu.
   - Choose the preferred installation language and proceed to the main summary screen.

2. **Localization and Software Selection:**
   - **Keyboard & Language:** Keep default settings (English / US) for server administration.
   - **Software Selection:** Choose **Minimal Install** to keep the attack surface small and ensure maximum performance for the VPN server.

3. **Custom Disk Partitioning:**
   - Access the *Installation Destination* menu and select custom manual partitioning (`Standard Partition`).
   - Create dedicated mount points to isolate system logs and critical data:
     - `/boot`: ~1 GB (for kernel files)
     - `swap`: ~2 GB (for virtual memory management)
     - `/`: Remaining space (root filesystem)

4. **Network & Hostname Configuration:**
   - Set a clear hostname for the server (exemple `vpn-server.local`).
   - Enable the Ethernet interface during installation to prepare for network configuration.

5. **Security & User Account Setup:**
   - Set a strong root password.
   - Create a dedicated administrative user account with administrator privileges.
   - Complete the installation and reboot the virtual machine.

## Verification
- Log in to the newly installed system via the console using the root credentials or the created administrative account.
- Run `cat /etc/redhat-release` to verify the exact operating system version.

## Result
AlmaLinux 8.10 Minimal is successfully installed, partitioned, and ready for network and service configurations.

## Evidence
![AlmaLinux Installation](../screenshots/02-almalinux-installation.png)
