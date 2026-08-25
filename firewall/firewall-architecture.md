# Industrial Firewall Architecture

## 1. Overview

The Tacitine Industrial Firewall was deployed between the IT Network and the DCS Network.

The firewall acted as the security boundary between the two network zones and provided controlled communication between them.

The firewall architecture was designed to provide:

- Network segmentation
- Controlled communication
- Traffic filtering
- Policy-based access control
- Host-level access restrictions

---

## 2. Network Zones

The firewall architecture consisted of two primary security zones.

### IT Network

```text
Network: 192.168.10.0/24
Zone: LAN
```

The LAN zone represented the IT Network.

### DCS Network

```text
Network: 192.168.20.0/24
Zone: WAN
```

The WAN zone represented the DCS Network.

---

## 3. Firewall Interfaces

### WAN Interface

```text
Interface    : WAN-1
IP Address   : 192.168.20.1
Subnet Mask  : 255.255.255.0
Zone         : WAN
```

### LAN Interface

```text
Interface    : LAN-2
IP Address   : 192.168.10.1
Subnet Mask  : 255.255.255.0
Zone         : LAN
```

### Management Interface

```text
Interface    : LAN-1
IP Address   : 192.168.1.1
Subnet Mask  : 255.255.255.0
```

---

## 4. Logical Architecture

```text
                    IT NETWORK
                  192.168.10.0/24
                         |
                         |
                      LAN-2
                         |
              +----------------------+
              |      TACITINE        |
              |  INDUSTRIAL FIREWALL |
              +----------------------+
                         |
                       WAN-1
                         |
                         |
                    DCS NETWORK
                  192.168.20.0/24
```

---

## 5. Security Boundary

The firewall separated the IT and DCS network environments.

Traffic between the two zones was controlled through firewall policies rather than allowing unrestricted communication.

This provided an additional security layer between the IT environment and the DCS environment.

---

## 6. Firewall Security Functions

The firewall architecture provided:

- Zone-based access control
- Traffic filtering
- Host-level access control
- Controlled inter-zone communication
- Network segmentation

The firewall therefore formed the primary security boundary between the IT and DCS networks.