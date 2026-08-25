# Zone Policy Configuration

## 1. Overview

Communication between the WAN and LAN zones was controlled using a zone-based firewall policy.

During troubleshooting, communication remained blocked even after the required firewall rule had been created.

Investigation revealed that the default zone policies were preventing the required traffic flow.

---

## 2. WAN-to-LAN Policy

A zone policy was created to permit the required communication from the WAN zone to the LAN zone.

### Policy Configuration

```text
Rule Name        : WAN_to_LAN
Source Zone      : WAN
Destination Zone : LAN
Action            : ACCEPT
```

---

## 3. Purpose

The WAN-to-LAN policy enabled the required inter-zone communication.

The policy allowed traffic originating from the WAN zone to reach the LAN zone according to the configured firewall rules.

---

## 4. Troubleshooting Process

The issue was investigated through the following sequence:

```text
Communication Failure
        |
        v
Firewall Rule Checked
        |
        v
Firewall Rule Was Present
        |
        v
Zone Policy Investigated
        |
        v
Default Zone Policy Found
        |
        v
WAN-to-LAN Policy Created
        |
        v
Action = ACCEPT
        |
        v
Inter-Zone Routing Enabled
        |
        v
Connectivity Revalidated
```

---

## 5. Root Cause

The communication failure was caused by the default zone policy preventing the required traffic flow.

Therefore, checking only the individual firewall rule was not sufficient.

The overall zone-policy configuration had to be investigated.

---

## 6. Resolution

The WAN-to-LAN zone policy was created with the following configuration:

```text
Source Zone      : WAN
Destination Zone : LAN
Action            : ACCEPT
```

This enabled the required inter-zone routing.

---

## 7. Key Learning

The troubleshooting process demonstrated that firewall behavior depends on the interaction between:

- Source zones
- Destination zones
- Firewall rules
- Default policies
- Routing
- Network interfaces

A rule may appear to be correctly configured while traffic is still blocked by another part of the firewall policy structure.