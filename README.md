
# Cychat Server

### A Linux-Based LAN Server Management and Windows Client Administration Tool

Cychat Server is a Bash-based server administration utility developed as my **BSc Final-Year Project**. It was designed to simplify Local Area Network (LAN) management through an interactive command-line interface running on Ubuntu Server.

The project provides a centralised way to configure network services, manage DHCP, establish SSH connections, and perform remote administrative operations on connected Windows clients.

One of its primary features is the ability to remotely manage screenshot-related functionality on Windows clients, including Print Screen, Snipping Tool, and On-Screen Keyboard settings.

This project explores the practical application of Linux system administration, network configuration, client-server communication, remote administration, and Windows system management.

---
    
<a href="https://imgur.com/c2M0epF"><img src="https://i.imgur.com/c2M0epF.png" title="source: imgur.com" /></a>  
    
<a href="https://imgur.com/Sw0JFgP"><img src="https://i.imgur.com/Sw0JFgP.png" title="source: imgur.com" /></a> 

## Key Features

### 1. DHCP Server Management
- Check DHCP server status.
- Enable, disable, and restart DHCP services.
- Configure DHCP network interfaces.
- Define subnets, IP address ranges, gateways, and broadcast addresses.
- Assign fixed IP addresses to clients using MAC addresses.
- View connected DHCP clients and their leases.

### 2. SSH-Based Remote Administration
- Establish SSH connections with Windows clients.
- Execute remote administrative commands.
- Manage Windows client settings remotely.
- Check SSH service status.
- Restart SSH services.
- Generate public keys for client authentication.

### 3. Windows Screenshot Management
One of the distinctive features of Cychat Server is remote management of screenshot-related functionality on connected Windows clients.

The administrator can:
- Disable Print Screen functionality.
- Restrict access to the Windows Snipping Tool.
- Modify Windows registry settings related to screenshot shortcuts.
- Restore Print Screen functionality.
- Re-enable the Snipping Tool.
- Disable and restore the On-Screen Keyboard.

These operations are performed through SSH using remote Windows commands and registry modifications.

*Note: These controls are intended for authorised administration of managed Windows devices and do not prevent every possible screenshot method.*

### 4. Network Configuration
- Configure static IP addresses.
- Switch between static and DHCP network configurations.
- Manage network interfaces using NetworkManager.
- Restart network services.
- Apply basic network configuration fixes.
- Configure DNS settings.

### 5. Interactive Administration Interface
The application provides a menu-driven terminal interface divided into two main sections:

- **Server and Client Management:** DHCP operations, SSH services, client administration, and screenshot-related controls.
- **Network Configuration:** NetworkManager operations, static IP configuration, DHCP configuration, and network interface management.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Bash | Main application and automation |
| Ubuntu Server | Server operating system |
| ISC DHCP Server | Dynamic IP allocation |
| OpenSSH | Remote client communication |
| Windows 10 | Client operating system |
| Windows Registry | Remote client configuration |
| Netplan | Network configuration |
| UFW | Firewall management |
| NetworkManager | Network administration |

---

## System Architecture

Cychat Server follows a basic client-server architecture.

### Server Side
- Ubuntu Server acts as the central administration machine.
- ISC DHCP Server manages IP address allocation.
- SSH provides remote communication with Windows clients.
- Bash script provides the administrative interface.

### Client Side
- Windows 10 machines connect to the local network.
- OpenSSH Server enables remote administration.
- Windows commands are executed remotely through SSH.
- Registry modifications manage supported screenshot and keyboard functionality.

---

## Installation and Setup

### Server Requirements
- Ubuntu Server (recommended).
- Root or sudo privileges.
- Network interface connected to the LAN.
- Internet connectivity for initial package installation.

### Installation Steps

**1. Install Ubuntu Server**

Download Ubuntu Server from:

https://ubuntu.com/download/server

**2. Clone the repository**

```bash
git clone https://github.com/noexistper/Cychat-Server
```

**3. Navigate to the project directory**

```bash
cd Cychat-Server
```

**4. Execute the script**

```bash
sudo bash Cychat.sh
```

**5. Install required packages**

The script checks for the required packages and prompts the administrator to install any missing dependencies.

Enter `Y` when prompted.

**6. Access the administration menu**

Once setup is complete, the main administration menu will appear.

### Windows Client Setup

1. Use Windows 10 as the client operating system.
2. Open Windows Settings.
3. Navigate to System and Optional Features.
4. Install the OpenSSH Server feature.
5. Configure and start the SSH service.
6. Allow SSH connections through Windows Firewall.
7. Ensure the server and clients are connected to the same LAN.
8. Verify SSH connectivity between the server and client.

Once configured, the server can remotely execute supported client administration operations.

---

## Project Limitations

- Originally developed and tested using Ubuntu Server.
- Primarily designed for Windows 10 clients.
- Other Linux distributions may require configuration adjustments.
- Requires SSH access and appropriate administrative permissions on Windows clients.
- Network configuration assumes a conventional IPv4 LAN environment.
- Screenshot-related restrictions apply only to the Windows functionality explicitly configured by the script.

---

## Academic Background

**Project Type:** BSc Final-Year Project  
**Project Name:** Cychat Server  
**Primary Language:** Bash  
**Server Environment:** Ubuntu Server  
**Client Environment:** Windows 10

This was one of my first substantial hands-on projects involving Linux server administration and client-server networking.

The project provided practical experience in Linux system administration, network service configuration, remote communication, Windows registry management, and shell scripting.

It was an important part of my undergraduate journey and an early opportunity to explore the relationship between networking, operating systems, and automation.

---

## Repository

**GitHub:** https://github.com/noexistper/Cychat-Server

**Author:** noexistper
