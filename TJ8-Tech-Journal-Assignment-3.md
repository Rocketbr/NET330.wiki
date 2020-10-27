# TJ8-Tech Journal Assignment 3

This Tech Journal is for the process of lab 8-1 and 8-2 in NET 330.

## Tech Journal Entry for LAB 8-1
To start it is important to do the initial configurations for all the IP addresses for each port. Make sure they all have the correct IP and are not overlapping each other. Next make sure that User-Laptop and Data Center Laptop are set to be on a vlan which can be configured to the port they are connected to on the multilayer switch. From here on its about the use of OSPF on each of the routers. Start by enabling "ip routing" on the switch. Next set the interface for each Vlan like ``interface vlan 5`` then ``ip address 172.16.5.1 255.255.255.0``. Do this for each of the Vlans. Now comes the OSPF. Starting on the multilayer switch said ``network 172.16.5.0 0.0.0.255 area 0`` Do this for each of the IPs neighboring the switch/router. To make sure it works, if BTV wants to send data to MTL they must have the same info inside each. ``network 172.16.0.0 0.0.0.3 area 0``

## Tech Journal Entry for LAB 8-2
Once BTV is setup with the OSPF you can simply open up config for the router and use  "default-information originate" then ``redistribute ospf 1``. This should send the files from BTV to the other routes making it easy to ping from one router to the next. 