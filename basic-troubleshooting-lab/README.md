# Basic Network Troubleshooting Lab
> **Status:** not yet verified in my lab. Remove this line after testing and adding screenshots.

Practises finding and fixing 5 common L1-L3 faults.

## 1. Topology
1 x 2911 router (R1), 1 x 2960 switch (SW1), 3 PCs.

| From | To | Cable |
|---|---|---|
| R1 G0/0 | SW1 G0/1 | Copper straight-through |
| PC1 | SW1 Fa0/1 | Copper straight-through |
| PC2 | SW1 Fa0/2 | Copper straight-through |
| PC3 | SW1 Fa0/3 | Copper straight-through |

## 2. PC IP setup (Desktop > IP Configuration > Static)
| PC | VLAN | IP address | Subnet mask | Default gateway |
|---|---|---|---|---|
| PC1 | 10 (Sales) | 192.168.10.2 | 255.255.255.0 | 192.168.10.1 |
| PC2 | 10 (Sales) | 192.168.10.3 | 255.255.255.0 | 192.168.10.1 |
| PC3 | 20 (HR) | 192.168.20.2 | 255.255.255.0 | 192.168.20.1 |

## 3. Switch commands
```
enable
configure terminal
hostname SW1
vlan 10
 name Sales
 exit
vlan 20
 name HR
 exit
interface f0/1
 switchport mode access
 switchport access vlan 10
 exit
interface f0/2
 switchport mode access
 switchport access vlan 10
 exit
interface f0/3
 switchport mode access
 switchport access vlan 20
 exit
interface g0/1
 switchport mode trunk
 end
write memory
```

## 4. Router commands
```
enable
configure terminal
hostname R1
interface g0/0
 no shutdown
 exit
interface g0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
 exit
interface g0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
 end
write memory
```

## 5. Verify
| Device | Command | What you should see |
|---|---|---|
| SW1 | `show vlan brief` | Ports listed under VLAN 10 and 20 |
| SW1 | `show interfaces trunk` | Gi0/1 is trunking |
| R1 | `show ip interface brief` | g0/0, g0/0.10, g0/0.20 are up/up |

## 6. Fault exercises
First confirm all pings work. Inject one fault, diagnose, fix, and ping again before the next one. Run the switch and router commands from privileged mode (`enable`), and use `configure terminal` before injecting a fault.

### Fault 1: Wrong IP address on a PC
**Inject:** Set PC2 IP to 192.168.11.3

**Symptom:** PC1 cannot ping PC2

**Root cause:** PC2 IP is outside the VLAN 10 network

**Diagnose:** PC2: `ipconfig`; PC1: `ping 192.168.10.3`

**Fix:** PC2 IP Configuration: IP 192.168.10.3, mask 255.255.255.0

### Fault 2: Wrong default gateway
**Inject:** Set PC1 gateway to 192.168.10.100

**Symptom:** PC1 can ping PC2 but not PC3

**Root cause:** PC1 sends traffic for other networks to the wrong address

**Diagnose:** PC1: `ipconfig`, `ping 192.168.10.1`

**Fix:** PC1 IP Configuration: gateway 192.168.10.1

### Fault 3: Router interface administratively down
**Inject:** R1: `interface g0/0` then `shutdown`

**Symptom:** No PC can ping its gateway; PC1 can still ping PC2

**Root cause:** R1 G0/0 is shut down

**Diagnose:** R1: `show ip interface brief`

**Fix:**
```
configure terminal
interface g0/0
no shutdown
end
```

### Fault 4: Switch port in the wrong VLAN
**Inject:** SW1: `interface f0/2` then `switchport access vlan 20`

**Symptom:** PC2 cannot ping PC1 or its gateway

**Root cause:** Fa0/2 is in VLAN 20 instead of VLAN 10

**Diagnose:** SW1: `show vlan brief`

**Fix:**
```
configure terminal
interface f0/2
switchport access vlan 10
end
```

### Fault 5: Missing trunk on the switch-to-router link
**Inject:** SW1: `interface g0/1` then `no switchport mode trunk`

**Symptom:** No PC can ping its gateway; PC1 can still ping PC2

**Root cause:** SW1 G0/1 is not a trunk, so VLAN 10 and 20 do not reach R1

**Diagnose:** SW1: `show interfaces trunk` (Gi0/1 missing), `show vlan brief`

**Fix:**
```
configure terminal
interface g0/1
switchport mode trunk
end
```


## Screenshots
Add topology, `show` command output and ping results here.
