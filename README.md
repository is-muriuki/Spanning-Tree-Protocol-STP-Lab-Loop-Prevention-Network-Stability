# Spanning-Tree-Protocol-STP-Lab-Loop-Prevention-Network-Stability
This project explores the implementation of Spanning Tree Protocol (STP) in a multi-switch environment, focusing on root bridge election, port roles, and loop prevention. It includes practical configurations, topology visualization, and verification outputs to demonstrate how STP ensures a stable and loop-free Layer 2 network.
# what is stp 
Spanning Tree Protocol (STP) is used to prevent switching loops in a Layer 2 network. It does this by blocking redundant paths while still keeping them available as backup links.
## configurations
   ### sw1
   enable
configure terminal
spanning-tree mode pvst
spanning-tree vlan 1 priority 4096
  ### sw2
  enable
configure terminal
spanning-tree mode pvst
### verifications commands
show spanning-tree
show spanning-tree vlan 10


#### Key concepts learned
- Root Bridge election
- Port roles (Root Port, Designated Port, Blocking Port)
- BPDU (Bridge Protocol Data Units)
- STP convergence

### conclusion
STP helps avoid broadcast storms and ensures network stability by disabling redundant paths.
