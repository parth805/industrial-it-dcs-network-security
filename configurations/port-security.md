# Port Security Configuration

## 1. Overview

Port Security was implemented on the Cisco Catalyst 2960X access ports to restrict unauthorized devices from connecting to the network.

The configuration used:

- Maximum MAC address limit
- Sticky MAC Address Learning
- Shutdown violation mode

---

## 2. Configuration

```cisco
interface gigabitEthernet1/0/1

switchport mode access

switchport port-security

switchport port-security maximum 1

switchport port-security mac-address sticky

switchport port-security violation shutdown
```

The same security configuration can be applied to the required access ports.

---

## 3. Configuration Parameters

### Maximum MAC Address

```cisco
switchport port-security maximum 1
```

Only one secure MAC address was permitted on the configured access port.

### Sticky MAC Address Learning

```cisco
switchport port-security mac-address sticky
```

Sticky MAC learning allowed the switch to dynamically learn the MAC address connected to the port and associate it with the port-security configuration.

### Violation Mode

```cisco
switchport port-security violation shutdown
```

The port was configured to shut down when a port-security violation occurred.

---

## 4. Verification

Port Security status can be checked using:

```cisco
show port-security
```

For an individual interface:

```cisco
show port-security interface gigabitEthernet1/0/1
```

Secure MAC addresses can be checked using:

```cisco
show port-security address
```

---

## 5. Security Objective

Port Security was used to:

- Restrict unauthorized devices
- Control which devices could use an access port
- Reduce the risk of unauthorized network access
- Provide Layer-2 access control