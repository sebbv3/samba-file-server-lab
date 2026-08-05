# Samba File Server Lab

## Overview

This project demonstrates how to deploy and configure a Samba File Server on Ubuntu Linux to share files with a Windows client using the SMB (Server Message Block) protocol.

The objective was to create a fully functional file-sharing environment and verify successful communication between Linux and Windows.

---

## Environment

- Ubuntu Linux
- Windows 11
- VirtualBox
- Samba (SMB)
- UFW Firewall

---

## Features

- Installed and configured Samba
- Created a shared directory (`/srv/shared`)
- Configured SMB shares in `smb.conf`
- Configured read/write permissions
- Enabled Samba through the UFW firewall
- Verified the Samba service
- Connected to the shared folder from Windows
- Successfully transferred files between Ubuntu and Windows

---

## Network Configuration

- Ubuntu VM
- Samba Service (`smbd`)
- Host-Only Network
- Windows Client

Shared folder:

```text
/srv/shared
```

Share name:

```text
Shared
```

Windows access:

```text
\\192.168.56.101\Shared
```

---

## Commands Used

```bash
sudo apt update
sudo apt install samba -y

sudo mkdir -p /srv/shared
sudo chmod 777 /srv/shared

sudo nano /etc/samba/smb.conf

testparm

sudo systemctl restart smbd
sudo systemctl status smbd

sudo ufw allow Samba
sudo ufw reload

smbstatus
```

---

## Validation

The project was successfully tested by:

- Accessing the Ubuntu shared folder from Windows
- Creating files from Ubuntu and viewing them in Windows
- Creating files from Windows and viewing them in Ubuntu
- Verifying the Samba service and active SMB sessions

---

## Skills Demonstrated

- Linux Administration
- Samba Configuration
- SMB File Sharing
- Network Configuration
- File Permissions
- UFW Firewall
- Windows ↔ Linux Connectivity
- Troubleshooting
- VirtualBox Networking
