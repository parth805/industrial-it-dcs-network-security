# BPDU Guard Configuration

## 1. Overview

BPDU Guard was configured on edge/access ports to protect the switching environment from unexpected Bridge Protocol Data Units (BPDUs).

The feature was used as a Layer-2 security mechanism.

---

## 2. Configuration

```cisco
interface range gigabitEthernet1/0/1 - 3

spanning-tree portfast

spanning-tree bpduguard enable
```

---

## 3. Working Principle

BPDU Guard was enabled on ports intended to operate as edge/access ports.

If a BPDU packet was received on a protected port, the port transitioned into an err-disabled state.

This helped prevent an unauthorized switch from being connected to the protected access port and affecting the Spanning Tree topology.

---

## 4. Verification

The Spanning Tree configuration can be checked using:

```cisco
show spanning-tree summary
```

---

## 5. Security Objective

BPDU Guard provided protection against:

- Unauthorized switch connections
- Unexpected Layer-2 topology changes
- Potential Spanning Tree manipulation

It therefore added another Layer-2 protection mechanism to the industrial switching environment.