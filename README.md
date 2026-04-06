Network Fundamentals: Layer 2 & Ethernet Analysis
Project Objective
The goal of this lab was to move beyond theoretical concepts and observe how a Local Area Network (LAN) actually handles data. I used a combination of simulation (Cisco Packet Tracer) and real-world tools (Wireshark) to analyze Ethernet Frames and MAC Address Learning.

Tools & Environment
Cisco Packet Tracer: Used to build a virtual topology (Switch, PCs, and Server) to observe internal switch logic.

Wireshark: Used to capture live production traffic on my host machine to see how my real network hardware communicates.

VS Code: Used for documentation and managing this GitHub repository.

 Key Observations
1. The Switch Learning Process
During the initial communication, I observed the switch perform Unknown Unicast Flooding. Because its MAC address table was empty, it sent the frame to all ports. I specifically noticed:

Rejection: PC1 received the frame but rejected it (indicated by a Red Cross) because the destination MAC address did not match its own hardware ID.

Learning: Once the Server replied, the switch dynamically updated its MAC Address Table.

2. MAC Address Table Verification
I used the Cisco IOS command show mac address-table to verify that the switch had successfully mapped the end devices to their physical ports:

Fa0/1: Mapped to PC0

Fa0/3: Mapped to the Server
This proves how the switch moves from shouting to everyone to sending unicast messages directly to the target.

3. Real-World ICMPv6 Capture
Using Wireshark, I captured live ICMPv6 (Neighbor Advertisement) packets.

Encapsulation: Verified the Ethernet II header.

Protocol Identification: Observed the Type Field 0x86dd, confirming the traffic was IPv6.

Security Best Practice: All physical hardware IDs (MACs) and unique IPv6 identifiers in the screenshots have been redacted to follow industry data privacy standards.

Skills Demonstrated
Layer 2 Logic: Understanding the difference between a Hub (broadcasting) and a Switch (filtering/forwarding).

Traffic Analysis: Identifying protocols within a live packet capture.

Security Hygiene: Redacting sensitive network information before public disclosure.

Network Documentation: Using Markdown and Git for technical portfolio management.
