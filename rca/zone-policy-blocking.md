# RCA: WAN-to-LAN Zone Policy Blocking

## Problem

Communication remained blocked even after the required firewall rule had been created.

This indicated that the problem was not limited to the individual firewall rule.

---

## Observed Symptom

The configured firewall rule was present, but the expected communication between the network zones was still not occurring.

---

## Investigation

The firewall configuration was investigated beyond the individual filter rule.

The zone-policy configuration was examined to determine whether another policy was preventing the traffic flow.

---

## Root Cause

The default zone policies were preventing the required traffic flow.

Therefore, the firewall rule alone was not sufficient to permit the required communication.

---

## Resolution

A WAN-to-LAN zone policy was created.

```text
Rule Name        : WAN_to_LAN
Source Zone      : WAN
Destination Zone : LAN
Action           : ACCEPT
```

---

## Result

The WAN-to-LAN policy enabled the required inter-zone routing.

Connectivity was then revalidated.

---

## Troubleshooting Flow

```text
Communication Failure
        ↓
Firewall Rule Checked
        ↓
Required Rule Already Present
        ↓
Investigate Zone Policies
        ↓
Default Zone Policy Blocking Traffic
        ↓
Create WAN-to-LAN Policy
        ↓
Action = ACCEPT
        ↓
Inter-Zone Routing Enabled
        ↓
Connectivity Revalidated
```

---

## Root Cause Analysis

The important finding was that firewall troubleshooting required looking at the complete policy path rather than checking only one rule.

The traffic flow depended on the interaction between:

- Source zone
- Destination zone
- Firewall rules
- Zone policies
- Routing

---

## Key Learning

A firewall rule being present does not necessarily mean that traffic will be allowed.

The complete policy chain must be investigated when diagnosing blocked communication.