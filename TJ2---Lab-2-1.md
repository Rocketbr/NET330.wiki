This is the tech journal entry for the Lab 2-1 assignment. The following information should cover the required deliverable. 

***

To begin, lets start with the commands used in order to enable and configure the cisco Switch and Routers:






***
**Interface IPs and ranges:**

10.12.0.0/16

| VLAN | VLAN_NAME | Hosts Needed | Network | Netmask | Router Address |
| --- | --- | --- | --- | ---| ---|
| 1 | Management | 250 | 10.12.10.0 | /24 255.255.255.0 | 10.12.10.1 10.12.10.1 - 10.12.10.254 |
| 100 | FacStaff | 200 | 10.12.11.0| /24 255.255.255.0 | 10.12.11.1 10.12.11.1 - 10.12.11.254 |
| 110 | Student | 450 | 10.12.8.0 | /23 255.255.254.0 | 10.12.8.1 10.12.8.1 - 10.12.9.254 |
| 130 | Lab1 | 35 | 10.12.12.0 | /26 255.255.255.192 | 10.12.12.1 10.12.12.1 - 10.12.12.62 |
|140 | StuLab2 | 35 | 10.12.12.64 | /26 255.255.255.192 | 10.12.12.65 10.12.12.65 - 10.12.12.126 |
| 200 | StuWireless | 900 | 10.12.0.0 | /22 255.255.252.0 | 10.12.0.1 10.12.0.1 - 10.12.4.254 |
|210 | FSWireless | 650 | 10.12.4.0 | /22 255.255.252.0 | 10.12.4.1 10.12.4.1 - 10.12.8.254 |


All edge switches were assigned VLAN 100 (FacStaff) on ports 4-12.
 
All edge switches were assigned VLAN 110 (Student) on ports 13-20.

East-edge-02 was assigned vlan 130 ports 21-24 while West-edge-02 was assigned vlan 140 for ports 21-24.

A faster way to set the ports for the switches was to use the following:

`(config)interface range FastEthernet 0/x-y (let's you configure multiple ports at one time)
(config-if-range)switchport access vlan x (defines the vlan for all ports in the range)`

On each of the switches fast ethernet 0/1 and 0/2 were set to trunk so that all vlans can pass through. From there East-edge-01 and East-edge-02 were plugged into east-core switch, while West-edge-01 and West-edge-02 were connected to the west core switch.

East-core-switch was used as the routing for the network. Using the following commands with the respective vlan and ip address created the gateway for the vlans.

`(config)ip routing (turns on routing on multilayer switches)
(config)interface vlan 100 (brings you into vlan interface config mode)
(config-if)ip address 10.25.100.1 255.255.255.0 (set the ip address of 10.25.100.1 for vlan 100 on a routing switch)`

All that remained was connecting East core to west core. Setting both core switches GigabitEthernet0/1 to trunk support and connecting them together brought the full network together.


