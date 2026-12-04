# Centralized DHCP Server with DHCP Relay (Router-on-a-Stick)

A Cisco Packet Tracer lab where one DHCP server, placed on a separate network, gives IP addresses to three VLANs through a router using `ip helper-address`.

## Topology

- 1 x Cisco 2911 router (inter-VLAN routing)
- 1 x switch for the clients (PC0 to PC5)
- 1 x switch for the server
- 1 x server running the DHCP service

![Topology](topology.jpg)

## Addressing

| VLAN | Name   | Network          | Gateway       | Ports         | Hosts                    |
|------|--------|------------------|---------------|---------------|--------------------------|
| 10   | HR     | 192.168.10.0/24  | 192.168.10.1  | Fa0/1 - Fa0/2 | PC0, PC1                 |
| 20   | SALES  | 192.168.20.0/24  | 192.168.20.1  | Fa0/3 - Fa0/4 | PC2, PC3                 |
| 30   | MGMT   | 192.168.30.0/24  | 192.168.30.1  | Fa0/5 - Fa0/6 | PC4, PC5                 |
| -    | Server | 192.168.100.0/24 | 192.168.100.1 | Router Gig0/1 | Server0 (192.168.100.10) |

The switch port Fa0/7 is a trunk to the router (Gig0/0).

## How it works

1. A PC sends a DHCP Discover as a broadcast inside its VLAN.
2. The router sub-interface of that VLAN receives it. Because `ip helper-address 192.168.100.10` is set, the router forwards it as unicast to the DHCP server.
3. The server picks the pool that matches the sub-interface address and replies with an IP, mask, gateway and DNS.

## Configuration

### Router

- Sub-interfaces `Gig0/0.10`, `Gig0/0.20`, `Gig0/0.30` with `encapsulation dot1Q` and the VLAN gateway address.
- `ip helper-address 192.168.100.10` on each sub-interface.
- `Gig0/1` has 192.168.100.1/24 toward the server.

![Router interfaces](router-interfaces.jpg)

![Router running-config 1](router-config-1.jpg)

![Router running-config 2](router-config-2.jpg)

### Client switch

- VLANs 10 (HR), 20 (SALES), 30 (MGMT).
- Access ports for each pair of PCs, and a trunk on Fa0/7.

![show vlan brief](vlan-brief.jpg)

![show interfaces trunk](trunk.jpg)

### DHCP server pools

| Pool        | Gateway      | DNS     | Start IP     | Mask          | Max users |
|-------------|--------------|---------|--------------|---------------|-----------|
| Pool-Vlan10 | 192.168.10.1 | 8.8.8.8 | 192.168.10.2 | 255.255.255.0 | 254       |
| Pool-Vlan20 | 192.168.20.1 | 8.8.8.8 | 192.168.20.2 | 255.255.255.0 | 254       |
| Pool-Vlan30 | 192.168.30.1 | 8.8.8.8 | 192.168.30.2 | 255.255.255.0 | 254       |

![DHCP pools](dhcp-pools-fixed.jpg)

## Verification

All six PCs received an address from the correct VLAN pool by DHCP.

| PC  | VLAN | Result                  |
|-----|------|-------------------------|
| PC0 | 10   | 192.168.10.2            |
| PC1 | 10   | 192.168.10.3            |
| PC2 | 20   | 192.168.20.2            |
| PC3 | 20   | 192.168.20.3            |
| PC4 | 30   | 192.168.30.2            |
| PC5 | 30   | 192.168.30.3            |

![PC0](pc0.jpg)
![PC1](pc1.jpg)
![PC2](pc2.jpg)
![PC3](pc3.jpg)
![PC4](pc4.jpg)
![PC5](pc5.jpg)

Ping from PC0 (VLAN 10) to PC3 (VLAN 20) works through the router. The first request timed out while ARP resolved, then 3 of 4 replied.

![Ping between VLANs](ping.jpg)

## Troubleshooting notes

At first the PCs got APIPA addresses (169.254.x.x). The cause was wrong values in the server pools:

- The gateway of Pool-Vlan30 was 192.168.100.1 instead of 192.168.30.1.
- The DNS field held a subnet mask instead of a DNS address.
- Pool-Vlan10 had Max Users set to 1.

![Pools before the fix](dhcp-pools-wrong.jpg)

After fixing the pools, all PCs received addresses.
