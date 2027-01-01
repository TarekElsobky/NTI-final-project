# NTI Final Project: Secure Enterprise Network

A multi-site enterprise network built with Cisco devices in Packet Tracer. The goal is to connect several LANs over routed links and protect each part of the network with a different security technology.

## How the network is organized

- **Routers R1 to R12** connect the sites. R8, R9, R10 and R12 are the main interconnection points.
- **An ASA firewall** sits behind R9, with separate Inside and DMZ networks.
- **Switches** connect the end devices and servers at each site.
- **Addressing** uses /29 subnets for the LANs and /30 subnets for the router links.
- **OSPF** is the routing protocol, with MD5 authentication on serial links.

## Security features

### Device hardening
Devices are protected with encrypted passwords, SSH for remote access, login attempt blocking, idle session timeouts and a warning banner.

### Role-Based CLI (R1)
Administrators get only the access their job needs, through three views: **NET-ADMIN** manages network settings, **SECURITY** monitors security settings, and **HELPDESK** is limited to monitoring and troubleshooting.

### Access Control Lists (R7)
IPv4 and IPv6 ACLs control what each PC can do. PC6 to PC8 may only ping, while PC9 and PC10 may also browse the web. Spoofed addresses and incoming pings from outside are blocked.

### Centralized authentication and logging (R3)
Remote logins are checked against a TACACS+ server, then RADIUS, then the local user database as a fallback. A dedicated server collects logs (Syslog) and provides authenticated time synchronization (NTP).

### Zone-Based Firewall (R6)
The network is split into Private, Public and DMZ zones. Inside users can reach the outside and receive replies. Outside users can reach only the FTP, web and DNS services in the DMZ.

### Intrusion Prevention System (R4)
R4 inspects traffic heading to its LAN, raises an alert for ICMP echo requests (ping) and drops them.

### Layer 2 security (R5, S1, S2, S6)
R5 routes between VLANs and assigns addresses with DHCP. VLAN 10 and VLAN 20 carry users, VLAN 99 is for management, and VLAN 1000 holds unused, shut-down ports. The switches are protected with:

- **Port Security** to limit each user port to one device.
- **DHCP Snooping** to block rogue DHCP servers.
- **Dynamic ARP Inspection** and **IP Source Guard** to prevent address spoofing.
- **BPDU Guard** and **Root Guard** to protect Spanning Tree.

### Site-to-site IPsec VPN (R2 and R11)
Traffic between the R2 and R11 LANs is encrypted with AES as it crosses the network.

## Connections

| Device | Interface | Connected to | Remote interface |
|---|---|---|---|
| R1 | Gi0/0/1 | Switch S | Gi0/1 |
| R1 | Se0/1/0 | R10 | Se0/1/0 |
| R2 | Gi0/0/0 | S5 | Gi0/1 |
| R2 | Se0/1/0 | R10 | Se0/1/1 |
| R3 | Se0/1/0 | R9 | Se0/1/1 |
| R3 | Gi0/0/0 | S4 | Gi0/1 |
| R4 | Se0/1/1 | R9 | Se0/2/0 |
| R4 | Gi0/0/0 | S3 | Gi0/1 |
| R5 | Gi0/0/1 | R9 | Gi0/0/0 |
| R5 | Gi0/0/0 | S2 | Gi0/1 |
| R6 | Se0/1/0 | R8 | Se0/1/0 |
| R6 | Gi0/0/1 | S8 | Gi0/1 |
| R6 | Gi0/0/0 | S7 | Gi0/1 |
| R7 | Se0/1/0 | R8 | Se0/1/1 |
| R7 | Gi0/0/1 | S9 | Gi0/1 |
| R8 | Se0/1/0 | R6 | Se0/1/0 |
| R8 | Se0/1/1 | R7 | Se0/1/1 |
| R8 | Se0/2/0 | R12 | Se0/2/0 |
| R8 | Se0/2/1 | R9 | Se0/2/1 |
| R9 | Se0/1/0 | R10 | Se0/2/0 |
| R9 | Se0/1/1 | R3 | Se0/1/0 |
| R9 | Se0/2/0 | R4 | Se0/1/1 |
| R9 | Se0/2/1 | R8 | Se0/2/1 |
| R9 | Gi0/0/0 | R5 | Gi0/0/1 |
| R9 | Gi0/0/1 | ASA | Gi1/3 |
| R10 | Se0/1/0 | R1 | Se0/1/0 |
| R10 | Se0/1/1 | R2 | Se0/1/2 |
| R10 | Se0/2/0 | R9 | Se0/1/0 |
| R10 | Se0/2/1 | R12 | Se0/1/0 |
| R11 | Se0/1/0 | R12 | Se0/1/1 |
| R11 | Gi0/0/0 | S10 | Gi0/1 |
| R12 | Se0/1/0 | R10 | Se0/2/1 |
| R12 | Se0/1/1 | R11 | Se0/1/0 |
| R12 | Se0/2/0 | R8 | Se0/2/0 |
| ASA | Gi1/3 | R9 | Gi0/0/1 |
| ASA | Gi1/1 | Inside (IN) | Gi0/1 |
| ASA | Gi1/2 | DMZ | Gi0/1 |

## IP addressing

### LANs (/29, mask 255.255.255.248)

The gateway is the first usable address in each subnet.

| Network | Subnet | Gateway | Usable range | Broadcast |
|---|---|---|---|---|
| R7 ACL | 10.10.10.0/29 | .1 | .1 to .6 | .7 |
| R3 AAA | 10.10.10.8/29 | .9 | .9 to .14 | .15 |
| R5 VLAN 99 | 10.10.10.16/29 | .17 | .17 to .22 | .23 |
| R1 LAN | 10.10.10.24/29 | .25 | .25 to .30 | .31 |
| R2 LAN | 10.10.10.32/29 | .33 | .33 to .38 | .39 |
| R4 LAN | 10.10.10.40/29 | .41 | .41 to .46 | .47 |
| ASA DMZ | 10.10.10.48/29 | .49 | .49 to .54 | .55 |
| ASA Inside | 10.10.10.56/29 | .57 | .57 to .62 | .63 |
| R5 VLAN 10 | 10.10.10.64/29 | .65 | .65 to .70 | .71 |
| R5 VLAN 20 | 10.10.10.72/29 | .73 | .73 to .78 | .79 |
| R6 DMZ | 10.10.10.80/29 | .81 | .81 to .86 | .87 |
| R6 Inside | 10.10.10.88/29 | .89 | .89 to .94 | .95 |
| R11 LAN | 10.10.10.96/29 | .97 | .97 to .102 | .103 |

### Host addresses

| Device | Address |
|---|---|
| PC0 | 10.10.10.26 |
| PC1 | 10.10.10.34 |
| PC2 | 10.10.10.42 |
| PC3, PC4 | DHCP (from R5) |
| PC5 | 10.10.10.90 |
| PC6 to PC10 | 10.10.10.2 to 10.10.10.6 |
| PC11 | 10.10.10.98 |
| PC12 | 10.10.10.58 |
| TACACS+ server | 10.10.10.10 |
| RADIUS server | 10.10.10.11 |
| Syslog/NTP server | 10.10.10.12 |
| S1 management | 10.10.10.18 |
| S2 management | 10.10.10.19 |
| S6 management | 10.10.10.20 |
| Server0 (ASA DMZ) | 10.10.10.50 |
| Web server (R6 DMZ) | 10.10.10.82 |

### WAN links (/30, mask 255.255.255.252)

11 serial links and 2 routed Ethernet links (R5-R9 and R9-ASA).

| Link (A to B) | Subnet | A | B | Broadcast |
|---|---|---|---|---|
| R1 to R10 | 10.10.10.204 | .205 | .206 | .207 |
| R2 to R10 | 10.10.10.208 | .209 | .210 | .211 |
| R3 to R9 | 10.10.10.212 | .213 | .214 | .215 |
| R4 to R9 | 10.10.10.216 | .217 | .218 | .219 |
| R6 to R8 | 10.10.10.220 | .221 | .222 | .223 |
| R7 to R8 | 10.10.10.224 | .225 | .226 | .227 |
| R8 to R12 | 10.10.10.228 | .229 | .230 | .231 |
| R8 to R9 | 10.10.10.232 | .233 | .234 | .235 |
| R9 to R10 | 10.10.10.236 | .237 | .238 | .239 |
| R10 to R12 | 10.10.10.240 | .241 | .242 | .243 |
| R11 to R12 | 10.10.10.244 | .245 | .246 | .247 |
| R5 to R9 | 10.10.10.248 | .249 | .250 | .251 |
| R9 to ASA | 10.10.10.252 | .253 | .254 | .255 |
