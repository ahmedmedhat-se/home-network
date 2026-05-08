# Configure & Secure a Home Router

> Team: **Ahmed Medhat - Mohammed Haythem - Sana Muhammed**

<div align="center">
  <img src="./public/home-network-topology.png" alt="Home Network Topology" width="600" />
</div>

---
## Project Overview
This project involved **designing and securing a home office network for Dr. XXX, a university professor handling sensitive research data from home.**

The goal was to create a secure and reliable network where all devices receive automatic IP addressing, wireless communication is protected, and guest users are isolated from internal work devices.

---
## FULL STEP-BY-STEP IMPLEMENTATION (Cisco Packet Tracer A-Z)
### Objective
1) 1 Wireless Router
2) 3 Wired PCs
3) 1 Laptop (Wi-Fi)
4) 1 Tablet (Wi-Fi)
5) DHCP Enabled
6) WPA2 Wi-Fi Security
7) Strong Admin Credentials
8) Guest Wi-Fi Isolation
9) Basic Firewall Rule
10) Internet Connectivity

---
## Phase 1 — Topology Setup
### Step 1: Open Cisco Packet Tracer
```js
Create new project.
```

### Step 2: Add Devices
- Intermediary Devices
```bash
From bottom menu:
Network Devices > Wireless Devices

Add:
Wireless Router (Home Router)
```

- End Devices
```bash
From bottom menu:
Network Devices > End Devices

Add:
PC0
PC1
PC2
Laptop0
Tablet0
```

### Step 3: Connect Devices
```js
Use Bolt to automatically choose connection type.
```

### Step 4: Add wireless modules
![Wireless Module](./public/interfaces/wireless-module.png)
*Wireless module interface*

```bash
Open every PC:
Switch OFF > Pick WMP300N wireless module > Switch ON

Open Laptop0:
Switch OFF > Pick WPC300N wireless module > Switch ON
```

### Step 5: Configure Router
**Configure Router (Setup)**
![DHCP Configs](./public/interfaces/dhcp-configs.png)
*DHCP configs interface*

```bash
Open router0:
Go to GUI Tab > Setup.

Configure LAN IP:
Router Local IP: 192.168.0.1
Subnet Mask: 255.255.255.0

Enable DHCP:
Start IP: 192.168.0.100
Max Users: 50
DNS: 8.8.8.8

Click Save Settings.
```

**Configure Router (Secure Router Admin Panel)**
**For specified versions username can't be modified.**
![Adminstration Settings](./public/interfaces/adminstiration.png)
*Adminstration settings interface*

```bash
Go to GUI Tab > Adminstration > Router Access.
Add new password to prevent brute force / Prevent default credential attacks.
```

**Configure Router (Secure Wi-Fi)**
![Wireless Settings](./public/interfaces/wireless-settings.png)
*Wireless settings interface*

![Wireless Security Settings](./public/interfaces/wireless-security.png)
*Wireless security settings interface*

![Guest Network Settings](./public/interfaces/guest-network.png)
*Guest network settings interface*

```bash
1. Home Network:
Go to GUI Tab > Wireless Settings.
SSID: DrXXX_HomeOffice

Go to GUI Tab > Wireless Settings > Wireless Security.
WPA2 Personal
AES Encryption
Password: SecureWifi!2026#

2. Guest Network:
Go to GUI Tab > Guest Network.
Diable: Allow guests to access my local network (Guests are fully isolated)
SSID: DrXXX_Guest
WPA2 Personal
AES Encryption
Password: DrXXX_Guest!2026#
Enable: SSID broadcast

Guest Data
IP: 192.168.0.100
Subnet: 255.255.255.0
Gateway: 192.168.0.1
```

**Configure Devices (Assigning IPs)**
![Assigning IPs](./public/interfaces/assigning-ip.png)
*Assigning IPs interface*

```bash
Open every device:
Go to Desktop tab > IP Configuration > Request for a new IP using DHCP option.

DHCP Request Successful: The specific devices gets an IP automatically.
```

**Connect Wireless Devices**
![Wi-Fi Connection](./public/interfaces/wifi-connection.png)
*Wi-Fi connection interface*

```bash
Open every device:
Go to Desktop tab > PC Wireless > Connect > Refresh > Choose your SSID > Connect > Add password > Connect

Devices connected to the Wi-Fi successfully.
```

### Step 6: Configure Firewall
**Block Specific IP**
**Connect Wireless Devices**
![Blocked List](./public/interfaces/blocked-list.png)
*Blocked list interface*

```bash
Open the Home Router router0:
Go to GUI tab > Access Restrictions

If You Want To Block a Device IP:
Inside Access Restrictions:
Press: Enable
Set: Policy Name: BlockGuest
Then click: Edit List
Add: 192.168.0.100
Then choose: Always
Save Settings.
```

### Step 7: Phase 7 — Verify Connectivity
![Verification Commands](./public/interfaces/ipconfig.png)
*Verification commands interface - ipconfig*

![Verification Commands](./public/interfaces/failed-ping.png)
*Verification commands interface - failed ping*

```bash
Test Commands on PCs
Go to Desktop tab > Command Prompt
ipconfig
ping 192.168.0.1
ping 8.8.8.8
Should succeed.

Test Guest Isolation
Guest device:
ping 192.168.0.100
Should FAIL.
```

---
## Common Questions:
### Why WPA2:
1) Strong encryption
2) Prevent sniffing
3) Better than WEP/WPA

---
## License
**PROPRIETARY LICENSE**
© 2026 Ahmed Medhat. All Rights Reserved.
This project is a personal, non-commercial work created solely for the purpose of demonstrating full-stack web development skills.

---
## Author
* **Ahmed Medhat**