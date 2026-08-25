# Testing & Validation

## 1. Overview

The implemented industrial network security architecture was validated through controlled connectivity, routing, and network configuration tests.

Testing was performed to verify:

- Network connectivity
- Routing behavior
- Firewall policy enforcement
- Host-level access control
- Network configuration
- Communication between IT and DCS network segments

---

## 2. Connectivity Verification

Ping was used to verify connectivity to the configured network gateways and DCS host.

### Commands

```cmd
ping 192.168.10.1
ping 192.168.20.1
ping 192.168.20.2
```

### Purpose

The ping tests were used to verify whether the relevant network devices and hosts were reachable.

---

## 3. Routing Verification

Traceroute was used to investigate the path taken by network packets.

### Commands

```cmd
tracert 192.168.10.1
tracert 192.168.10.3
```

### Purpose

Traceroute was particularly useful during troubleshooting because it helped identify the actual path followed by packets.

During the wireless routing conflict investigation, traceroute showed that packets were reaching a wireless gateway rather than the intended firewall.

This helped identify the active Wi-Fi interface as the root cause of the routing problem.

---

## 4. Host Network Configuration Verification

The following commands were used to inspect the network configuration of hosts.

### IP Configuration

```cmd
ipconfig
```

### Detailed IP Configuration

```cmd
ipconfig /all
```

These commands were used to inspect the configured network interfaces and IP configuration.

---

## 5. ARP Verification

The ARP table was inspected using:

```cmd
arp -a
```

This was used as part of network troubleshooting and verification.

---

## 6. Routing Table Verification

The host routing table was checked using:

```cmd
route print
```

This helped investigate the routing path used by the host.

---

## 7. Firewall Rule Verification

Firewall policies were verified using controlled ping tests.

The objective was to confirm that authorized communication was permitted while unauthorized communication was blocked.

### IT-PC1

```text
Source:
192.168.10.2

Destination:
192.168.20.2

Expected Result:
BLOCKED
```

### IT-PC2

```text
Source:
192.168.10.3

Destination:
192.168.20.2

Expected Result:
ALLOWED
```

---

## 8. Validation Result

The testing confirmed successful host-level access control.

```text
IT-PC1 → DCS
   BLOCKED

IT-PC2 → DCS
   ALLOWED
```

This demonstrated that the configured firewall policies were able to differentiate between authorized and unauthorized IT clients.

---

## 9. Troubleshooting Validation

Testing was also used as part of the troubleshooting process.

The general troubleshooting approach was:

```text
Observe Failure
      ↓
Check Configuration
      ↓
Test Connectivity
      ↓
Trace Traffic Path
      ↓
Identify Root Cause
      ↓
Apply Resolution
      ↓
Retest
      ↓
Verify Expected Behavior
```

---

## 10. Commands Used During the Project

### Connectivity

```cmd
ping <destination>
```

### Routing Path

```cmd
tracert <destination>
```

### IP Configuration

```cmd
ipconfig
ipconfig /all
```

### ARP Table

```cmd
arp -a
```

### Routing Table

```cmd
route print
```

---

## 11. Final Validation

The final validation confirmed that:

- Network connectivity could be tested using ping.
- Packet paths could be investigated using traceroute.
- Host network configuration could be inspected using `ipconfig`.
- ARP information could be examined using `arp -a`.
- Routing decisions could be investigated using `route print`.
- Firewall policies could be validated through controlled connectivity tests.
- Authorized IT access to the DCS network was permitted.
- Unauthorized IT access to the DCS network was blocked.

The testing process therefore provided evidence that the implemented network security and access-control configuration behaved according to the intended policy.