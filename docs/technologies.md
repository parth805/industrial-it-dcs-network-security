# Technologies & Tools

## 1. Networking Hardware

### Cisco Catalyst 2960X

Used as the primary Layer-2 networking device.

### Tacitine Industrial Firewall

Used as the security boundary between the IT Network and DCS Network.

---

## 2. Switching Technologies

### VLAN

Used for logical network segmentation.

Configured VLANs:

```text
VLAN 10 → IT_NETWORK
VLAN 20 → DCS_NETWORK
VLAN 100 → MANAGEMENT
```

### Layer-2 Switching

The Cisco Catalyst 2960X provided Layer-2 connectivity between network devices.

### 802.1Q

Used as the VLAN trunking technology referenced in the project architecture.

### Access Ports

Used to connect IT, DCS and firewall-related devices to their respective VLANs.

---

## 3. Switch Security

### Port Security

Used to restrict unauthorized devices on access ports.

### Sticky MAC

Used to dynamically learn secure MAC addresses.

### BPDU Guard

Used to protect edge ports from unexpected BPDU packets.

### Management VLAN

Used to isolate switch-management traffic.

### SSH

Used for secure remote administration.

---

## 4. Firewall Technologies

### Industrial Firewall

Used to establish the security boundary between the IT and DCS environments.

### Security Zones

The firewall used:

```text
LAN Zone → IT Network
WAN Zone → DCS Network
```

### Zone-Based Policy

Used to control communication between firewall zones.

### Firewall Filter Rules

Used to selectively allow or block communication between hosts.

### Host-Level Access Control

Used to distinguish authorized and unauthorized clients.

---

## 5. Administration & Monitoring

### Cisco Device Manager

Used to monitor and manage the Cisco Catalyst 2960X.

### Cisco IOS CLI

Used for switch configuration and verification.

---

## 6. Network Troubleshooting Tools

### Ping

Used to verify network connectivity.

### Traceroute / Tracert

Used to determine the path followed by network packets.

### IPConfig

Used to inspect host IP configuration.

### ARP

Used to inspect IP-to-MAC address mappings.

### Route Print

Used to inspect the host routing table.

---

## 7. Verification Commands

Cisco verification commands used during the project included:

```cisco
show ip interface brief
show vlan brief
show running-config
show interfaces status
show mac address-table
show port-security
show port-security interface
show port-security address
show spanning-tree summary
show ip ssh
```

---

## 8. Core Technical Areas

The project combined knowledge of:

- Industrial networking
- Layer-2 switching
- VLAN segmentation
- Network security
- Firewall configuration
- Access control
- Routing
- Troubleshooting
- Root-cause analysis
- Connectivity validation