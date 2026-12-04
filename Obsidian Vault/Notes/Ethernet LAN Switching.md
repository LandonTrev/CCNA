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

### MAC Addresses
 - 6 byte (48-bit) physical address assigned to the device when it is made.
 - AKA Burned In Address (BIA)
 - Is globally unique
 - The first 3 bytes are the OUI (Organizationally Unique Identifier), which is assigned to the company making the device.
 - The last 3 bytes are unique to the device itself
 - Written as 12 hexadecimal characters
#### Decimal
Uses 10 possible digits (0-9)

#### Hexadecimal
Uses 16 possible digits:
![379](../Images/Pasted%20image%2020261113135547.png)

### Working Example

![662](../Images/Pasted%20image%2020261113135802.png)

**Unicast Frame:** A frame destined for a single target

In this situation PC1 is attempting to send a frame to PC2. The PC will first send a unicast frame to the switch where it will mark the source MAC address in its mac address table **(how switches dynamically learn where each device on the network is)**. Now the tricky piece. The switch does not know who has the destination MAC as it is not in its table so it will send a flood out of every port on the switch besides the port the frame came in on. PC3 will drop the packet and PC2 will receive the packet and process it normally up the OSI stack.

**Unknown Unicast Frame = FLOOD:** A frame with a destination MAC unknown to the switch. This prompts the need to flood the frame to all the ports on the switch. If they arrive at the incorrect device the packet will be dropped. If at the correct MAC, the PC will receive the packet and process it normally.

> If no reply is sent from PC2 then the MAC address will not be stored in the table. An address is only stored when traffic is transmitted from a particular MAC or device.


**Known Unicast Frame:** A frame that is directly forwarded to the destination MAC due to it already being listed in the switches MAC address table.


> **NOTE:** On Cisco switches dynamically learned MAC addresses are removed from The MAC Address table after 5 minutes of inactivity.


### Another Example
![481](../Images/Pasted%20image%2020261117174214.png)

**PC1 -> PC 3**
- MAC address of PC1 is learned by SW1 when it forwards the frame.
- Now the destination address is unknown *(unknown unicast frame)*, so the frame is flooded out every interface on the switch. 
- SW2 now receives the flood from PC1 over the F0/3 interface, which prompts an update in its table (.0001 MAC, F0/3). *Note: Although PC1 is connect to SW1 over F0/1, SW2 reaches SW1 over the F0/3 interface
- Will continue to flood out the rest of the interfaces associated with SW2.
- Will be dropped by every other device except for PC3, the one with the destination .0003.
- If it reply's and reaches SW2, PC3 will now be added to the MAC address table on interface F0/1. 
- SW2 knows that to reach the destination address the frame must be forwarded over the F0/3 interface. 
- SW1 will list PC3's mac and interface F0/3 once the frame arrives. 
- Finally SW1 knows the route to the destination MAC is over F0/1 where it will reach PC1.

### QUIZ

1. Which field of an Ethernet frame provides receiver clock synchronization?

==🔵**a) Preamble**== (The preamble is a series of 1's and 0s (7 bytes of 10101010) which allows the receiving device to synchronize its receive clock.
b) SFD (The Start Frame Delimiter, signifies the end of the Preamble)
c) Type (indicates type of packet encapsulated within the Frame)
d) FCS (used to detect errors that occurred during transmission)

2. How long is the physical address of a network device?

a) 32 bytes
b) 32 bits
c) 48 bytes
==🔵d) 48 bits== (A MAC address is 48 bits or 6 bytes long)

3. What is the OUI of this MAC address? E8BA.7011.2874

a) E8BA
==🔵b) E8BA.70==
c) 7011
d) E8BA.7011

> The OUI is the (Organizationally Unique Identifier) which is assigned to the company making the device. It is made up of the first half 3 bytes or 24 bits of a MAC address. Their are 6 bytes and 12 hexadecimal characters in a MAC address or a total of 48 bits. If we are only looking at the first 3 bytes of a MAC address this would be equivalent to the first 6 characters in the MAC.

4. Which field of an Ethernet frame does a switch use to populate its MAC address table?

a) Preamble
b) Length
==🔵c) Source MAC==
d) Destination MAC

> A switch uses the Source MAC Address field to populate its MAC address table. It associates the source MAC with the interface on which the frame was received. This allows the switch to learn how to reach other devices on the network. 

5. What kind of frame does a switch flood out of all interfaces except the one it was received on?

==🔵a) Unknown unicast==
b) Known unicast
c) Allcast

















