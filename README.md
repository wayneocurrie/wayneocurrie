# Wayne Currie

### Network Security Specialist

**Designing secure networks · Building resilient infrastructure · Automating operations**

---

## About Me

I’m a Network Security Specialist focused on enterprise networking, network security architecture, and practical automation.

I design and secure network infrastructure, troubleshoot complex routing and access control problems, and use Python and infrastructure-as-code principles to make network operations more consistent and repeatable.

This GitHub documents hands-on labs, security research, and real engineering work — including what worked and what still needs improvement.

---

## Technical Focus

`Azure Networking` · `Hub-Spoke Architecture` · `Network Security Groups` · `Routing & Switching`  
`Firewalls` · `Linux NVAs` · `nftables` · `VLANs` · `OSPF` · `NAT` · `DMZ`  
`Zero Trust concepts` · `ISO/IEC 27001` · `Python` · `Network Automation`

---

## Featured Projects

### ☁️ Azure Hub-Spoke Network Security Lab
Designed and validated a secure Azure hub-and-spoke architecture with a Linux Network Virtual Appliance (NVA) as the central inspection point.

Key elements:
- Isolated Production and Development spokes (no direct peering)
- User-Defined Routes forcing inter-spoke traffic through the NVA
- Network Security Groups with explicit allow/deny + default deny
- Stateful nftables policy on the NVA permitting only an approved TCP 8080 flow
- Azure Bastion for management (no public IPs on workload VMs)

The project includes architecture diagrams, implementation notes, validation evidence (packet captures, effective routes, counters), and honest documentation of remaining gaps.

`Azure` `Hub-Spoke` `NSG` `UDR` `NVA` `nftables` `Network Security`

[View the project →](https://github.com/wayneocurrie/Azure-Hub-Spoke-Network-Security-Lab)

---

### 🔥 FortiGate Perimeter Security & DMZ Lab
Built an enterprise-style network perimeter using FortiGate with dedicated WAN, LAN, and DMZ security zones.

Covered firewall policies, NAT, traffic logging, network segmentation, controlled internet access, and secure publishing of a web service from the DMZ.

`FortiGate` `Cisco IOS` `Linux` `NAT` `Firewall Policies` `DMZ`

[View the documentation →](https://github.com/wayneocurrie/wayneocurrie/blob/main/network-security/fortigate-perimeter-security-dmz-lab.md)

---

### 🌐 Multi-Area OSPF Enterprise Routing Lab
Configured a hierarchical multi-area OSPF network with Area 0 backbone and separate server/branch areas connected through Area Border Routers.

Covered neighbor establishment, inter-area route propagation, passive interfaces, loopback-based router IDs, troubleshooting, and end-to-end connectivity verification.

`Cisco IOS` `OSPFv2` `IPv4` `Routing`

[View the documentation →](https://github.com/wayneocurrie/wayneocurrie/blob/main/network-security/multi-area-ospf-enterprise-routing-lab.md)

---

### 🛡️ VLAN Hopping: Switch Spoofing and DTP Abuse
Security research on how misconfigured switchports can allow an attacker to negotiate a trunk using Dynamic Trunking Protocol (DTP).

Documents the attack flow, verification methods, and defensive configuration practices to prevent VLAN-hopping attacks.

`Cisco IOS` `VLANs` `DTP` `Layer 2 Security` `Switch Hardening`

[View the research →](https://github.com/wayneocurrie/wayneocurrie/blob/main/network-security/vlan-hopping-part-1.md)

---

### 📡 HackWiFi
A modular Python toolkit for authorized Wi-Fi security testing in controlled lab environments.

Combines Python automation with Kali Linux and the Aircrack-ng suite for scanning, packet capture, deauthentication, and offline password analysis.

**For educational and authorized testing only.**

`Python` `Kali Linux` `Aircrack-ng` `Wireless Security`

[Explore the repository →](https://github.com/wayneocurrie/hackwifi)

---

### 🧮 IPv4 Subnet Calculator
A Python CLI tool that applies IPv4 addressing and subnetting concepts through automation.

Calculates network address, usable host ranges, block size, and can further subnet a network based on a user-supplied prefix.

`Python` `IPv4` `CIDR` `Subnetting` `Network Automation`

[Explore the repository →](https://github.com/wayneocurrie/SubnettingCalculator)

---

## Current Focus

- Strengthening Azure networking and network security skills
- Building and documenting reproducible security labs with clear evidence
- Expanding network automation (Python, Netmiko, Ansible)
- Deepening knowledge of Zero Trust principles and security frameworks
- Continuous improvement of documentation quality and engineering rigor

---

## Let’s Connect

Open to conversations about networking, cybersecurity, automation, and opportunities to build more secure infrastructure.

**Networking + Cybersecurity + Automation**
