In this network we have the following connected together:
- Server
- PC
- x2 Switches
- x2 Routers

The labels "G0/x, F0/x" indicate the network interfaces used to connect the devices.

"G" in these terms means Gigabit ethernet which operates at 1 Gbps

"F" in these terms means FastEthernet which operates at a network speed of 100 Mbps

The network address labeled at the top of the packet tracer lab are used to connect different networks. Here there are two displayed. The one on the left includes every node until the second router.

These are all in a single network or subnet. You can even see .100 labeled for SRV1 indicated that is its address "192.168.1.100" and the .1 on the router "192.168.1.1".

The second subnet includes the two network interfaces on the routers.

### Simulation Mode

**STP (from SW2)**

- L2 protocol, only L2 + L1 info
- L2 header = IEEE 802.3, so Ethernet
- shows device encapsulating PDU into an Ethernet frame
- L1 info = interfaces it goes out of (physical ports are L1)

**OSPF (from R1)**

- L3 protocol, finds best paths to networks
- has L3, L2, L1 info
- L3 header has src/dst IP

**DHCP (from PC1)**

- L7 protocol, gets IP automatically
- generated it w/ `ipconfig /release` then `ipconfig /renew` (Desktop → Command Prompt)
- shows L7, L4, L3, L2, L1, but no L5/L6
    - TCP/IP model folds 5/6/7 into one application layer
- L4 = PDU encapsulated into a UDP segment (L4 PDU = segment)

















