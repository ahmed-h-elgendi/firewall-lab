# Firewall Lab — FortiGate and Sophos in Series (Practical Exam Project)

Practical exam project from the IT Gate Academy firewall course: two firewalls protecting two sites joined over a WAN link, with a DMZ web server, a site-to-site VPN between the firewalls, and policy work covering web filtering, application control and antivirus.

**Environment:** FortiGate VM, Sophos Firewall VM, VMware Workstation, Windows hosts
**Scope:** the FortiGate practical exam project, plus the Sophos coursework project (VPN, DMZ, antivirus)

## Topology

```mermaid
graph LR
  subgraph SiteA["Site A"]
    FA["FortiGate VM"] --- LANA["LAN A<br/>Windows host"]
    FA --- DMZ["DMZ<br/>web server"]
  end
  subgraph SiteB["Site B"]
    FB["Sophos Firewall VM"] --- LANB["LAN B<br/>Windows host"]
  end
  FA ===|"WAN link"| FB
```

Two firewalls in series over a WAN link, each protecting its own LAN with a Windows host behind it. A DMZ on the Site A side hosts a web server.

## What was configured

**Interfaces and NAT.** WAN and LAN interfaces configured on both firewalls, with NAT so each LAN reaches the other side and the internet through its own firewall.

**DMZ.** A DMZ segment built on the Site A firewall hosting a web server, with policy allowing only the access the web server needs, and nothing from the DMZ reaching the internal LAN beyond what is explicitly permitted.

**Site-to-site VPN.** An IPsec site-to-site tunnel between the two firewalls so the two LANs can reach each other across the WAN link, with the required certificates downloaded and installed for the tunnel.

**DHCP relay.** DHCP relay configured on each firewall so clients behind it receive addressing from the Windows host on its LAN.

**Firewall policies.**
- A Facebook deny rule, blocking that destination for the LAN
- Web filtering applied to the outbound policy
- A security profile with antivirus and application control on outbound traffic
- Two administrator profiles, separating full administrative access from a restricted one

## Verification

- Connectivity from each LAN to its own firewall gateway and out to the internet
- Site-to-site VPN tunnel established, with hosts on LAN A reaching hosts on LAN B
- The DMZ web server reachable from the outside, and blocked from reaching the internal LAN
- Facebook deny rule tested by attempting the destination and confirming the block
- Web filtering and antivirus confirmed by test traffic
- DHCP relay confirmed by clients receiving addresses from the Windows host

## Notes

This repository documents the lab as it was completed, as part of the FortiGate practical exam and the Sophos coursework. Firewall configuration exports are not included here; the README records the design, the policies applied and how each was verified.
