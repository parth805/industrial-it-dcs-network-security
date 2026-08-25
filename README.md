# Industrial Network Security Architecture

### Cisco Catalyst 2960X + Tacitine Industrial Firewall

> Industrial IT/DCS network security implementation involving VLAN segmentation, Layer-2 security, firewall-based access control, troubleshooting, and connectivity validation.

---

## 📌 Project Overview

This project focused on implementing and validating an industrial network security architecture using a **Cisco Catalyst 2960X switch** and a **Tacitine Industrial Firewall**.

The implementation combined switch-level security mechanisms with firewall-based access control to establish controlled communication between the **IT Network** and **DCS Network**.

The project involved:

- VLAN-based network segmentation
- Port Security
- Sticky MAC Address Learning
- BPDU Guard
- Dedicated Management VLAN
- SSH-based switch administration
- Industrial firewall deployment
- Zone-based access control
- Host-level access control
- Traffic filtering
- Network troubleshooting
- Root Cause Analysis
- Connectivity validation

---

# 🏗️ System Architecture

The industrial firewall was positioned between the IT and DCS network environments.

```text
                       IT NETWORK
                     192.168.10.0/24
                            |
                            |
                         LAN-2
                            |
                  +-------------------+
                  |     TACITINE      |
                  |    INDUSTRIAL     |
                  |     FIREWALL      |
                  +-------------------+
                            |
                          WAN-1
                            |
                            |
                       DCS NETWORK
                     192.168.20.0/24
```

The Cisco Catalyst 2960X provided Layer-2 switching and VLAN segmentation, while the Tacitine Industrial Firewall acted as the security boundary between the IT and DCS environments.

---

## 📷 Project Setup

![Industrial Network Setup](screenshots/01-project-setup.jpg)

The project setup and network architecture were documented during the implementation.

---

# 🔐 Security Architecture

The implementation used multiple layers of security.

```text
                    Industrial Network
                           |
                           ↓
                  +----------------+
                  | VLAN Segments   |
                  +----------------+
                           |
                           ↓
                  +----------------+
                  | Port Security  |
                  | Sticky MAC     |
                  | BPDU Guard     |
                  +----------------+
                           |
                           ↓
                  +----------------+
                  | Management VLAN|
                  |      + SSH      |
                  +----------------+
                           |
                           ↓
                  +----------------+
                  | Industrial      |
                  | Firewall        |
                  +----------------+
                           |
                           ↓
                  +----------------+
                  | Zone Policies   |
                  | Traffic Rules   |
                  +----------------+
                           |
                           ↓
                      DCS Network
```

---

# 🖥️ Cisco Catalyst 2960X

The Cisco Catalyst 2960X was used as the primary Layer-2 networking device.

The switch was configured with:

- VLAN segmentation
- Access ports
- Port Security
- Sticky MAC
- BPDU Guard
- Management VLAN
- SSH

### Cisco Device Manager

![Cisco Device Manager](screenshots/05-cisco-switch.jpg)

The switch was managed and monitored using Cisco Device Manager.

---

# 🔒 Layer-2 Security

## Port Security

Port Security was implemented to restrict unauthorized devices from connecting to access ports.

The configuration used:

- Maximum MAC address limit
- Sticky MAC learning
- Shutdown violation mode

![Port Security](screenshots/02-port-security.jpg)

---

## BPDU Guard

BPDU Guard was configured on edge ports to protect the Spanning Tree topology from unexpected BPDU packets.

![BPDU Guard](screenshots/03-bpdu-guard.jpg)

---

## Management VLAN

A dedicated Management VLAN was configured to separate management traffic from operational traffic.

![Management VLAN](screenshots/04-management-vlan.jpg)

---

# 🧱 Industrial Firewall

The Tacitine Industrial Firewall was deployed between the IT and DCS networks.

![Industrial Firewall](screenshots/06-firewall-deployment.jpg)

The firewall provided:

- Network segmentation
- Traffic filtering
- Zone-based security
- Policy-based access control
- Host-level access restrictions

---

# 🛡️ Firewall Zones

The firewall used two primary security zones:

| Zone | Network | Purpose |
|---|---|---|
| LAN | 192.168.10.0/24 | IT Network |
| WAN | 192.168.20.0/24 | DCS Network |

The firewall controlled communication between these zones.

---

# ⚙️ Firewall Policy

A WAN-to-LAN zone policy was configured to allow the required inter-zone communication.

```text
Rule Name:
WAN_to_LAN

Source Zone:
WAN

Destination Zone:
LAN

Action:
ACCEPT
```

![Firewall Policy](screenshots/07-firewall-policy.jpg)

---

# 🎯 Host-Level Access Control

Firewall filter rules were used to distinguish between authorized and unauthorized IT clients.

### Authorized Client

```text
IT-PC2
    ↓
DCS Host
    ↓
ACCEPT
```

### Unauthorized Client

```text
IT-PC1
    ↓
DCS Host
    ↓
DROP
```

This demonstrated host-level access control between the IT and DCS environments.

![Firewall Rules](screenshots/09-firewall-rules.jpg)

---

# 🔍 Root Cause Analysis

A major part of the project involved troubleshooting real connectivity problems.

The troubleshooting cases included:

| Issue | Root Cause |
|---|---|
| Interface Assignment | Incorrect LAN/WAN interface mapping |
| Gateway Configuration | Incorrect/missing default gateway |
| Zone Policy Blocking | Default zone policy prevented traffic |
| Wireless Routing Conflict | Traffic followed an unintended Wi-Fi route |

---

## RCA Approach

The troubleshooting methodology followed:

```text
Observe
   ↓
Investigate
   ↓
Gather Evidence
   ↓
Identify Root Cause
   ↓
Apply Resolution
   ↓
Retest
   ↓
Verify
```

---

# 🧠 Highlighted RCA: Wireless Routing Conflict

One of the documented troubleshooting cases involved a connectivity failure even though the firewall rules were correctly configured.

Traceroute was used to investigate the actual packet path.

The investigation showed that the workstation had an active Wi-Fi adapter configured on another network.

Traffic was therefore being routed through the wireless gateway instead of the intended firewall path.

### Troubleshooting Flow

```text
Firewall Rules Correct
        ↓
Communication Still Failed
        ↓
Investigate Traffic Path
        ↓
Run Traceroute
        ↓
Wireless Gateway Detected
        ↓
Active Wi-Fi Adapter Identified
        ↓
Disable Wi-Fi
        ↓
Force Firewall Route
        ↓
Connectivity Revalidated
```

This demonstrated that the root cause was not always located in the firewall configuration itself and that the complete traffic path needed to be investigated.

---

# 🧪 Testing & Validation

The implementation was validated through controlled connectivity and routing tests.

### Connectivity

```bash
ping <destination>
```

### Routing Path

```bash
tracert <destination>
```

### Host Configuration

```bash
ipconfig
ipconfig /all
```

### ARP

```bash
arp -a
```

### Routing Table

```bash
route print
```

---

## Firewall Validation

The firewall policies were validated using controlled ping tests.

```text
IT-PC1 → DCS Host
       BLOCKED
```

```text
IT-PC2 → DCS Host
       ALLOWED
```

![Firewall Testing](screenshots/08-firewall-testing.jpg)

This confirmed that the firewall could differentiate between authorized and unauthorized IT clients.

---

# 💻 Secure Device Administration

SSH was configured on the Cisco Catalyst 2960X for secure remote administration.

The configuration included:

- RSA key generation
- SSH Version 2
- Local authentication
- SSH-only VTY access

![SSH Configuration](screenshots/10-ssh-configuration.jpg)

> Credentials and secrets have intentionally been excluded from this repository.

---

# 🛠️ Technologies & Tools

### Networking

- Cisco Catalyst 2960X
- Layer-2 Switching
- VLAN
- 802.1Q
- Access Ports

### Network Security

- Port Security
- Sticky MAC
- BPDU Guard
- Management VLAN
- SSH
- Industrial Firewall
- Zone-Based Security
- Traffic Filtering
- Host-Level Access Control

### Troubleshooting

- Ping
- Traceroute
- IP Configuration
- ARP
- Routing Table
- Cisco IOS Verification Commands

### Management

- Cisco Device Manager
- Cisco IOS CLI

---

# 📂 Repository Structure

```text
industrial-it-dcs-network-security/
│
├── README.md
│
├── screenshots/
│   ├── 01-project-setup.jpg
│   ├── 02-port-security.jpg
│   ├── 03-bpdu-guard.jpg
│   ├── 04-management-vlan.jpg
│   ├── 05-cisco-switch.jpg
│   ├── 06-firewall-deployment.jpg
│   ├── 07-firewall-policy.jpg
│   ├── 08-firewall-testing.jpg
│   ├── 09-firewall-rules.jpg
│   └── 10-ssh-configuration.jpg
│
├── docs/
│   ├── project-details.md
│   ├── cybersecurity-features.md
│   └── technologies.md
│
├── configurations/
│   ├── basic-switch.md
│   ├── vlan-configuration.md
│   ├── access-port-configuration.md
│   ├── management-vlan.md
│   ├── port-security.md
│   ├── bpdu-guard.md
│   ├── ssh-configuration.md
│   └── verification-commands.md
│
├── firewall/
│   ├── firewall-architecture.md
│   ├── zone-policy.md
│   └── firewall-rules.md
│
├── rca/
│   ├── interface-assignment.md
│   ├── gateway-configuration.md
│   ├── zone-policy-blocking.md
│   └── wireless-routing-conflict.md
│
└── testing/
    └── validation.md
```

---

# 📚 Documentation

Detailed documentation is available in:

- [Project Details](docs/project-details.md)
- [Cybersecurity Features](docs/cybersecurity-features.md)
- [Technologies & Tools](docs/technologies.md)

### Configurations

- [Basic Switch Configuration](configurations/basic-switch.md)
- [VLAN Configuration](configurations/vlan-configuration.md)
- [Access Port Configuration](configurations/access-port-configuration.md)
- [Management VLAN](configurations/management-vlan.md)
- [Port Security](configurations/port-security.md)
- [BPDU Guard](configurations/bpdu-guard.md)
- [SSH Configuration](configurations/ssh-configuration.md)
- [Verification Commands](configurations/verification-commands.md)

### Firewall

- [Firewall Architecture](firewall/firewall-architecture.md)
- [Zone Policy](firewall/zone-policy.md)
- [Firewall Rules](firewall/firewall-rules.md)

### Root Cause Analysis

- [Interface Assignment](rca/interface-assignment.md)
- [Gateway Configuration](rca/gateway-configuration.md)
- [Zone Policy Blocking](rca/zone-policy-blocking.md)
- [Wireless Routing Conflict](rca/wireless-routing-conflict.md)

### Testing

- [Validation](testing/validation.md)

---

# 🎯 Key Takeaways

This project provided practical experience in:

- Industrial network architecture
- Network segmentation
- Layer-2 security
- Firewall configuration
- Access control
- Network troubleshooting
- Root-cause analysis
- Connectivity validation
- Secure network administration

The project emphasized understanding the complete system and traffic path rather than troubleshooting individual configurations in isolation.

---

## Disclaimer

This repository is a portfolio representation of the industrial networking project.

Sensitive credentials and secrets are intentionally excluded.