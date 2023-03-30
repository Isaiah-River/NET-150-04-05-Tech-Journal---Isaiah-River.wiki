For today's lab we worked a bit more with static and RIP networks, taking a template network and setting up static and RIP routes. After I was able to ping between pc's 1-3 we then set up a VLAN on the last computer. The following process shows how I was able to configure the switch to support VLAN:
int FastEthernet0/1.10
encapsulate dot1q 10
ip address 90.0.0.2 255.0.0.0
exit
In the example of this lab, I used the VLAN 10, and named it Isaiah, and then I used VLAN 20 and named it River.
