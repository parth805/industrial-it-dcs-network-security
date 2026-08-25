# RCA: Wireless Routing Conflict

## Problem

During testing, communication failures were observed even though the firewall rules were correctly configured.

---

## Observed Symptom

The expected communication path was not being followed.

Traceroute showed that packets were reaching a wireless gateway instead of the firewall.

---

## Investigation

The traffic path was investigated using traceroute.

The investigation identified that the DCS workstation had an active Wi-Fi adapter configured with a different network.

Because the Wi-Fi interface was active, traffic was being routed through the wireless interface instead of the intended firewall interface.

---

## Root Cause

The DCS workstation had an active Wi-Fi adapter connected to a different network.

The system therefore selected the wireless route instead of routing traffic through the firewall interface.

```text
Expected Path:

DCS Workstation
       ↓
Firewall
       ↓
Network
```

But the observed path was:

```text
DCS Workstation
       ↓
Wi-Fi Interface
       ↓
Wireless Gateway
```

---

## Evidence

Traceroute showed that packets were reaching a wireless gateway rather than the firewall.

This indicated that the problem was related to the traffic path rather than the configured firewall rules.

---

## Resolution

The following actions were performed:

1. Disabled the Wi-Fi interface.
2. Forced routing through the firewall gateway.
3. Revalidated connectivity.

---

## Troubleshooting Flow

```text
Communication Failure
        ↓
Firewall Rules Checked
        ↓
Firewall Rules Correct
        ↓
Investigate Traffic Path
        ↓
Run Traceroute
        ↓
Wireless Gateway Detected
        ↓
Active Wi-Fi Adapter Identified
        ↓
Disable Wi-Fi Interface
        ↓
Force Routing Through Firewall
        ↓
Revalidate Connectivity
```

---

## Result

After disabling the Wi-Fi interface and forcing traffic through the firewall gateway, connectivity was revalidated.

---

## Root Cause Summary

```text
Firewall Configuration
        ↓
        Correct
        ↓
Connectivity Still Failed
        ↓
Traffic Path Investigated
        ↓
Active Wi-Fi Adapter
        ↓
Traffic Routed Through
Wireless Gateway
        ↓
Wi-Fi Disabled
        ↓
Firewall Route Used
        ↓
Connectivity Restored
```

---

## Key Learning

This troubleshooting case demonstrated that a connectivity failure does not necessarily originate from the firewall configuration.

The complete traffic path must be investigated.

In this case, the firewall rules were correct, but an active secondary network interface caused traffic to follow an unintended route.

Tools such as traceroute helped identify the actual path taken by packets and narrow down the root cause.