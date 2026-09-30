# ==============================================================================
# What is this file & why do we configure it?
# ------------------------------------------------------------------------------
# This document lists and explains the required network ports for our project.
# Think of a "firewall" as a security guard stationed at the doors of our server. 
# By default, a secure server blocks all incoming traffic for safety. 
# We configure the firewall to open *only* the specific doors (ports) needed 
# for remote management, the database, and the VPN tunnels, while keeping 
# everything else tightly locked down against intruders.
# ==============================================================================

## Required Network Ports & Services

| Port / Protocol | Service Name | Purpose & Why We Need It |
| :--- | :--- | :--- |
| **22 / TCP** | SSH (Secure Shell) | Allows administrators to securely connect to the server remotely via terminal command line. |
| **80 / TCP** | HTTP | Used for web traffic, initial package downloads, and potential web redirection (optional/utility). |
| **443 / TCP** | HTTPS | Required to securely access the Pritunl VPN Web Administration UI via a web browser. |
| **4444 / UDP** (or custom) | Pritunl / OpenVPN | The core VPN port where client devices connect to establish encrypted secure tunnels. |
| **27017 / TCP** | MongoDB | The internal database port used by Pritunl to store user accounts, settings, and logs (kept restricted locally if possible). |

## Quick Firewall Commands (AlmaLinux / Firewalld)

- **Check active firewall status and open ports:**
```bash
  sudo firewall-cmd --state
  sudo firewall-cmd --list-all
```
- **Permanently open a required port (HTTPS 443 ...):**

```Bash
sudo firewall-cmd --permanent --add-port=443/tcp
```
- **Reload the firewall to apply changes:**

```Bash
sudo firewall-cmd --reload
```
