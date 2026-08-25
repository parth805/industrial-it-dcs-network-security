# Project Details

## Industrial Network Security Architecture

### Project Title

**Industrial Network Security Architecture using Cisco 2960X & Tacitine Firewall**

---

## 1. Project Overview

The project focused on implementing security mechanisms on a Cisco Catalyst 2960X switch and deploying a Tacitine Industrial Firewall to establish controlled communication between the IT Network and DCS Network.

The Cisco switch was secured using multiple Layer-2 security mechanisms before implementing the firewall architecture.

The overall implementation combined:

- Network segmentation
- Switch-level security
- Firewall-based access control
- Traffic filtering
- Secure device administration
- Connectivity testing
- Troubleshooting and root-cause analysis

---

## 2. Cisco Catalyst 2960X

The Cisco Catalyst 2960X was used as the primary Layer-2 networking device.

The switch was managed through the Cisco Device Manager web interface.

The management interface provided visibility into:

- Switch health
- Port utilization
- Interface status
- Device information
- Device uptime
- Software version
- Temperature status
- Fan status
- Management IP address

The switch provided VLAN-based network segmentation and secure connectivity for the IT devices and communication with the Tacitine Industrial Firewall.

---

## 3. Network Segmentation

Three VLANs were configured:

| VLAN | Name | Purpose |
|---:|---|---|
| 10 | IT_NETWORK | IT Network |
| 20 | DCS_NETWORK | DCS Network |
| 100 | MANAGEMENT | Management Network |

The Management VLAN was used to separate management traffic from operational traffic.

---

## 4. Switch Security

The Cisco Catalyst 2960X was secured using:

### Port Security

Restricted unauthorized devices from connecting to access ports.

### Sticky MAC

Allowed the switch to dynamically learn and associate MAC addresses with secured ports.

### BPDU Guard

Protected edge ports from unexpected BPDU packets and unauthorized switch connections.

### SSH

Provided secure remote administration of the switch.

---

## 5. Industrial Firewall

The Tacitine Industrial Firewall was deployed between the IT Network and DCS Network.

The firewall acted as the security boundary between the two environments.

The firewall provided:

- Controlled communication
- Traffic inspection
- Policy-based access control
- Network segmentation
- Traffic filtering
- Host-level access control

---

## 6. Troubleshooting

The project included practical troubleshooting of multiple network and firewall issues.

The documented cases included:

1. Incorrect LAN/WAN interface assignment
2. Missing or incorrect default gateway configuration
3. WAN-to-LAN zone-policy blocking
4. Wireless routing conflict

Each issue was investigated to identify the underlying cause before applying the resolution.

---

## 7. Firewall Policy Verification

Firewall policies were verified using controlled connectivity tests.

The testing demonstrated:

```text
IT-PC1 → DCS
BLOCKED
```

while:

```text
IT-PC2 → DCS
ALLOWED
```

This confirmed successful host-level access control.

---

## 8. Overall Learning

The project provided practical exposure to industrial networking and network-security implementation.

It involved both configuration and troubleshooting, requiring investigation of:

- Switch configuration
- VLANs
- Interfaces
- Gateways
- Routing paths
- Firewall rules
- Zone policies
- Host network interfaces

The project helped connect networking concepts with practical industrial implementation and troubleshooting.