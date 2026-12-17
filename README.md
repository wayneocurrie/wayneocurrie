<h1 align="center">Wayne Currie</h1>

<p align="center">
  <strong>Network Security Professional</strong> | BSc in Computer Networking & Security, Cyber Security | CCNA
</p>

<p align="center">
  <a href="https://waynecurrie.net/">Personal Website</a> ·
  <a href="https://www.linkedin.com/in/wayne-currie/">LinkedIn</a> ·
  <a href="https://github.com/wayneocurrie/wayneocurrie/tree/main/network-security">Security labs and technical guides</a>
</p>

I design and troubleshoot networks across Azure, FortiGate, Cisco, Zero Trust Network Access (ZTNA) and Check Point environments.

## Featured work

### [Azure Secure Hub-and-Spoke Architecture](https://github.com/wayneocurrie/Azure-Secure-Hub-and-Spoke-Architecture)

I built a lab where a production client could reach a development service on **TCP 8080**. Custom routes on both spokes sent traffic through a Linux firewall in the hub. Azure network security groups and a stateful nftables policy restricted which hosts could initiate connections.

<p align="center">
  <a href="https://github.com/wayneocurrie/Azure-Secure-Hub-and-Spoke-Architecture/blob/main/docs/design.md">
    <img src="https://raw.githubusercontent.com/wayneocurrie/Azure-Secure-Hub-and-Spoke-Architecture/main/architecture/logical.png" width="840" alt="Azure network topology showing production and development spokes connected through a central Linux firewall">
  </a>
</p>

> **Result** — The client received the test page. On the firewall, I captured both the HTTP request and the **200 OK** response. A request on TCP 8081 and a new connection in the reverse direction both timed out.

[Review the validation results](https://github.com/wayneocurrie/Azure-Secure-Hub-and-Spoke-Architecture/blob/main/docs/validation.md) · [Inspect the packet capture](https://github.com/wayneocurrie/Azure-Secure-Hub-and-Spoke-Architecture/blob/main/evidence/nva-bidirectional-packet-capture.png)

---

### [FortiGate perimeter security and DMZ](https://github.com/wayneocurrie/wayneocurrie/blob/main/network-security/fortigate-perimeter-security-dmz-lab.md)

I separated the WAN, internal LAN and DMZ into distinct security zones. I configured a FortiGate virtual IP and destination NAT to publish a web service in the DMZ, then tested access from both sides of the perimeter.

<p align="center">
  <a href="https://github.com/wayneocurrie/wayneocurrie/blob/main/network-security/fortigate-perimeter-security-dmz-lab.md">
    <img src="network-security/assets/dmz/logical-topology.png" width="667" alt="FortiGate separating WAN, internal LAN and DMZ zones, with the firewall policy matrix">
  </a>
</p>

> **Result** — An external client retrieved the web page. A ping from the DMZ host to the internal LAN failed as expected under the default-deny policy.

---

### [Multi-area OSPF troubleshooting](https://github.com/wayneocurrie/wayneocurrie/blob/main/network-security/multi-area-ospf-enterprise-routing-lab.md)

A branch client had **100% packet loss** to a server in another OSPF area. I traced the missing neighbor adjacency to a network statement on R2 that excluded its backbone interface.

<p align="center">
  <a href="https://github.com/wayneocurrie/wayneocurrie/blob/main/network-security/multi-area-ospf-enterprise-routing-lab.md">
    <img src="network-security/assets/ospf/logical-topology.png" width="840" alt="OSPF Area 0 connecting the server LAN in Area 100 and branch LAN in Area 200">
  </a>
</p>

> **Result** — After correcting the network statement, I verified neighbor formation, checked the inter-area routes and confirmed that the branch client in Area 200 could reach the server in Area 100 through Area 0.

## Security guides and tools

| Project | Focus |
| --- | --- |
| **[VLAN hopping prevention](https://github.com/wayneocurrie/wayneocurrie/blob/main/network-security/vlan-hopping-part-1.md)** | Preventing switch spoofing and unintended trunk negotiation |
| **[Windows Server VPN](https://github.com/wayneocurrie/vpn-configuration-docs)** | Configuring remote access with SSTP and L2TP/IPsec |
| **[Samba Active Directory](https://github.com/wayneocurrie/Installing-and-Configuring-Samba-for-Active-Directory)** | Deploying a domain controller on Ubuntu and managing directory users |
| **[IoT security](https://github.com/wayneocurrie/wayneocurrie/blob/main/network-security/how-to-secure-iot-devices.md)** | Reducing exposure from connected devices and insecure defaults |
| **[IPv4 subnet calculator](https://github.com/wayneocurrie/SubnettingCalculator)** | Using Python to calculate host ranges and divide networks by CIDR prefix |
