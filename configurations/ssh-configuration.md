# SSH Configuration

## 1. Overview

Secure Shell (SSH) was configured on the Cisco Catalyst 2960X switch to provide secure remote administrative access.

SSH provides encrypted communication between the administrator and the network device.

---

## 2. Configuration

The following is a sanitized representation of the SSH configuration used during the project.

```cisco
hostname SWITCH0

ip domain-name <SANITIZED_DOMAIN>

username <SANITIZED_USERNAME> privilege 15 secret <REDACTED>

crypto key generate rsa

ip ssh version 2

line vty 0 15

login local

transport input ssh

end

write memory
```

---

## 3. Configuration Components

### Hostname

```cisco
hostname SWITCH0
```

The hostname identifies the switch.

### Domain Name

```cisco
ip domain-name <SANITIZED_DOMAIN>
```

A domain name was configured as part of the RSA/SSH setup.

### Local User

```cisco
username <SANITIZED_USERNAME> privilege 15 secret <REDACTED>
```

A local administrative user was configured.

The actual username and secret from the project configuration are intentionally not published.

### RSA Keys

```cisco
crypto key generate rsa
```

RSA keys were generated for SSH.

### SSH Version

```cisco
ip ssh version 2
```

SSH Version 2 was enabled.

### VTY Lines

```cisco
line vty 0 15

login local

transport input ssh
```

The VTY lines were configured to authenticate using the local user database and permit SSH as the remote access protocol.

---

## 4. Verification

SSH configuration can be verified using:

```cisco
show ip ssh
```

---

## 5. Security Objective

SSH was used to provide:

- Encrypted remote administration
- Secure authentication
- Protection against plaintext credential transmission
- Controlled remote access to the switch

SSH therefore provided a more secure method of remote device administration than unencrypted remote-access protocols.