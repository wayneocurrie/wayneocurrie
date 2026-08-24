# FortiGate Perimeter Security & DMZ Lab

## 1. Objective

To design and implement a secure network perimeter using a FortiGate firewall by:

- Enforcing inbound and outbound traffic control using security policies
- Enabling NAT for controlled internet access from internal networks
- Segmenting the network into security zones (WAN, LAN, DMZ)
- Providing visibility and control over traffic flow using firewall policies and logging
- Exposing selected services securely using controlled DMZ access

## 2. Business Problem

The existing environment lacked proper perimeter security controls. As a result:

- Internal services were either fully exposed or completely unreachable
- No centralized traffic filtering or inspection at the network edge
- No visibility into user or service access attempts
- No secure separation between internal systems and public-facing services

This created significant security and compliance risks due to the absence of a defined network perimeter.

## 3. Network Design Overview

### 3.1 Components

- FortiGate VM (Firewall / Gateway)
- Cisco Catalyst 3560-X Switch (SW1)
- VMware NAT / Bridged WAN Network (`192.168.159.0/24`)
- Internal LAN (`10.10.10.0/24`)
- DMZ Network (`10.10.20.0/24`)
- Ubuntu Server (DMZ Web Server)

### 3.2 Interface Mapping

| Device | Interface | IP Address | Role |
|---|---|---|---|
| FortiGate | port1 | `192.168.159.x` (DHCP) | WAN |
| FortiGate | port2 | `10.10.10.1/24` | LAN Gateway |
| FortiGate | port3 | `10.10.20.1/24` | DMZ Gateway |
| Catalyst 3560-X | VLAN 10 SVI | `10.10.10.2/24` | LAN Mgmt |
| Ubuntu Server | ens33 | `10.10.20.128/24` | DMZ Web Server |

### 3.3 Logical Topology

Traffic flows through three distinct security zones, each terminated on a dedicated FortiGate interface:

![FortiGate WAN, LAN, and DMZ logical topology](assets/dmz/logical-topology.png)

## 4. Configuration Summary

### 4.1 FortiGate Interface Configuration

`port1` was configured as the WAN interface, receiving its address dynamically from the upstream VMware NAT segment:

```fortios
config system interface
    edit port1
        set mode dhcp
        set allowaccess ping https ssh
    next
    edit port2
        set ip 10.10.10.1 255.255.255.0
        set allowaccess ping https ssh
        set alias "LAN"
    next
    edit port3
        set ip 10.10.20.1 255.255.255.0
        set allowaccess ping
        set alias "DMZ"
    next
end
```

### 4.2 Switch Configuration (Catalyst 3560-X)

VLAN 10 was created for LAN segmentation, with the switch management SVI placed in the same subnet as the FortiGate LAN gateway:

```text
SW1(config)# vlan 10
SW1(config-vlan)# name LAN_USERS
SW1(config-vlan)# exit
SW1(config)# interface vlan 10
SW1(config-if)# ip address 10.10.10.2 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)# ip default-gateway 10.10.10.1
```

## 5. Initial Problems Encountered

After basic interface configuration, the following symptoms were observed during initial testing:

- Switch could ping the FortiGate LAN gateway (`10.10.10.1`) successfully
- Switch could not reach the external internet
- FortiGate itself had internet connectivity via `port1`
- DMZ host initially had no default gateway, producing "network unreachable" errors
- Web services hosted in the DMZ were not reachable from external networks

## 6. Root Cause Analysis

FortiGate operates on a default-deny security model, which has three direct implications:

- All inter-zone traffic is blocked by default until an explicit policy permits it
- No automatic routing exists between interfaces, even when directly connected
- NAT must be explicitly enabled per policy for outbound translation to occur

Additional contributing factors identified during troubleshooting:

- DMZ host lacked a default gateway (`10.10.20.1`), preventing outbound routing from the host itself
- Missing WAN-bound policies initially prevented LAN and DMZ from reaching the internet
- VIP configuration was required before inbound HTTP traffic could be mapped to the DMZ server

## 7. Solution Implementation (Policy Configuration)

### 7.1 LAN to WAN Firewall Policy

Permits internal LAN devices to reach the internet with source NAT applied:

```fortios
config firewall policy
    edit 1
        set name "LAN_to_WAN"
        set srcintf "port2"
        set dstintf "port1"
        set srcaddr "all"
        set dstaddr "all"
        set action accept
        set schedule "always"
        set service "ALL"
        set nat enable
        set logtraffic all
    next
end
```

### 7.2 LAN to DMZ Policy

Permits controlled communication from the internal LAN into the DMZ. NAT is intentionally disabled, both subnets are internal, and preserving the source address is required for log fidelity and host-level access control:

```fortios
config firewall policy
    edit 2
        set name "LAN_TO_DMZ"
        set srcintf "port2"
        set dstintf "port3"
        set srcaddr "all"
        set dstaddr "all"
        set action accept
        set schedule "always"
        set service "ALL"
        set logtraffic all
    next
end
```

### 7.3 DMZ to WAN Policy

Permits DMZ systems to reach the internet (e.g. for package updates) through source NAT:

```fortios
config firewall policy
    edit 3
        set name "DMZ_TO_WAN"
        set srcintf "port3"
        set dstintf "port1"
        set srcaddr "all"
        set dstaddr "all"
        set action accept
        set schedule "always"
        set service "ALL"
        set nat enable
        set logtraffic all
    next
end
```

### 7.4 Policy Design Note

No explicit DMZ-to-LAN policy exists. This is intentional: the default-deny posture ensures a compromised DMZ host cannot pivot into the trusted LAN, which is the core security benefit of running a DMZ.

## 8. DMZ Host Configuration

The Ubuntu Server hosted within the DMZ was configured with a static IP, the FortiGate DMZ interface as its default gateway, and public DNS resolvers. Configuration was applied via Netplan.

### 8.1 Netplan Configuration

File: `/etc/netplan/00-installer-config.yaml`

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens33:
      dhcp4: no
      addresses:
        - 10.10.20.128/24
      routes:
        - to: default
          via: 10.10.20.1
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
```

Applied with:

```bash
sudo netplan apply
ip addr show ens33
ip route
```

### 8.2 Web Service

Apache2 was installed and bound to port 80 to provide a target service for the inbound VIP test:

```bash
sudo apt update && sudo apt install -y apache2
sudo systemctl enable --now apache2
```

## 9. DMZ Web Publishing Preparation

A Virtual IP (VIP) object was configured on FortiGate to expose the DMZ web server. The VIP performs destination NAT to translate traffic arriving on the WAN interface to the internal DMZ host.

### 9.1 VIP Configuration

```fortios
config firewall vip
    edit "DMZ_WEB_2"
        set extintf "port1"
        set extip 192.168.159.137
        set mappedip "10.10.20.128"
        set portforward enable
        set extport 80
        set mappedport 80
    next
end
```

### 9.2 WAN to DMZ Policy (Referencing the VIP)

A matching policy was required to permit the translated traffic into the DMZ. The VIP is referenced as the destination address:

```fortios
config firewall policy
    edit 4
        set name "WAN_TO_DMZ_WEB"
        set srcintf "port1"
        set dstintf "port3"
        set srcaddr "all"
        set dstaddr "DMZ_WEB_2"
        set action accept
        set schedule "always"
        set service "HTTP"
        set logtraffic all
    next
end
```

### 9.3 Purpose of the VIP

The VIP maps inbound HTTP traffic received on the WAN interface to the internal DMZ web server. This allows controlled exposure of a single service (TCP/80) on a single host, while keeping the rest of the DMZ subnet and the entire LAN unreachable from the WAN.

## 10. Verification Results

Each traffic flow was validated using ping, curl, and FortiGate session logging. Representative tests follow.

### 10.1 FortiGate WAN Reachability

![Ping from FortiGate firewall to 8.8.8.8](assets/dmz/fortigate-wan-ping.png)

*Figure 1: Ping from FortiGate Firewall to `8.8.8.8`.*

### 10.2 LAN to Internet (via NAT)

![Ping tests from Catalyst switch](assets/dmz/lan-ping-tests.png)

*Figure 2: Ping from Catalyst Switch to the Firewall.*

### 10.3 DMZ Host to Internet (via NAT)

![Ping test from DMZ host](assets/dmz/dmz-host-ping.png)

*Figure 3: Ping from DMZ Host to Internet.*

### 10.4 Inbound VIP Test (WAN -> DMZ Web Server)

![Curl from external client returning the DMZ index page](assets/dmz/inbound-vip-curl.png)

*Figure 4: Curl from external client returning DMZ index page.*

### 10.5 Segmentation Test (DMZ -> LAN Should Fail)

Confirms the absence of a DMZ-to-LAN policy is being enforced:

![Failed ping from DMZ host to local network](assets/dmz/dmz-to-lan-blocked.png)

*Figure 5: Ping from DMZ host to Local Network.*

Result summary:

- FortiGate successfully reached the internet
- LAN devices accessed the internet through source NAT
- Switch management interface communicated with FortiGate over VLAN 10
- DMZ host reached the internet through source NAT
- External HTTP requests to the WAN IP were translated to the DMZ web server
- DMZ-to-LAN traffic was correctly blocked by default-deny, confirming segmentation

## 11. How NAT Solved the Problem

The internal subnets used in this design - `10.10.10.0/24` (LAN) and `10.10.20.0/24` (DMZ) - are RFC1918 private address spaces and are not routable on the public internet. Two layers of NAT make end-to-end connectivity possible in this lab environment.

### 11.1 Source NAT at the FortiGate

Outbound traffic from the LAN and DMZ is source-NAT'd by FortiGate to its `port1` (WAN) IP `192.168.159.137` using the `set nat enable` directive on the `LAN_to_WAN` and `DMZ_to_WAN` policies.

### 11.2 Second-Layer NAT at the VMware Host

Because the WAN segment (`192.168.159.0/24`) is itself a private VMware NAT network, the host hypervisor performs a second translation from `192.168.159.137` to the physical machine's public IP before traffic reaches the internet. This is a property of the lab environment, not the FortiGate configuration. In a production deployment, `port1` would receive a publicly routable address directly from the ISP and only one NAT stage would exist.

### 11.3 Destination NAT (VIP) for Inbound Traffic

For inbound publishing, the VIP object reverses the flow: traffic destined for `192.168.159.137:80` is translated to `10.10.20.128:80` on the DMZ web server. The source address of the external client is preserved, which is what allows FortiGate logs to show the true originator of each request.

## 12. Final Architecture Outcome

### 12.1 Security Zones Established

| Zone | Interface | Purpose |
|---|---|---|
| WAN | port1 | External internet access |
| LAN | port2 | Internal user network |
| DMZ | port3 | Public-facing services (web server) |

### 12.2 Capabilities Delivered

- Network segmentation enforced between LAN, DMZ, and WAN via separate FortiGate interfaces
- Default-deny posture between all zones, with explicit allow policies per flow
- NAT-based outbound connectivity for LAN and DMZ hosts
- Isolation of public-facing systems within a dedicated DMZ subnet
- Controlled inbound service exposure via VIP (DNAT) with per-port granularity
- Centralized perimeter enforcement and traffic logging through FortiGate
- Verified blocking of DMZ-to-LAN traffic, eliminating lateral movement risk from compromised DMZ hosts

### 12.3 Production Hardening - Next Steps

The current build is functional but uses permissive `all`/`all`/`ALL` rules for clarity. The following refinements would be applied before promoting this design to a production environment:

- Replace `all` source/destination addresses with named address objects (`LAN_SUBNET`, `DMZ_WEB_SERVERS`, etc.)
- Restrict the `LAN_to_WAN` service set to required protocols (HTTP, HTTPS, DNS, NTP) rather than `ALL`
- Enable SSL inspection, IPS, antivirus, and web filtering profiles on outbound policies
- Add an explicit deny-all policy at the bottom of each interface pair with logging enabled, for visibility on dropped traffic
- Configure syslog forwarding for long-term log retention
- Implement two-factor authentication for FortiGate administrative access
