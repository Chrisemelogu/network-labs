# Small office network with staff and guest VLANs

A Cisco Packet Tracer lab: one 2911 router, one 2960 switch and four PCs.
Staff and guests are on separate VLANs, and guests cannot reach the staff network.

![Network topology](topology.png)

## Design

| VLAN | Name  | Subnet          | Gateway      | Switch ports | PCs      |
|------|-------|-----------------|--------------|--------------|----------|
| 10   | STAFF | 192.168.10.0/24 | 192.168.10.1 | Fa0/1-2      | PC0, PC1 |
| 20   | GUEST | 192.168.20.0/24 | 192.168.20.1 | Fa0/11-12    | PC2, PC3 |

- Gig0/1 on the switch is a trunk to Gig0/0 on the router (router-on-a-stick).
- The router provides DHCP. Addresses .1 to .10 are excluded.
- The access list `GUEST-IN` blocks traffic from guests to staff.

## Switch configuration

```
hostname SW1
Vlan 10
 name STAFF
Vlan 20
 name GUEST
interface range fa0/1-2
 switchport mode access
 switchport access Vlan 10
interface range fa0/11-12
 switchport mode access
 switchport access Vlan 20
interface g0/1
 switchport mode trunk
```

## Router configuration

```
hostname R1
interface g0/0
 no shutdown
interface g0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface g0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
exit
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.20.1 192.168.20.10
ip dhcp pool STAFF
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
ip dhcp pool GUEST
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
exit
ip access-list extended GUEST-IN
 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
 permit ip any any
interface g0/0.20
 ip access-group GUEST-IN in
```

## Tests

| From | To                          | Expected    |
|------|-----------------------------|-------------|
| PC0  | Staff gateway and PC1       | Reply       |
| PC2  | Guest gateway and PC3       | Reply       |
| PC2  | PC0 (staff)                 | Unreachable |

## What I learned

- (Add two or three points in your own words.)
