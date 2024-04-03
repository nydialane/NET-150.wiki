Lab 11/1 - 4.3.24 - VLANs on Packet Tracer

In this lab, I used a prebuilt packet tracer lab file that had the setup for a VLAN. There were 3 floors that all had one PC from ENG, MKT, and ACT. I had to configure (for the first time) the switches to make their serial ports associated with a certain VLAN. Overall this lab wasn't too difficult but it was only an introduction to the subject of VLANs. 

`To remember: `

_**Creating a VLAN:**_

* open up the switch's interface
* config tab
* under the bold main tab "switching" there is "VLAN Database"
* you will see a spot to type the VLAN number and name
* name can be anything you want (try to keep them all capital)
* number is in decimal
* click add once it is filled out

_**Configuring VLANs:**_

* open up the switch's interface
* config tab
* choose the port you would like to configure under the "interface" main tab
* next to 'VLAN' you will see a drop-down
* chose the VLAN you would like the port to be a part of

_**Making a trunk (used between switches)(serial):**_

* open up the switch's interface
* config tab
* choose the port you would like to configure under the "interface" main tab
* there will be a little drop down to the left of 'VLAN' that should currently say 'access'
* click that and change it to trunk
* next to 'VLAN' you will see a drop-down
* chose the VLANs you would like to be a part of the switch-to-switch connection

_**Router on a Stick (ROAS):**_

A technique to connect a router with a single physical link to a switch and perform IP routing between VLANs. From the switch's perspective, this physical link is configured as a trunk port allowing all VLANs that are going to be routed.