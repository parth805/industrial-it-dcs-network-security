# Management VLAN Configuration

## 1. Overview

A dedicated Management VLAN was configured to isolate management traffic from operational traffic.

The Management VLAN was configured using VLAN ID 100.

---

## 2. Management VLAN

```text
VLAN ID:
100

VLAN Name:
MANAGEMENT
```

---

## 3. Switch Virtual Interface

The Management VLAN interface was configured as:

```cisco
interface vlan100
ip address 192.168.100.2 255.255.255.0
no shutdown
ip default-gateway 192.168.100.1
```

---

## 4. Purpose

The dedicated Management VLAN provided a separate logical network for switch administration.

This helped separate management traffic from the operational network segments.

---

## 5. Verification

The interface configuration can be verified using:

```cisco
show ip interface brief
```

The expected interface status was:

```text
Vlan100
192.168.100.2
up/up
```