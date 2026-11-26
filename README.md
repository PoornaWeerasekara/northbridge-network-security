# Northbridge Savings & Finance: Network Security Upgrade

> Taking a regional bank from a single flat network to a segmented, monitored
> and authenticated design. Eight threats modelled, seven layered controls
> built and verified in Cisco Packet Tracer.

![Cisco IOS](https://img.shields.io/badge/Cisco-IOS-1BA0D7?logo=cisco&logoColor=white)
![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-8.x-005073)
![Layer 2 Security](https://img.shields.io/badge/Layer%202-Hardening-2E7D32)
![IPsec VPN](https://img.shields.io/badge/IPsec-VPN-6A1B9A)
![Zone Based Firewall](https://img.shields.io/badge/ZBF-Zone%20Policy-B71C1C)

IE3122 Network Security, SLIIT. October 2026.

---

## The problem

Northbridge Savings & Finance runs a head office, six branches and about 450
employees. Core banking, the customer database and the online banking portal
all live at head office.

For years the security budget went on vaults and cameras instead of the
network. What was left behind:

| Finding | Why it matters |
|---|---|
| One flat network | Head office, branches, guest Wi-Fi and point-of-sale all on the same segment. Nothing to stop lateral movement |
| One shared VPN password | Every contractor and remote worker used it. No way to tell who logged in |
| No IDS, IPS or central authentication | Nothing watching, nothing to revoke |
| No firewall beyond the ISP router | The perimeter was effectively a consumer-grade device |

Two events forced the review. A neighbouring bank was hit by ransomware that
started on one branch workstation and spread unchecked. Separately, a
Northbridge employee was called by someone posing as IT helpdesk and nearly
handed over their password.

---

## Before and after

| | Before | After |
|---|---|---|
| Segmentation | Single flat broadcast domain | Five VLANs: core banking, staff, branch, guest, DMZ |
| East-west traffic | Unrestricted | Extended ACL blocks guest and branch from core banking |
| Perimeter | ISP router only | Zone-based firewall with internet, internal, VPN and partner zones |
| Remote access | One shared password | Per-user VPN logins backed by AAA |
| Layer 2 | Default, unhardened | Port security, DHCP snooping, DAI, trunk hardening |
| Partner integration | Direct into the flat network | Isolated DMZ |

---

## Architecture

```mermaid
flowchart TB
    INET([Internet]) --> FW

    subgraph PERIM [Perimeter]
        FW[Zone-Based Firewall<br/>internet / internal / vpn / partner]
    end

    FW --> DMZ
    FW --> CORE

    subgraph DMZ [DMZ Zone]
        PAY[Payment Partner Services]
        WEB[Public-Facing Services]
    end

    subgraph CORE [Core Layer]
        R1[Core Router<br/>inter-VLAN routing + ACLs]
    end

    R1 --> DIST

    subgraph DIST [Distribution / Access Layer]
        SW[Hardened Switches<br/>port security · DHCP snooping<br/>DAI · trunk hardening]
    end

    SW --> V10[VLAN 10<br/>Core Banking]
    SW --> V20[VLAN 20<br/>Staff]
    SW --> V30[VLAN 30<br/>Branch]
    SW --> V40[VLAN 40<br/>Guest Wi-Fi]

    VPN([Remote Staff & Contractors]) -->|IPsec + per-user AAA| FW
```

A core, distribution and access layout was chosen over a flatter three-zone
design so the bank can add branches without redesigning the network.

---

## Threat model

Eight threats, each traced from the asset at risk through the attack path to
likelihood and impact.

| # | Threat | Attack path | Layer |
|---|---|---|---|
| T1 | CAM table flooding | Flood the switch, force it to behave like a hub, read other people's traffic | L2 |
| T2 | DHCP spoofing | Rogue DHCP server hands out an attacker gateway | L2 |
| T3 | ARP spoofing | Forged ARP replies claim to be the gateway | L2 |
| T4 | VLAN hopping | Double-tagged frames cross into a VLAN the attacker cannot reach | L2 |
| T5 | Vishing | Caller posing as IT helpdesk obtains credentials | Human |
| T6 | Shared VPN account | One leaked password grants anonymous remote access | Access |
| T7 | Ransomware on a flat network | One branch workstation infects everything, including head office | Network |
| T8 | Third-party vendor integration | Payment vendor connection becomes a route into core banking | Perimeter |

T3 was rated critical: ARP has no built-in authentication, the network was
flat, and nothing was monitoring it.

---

## Controls

Seven controls, deliberately designed so each one covers more than a single
threat rather than pairing one control to one threat.

| # | Control | Implementation | Threats closed |
|---|---|---|---|
| C1 | Port security | Sticky MAC, per-port MAC limit, shutdown on violation | T1 |
| C2 | DHCP snooping | Trusted uplinks, untrusted access ports, binding table, rate limit | T2 |
| C3 | Dynamic ARP Inspection | ARP validated against the DHCP snooping bindings | T3 |
| C4 | Trunk hardening | Unused native VLAN, allowed-VLAN list, DTP off | T4 |
| C5 | VLAN segmentation + extended ACL | Five VLANs, guest and branch blocked from core banking | T7, T8 |
| C6 | Zone-based firewall + DMZ | Internet, internal, VPN and partner zones | T8 |
| C7 | Per-user VPN with AAA | Individual logins replace the shared account, plus vishing training | T5, T6 |

---

## Selected configuration

**Dynamic ARP Inspection, validated against the snooping table**

```
vlan 99
 name NATIVE
ip arp inspection vlan 20
```

**Trunk hardening, closing the double-tagging path**

```
interface GigabitEthernet0/1
 ip arp inspection trust
 switchport trunk native vlan 99
 switchport trunk allowed vlan 20,99
 switchport nonegotiate
```

**IPsec VPN with per-user authentication**

```
crypto isakmp policy 10
crypto isakmp client configuration group NB-REMOTE
crypto ipsec transform-set VPN-TS esp-3des esp-sha-hmac
crypto dynamic-map VPN-DYN 10
crypto map VPN-MAP client authentication list VPN-AUTH
crypto map VPN-MAP isakmp authorization list VPN-GROUP
crypto map VPN-MAP 10 ipsec-isakmp dynamic VPN-DYN
```

Full configurations for every device are in `configs/`.

---

## Verification

Nothing was assumed to work. Every control was configured, then proven with a
show command and a connectivity test.

| Control | Verified with | Result |
|---|---|---|
| Port security | `show port-security` | Sticky MACs learned, violation action set |
| DHCP snooping | `show ip dhcp snooping binding` | Binding table populated, uplink trusted |
| DAI | `show ip arp inspection vlan 20` | Source, destination and IP validation enabled, active |
| Trunk hardening | `show interfaces gi0/1 switchport` | Native VLAN 99, negotiation off, allowed list 20,99 |
| ACL | `show ip access-lists` + ping | Core banking reachable from staff, blocked from guest and branch |
| VPN | `show crypto ipsec sa` | Tunnel established, packets decrypting, individual user authenticated |

Example, DAI active on VLAN 20:

```
SW-HO#show ip arp inspection vlan 20
Source Mac Validation      : Enabled
Destination Mac Validation : Enabled
IP Address Validation      : Enabled

 Vlan   Configuration   Operation   ACL Match   Static ACL
 ----   -------------   ---------   ---------   ----------
   20   Enabled         Active
```

---

## Known limitation

The VPN tunnel was confirmed with `show crypto ipsec sa`, which showed packets
being decrypted, but the session never appeared in the zone-based firewall
session table. After testing, this was identified as a Packet Tracer
limitation rather than a configuration fault.

It is recorded here rather than quietly presented as a clean result. On real
hardware this is the next thing to retest.

---

## What I would add next

- Syslog and SNMP to a central collector, so the monitoring gap is closed
  rather than only noted
- Site-to-site tunnels between head office and branches, instead of
  remote-access VPN alone
- 802.1X port authentication, which closes the physical access path more
  thoroughly than port security alone
- Validation on real hardware or GNS3, to retest the firewall session issue

---

## Repository contents

```
configs/        Running configuration per device
verification/   show command output for each control
topology/       Packet Tracer file
report/         Full written report, including the threat model
images/         Verification screenshots
```

Open the topology in Cisco Packet Tracer 8.x and compare each device against
the matching file in `configs/`.

---

## Skills demonstrated

Threat modelling, asset-to-risk analysis, Layer 2 attack surface hardening,
VLAN design and segmentation, extended ACLs, zone-based firewall policy, IPsec
VPN with AAA, Cisco IOS CLI, structured verification, and technical
documentation.

---

**Poorna Weerasekara**
BSc (Hons) in Information Technology, Cyber Security
Sri Lanka Institute of Information Technology
[LinkedIn](https://www.linkedin.com/in/poorna-weerasekara2003) · [GitHub](https://github.com/PoornaWeerasekara)
