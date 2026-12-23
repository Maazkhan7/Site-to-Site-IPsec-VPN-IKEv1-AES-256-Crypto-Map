<div align="center">

# 🔐 Site-to-Site IPsec VPN
### IKEv1, AES-256 and Crypto Maps – EVE-NG

![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![EVE-NG](https://img.shields.io/badge/EVE--NG-Lab-blue?style=for-the-badge)
![CCNP](https://img.shields.io/badge/Level-CCNP-orange?style=for-the-badge)
![IPsec](https://img.shields.io/badge/VPN-IPsec-red?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

</div>

---

## 🎯 Project Overview

Two sites, `192.168.10.0/24` and `192.168.20.0/24`, are joined by an IPsec tunnel across a transit router. An access list selects the traffic to protect, and a crypto map on the WAN interface encrypts it.

| Item | Detail |
|---|---|
| Platform | EVE-NG, Cisco IOL (IOS XE 17.18) |
| Devices | 3 routers, 2 switches, 2 VPCS |
| Phase 1 (IKEv1) | AES-256, SHA, pre-shared key, DH group 14 |
| Phase 2 (IPsec) | ESP AES-256, SHA-HMAC, **tunnel mode** |
| Routing | OSPF process 1, area 0 |

## 🗺️ Topology

![Topology](topology.png)

| Device | Interface | Address |
|---|---|---|
| R1 | E0/1 (WAN) | 1.1.1.1/24 |
| R1 | E0/0 (LAN) | 192.168.10.1 |
| R3 | E0/0 (WAN) | 2.1.1.2 |
| R3 | E0/1 (LAN) | 192.168.20.1 |
| VPC6 | eth0 | 192.168.10.2 |
| VPC7 | eth0 | 192.168.20.2 |

---

## ⚙️ Configuration

### R1

```cisco
! Phase 1: how the peers build a secure channel
crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 14
crypto isakmp key cisco address 2.1.1.2

! Interesting traffic: what to encrypt
access-list 120 permit ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255

! Phase 2: how to protect the data
crypto ipsec transform-set ipsec esp-aes 256 esp-sha-hmac
 mode tunnel

! Tie it together and apply it to the WAN interface
crypto map site2site 10 ipsec-isakmp
 set peer 2.1.1.2
 set transform-set ipsec
 match address 120
interface Ethernet0/1
 crypto map site2site
```

### R3

The same, with the peer and key address set to `1.1.1.1` and the crypto map on R3's WAN interface. Its ACL 120 must be the **mirror image** of R1's:

```cisco
access-list 120 permit ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
```

> ⚠️ `cisco` is a lab-only key. Use a long random key in a real network.

---

## ✅ Verification

### 1. Crypto configuration on R1
![R1 crypto config](01-r1-crypto-config.png)

### 2. IKE phase 1 policy
![ISAKMP policy](02-r1-isakmp-policy.png)

### 3. Crypto map
![Crypto map](03-r1-crypto-map.png)

Shows the peer, ACL 120, the transform set and the interface in one place. This is a good first command when a tunnel fails.

### 4. Transform set
![Transform set](04-r1-transform-set.png)

### 5. Interesting traffic is matching
![ACL matches](05-r1-acl-matches.png)

ACL 120 shows **6 matches**: real traffic hit the crypto ACL.

### 6. IKE phase 1 is up
![ISAKMP SA](06-r1-isakmp-sa.png)

```text
dst             src             state          conn-id status
2.1.1.2         1.1.1.1         QM_IDLE           1001 ACTIVE
```

`QM_IDLE` + `ACTIVE` is the healthy state for IKEv1.

### 7. Crypto configuration on R3
![R3 crypto config](07-r3-crypto-config.png)

### 8. Site A to Site B
![VPC6 to VPC7](08-vpc6-ping-trace.png)

```text
VPCS> trace 192.168.20.2
 1   192.168.10.1
 2   2.1.1.2
 3   *192.168.20.2
```

Router2 is in the physical path but **does not appear in the trace**. The original packet is hidden inside ESP, so its TTL does not change at Router2.

### 9. Site B to Site A
![VPC7 to VPC6](09-vpc7-ping-trace.png)

---

## 🏆 Key Takeaways

1. **Phase 1** builds the secure channel, **phase 2** protects the user data.
2. The crypto ACL decides what to encrypt. It does not filter traffic.
3. The ACLs on the two peers must mirror each other.
4. The tunnel comes up only when interesting traffic arrives.
5. A crypto map tunnel protects unicast IP only, so OSPF cannot run inside it. That is why GRE over IPsec exists.

## 🛠️ Troubleshooting

| Problem | Likely cause |
|---|---|
| No SA at all | No interesting traffic yet, or the crypto map is not on the WAN interface |
| Stuck in `MM_NO_STATE` | Peer unreachable, or the phase 1 policies do not match |
| Stuck in `MM_KEY_EXCH` | Pre-shared keys do not match |
| Phase 1 up, no traffic | Transform sets do not match, or the ACLs are not mirrored |

## 🚀 Possible Improvements

- Capture `show crypto ipsec sa` to show the encrypt and decrypt counters.
- Stop advertising the LANs to the transit router. In this lab OSPF also covers them, so if the VPN were removed the sites could still talk **unencrypted**.
- Move to IKEv2, SHA-256 and PFS.
- Run a routing protocol through the VPN: see [GRE over IPsec](https://github.com/Maazkhan7/GRE-over-IPsec-VPN-with-OSPF-and-Tunnel-Protection).

## 📁 Files

| File | Description |
|---|---|
| `topology.png` | Topology with command box |
| `01` – `09` `.png` | Verification screenshots |
| `ipsec-eve-ng-lab.zip` | EVE-NG lab export (topology only, no saved device configurations) |

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7)

</div>
