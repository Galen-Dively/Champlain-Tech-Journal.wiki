### Tech Journal for Lab00: Routing and Windows

#### **Course Journal Entry for SYS265**

##### Initial Entry:
In this lab, we set up a routed network with a pfSense firewall and configured a Windows 10 workstation, a Server Core system, and a Server 2019 GUI system. These steps were foundational for building a realistic server environment for future labs. Below, I’ve documented detailed notes on my environment configuration and research topics.

---

### **Environment Configuration Notes**

#### **Firewall (FW01) Setup**
- **Virtual Networking:** Configured with two interfaces:
  - WAN: Assigned unique public IP from Canvas, upstream gateway set to 10.0.17.2.
  - LAN: Set to 10.0.5.2/24.
- **pfSense Configuration:**
  - Set hostname to `fw01-galen`.
  - Domain set to `galen.local`.
  - Primary DNS Server set to `8.8.8.8`.
  - Disabled "block RFC1918 Private Networks."
  - Tested connectivity via shell (Option 8) and verified ping to `google.com`.

#### **Windows 10 Workstation (WKS01)**
- **Network Configuration:**
  - Static IP: 10.0.5.100.
  - Netmask: 255.255.255.0.
  - Gateway: 10.0.5.2.
  - DNS: 10.0.5.2.
- **Hostname:** Set to `wks01-galen`.
- **Local Admin Account:** Created a new local named administrator account for term usage.
- **Verification:** Successfully pinged the LAN gateway and resolved external domains (e.g., `google.com`).

#### **Server Core (AD01)**
- **Network Configuration:**
  - IP: 10.0.5.5.
  - Netmask: 255.255.255.0.
  - Gateway: 10.0.5.2.
  - Preferred DNS: 10.0.5.2.
- **Hostname:** Set to `ad01-galen`.
- **Windows Updates:** Configured manual updates.
- **Active Directory Installation:**
  - Used PowerShell to install AD and created a new forest with the domain name `galen.local`.
  - Verified domain admin account setup.

#### **Server 2019 GUI (MGMT01)**
- **Network Configuration:**
  - IP: 10.0.5.10.
  - Gateway: 10.0.5.2.
  - DNS: 10.0.5.2.
- **Hostname:** Set to `mgmt01-galen`.
- **Domain Join:** Joined the system to `galen.local` domain.
- **Server Manager Configuration:** Added AD01 to the list of managed servers.
- **Features Installation:** Installed Active Directory and DNS management tools.

#### **Active Directory and DNS Configuration**
- **Domain Users:** Created the following users:
  - `galen.dively` (domain user).
  - `galen.dively-adm` (domain admin).
  - Added `-adm` account to the Domain Admins group.
- **DNS Configuration:**
  - Created a reverse lookup zone for the 10.0.5.0/24 network.
  - Added A and PTR records for:
    - `fw01-galen`.
    - `ad01-galen`.
    - `mgmt01-galen`.

#### **Workstation Domain Join**
- Joined `wks01` to the domain using the `galen.dively` domain user account.
- Configured to log in with domain credentials.

---

### **Additional Guidance for Completing the Lab**

#### **Firewall Configuration:**
1. Access pfSense console via the assigned public IP or the virtual console.
2. Configure WAN and LAN interfaces as per the instructions.
3. Ensure connectivity to the internet by pinging an external address like `google.com`.
4. Use the web interface for further configurations like setting hostname, DNS server, and disabling private network blocks.

#### **Windows System Setup:**
1. On initial setup of WKS01, create the required local admin account.
2. Assign a static IP and verify connectivity with `ping` and DNS resolution tests.
3. Rename the system hostname according to the format `wks01-galen`.
4. Use Active Directory Users and Computers from MGMT01 to manage user accounts and groups.

#### **Server Core Installation and AD Configuration:**
1. Use `sconfig` to set up networking, hostname, and updates.
2. Use PowerShell commands like `Install-ADDSForest` to configure the AD forest and domain.
3. Verify domain admin privileges and ensure proper DNS setup for the server.

#### **Server 2019 GUI (MGMT01):**
1. Configure networking and join the domain.
2. Use Server Manager to add and manage AD01.
3. Configure reverse DNS zones and ensure A and PTR records for all systems are correctly set.
4. Test domain logins using both standard and admin user accounts.

---

### **Research Topics**
1. **pfSense Advanced Firewall Rules:**
   - Explored advanced NAT and rule configuration for load balancing and VPN setup.
2. **PowerShell for AD Management:**
   - Learned how to create users, query objects, and manage groups efficiently.
3. **Reverse Lookup Zones:**
   - Gained a deeper understanding of how PTR records assist in IP-to-hostname resolution.
