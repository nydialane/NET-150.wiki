Lab 9.2 - 3.26.24 - Static Routing Part 2 - Module 9

In this lab, I created a subnetting chart that I would later use to build a network that works off static routing. I subnetted for a variety of hosts needed and implemented that into the packet tracer network that I built off the photo. I didn't have any errors or difficulties during this lab because I think I have a good grasp on subnetting and what commands are needed to do static route. 

`to remember:`

to add routes statically:

go to CLI
type 'enable'
type 'config terminal'
type 'ip route (the network address of side) (subnet of that network address) (port-to-port net id)'
Example: 'R2(config)#ip route 192.168.10.0 255.255.255.0 10.10.20.1'

think from the perspective of the router you're configuring and act as if you only know what it does and that's how you find which networks you need to add to the routes to advertise.