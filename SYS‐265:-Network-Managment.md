### Tech Journal for Lab: Network Management (SNMP Configuration)

#### **Course Journal Entry for SYS265**

##### Initial Entry:
In this lab, I configured SNMP services on fw01, web01, and ad01, and set up a Linux-based network monitoring system (nmon01). The goal was to establish SNMP communication for querying system properties and observing traffic. Below are detailed notes on the steps taken and key concepts researched during the lab.

---

### **Environment Configuration Notes**

#### **Firewall (fw01) SNMP Setup**
- **Platform:** pfSense.
- **Configuration Steps:**
  1. Accessed the pfSense WebGUI via WAN.
  2. Enabled SNMP under **Services > SNMP Daemon**.
  3. Configured the following:
     - **Community String:** SYS265.
     - **System Contact:** Set to my name.
     - **Bind Interface:** LAN.
  4. Saved the configuration and restarted the SNMP service via the pfSense shell.
- **Testing:** Used `snmpwalk` from nmon01 to verify SNMP data retrieval from fw01:
  ```bash
  snmpwalk -v2c -c SYS265 fw01
  ```

#### **Linux Monitoring System (nmon01)**
- **Platform:** Rocky Linux 9.
- **Configuration Steps:**
  1. Configured networking:
     - Static IP: 10.0.5.11/24.
     - DNS Server: 10.0.5.2.
     - Domain Search Suffix: `sys265.local`.
     - Hostname: `nmon01-myname`.
  2. Disabled root SSH access and created a named sudo user.
  3. Installed SNMP tools:
     ```bash
     sudo dnf install net-snmp-utils
     ```
  4. Tested SNMP connectivity to fw01 using `snmpwalk`.

#### **Web Server (web01) SNMP Setup**
- **Platform:** Rocky Linux 9.
- **Configuration Steps:**
  1. Installed SNMP daemon:
     ```bash
     sudo dnf install net-snmp
     ```
  2. Created a backup of the SNMP configuration file:
     ```bash
     sudo cp /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.bak
     ```
  3. Replaced the configuration with the following:
     ```
     rocommunity SYS265
     syslocation Web01
     syscontact MyName
     ```
  4. Restarted the SNMP service:
     ```bash
     sudo systemctl restart snmpd
     ```
  5. Opened the SNMP port permanently via the firewall:
     ```bash
     sudo firewall-cmd --permanent --add-port=161/udp
     sudo firewall-cmd --reload
     ```
  6. Verified SNMP functionality using `snmpwalk` from nmon01.

#### **Active Directory Server (ad01) SNMP Setup**
- **Platform:** Windows Server 2019 Core.
- **Configuration Steps:**
  1. Installed the SNMP Service feature via Server Manager on mgmt01.
  2. Enabled remote management by adjusting the firewall rules:
     ```powershell
     Enable-NetFirewallRule -DisplayGroup "Remote Event Log Management"
     ```
  3. Configured SNMP service properties:
     - Added the `SYS265` community string.
     - Limited SNMP queries to the IP of nmon01 (10.0.5.11).
  4. Restarted the SNMP service:
     ```powershell
     Restart-Service snmp
     ```
  5. Queried ad01 from nmon01 using `snmpwalk` to confirm configuration.

#### **Traffic Capture on web01**
- **Objective:** Capture SNMP packets between nmon01 and web01 to observe the community string in plaintext.
- **Steps:**
  1. Started a tcpdump session on web01:
     ```bash
     sudo tcpdump -i eth0 port 161 -X -c 10
     ```
  2. Ran `snmpwalk` from nmon01 to query web01.
  3. Captured the packets and observed the community string in the output, demonstrating the lack of encryption in SNMPv2c.

---

### **Research Topics**

#### 1. **SNMP Security Concerns:**
- **Problem:** SNMPv2c uses plaintext community strings, which are vulnerable to interception.
- **Solution:** Transition to SNMPv3, which offers encryption and authentication. For testing purposes in this lab, SNMPv2c was used to observe its security flaws.

#### 2. **Linux Firewall Management:**
- **Challenge:** Configuring firewalld to allow SNMP traffic.
- **Solution:** Used the `firewall-cmd` utility to open port 161/udp permanently.
  - Learned about zones and runtime vs. permanent rules.

#### 3. **Windows Remote Management:**
- **Challenge:** Enabling remote management for ad01.
- **Solution:** Used PowerShell to enable the "Remote Event Log Management" firewall group, allowing remote administrative tools like Event Viewer and SNMP queries.

---

### **Lessons Learned**
1. **Importance of Secure SNMP Configuration:** Without encryption, SNMP traffic is vulnerable to interception. Future deployments should use SNMPv3.
2. **Linux and Windows SNMP Management:** Each platform requires different tools and configurations but achieves the same monitoring goals.
3. **Firewall Rules:** Ensuring the correct ports are open is critical for network services to function.
