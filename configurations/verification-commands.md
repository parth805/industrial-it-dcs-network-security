# Verification Commands

## 1. Overview

Various Cisco IOS commands were used to verify switch configuration, VLANs, interfaces, MAC addresses, Port Security, Spanning Tree and SSH.

---

## 2. IP Interface Verification

```cisco
show ip interface brief
```

Used to check the status and IP configuration of switch interfaces.

---

## 3. VLAN Verification

```cisco
show vlan brief
```

Used to verify configured VLANs and their associated ports.

---

## 4. Running Configuration

```cisco
show running-config
```

Used to inspect the active switch configuration.

---

## 5. Interface Status

```cisco
show interfaces status
```

Used to check the operational status of switch interfaces.

---

## 6. MAC Address Table

```cisco
show mac address-table
```

Used to inspect MAC addresses learned by the switch.

---

## 7. Port Security Verification

```cisco
show port-security
```

Used to verify the overall Port Security configuration.

```cisco
show port-security interface gigabitEthernet1/0/1
```

Used to inspect Port Security on a specific interface.

```cisco
show port-security address
```

Used to view secure MAC addresses.

---

## 8. Spanning Tree Verification

```cisco
show spanning-tree summary
```

Used to verify Spanning Tree status and BPDU Guard-related configuration.

---

## 9. SSH Verification

```cisco
show ip ssh
```

Used to verify SSH configuration and SSH version.

---

## 10. Verification Philosophy

Configuration commands were followed by verification commands to confirm that the intended configuration was actually active.

The verification process helped identify configuration issues during implementation and troubleshooting.