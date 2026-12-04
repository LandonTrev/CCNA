
### Ethernet Frame

![546](../Images/Pasted%20image%2020261118213608.png)

- The Preamble + SFD is usually not considered part of the Ethernet header
- Therefore the size of the Ethernet Header + Trailer is 18 bytes (6+6+2+4)
- The minimum size for an Ethernet frame (Header + Payload [PACKET] + Trailer) is 64 bytes. 
- 64 -18 bytes = 46 bytes
- Therefore the minimum payload size is 46 bytes
- If the payload is less than 46 bytes, padding bytes are added.

### Example
- Using Gigabit ethernet interfaces
- MAC Addresses are now realistic (OUI is the same on all PC's)
![700](../Images/Pasted%20image%2020261118214948.png)


The network here is 192.168.1.0/24

#### ARP
- ARP stands for Address Resolution Protocol
- ARP is used to discover the Layer 2 address (MAC address) of a known Layer 3 address (IP address)
- Consists of two messages:
	- ARP Request
	- ARP Reply

- ARP Request is a broadcast = sent to all hosts on the network 
- ARP Reply is unicast =  sent only to one host (the host that sent the request)

**EtherType values to remember:**

|Protocol|EtherType|
|---|---|
|IPv4|0x0800|
|IPv6|0x86DD|
|ARP|0x0806|

(The `0x` just means it’s hexadecimal.)

Quick hex refresher: one hex digit is 4 bits, so two hex digits make 1 byte. Twenty 0s in a Wireshark capture means 10 bytes of padding.

### IP and MAC working together

When one PC sends data to another, the frame carries more than source and destination MAC addresses. Inside it is an **IP packet with its own source and destination IP addresses**.

The catch is that users type in an **IP address**, not a MAC address. Switches are Layer 2 devices, so they forward based on MAC addresses. Before PC1 can send anything to PC3, it has to work out PC3’s MAC address on its own. ARP is how it does that.

### ARP (Address Resolution Protocol)

ARP **finds the Layer 2 (MAC) address that goes with a known Layer 3 (IP) address.**

It uses two messages:

1. **ARP Request**: sent by the device that needs the MAC address. It’s a **broadcast** with destination MAC `FFFF.FFFF.FFFF`, because the sender doesn’t know who to address it to yet.
2. **ARP Reply**: sent back by the device that owns the IP. It’s **unicast**, because the request included the sender’s MAC as its source address, so the replier knows exactly where to send it.

#### Walkthrough (PC1 → PC3)

1. PC1 sends an ARP request as a broadcast.
2. SW1 learns PC1’s MAC on G0/0 (a **dynamic** entry), then floods the frame out every port except the one it came in on.
3. PC2 sees that the destination IP isn’t its own and **ignores it**.
4. SW2 learns PC1’s MAC on G0/2 and floods the frame out G0/0 and G0/1.
5. PC4 ignores it. PC3 sees that the IP matches its own and **sends an ARP reply**.
6. SW2 learns PC3’s MAC on G0/0. The reply is a **known unicast** frame, so SW2 forwards it out G0/2 only, with no flooding.
7. SW1 forwards it out G0/0 to PC1.
8. PC1 adds PC3 to its **ARP table**.

In Wireshark, the ARP request reads like _“Who has 192.168.1.3? Tell 192.168.1.1”_ and the reply reads like _“192.168.1.3 is at 0c2f.b06a.3900.”_

#### Viewing the ARP table

- **Windows / macOS / Linux:** `arp -a`
    - Columns: **Internet Address, Physical Address, Type**
    - **Static** means a default entry that wasn’t learned through ARP.
    - **Dynamic** means it was learned with an ARP request and reply.
- **Cisco IOS:** `show arp` (privileged EXEC)

### Ping

Ping is a utility for **testing reachability** between two devices. It also measures **round-trip time**.

It also uses two messages:

- **ICMP Echo Request**
- **ICMP Echo Reply**

Unlike an ARP request, the echo request is **unicast**, not broadcast. That means the sender needs the destination MAC first, which is why ARP has to happen before the ping.

**Ping in Cisco IOS:**

- `ping 192.168.1.3`
- By default it sends **5 echo requests of 100 bytes each**.
- `!` means success and `.` means failure.
- You can change the size with `ping 192.168.1.3 size 36`.

**Why the first ping often fails:** the PC is still doing ARP to learn the MAC address, and that first ping times out in the meantime. That’s how you end up with `.!!!!` and an 80% success rate.

### MAC address table on a Cisco switch

Command: `show mac address-table`  
(Older IOS versions use `show mac-address-table` with the extra hyphen.)

It has four columns:

| Field           | Meaning                                                             |
| --------------- | ------------------------------------------------------------------- |
| **Vlan**        | Virtual LAN. The default is 1 (VLANs get covered later)             |
| **Mac Address** | The learned MAC                                                     |
| **Type**        | DYNAMIC when learned automatically, STATIC when configured manually |
| **Ports**       | The interface it was learned on                                     |

**Aging:** if a switch hears nothing from a dynamic MAC for **5 minutes**, it drops the entry.

#### Clearing the table manually

| Command                                           | What it does                                            |
| ------------------------------------------------- | ------------------------------------------------------- |
| `clear mac address-table dynamic`                 | Clears **all** dynamic entries                          |
| `clear mac address-table dynamic address <mac>`   | Clears **one specific** MAC                             |
| `clear mac address-table dynamic interface <int>` | Clears every dynamic entry learned on **one interface** |

Watch the hyphen: it’s **mac address-table**, with a space after “mac” and a hyphen before “table.” The quiz tests this.

### Which frames get flooded?

A switch sends **broadcast** and **unknown unicast** frames out every interface except the one they arrived on. **Known unicast** frames go out only the port listed in the MAC table.

### Side note: GNS3 vs Packet Tracer

- **Packet Tracer** is a _simulator_. It imitates how a network behaves, and it’s free.
- **GNS3** is an _emulator_ that runs real Cisco IOS. GNS3 itself is free, but you have to supply your own IOS images. It also integrates with Wireshark for packet captures.

### Quick recap

- Min Ethernet payload is 46 bytes, and anything smaller gets zero padding.
- ARP request is broadcast and ARP reply is unicast. ARP maps an IP to a MAC.
- Ping uses ICMP echo request and reply, both unicast.
- `show mac address-table` shows Vlan, Mac Address, Type, and Ports.
- Dynamic entries age out after 5 minutes, and `clear mac address-table dynamic` clears them by hand.

### Quiz

![](../Images/Pasted%20image%2020261203161256.png)

B. They are padding bytes, The ping sent was 36 bytes but the minimum ethernet payload size is 46 bytes.

![565](../Images/Pasted%20image%2020261203161456.png)

A. ARP request. The request message is used to learn layer 2 MAC of a host. Since layer 2 is not known the message has to be broadcast to all hosts on the local network. 

![](../Images/Pasted%20image%2020261203162121.png)


![](../Images/Pasted%20image%2020261203163908.png)