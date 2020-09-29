This page is about how to setup a DHCP server along with any important information about Lab 4-1.

In order to setup a DHCP server you must first have your IP ranges set on the router itself. Also if you want to DHCP server to function you must add the following code to each line for each vlan on the router: ip helper-address (your dhcp server ip here). So in this example it would look like: ip helper-address 10.12.7.3.

To add server pools you click the tab for services on the server and the click the option for DHCP. Set the pool name to be the same as your vlan then add its default gateway, dns server, start IP (x.x.x.0), subnet mask, and max number of users. Once that is complete click save to continue forward. You will have to add the server pool for the default vlan 1 or else your routing my not work. 

When working on Lab 4-1 I had the problem where my dhcp would not correctly assign the ip. Turns out I forgot to add the IP helper address to the vlan interface so the router did not know where to get the ip. 