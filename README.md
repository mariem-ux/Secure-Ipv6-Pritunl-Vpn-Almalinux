# Open-Source Enterprise VPN Solution: Pritunl on AlmaLinux

<p align="center">
  <img src="https://img.shields.io/badge/AlmaLinux-8.10-blue?style=for-the-badge&logo=almalinux&logoColor=white" alt="AlmaLinux">
  <img src="https://img.shields.io/badge/Pritunl-VPN-orange?style=for-the-badge&logo=openvpn&logoColor=white" alt="Pritunl">
  <img src="https://img.shields.io/badge/MongoDB-Database-green?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB">
  <img src="https://img.shields.io/badge/DualStack-IPv4%2FIPv6-yellow?style=for-the-badge&logo=internet&logoColor=white" alt="Dual-Stack">
</p>

<p align="center">
  <img src="screenshots/07-vpn-server.png" alt="Pritunl Dashboard" width="850"/>
</p>

<p align="center">
  <b>End-of-Year Internship Project / Academic Technical Documentation</b><br>
  <b>Author:</b> Mariem Rmili<br>
  <b>Environment:</b> AlmaLinux 8.10 / Pritunl VPN / MongoDB / Dual-Stack (IPv4 & IPv6)
</p>

---

## Project Overview

This repository contains the complete technical documentation, configuration files, and visual evidence for an enterprise-grade Virtual Private Network (VPN) deployment. The core objective of this project is to implement a secure, scalable, and high-performance remote access infrastructure using **Pritunl** (an open-source enterprise VPN gateway built on OpenVPN and WireGuard technologies) running on an **AlmaLinux** server.

Key features implemented in this architecture include:
* **Robust Database Backend**: Integration with MongoDB for persistent configuration and user state management.
* **Dual-Stack Connectivity**: Full operational support for both IPv4 and IPv6 networks.
* **Enhanced Security**: Mandatory Two-Factor Authentication (2FA/TOTP), fine-grained firewall rules, and strict access controls.
* **Comprehensive Monitoring**: Real-time server output logging, connection tracking, and bandwidth graphing.

---

## Tools & Technologies

Here is the stack of tools and technologies leveraged throughout the deployment and configuration of this infrastructure:

<p align="left">
  <img src="https://img.shields.io/badge/AlmaLinux-8.10-%2312100E?style=for-the-badge&logo=almalinux&logoColor=white" alt="AlmaLinux">
  <img src="https://img.shields.io/badge/Pritunl-VPN-%23E95420?style=for-the-badge&logo=openvpn&logoColor=white" alt="Pritunl">
  <img src="https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB">
  <img src="https://img.shields.io/badge/Linux-Server-%23FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Bash-Scripting-%234EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white" alt="Bash">
  <img src="https://img.shields.io/badge/OpenVPN-Protocol-%23EA7E20?style=for-the-badge&logo=openvpn&logoColor=white" alt="OpenVPN">
  <img src="https://img.shields.io/badge/WireGuard-VPN-%2388171A?style=for-the-badge&logo=wireguard&logoColor=white" alt="WireGuard">
  <img src="https://img.shields.io/badge/Git-Versioning-%23F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git">
</p>

---

## Network Architecture

The deployment ensures a secure bridge between remote client devices and internal private network infrastructure.

```mermaid
flowchart LR
    U["Remote Users<br/>(IPv4 / IPv6)"] --> I["Internet / Public Zone"]
    I -->|"2222/tcp (Dual-Stack)"| G["Pritunl VPN Gateway<br/>(AlmaLinux)"]
    G -->|"TUN (192.168.247.0/24)"| P["Internal Private Network"]
```

* **Public Interface**: Accepts incoming encrypted client connections on configurable ports (`2222/tcp` default or custom ports) with IPv4/IPv6 dual-stack enabled.
* **TUN Interface**: Manages virtual network adapters (example : `192.168.247.0/24`) for connected clients.

---

## Step-by-Step Deployment Guide

### 1. Database Installation & Initialization (MongoDB)
Pritunl relies on MongoDB to store server states, user profiles, and organization data.
* **Evidence**: Database service initialization and verification.
  
  ![MongoDB Setup](screenshots/05-mongodb.png)

### 2. Pritunl Server Setup & Web Console
After installing the Pritunl package and initializing the web console (`06-pritunl-installation.png`), the administrator defines the administrative credentials, public endpoints, and console ports.

* **Initial Configuration & IPv6 Integration**: The web console enables dual-stack handling by allowing IPv4 public addresses alongside IPv6 connectivity options.
  
  ![IPv6 Configuration](screenshots/09-ipv6-configuration.png)

### 3. VPN Server Operations (`vpn-ati`)
Once initialized, the VPN server is activated, displaying real-time telemetry, uptime statistics, active users, and live daemon output logs.

* **Server Dashboard & Live Logs**:
  
  ![VPN Server Status](screenshots/07-vpn-server.png)

### 4. Security & Two-Factor Authentication (2FA)
To prevent unauthorized access, each provisioned user profile generates a secure cryptographic secret and a corresponding QR code for authenticator apps (Google Authenticator, FreeOTP, etc.).

* **2FA Provisioning Panel (Redacted for Security)**:
  
  ![QR Authentication](screenshots/08-qr-authentication.png)

---

## Quick Verification & Testing

To verify that the VPN service is running correctly on the AlmaLinux host:

```bash
# Check Pritunl service status
sudo systemctl status pritunl

# Verify MongoDB database connectivity
sudo systemctl status mongod

# Check listening ports (web console and VPN ports ....)
sudo ss -tulpn | grep -E 'pritunl|mongod'
```

## License & Academic Context

This project was developed as part of practical coursework and internship training in network and systems engineering. All configurations provided in this repository are for educational, security auditing, and enterprise reference purposes.
