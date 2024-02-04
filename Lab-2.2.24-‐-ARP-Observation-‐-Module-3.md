`Lab 2.2.24 - ARP Observation - Module 3`
In this lab, we used a VM to ping our default gateway and view the ARP. We used Wireshark within our VM to capture this. We also tried to ping Google but only got a reply from our default gateway/router because that was the first and last hop on the pings route to Google and anything past that is not on our LAN. 


`To remember:`
- section out ARP replies by using "arp" in filter
- spanning-tree helps to prevent broadcast storms
- to dump arp cmd prompt "arp -d"
- check arp "arp -a"

Optional, If you have administrator access to a Windows 10 system, can you figure out how to install wireshark, dump your arp cache, and capture the associated arp traffic to and from your default gateway? 

Yep! I did that during this lab all on the VM!
