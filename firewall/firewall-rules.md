# Firewall Filter Rules

## 1. Overview

Firewall filter rules were configured to control communication between IT clients and the DCS network.

The rules demonstrated host-level access control by allowing authorized communication and blocking unauthorized communication.

---

## 2. Allow Authorized IT Client

An authorized IT client was permitted to communicate with the DCS host.

### Rule Configuration

```text
Rule Name      : Allow_ITPC2_to_DCS
Source IP      : 192.168.10.3
Destination IP : 192.168.20.2
Action          : ACCEPT
```

### Purpose

This rule allowed the authorized IT client to communicate with the specified DCS host.

---

## 3. Block Unauthorized IT Client

An unauthorized IT client was prevented from communicating with the DCS host.

### Rule Configuration

```text
Rule Name      : Block_ITPC1_to_DCS
Source IP      : 192.168.10.2
Destination IP : 192.168.20.2
Action          : DROP
```

### Purpose

This rule prevented the unauthorized IT client from accessing the specified DCS host.

---

## 4. Allow DCS Access to IT

A rule was configured to allow communication from the DCS host toward the LAN zone.

### Rule Configuration

```text
Rule Name       : Allow_DCS_to_IT
Source IP       : 192.168.20.2
Destination Zone: LAN
Action           : ACCEPT
```

---

## 5. Firewall Policy Logic

The configured rules implemented host-level access control.

```text
                    DCS HOST
                  192.168.20.2
                       ^
                       |
             +---------+---------+
             |                   |
             |                   |
          IT-PC1              IT-PC2
       192.168.10.2        192.168.10.3
             |                   |
           DROP                ACCEPT
             |                   |
             v                   v
          BLOCKED              ALLOWED
```

---

## 6. Rule Summary

| Rule | Source | Destination | Action |
|---|---|---|---|
| Allow_ITPC2_to_DCS | 192.168.10.3 | 192.168.20.2 | ACCEPT |
| Block_ITPC1_to_DCS | 192.168.10.2 | 192.168.20.2 | DROP |
| Allow_DCS_to_IT | 192.168.20.2 | LAN Zone | ACCEPT |

---

## 7. Security Objective

The firewall rules were designed to demonstrate that access between the IT and DCS environments could be controlled at the host level.

Instead of allowing unrestricted communication between the networks:

- Authorized traffic was permitted.
- Unauthorized traffic was blocked.
- DCS-to-IT communication was explicitly controlled.

---

## 8. Validation

The firewall rules were validated through controlled connectivity testing.

The expected behavior was:

```text
IT-PC1 → DCS Host
        BLOCKED

IT-PC2 → DCS Host
        ALLOWED
```

This demonstrated successful implementation of host-level access control.

---

## 9. Result

The firewall configuration successfully demonstrated selective communication between IT and DCS network hosts.

The implementation showed how firewall policies can be used to enforce different access decisions for different hosts within the same network environment.