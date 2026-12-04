**Note:** There is no lab for Day 5 Ethernet LAN Switching Part 1. This lab encompasses the information in both Day 5 and Day 6 lectures

![](../Images/Pasted%20image%2020261203175757.png)

1. Since both switches have an empty MAC address table and PC's have an empty ARP table the first step is an ARP request. PC1 will have to ARP for PC3 to receive its MAC address. PC3 will then reply (ARP reply) back to PC1 with its L2 address. All devices will receive the broadcast except PC1 in this case, but only the device with the desired IP address will answer. Now that the L2 address is known an ICMP echo request can be sent to PC3 via a unicast frame. PC3 will then send the ICMP echo reply communicating that the two devices can reach one another on the network.

2. Analyzing the movement of the frames as they moved across the network for both ARP and ICMP was useful in understanding the steps in the process and what layers these were acting on. The PC's can all reach each one another via ping and the simulation mode showed us what was happening between the two.

3. MAC addresses were learned via ARP and stored on each device after the ARP reply is received. Switches learn MAC address as they receive traffic over a particular interface from a specific address. 

4. After enabling User Exec Mode with the `en` command on the switch. We were able to use the command `show mac address-table` and to clear the mac addresses we used `clear mac address-table dynamic`. To go further to view the arp table of devices the command is `arp -a`. To clear a devices arp cache `arp -d` can be used.

***QUESTIONS 4-5 are combined into question 4***

### Summary

These videos are a god send right now and specifically in this video is where things started to click. I now better understand the OSI layers in relation to how and why packets/frames are being sent. '

When PC1 pinged PC3, PC1 built the ICMP packet first but couldn't send it until it knew PC3's MAC address. It sent an ARP request as a broadcast (FFFF.FFFF.FFFF), which both switches flooded to every PC. Only PC3 replied, because the target IP matched its own, and the reply went back as a unicast. Along the way, both switches learned the source MACs and which ports they came in on. After that, the ping itself went straight from PC1 to PC3 with no flooding.

One thing that tripped me up was a frame that looked like a broadcast but was really an unknown unicast flood. The destination MAC was PC3's, but the switch didn't have it in its table yet, so it sent the frame out every port. PC2 and PC4 just dropped it.

Encapsulation happens as data goes down the layers on the way out, and decapsulation happens as it goes up the layers on the way in. Each header has its own addresses and a field that says what's inside: MAC + EtherType at L2, IP + Protocol at L3, ports at L4. Switches only read the L2 header. Routers rebuild the frame at every hop, so MACs change but IPs stay the same end to end.

Commands used: `show mac address-table` to see what each switch learned, and `clear mac address-table dynamic` to wipe it. On the PCs, `arp -a` shows the ARP cache.