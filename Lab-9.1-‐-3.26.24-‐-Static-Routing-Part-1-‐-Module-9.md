Lab 9.1 - 3.26.24 - Static Routing Part 1 - Module 9

In this lab, I used a previously set-up packet tracer file. I added static routes between routers that advertised the networks that aren't directly connected to the router being configured. This allowed me to ping computers from different sides of the networks.

`To remember:`

to add routes statically:
* go to CLI
* type 'enable'
* type 'config terminal'
* type 'ip route (the network address of side) (subnet of that network address) (port-to-port net id)'
* Example: 'R2(config)#ip route 192.168.10.0 255.255.255.0 10.10.20.1'

to see the routes currently set-up in a router:
* go to CLI
* make sure you're out of config mode by typing 'exit'
* type 'show ip route'
* c means it's directly connected
* s means statically connected
* shows the info we put in when making the static route