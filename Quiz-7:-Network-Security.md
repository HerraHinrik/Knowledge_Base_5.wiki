<h3>1. Your target range is `192.168.50.0/24`. Treating its first and last addresses as the network and broadcast addresses, how many are left for hosts? </h3>
Answer: 254
<h3>2. Why does ARP poisoning succeed against a switched network? </h3>
Answer: A host believes an ARP reply it never asked for.
<h3>3. Which control keeps an unknown device off a wall socket in the first place?<h3>
Answer: 802.1X: the port authenticates the device.
<h3>4. A "BadUSB" attack (such as a Rubber Ducky) bypasses firewall restrictions and antivirus checks by identifying itself to the Operating System as which type of device? </h3>
Answer: A Human Interface Device (Keyboard).
<h3>5. In a BGP Hijacking attack, how does an attacker convince global routers to send traffic to them instead of the legitimate victim? </h3>
Answer: By announcing a more specific prefix than the victim holds.
<h3>6. Why does a SYN flood exhaust a server rather than merely annoy it? </h3>
Answer: The server keeps state for every half-open connection.
<h3>7. If you are configuring a standard Packet Filtering Firewall, which of the following pieces of information can you use to create a rule? </h3>
Answer: The Destination Port Number. & The Transport Protocol (TCP, UDP, or ICMP). & The Source IP Address.
<h3>8. An administrator argues that because their network uses Network Address Translation (NAT), it is immune to malware infections. Is that assumption correct? </h3>
Answer: No, because NAT only rewrites addresses; it inspects nothing.
<h3>9. A resolver answers `bank.example` with an address the attacker chose. Why is that possible? </h3> 
Answer: DNS answers carry no authentication: whoever answers first is believed.
<h3>10. Why is it possible for a malicious actor to send an email that looks like it came from a trusted CEO (ceo@company.com) without needing to hack the CEO's account? </h3>
Answer: SMTP does not check that the sender may use the domain in `From:`.