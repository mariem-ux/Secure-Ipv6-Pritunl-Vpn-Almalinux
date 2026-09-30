# 05 - MongoDB Installation

## Objective
Install and configure MongoDB as the database backend required for storing user states, organizational data, and configurations for the Pritunl VPN server.

## Prerequisites
- AlmaLinux server with root or sudo privileges.
- Active internet connectivity to download the official repository packages.

## Implementation Steps

1. **Configure the MongoDB Repository:**
   - Create or update the official MongoDB repository configuration file (matching the template in `configuration/mongodb/mongodb-org.repo.example`):
```bash
     sudo nano /etc/yum.repos.d/mongodb-org.repo
```
   - Add the appropriate version repository configuration (e.g., MongoDB 4.4).

2. **Install MongoDB:**
   - Install the MongoDB database packages using the package manager:
```bash
     sudo dnf install -y mongodb-org
```

3. **Start and Enable the MongoDB Service:**
   - Start the database daemon and configure it to launch automatically at system boot:
```bash
     sudo systemctl start mongod
     sudo systemctl enable mongod
```

## Verification
- Check the active status of the MongoDB service to ensure it is running correctly:
```bash
  sudo systemctl status mongod
```

## Result
MongoDB is successfully installed, running, and ready to act as the primary backend database for the Pritunl VPN application.


## Evidence
![MongoDB Installation](../screenshots/05-mongodb.png)

