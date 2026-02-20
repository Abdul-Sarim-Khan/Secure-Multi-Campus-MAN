This project implements a mesh/ring architecture to connect the Main, North, Gulshan, and Airport campuses.  Key technical implementations include:

- Dynamic Routing: OSPF Area 0 configuration for intelligent path selection. 

- Network Security: Extended Access Control Lists (ACLs) to isolate student traffic from administrative segments and central servers.

- Advanced Switching: Implementation of Switched Virtual Interfaces (SVIs) for efficient inter-VLAN routing. 

- Fault Tolerance: Distributed DHCP services with DHCP Relay (ip helper-address) to ensure local connectivity during WAN failures.
