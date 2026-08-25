# Basic Cisco Switch Configuration

## 1. Overview

The Cisco Catalyst 2960X switch was configured as the primary Layer-2 networking device.

The initial configuration established the switch identity and disabled DNS lookup.

---

## 2. Configuration

```cisco
enable
configure terminal

hostname SWITCH0

no ip domain-lookup

end

write memory
```

---

## 3. Configuration Details

### Hostname

```cisco
hostname SWITCH0
```

The hostname was configured to identify the switch within the network.

### Disable DNS Lookup

```cisco
no ip domain-lookup
```

DNS lookup was disabled to prevent the switch from attempting to resolve incorrectly entered CLI commands as domain names.

---

## 4. Save Configuration

```cisco
write memory
```

The configuration was saved to preserve the changes.

---

## 5. Verification

The configured switch parameters can be verified using:

```cisco
show running-config
```

The configuration establishes the initial baseline for the subsequent VLAN and security configurations.