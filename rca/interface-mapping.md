# RCA: Interface Assignment Issue

## Problem

During the initial firewall deployment, the LAN and WAN interfaces were incorrectly mapped.

This incorrect interface assignment prevented communication between the network segments.

---

## Observed Symptom

Communication between the network segments was not working as expected.

The initial investigation focused on the physical connections and firewall interface configuration.

---

## Investigation

The following checks were performed:

1. Verified the physical connections.
2. Checked the LAN and WAN interface assignments.
3. Checked the interface status through the firewall monitoring dashboard.

---

## Root Cause

The LAN and WAN interfaces were incorrectly mapped during the initial configuration.

Because the interfaces were assigned incorrectly, the firewall could not provide the intended connectivity between the network segments.

---

## Resolution

The interface assignments were corrected.

The following interfaces were reconfigured:

```text
WAN Interface : WAN-1
LAN Interface : LAN-2
```

The interface status was then confirmed through the firewall monitoring dashboard.

---

## Validation

After correcting the interface assignments, connectivity between the network segments was revalidated.

---

## Troubleshooting Flow

```text
Communication Failure
        ↓
Check Physical Connections
        ↓
Check Firewall Interfaces
        ↓
Incorrect LAN/WAN Mapping Found
        ↓
Reconfigure WAN-1 and LAN-2
        ↓
Verify Interface Status
        ↓
Revalidate Connectivity
```

---

## Key Learning

The issue demonstrated the importance of verifying both physical connectivity and logical interface assignments during network troubleshooting.

A configuration problem at the interface level can prevent communication even when other firewall settings are correctly configured.