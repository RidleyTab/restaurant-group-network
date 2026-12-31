# Restaurant Group Network

A three-site network for a small restaurant group: a head office and two restaurants. I designed the addressing, built it in Cisco Packet Tracer, tested it, and then fixed ten faults in it, five of them planted without my knowing what or where.

I chose a restaurant group because I've worked in hospitality, and the problem is a real one: card terminals and guest Wi-Fi often share the same building, and they should never be able to reach each other.

![Network topology](screenshots/topology.png)

## At a glance

| | |
|---|---|
| **Sites** | Head office (HQ), Restaurant A, Restaurant B, plus a simulated ISP |
| **Devices** | 4 routers (2911), 1 multilayer switch (3560), 4 access switches (2960), 1 server, 11 end devices |
| **Switching** | VLANs, 802.1Q trunks, LACP EtherChannel, spanning tree root placement, PortFast and BPDU Guard, port security, DHCP snooping |
| **Routing** | Single-area OSPF, inter-VLAN routing (SVIs and router on a stick), default route, PAT |
| **Services** | Central DHCP with relay, DNS, NTP, Syslog |
| **Security** | Guest isolation with an extended ACL, SSH on all 8 company routers and switches, from management subnets only |
| **Result** | 15 of 15 acceptance tests passed |

## What the business needed

1. Card terminals (POS) kept separate from everything else at each site
2. Guest Wi-Fi that reaches the internet and nothing inside the company
3. Both restaurants connected to head office and to each other
4. Addresses, time and logs managed from one place
5. Network devices managed only by IT

## Design choices

| Choice | Why |
|---|---|
| **A separate VLAN for each group** (staff/office, POS, guest, servers, management) | Limits what one compromised or misbehaving device can reach, and gives the ACLs clear boundaries |
| **VLSM, largest subnet first** | Each network gets the size it needs with no overlap. The whole company fits in 10.10.0.0/23 |
| **Multilayer switch at HQ, router on a stick at the restaurants** | HQ has two access switches and a server, so the core switch routes between VLANs at the centre. Each restaurant has one small switch, so one trunk to its router is enough |
| **Two-link LACP bundles at HQ** | An access switch stays connected if one uplink fails |
| **OSPF between sites** | New subnets are learned automatically, with no static routes to maintain at each site |
| **One internet exit at HQ** | NAT and the default route live in one place. OSPF shares the default route with the restaurants |
| **Unused native VLAN (1000)** | Untagged traffic never lands in a VLAN with users in it |
| **DHCP at HQ, relayed from the restaurants** | One place to manage address pools. POS, management and server devices keep fixed addresses |

## IP plan

The gateway is the first usable address in each subnet.

| Network | VLAN | Subnet | Gateway | Broadcast |
|---|---|---|---|---|
| HQ Office | 10 | 10.10.0.128/26 | 10.10.0.129 | 10.10.0.191 |
| HQ POS | 20 | 10.10.1.0/28 | 10.10.1.1 | 10.10.1.15 |
| HQ Servers | 50 | 10.10.1.64/29 | 10.10.1.65 | 10.10.1.71 |
| HQ Management | 99 | 10.10.1.48/28 | 10.10.1.49 | 10.10.1.63 |
| Restaurant A Staff | 10 | 10.10.0.192/27 | 10.10.0.193 | 10.10.0.223 |
| Restaurant A POS | 20 | 10.10.1.16/28 | 10.10.1.17 | 10.10.1.31 |
| Restaurant A Guest | 30 | 10.10.0.0/26 | 10.10.0.1 | 10.10.0.63 |
| Restaurant A Management | 99 | 10.10.1.72/29 | 10.10.1.73 | 10.10.1.79 |
| Restaurant B Staff | 10 | 10.10.0.224/27 | 10.10.0.225 | 10.10.0.255 |
| Restaurant B POS | 20 | 10.10.1.32/28 | 10.10.1.33 | 10.10.1.47 |
| Restaurant B Guest | 30 | 10.10.0.64/26 | 10.10.0.65 | 10.10.0.127 |
| Restaurant B Management | 99 | 10.10.1.80/29 | 10.10.1.81 | 10.10.1.87 |

| Link | Subnet | Addresses |
|---|---|---|
| HQ to Restaurant A | 10.10.1.88/30 | HQ-R1 .89, RA-R1 .90 |
| HQ to Restaurant B | 10.10.1.92/30 | HQ-R1 .93, RB-R1 .94 |
| HQ to ISP | 10.10.1.96/30 | HQ-R1 .97, ISP-R1 .98 |
| HQ router to core switch | 10.10.1.100/30 | HQ-R1 .101, HQ-CORE .102 |

## How guests are kept out

Both restaurant routers have this ACL inbound on their guest interface (`GigabitEthernet0/1.30`), as close to the source as possible:

```
ip access-list extended GUEST-IN
 10 permit udp any any eq bootps
 20 permit udp any host 10.10.1.66 eq domain
 30 deny   ip any 10.10.0.0 0.0.1.255
 40 permit ip any any
```

Guests can get an address and look up names. Every company subnet is then blocked in one line, and what's left is the internet. The order matters: if line 30 came first, guests would lose DNS.

## Testing

Every test was run on the finished network.

| # | Test | Expected | Result |
|---|---|---|---|
| 1 | OSPF neighbours on HQ-R1 | 3 neighbours, all FULL | Pass |
| 2 | Default route on RA-R1, RB-R1 and HQ-CORE | `O*E2 0.0.0.0/0` on each | Pass |
| 3 | Restaurant A staff to Restaurant A POS | Replies | Pass |
| 4 | Restaurant A staff to Restaurant B staff and the HQ server | Replies | Pass |
| 5 | Internet from all three sites | Replies, with PAT translations on HQ-R1 | Pass |
| 6 | Guest to POS and the HQ server, then to the internet | Blocked, blocked, allowed | Pass |
| 7 | SSH from the management PC | Logs in | Pass |
| 8 | SSH from a staff PC | Refused | Pass |
| 9 | DHCP leases on HQ-R1 | 5 clients | Pass |
| 10 | Port security on the POS ports | Secure-up, 1 sticky MAC | Pass |
| 11 | Spanning tree root for VLAN 10 | HQ-CORE | Pass |
| 12 | EtherChannel on HQ-CORE | Both bundles up, all members in use | Pass |
| 13 | NTP | Clock synchronized | Pass |
| 14 | Syslog on the HQ server | Messages from several devices | Pass |
| 15 | DHCP snooping on both restaurant switches | 2 entries each | Pass |

Test 3 is allowed on purpose in this version. See [What I'd do next](#what-id-do-next).

<details>
<summary><b>Command output</b></summary>

**OSPF neighbours (HQ-R1)**
![OSPF neighbours](screenshots/hq-r1-ospf.png)

**Routing table (RA-R1)**
![Routing table](screenshots/ra-r1-routes.png)

**PAT translations from three different sites (HQ-R1)**
![NAT translations](screenshots/hq-r1-nat.png)

**Access lists (RA-R1)**
![Access lists](screenshots/ra-r1-acls.png)

**EtherChannel (HQ-CORE)**
![EtherChannel](screenshots/hq-core-etherchannel.png)

**VLANs (RA-SW1)**
![VLANs](screenshots/ra-sw1-vlans.png)

</details>

## Troubleshooting

### Blind support tickets

I gave the finished network to an AI assistant and asked it to break things without telling me what or where, then send me helpdesk tickets describing only the symptoms. It planted five faults. I used show commands, pings and the PCs' own settings, and only asked for support on where to look when I got stuck. Other than that, I found and fixed all five tickets.

| Ticket | What I found | Fix |
|---|---|---|
| "Our staff PCs can't reach anything. The POS and guest Wi-Fi are fine." | Other VLANs worked over the same cable, so I checked the trunk. VLAN 10 was missing from its allowed list | Added VLAN 10 back to the trunk on RA-SW1 |
| "Nothing at Restaurant B can reach head office or the internet." | Its OSPF neighbour was missing on HQ-R1. The two ends of the WAN link were in different subnets | Corrected the address on HQ-R1 |
| "The card terminal at head office is completely dead." | The PC beside it was fine, so I went straight to its port, which was shut down | Re-enabled the port. Solved in 3 minutes |
| "Nobody has internet. The restaurants can still reach head office." | HQ's serial link was up/down. It was the DCE end and had no clock rate | Set the clock rate |
| "Nobody outside the server room can ping the server." | The server had the wrong default gateway, so it received traffic but couldn't reply. I spotted it before reading the ticket | Corrected the gateway |

### Real faults from the build

| Symptom | Cause | What I took from it |
|---|---|---|
| Two devices at HQ couldn't ping anything | I'd applied the core switch's EtherChannel config to an access switch, including its PC ports | Check which device I'm on before pasting. When the summary commands look healthy, read the config |
| OSPF was up, but HQ's subnets were missing | I'd opened an older backup file without the HQ switching config | Keep one main file and name backups clearly |
| One PC got the wrong DHCP settings | Its pool had a wrong address and no default router | Check the relay first, then the server |
| SSH logins failed on one switch, though the config was right | A simulator glitch, cleared by reopening the file. While checking, I found a mistyped ACL name on HQ-R1 that had been letting everyone in | Prove the config is right before changing more of it |
| Router clocks were exactly 6 hours out | Packet Tracer's NTP server sends local time instead of UTC, so the time zone was applied twice | When the error equals the offset, suspect the source |

## What I learned

- **Work in layers.** Neighbours, then routes, then end-to-end pings. It stops me guessing.
- **Use what still works.** If one VLAN fails and the others are fine on the same cable, most of the network is already ruled out.
- **Pick a test that can pass.** I fixed the internet ticket in about 5 minutes, then doubted it because a web page wouldn't load. The lab's "internet" has no web server. A ping and the NAT table gave the real answer.
- **A device that looks fine can still be the problem.** With a wrong gateway, it's the replies that get lost.

## What I'd do next

- **Lock down POS further.** Guests can't reach the card terminals, but staff PCs still can. A real card payment network should block that too.
- **Add a backup internet link.** HQ is a single point of failure for all three sites.
- **Use a public address on the ISP link.** The lab uses a private one to keep the plan in one range.

## Files

| | |
|---|---|
| `Restaurant-Group-Network.pkt` | The network. Opens in Cisco Packet Tracer 9.0 or later |
| `configs/` | Running config of all 9 routers and switches, with passwords removed |
| `screenshots/` | Topology and command output |

## About this project

Built in December 2026 while studying for the CCNA (200-301).

I ran it like a work project, with an AI assistant, Claude, acting as the lead engineer. It set the requirements and tasks, wrote build guides with reference commands, and reviewed my work. I worked out the IP plan, configured every device and did the troubleshooting. On the blind tickets it told me only the symptoms, never the cause. It also helped me draft this README.

**Ridley Tabilin**
