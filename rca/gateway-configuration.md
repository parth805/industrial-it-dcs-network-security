# RCA: Gateway Configuration Error

## Problem

Communication failures occurred because some hosts were configured without the correct default gateway.

---

## Observed Symptom

Hosts were unable to communicate correctly across the network segments.

The investigation identified incorrect or missing default gateway configuration on the hosts.

---

## Investigation

The network configuration of the affected hosts was checked.

The default gateway configuration was identified as the cause of the routing problem.

---

## Root Cause

The hosts did not have the proper default gateway configured.

The correct gateways were:

```text
DCS Gateway:
192.168.20.1

IT Gateway:
192.168.10.1
```

---

## Resolution

The appropriate default gateways were configured for the respective networks.

```text
IT Network
192.168.10.0/24
        ↓
Gateway
192.168.10.1
```

```text
DCS Network
192.168.20.0/24
        ↓
Gateway
192.168.20.1
```

---

## Result

After correcting the gateway configuration, routing functionality was restored.

---

## Troubleshooting Flow

```text
Communication Failure
        ↓
Check Host Network Configuration
        ↓
Check Default Gateway
        ↓
Incorrect/Missing Gateway Found
        ↓
Configure Correct Gateway
        ↓
Test Routing
        ↓
Routing Functionality Restored
```

---

## Key Learning

The issue demonstrated the importance of verifying host-level network configuration when troubleshooting connectivity.

Even when the firewall and network interfaces are correctly configured, an incorrect default gateway can prevent traffic from reaching the intended network path.