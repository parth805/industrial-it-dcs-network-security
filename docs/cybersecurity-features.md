# Cybersecurity Features

## Overview

The industrial network architecture incorporated multiple cybersecurity mechanisms at both the switching and firewall layers.

---

## 1. Network Segmentation

Network segmentation was implemented using VLANs.

The configured VLANs separated:

- IT Network
- DCS Network
- Management Network

This provided logical separation between different network functions.

---

## 2. Port Security

Port Security was implemented on switch access ports.

The configuration restricted the number of permitted MAC addresses on an access port.

The configured violation action was shutdown.

### Security Objective

- Restrict unauthorized devices
- Control access at the switch port
- Reduce unauthorized network access

---

## 3. Sticky MAC Address Learning

Sticky MAC Address Learning was enabled as part of Port Security.

The switch dynamically learned the MAC address associated with the secured port.

### Security Objective

- Associate known devices with specific access ports
- Reduce unauthorized device connections
- Provide MAC-based access control

---

## 4. BPDU Guard

BPDU Guard was enabled on edge/access ports.

If a BPDU was received on a protected port, the port transitioned into an err-disabled state.

### Security Objective

- Prevent unauthorized switch connections
- Protect the Spanning Tree topology
- Reduce the possibility of unwanted Layer-2 topology changes

---

## 5. Management VLAN

A dedicated Management VLAN was configured.

```text
VLAN ID:
100

Name:
MANAGEMENT
```

The purpose was to isolate management traffic from operational traffic.

---

## 6. SSH

SSH was configured for secure remote administration of the Cisco switch.

The configuration included:

- RSA key generation
- SSH Version 2
- Local authentication
- SSH-only VTY access

This provided encrypted remote administrative access.

---

## 7. Industrial Firewall

The Tacitine Industrial Firewall was positioned between the IT and DCS network zones.

It provided the primary security boundary between the two environments.

---

## 8. Zone-Based Security

Zone-based policies were used to control communication between network zones.

The WAN-to-LAN policy was configured to allow the required inter-zone communication.

---

## 9. Host-Level Access Control

Firewall rules were used to differentiate between authorized and unauthorized IT clients.

The implementation demonstrated:

```text
Authorized IT Client
        ↓
      ACCEPT
        ↓
     DCS Host
```

and:

```text
Unauthorized IT Client
        ↓
       DROP
        ↓
     DCS Host
```

---

## 10. Traffic Filtering

Firewall rules were used to selectively allow or block traffic.

This prevented unrestricted communication between the IT and DCS environments.

---

## 11. Layered Security

The project combined multiple security mechanisms:

```text
Network Segmentation
        +
Port Security
        +
Sticky MAC
        +
BPDU Guard
        +
Management VLAN
        +
SSH
        +
Industrial Firewall
        +
Zone Policies
        +
Host-Level Rules
```

Together, these mechanisms formed a layered industrial network security architecture.