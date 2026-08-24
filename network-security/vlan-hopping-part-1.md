# VLAN Hopping Part 1: How Switch Spoofing Works and How to Prevent It

**VLAN hopping** is a Layer 2 attack that allows an attacker to **bypass VLAN segmentation** and **gain access** to traffic from VLANs they were never intended to reach. Two common techniques are **switch spoofing (DTP abuse)** and **double tagging**.

## Method 1: Switch Spoofing (DTP Abuse)

Cisco switches can automatically negotiate trunk links using the **Dynamic Trunking Protocol (DTP)**.

If an access port is configured to dynamically negotiate trunking using:

- `dynamic auto`
- `dynamic desirable`

an attacker can impersonate another switch by sending DTP negotiation frames.

If the switch accepts the negotiation, the port becomes a trunk, allowing the attacker to send and receive traffic on VLANs permitted over that trunk, subject to the switch's configuration.

## Attack Flow

![Switch spoofing attack flow](assets/vlan-hopping/attack-flow.png)

## Detection

```text
Switch# show interface fa0/1 switchport
```

### Example of an Insecure Configuration

```text
Administrative Mode: dynamic desirable
Operational Mode: static access
```

If a user-facing access port unexpectedly changes to `Operational Mode: trunk`, it may indicate an attempted or successful DTP negotiation attack.

## Preventing Switch Spoofing

The following command forces the interface to operate only as an access port and prevents trunk negotiation.

```text
Switch(config)# interface range fa0/1-24
Switch(config-if-range)# switchport mode access
```

Disable DTP negotiation to prevent the interface from participating in automatic trunk formation.

```text
Switch(config-if-range)# switchport nonegotiate
```

## Best Practices

- Never leave user-facing ports in `dynamic auto` or `dynamic desirable`.
- Configure trunks manually using `switchport mode trunk`.
- Disable DTP with `switchport nonegotiate` wherever possible.
- Periodically verify switchport modes using `show interface switchport`.
- Reserve trunk ports exclusively for switch-to-switch links.

## Key Takeaway

- VLAN segmentation is only as strong as the switch configuration behind it. By disabling DTP and hardening access ports, you remove one of the easiest paths an attacker can use to bypass VLAN boundaries.
