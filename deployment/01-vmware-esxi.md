# 01 - VMware ESXi Virtualization Setup

## Objective
Deploy and configure the core virtualization environment on the VMware ESXi type-1 hypervisor to host the AlmaLinux server infrastructure for the VPN project at the Tunisian Internet Agency (ATI).

## Prerequisites
- Access to a VMware ESXi hypervisor management interface (vSphere Client / Web UI).
- AlmaLinux 8.10 Minimal ISO image uploaded to the ESXi datastore.
- Allocated hardware resources (vCPUs, RAM, Storage).

## Implementation Steps

1. **Datastore & ISO Preparation:**
   - Log in to the VMware ESXi web interface.
   - Upload the `AlmaLinux-8.10-x86_64-minimal.iso` image to the available datastore.

2. **Virtual Machine Creation:**
   - Create a new Virtual Machine with the following specifications:
     - **Guest OS Family:** Linux
     - **Guest OS Version:** Red Hat Enterprise Linux 8 (or compatible 64-bit)
     - **vCPUs:** 4 vCPUs allocated for performance.
     - **Memory (RAM):** 4 GB dedicated RAM.
     - **Hard Disk:** 10 GB thin/thick provisioned disk with custom partitioning.

3. **Virtual Network Mapping:**
   - Connect the virtual network adapter (`Network Adapter 1`) to the appropriate Virtual Switch (vSwitch) configured with proper VLAN tagging and security policies to handle dual-stack traffic.

## Verification
- Verify that the VM is successfully created, powered on, and correctly mounted to the AlmaLinux installation ISO.

## Result
The virtual machine shell is successfully provisioned and ready for the operating system installation.

## Evidence
![ESXi Installation](../screenshots/01-esxi-installation.png)
