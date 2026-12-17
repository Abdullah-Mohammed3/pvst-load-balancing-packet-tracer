# PVST+ Load Balancing with a Redundant Core (Packet Tracer)

## Objective
Add Layer 2 redundancy to a VLAN network and use PVST+ (per-VLAN
spanning tree) to balance traffic between two core switches, so both
uplinks of every access switch are useful.

## Topology
![Topology](images/topology.png)

- 2 x Multilayer switches (3560): MLS1, MLS2 (core, used as Layer 2 only)
- 3 x Access switches (2960): SW1, SW2, SW3
- End devices in VLANs 10, 20 and 30
- Every access switch connects to both cores. The access switches are
  not connected to each other.
- No router: this lab is only about STP, so only traffic inside the
  same VLAN is tested.

## VLANs
| VLAN ID | Name       |
|---------|------------|
| 10      | IT         |
| 20      | HR         |
| 30      | Finance    |
| 99      | Management |

## Port Assignment
| Device | Port  | Connected To | Mode   | VLAN |
|--------|-------|--------------|--------|------|
| SW1    | Fa0/1 | MLS1 Fa0/1   | Trunk  | -    |
| SW1    | Fa0/2 | MLS2 Fa0/2   | Trunk  | -    |
| SW2    | Fa0/3 | MLS1 Fa0/3   | Trunk  | -    |
| SW2    | Fa0/4 | MLS2 Fa0/4   | Trunk  | -    |
| SW3    | Fa0/5 | MLS1 Fa0/5   | Trunk  | -    |
| SW3    | Fa0/6 | MLS2 Fa0/6   | Trunk  | -    |
| MLS1   | Fa0/10| MLS2 Fa0/10  | Trunk  | -    |
| SW1    | Fa0/10 / 11 / 12 | PC1 / PC2 / PC3 | Access | 10 / 20 / 30 |
| SW2    | Fa0/10 / 11 / 12 | PC4 / PC5 / PC6 | Access | 10 / 20 / 30 |
| SW3    | Fa0/10 / 11 / 12 | PC7 / PC8 / SRV1 | Access | 10 / 20 / 30 |

Trunks carry all VLANs (no allowed-VLAN list), to keep the focus on STP.
That is why VLAN 1 also appears in the spanning-tree output.

## What I Configured
1. Redundant links: every access switch has one trunk to each core.
2. Set the STP mode to PVST on all switches:
   `spanning-tree mode pvst`
3. Chose the root bridge manually per VLAN, to split the load:

   | VLAN   | Root (primary) | Backup (secondary) |
   |--------|----------------|--------------------|
   | 10, 20 | MLS1           | MLS2               |
   | 30, 99 | MLS2           | MLS1               |

   Commands used: `spanning-tree vlan <list> root primary` and
   `root secondary`. In the running-config they appear as fixed
   priorities (24576 for primary, 28672 for secondary).
4. Enabled PortFast and BPDU Guard on all access ports (Fa0/10-12) of
   SW1, SW2 and SW3:
   `spanning-tree portfast`
   `spanning-tree bpduguard enable`

## Why
- **Redundancy:** with one link per access switch there is no loop, so
  STP has nothing to do. With two links, STP must block one of them.
- **Manual root:** by default the root is the switch with the lowest MAC
  address, which is random and could even be an access switch.
- **One root per VLAN:** if one core is root for every VLAN, all the
  links to the other core stay blocked. Splitting the roots makes each
  uplink forward for half of the VLANs and act as backup for the rest.
- **PortFast:** access ports go to forwarding immediately instead of
  waiting for the STP timers.
- **BPDU Guard:** if a switch is plugged into an access port by mistake,
  the port is shut down (err-disabled) so it cannot affect the topology.

## Results

### Before (default settings)
Every bridge had the default priority 32768, so the lowest MAC address won.

| VLAN              | Root |
|-------------------|------|
| 1, 10, 20, 30, 99 | MLS1 (lowest MAC, `0001.4336.902A`) |

On MLS2, the links to the access switches (Fa0/2, Fa0/4, Fa0/6) were
`Altn BLK`. Half of the links were unused.

| Before: MLS1 | Before: MLS2 |
|--------------|--------------|
| ![MLS1 before](images/stp-before-mls1.png) | ![MLS2 before](images/stp-before-mls2.png) |

### After (manual root per VLAN)

| VLAN | Root | Root priority |
|------|------|---------------|
| 10   | MLS1 | 24586 |
| 20   | MLS1 | 24596 |
| 30   | MLS2 | 24606 |
| 99   | MLS2 | 24675 |

On SW1, the root port and the blocked port are different per VLAN:

| VLAN   | Root port (forwarding) | Blocked port |
|--------|------------------------|--------------|
| 10, 20 | Fa0/1 (to MLS1)        | Fa0/2 (Altn BLK) |
| 30, 99 | Fa0/2 (to MLS2)        | Fa0/1 (Altn BLK) |

So both uplinks are used: VLANs 10 and 20 go through MLS1, VLANs 30 and
99 go through MLS2.

| After: MLS1 | After: MLS2 |
|-------------|-------------|
| ![MLS1 after](images/stp-after-mls1.png) | ![MLS2 after](images/stp-after-mls2.png) |

**SW1 (proof of the load balancing):**

![SW1 after](images/stp-after-sw1.png)

VLAN 1 was left at the default, so MLS1 is still its root.

## Tests

### 1. Failover
- Started a continuous ping from PC1 to PC4 (both in VLAN 10).
- Shut down SW1 Fa0/1, the root port for VLAN 10.
- Result: 5 ping replies were lost (sent 15, received 10), then the
  ping recovered by itself.
- On SW1, Fa0/2 (previously `Altn BLK`) became the new `Root FWD` and the
  root path cost changed from 19 to 38, because the traffic now reaches
  MLS1 through MLS2.

![Failover ping](images/failover-ping.png)
![Failover SW1](images/failover-sw1.png)

The timing comes from Packet Tracer, so it should not be taken as the
behavior of real hardware.

### 2. BPDU Guard
- Connected a new switch (SW4) to SW1 Fa0/13, an access port with
  PortFast and BPDU Guard enabled.
- Result: SW1 received a BPDU on that port and put it in the
  err-disabled state, as expected.
- The test port and SW4 were removed afterwards.

![BPDU Guard](images/bpduguard-errdisable.png)

## Verification Commands
- `show spanning-tree`
- `show spanning-tree vlan <id>`
- `show spanning-tree interface <port> portfast`
- `show running-config interface <port>`

## Device Configs
- [MLS1](configs/MLS1.txt)
- [MLS2](configs/MLS2.txt)
- [SW1](configs/SW1.txt)
- [SW2](configs/SW2.txt)
- [SW3](configs/SW3.txt)

## Limitations
- No router, so there is no inter-VLAN routing in this lab.
- Failover was tested on one uplink (SW1 Fa0/1) only.

## What I Learned
- Without redundancy, STP has no loops to prevent.
- The default root is chosen by lowest MAC address, which is random.
- PVST+ runs one spanning tree per VLAN, so each VLAN can have a
  different root and a different forwarding path.
- A lower priority wins; the VLAN ID is added to the priority.
- When the root port fails, a blocked port takes over automatically.
- BPDU Guard protects access ports from unexpected switches.

## Tools
- Cisco Packet Tracer
