# VLSM-Networking-LAB

A three-site network (Los Angeles, New York, Miami) built by a team
on Cisco routers and switches, using VLSM to divide 10.99.27.0/24
and static routes to connect the sites.

**Skills:** VLSM subnetting, static routing, Cisco IOS, connectivity testing

Topology (Topology recreated in Cisco Packet Tracer, as photos of the physical lab were not available)

<img width="273" height="296" alt="image" src="https://github.com/user-attachments/assets/2e2405bb-4ee4-4853-9cbb-d5b4d0b468a8" />

VLSM Network Values
  
<img width="946" height="119" alt="image" src="https://github.com/user-attachments/assets/9fae88a7-4a2c-4b49-b761-def9aba465ab" />

## Routing Tables
S = static route, C = directly connected

### LA-RTR
```
S  10.99.27.0/25   is directly connected, GigabitEthernet0/0/1
C  10.99.27.128/26 is directly connected, GigabitEthernet0/0/0
S  10.99.27.192/28 is directly connected, GigabitEthernet0/0/1
C  10.99.27.208/30 is directly connected, GigabitEthernet0/0/1
S  10.99.27.212/30 is directly connected, GigabitEthernet0/0/1
```

### NY-RTR
```
C  10.99.27.0/25   is directly connected, GigabitEthernet0/0/0
S  10.99.27.128/26 is directly connected, GigabitEthernet0/0/1
S  10.99.27.192/28 is directly connected, GigabitEthernet0/0/2
C  10.99.27.208/30 is directly connected, GigabitEthernet0/0/1
C  10.99.27.212/30 is directly connected, GigabitEthernet0/0/2
```

### MIA-RTR
```
S  10.99.27.0/25   is directly connected, GigabitEthernet0/0/2
S  10.99.27.128/26 is directly connected, GigabitEthernet0/0/2
C  10.99.27.192/28 is directly connected, GigabitEthernet0/0/0
S  10.99.27.208/30 is directly connected, GigabitEthernet0/0/2
C  10.99.27.212/30 is directly connected, GigabitEthernet0/0/2
```

## Ping Tests (physical lab)

| From   | To     | Destination  | First try   | Retry       |
|--------|--------|--------------|-------------|-------------|
| LA-PC  | NY-PC  | 10.99.27.1   | 4/4 replies | Not needed  |
| LA-PC  | MIA-PC | 10.99.27.193 | 4/4 replies | Not needed  |
| NY-PC  | LA-PC  | 10.99.27.129 | 4/4 replies | Not needed  |
| NY-PC  | MIA-PC | 10.99.27.193 | 4/4 replies | Not needed  |
| MIA-PC | LA-PC  | 10.99.27.129 | 4/4 replies | Not needed  |
| MIA-PC | NY-PC  | 10.99.27.1   | 4/4 replies | Not needed  |

All PC-to-PC paths succeeded. Initial timeouts cleared on retry,
consistent with ARP resolution.
