`Lab 1.26.24 ‐ Module 2`

In this lab, I looked at the process of pinging the router from my host computer as well as websites that are far from the land. I did this by using a command prompt and running WireShark to capture those pings. 

`Things to remember:`
- Just press the up arrow in cmd to copy the last prompt
- prefix with ping
- WireShark you can search and you should do ICMP (internet control messaging protocol) when you want to find information with pinging and MAC Addressing. 

Questions:

`What is a MAC address and what are its components?`
Media Access Control Panel. A MAC address starts with the block/vendor ID or the OUI which was given by the manufacture. 

`How to get a MAC address.`
Use command prompt ipconfig /all and go to Ethernet adapter Ethernet section. And the physical address will be the MAC address. 

`What is Wireshark and how to use it. `
Network Packet Analyzer. You can use it to track the ping and MAC address of the host computer as well as the router it is pinging. 

`How to find a protocol in Whireshark.`
search bar and use icmp