# Access Port Configuration

## 1. Overview

Access ports were configured to connect the IT clients, DCS connection, and firewall connection to their respective VLANs.

---

## 2. IT-PC1

The first IT client was connected to VLAN 10.

```cisco
interface gigabitEthernet1/0/1
switchport mode access
switchport access vlan 10
no shutdown
```

---

## 3. IT-PC2

The second IT client was connected to VLAN 10.

```cisco
interface gigabitEthernet1/0/2
switchport mode access
switchport access vlan 10
no shutdown
```

---

## 4. DCS Connection

The DCS connection was assigned to VLAN 20.

```cisco
interface gigabitEthernet1/0/3
switchport mode access
switchport access vlan 20
no shutdown
```

---

## 5. Firewall Connection

The firewall connection was assigned to VLAN 10.

```cisco
interface gigabitEthernet1/0/4
switchport mode access
switchport access vlan 10
no shutdown
```

---

## 6. Port Assignment Summary

| Interface | Connection | VLAN |
|---|---|---:|
| GigabitEthernet1/0/1 | IT-PC1 | 10 |
| GigabitEthernet1/0/2 | IT-PC2 | 10 |
| GigabitEthernet1/0/3 | DCS | 20 |
| GigabitEthernet1/0/4 | Firewall | 10 |

---

## 7. Purpose

The access-port configuration provided logical separation of the connected devices according to their network role.

Each access port was assigned to the required VLAN and enabled using `no shutdown`.