How data moves between switches and the end hosts connected to them.

First we will review the first two layers:
### OSI Model - Physical Layer (L1)

- Is responsible for sending and receiving bits as electrical, optical, or radio signals over the medium.
- Defines things like cables, connector, signal levels, and link speeds.
	Examples: 
	- Copper UTP Cables, fiber-optic cables, Wi-Fi radios and antennas, network interface cards (NICs).

### OSI Model - Data Link Layer (L2)

- Provides node-to-node connectivity and data transfer on a local network(PC to Switch, Switch to Router, Router to Router)
	- A hop is one step along the path between two devices:
		- From one router or host, to the next router or host in the path.
	- Switches don't count: a switch just extends the local network, allowing multiple devices to connect.

- Uses MAC (Media Access Control) addresses to identify interfaces.
	- PC1 sends message to the MAC of R1's G1 interface (NIC).
	- R1 sends the message to the MAC of R2's G1 interface (NIC).
	- R2 sends the message to the MAC of SRV1's interface (NIC).

- Protocol's at this layer include: 
	- Ethernet (IEEE 802.3)
	- Wi-Fi (IEEE 802.11)

### LANs
**There are different ways of defining a LAN:** 
Typically it is defined as a network contained in a relatively small area.

> **Note:** Multiple switches don't necessarily mean multiple LANs. If two switches are connected to one another while one is connected to the router they form a single LAN. If you needed to expand the existing LAN adding an extra switch may be useful. On the flip side, if switches were not connected to one another and had a cable running directly to the router; these form separate LANs 


### OSI Model - PDUs

Encapsulation process as data prepares to be sent over the network:

![471](../Images/Pasted%20image%2020261113124454.png)


**Data**: Data prepared by the upper levels of the OSI Model

**Data + L4 Header** = **Segment**

**Data + L4 Header + L3 Header = Packet**

**L2 Trailer + Data + L4 Header + L3 Header + L2 Header = Frame**

These different stages of preparing data to be forwarded are called **PDUs (Protocol Data Units)**


### Ethernet Frame

Ethernet frame encapsulating the packet with a header and trailer

![462](../Images/Pasted%20image%2020261113125122.png)

#### **Header**
**Preamble:** 
- Length: 7 bytes
- Alternating 1's and 0's
- 10101010 * 7
- Allows devices to synchronize their receiver clocks. 

**SFD:**
- Start Frame Delimiter
- Length: 1 Byte (8 Bits)
- 10101011
- Marks the end of the preamble and the rest of the frame.

**Destination + Source:**
- Indicate the devices sending and receiving the frame
- Consists of the destination and source `Mac Adress`
- MAC = Media Access Control
- = 6 byte (48-bit) address of the physical device

**Type AKA Length:** 
**Type/Length:**
- 2 byte (16-bit) field
- A value of 1500 or less in this field indicates the LENGTH of the encapsulated packet(in bytes) 
- A value of 1536 or greater in this field indicates the TYPE of the encapsulated packet (IPv4, IPV6), and the length is determined via other methods. 

IPv4 = 0x0800 (hexadecimal)
(2048 in decimal)

#### **Trailer**
**FCS**
- Frame Check Sequence
- 4 bytes (32 bits) in length
- Detects corrupted data by running a CRC algorithm over the received data
- CRC = Cyclic Redundancy Check
