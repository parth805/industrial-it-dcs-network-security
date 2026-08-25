# VLAN Configuration

## 1. Overview

VLANs were configured to provide logical network segmentation.

Three VLANs were created for the IT Network, DCS Network, and Management Network.

---

## 2. VLANs

| VLAN ID | VLAN Name | Purpose |
|---:|---|---|
| 10 | IT_NETWORK | IT Network |
| 20 | DCS_NETWORK | DCS Network |
| 100 | MANAGEMENT | Management Network |

---

## 3. Configuration

```cisco
configure terminal

vlan 10
name IT_NETWORK

vlan 20
name DCS_NETWORK

vlan 100
name MANAGEMENT

end

write memory
```

---

## 4. VLAN Purpose

### VLAN 10 — IT_NETWORK

Used for the IT network segment.

### VLAN 20 — DCS_NETWORK

Used for the DCS network segment.

### VLAN 100 — MANAGEMENT

Used to separate management traffic from operational network traffic.

---

## 5. Verification

The configured VLANs can be verified using:

```cisco
show vlan brief
```

The VLAN configuration provided the logical segmentation required for the industrial network architecture.