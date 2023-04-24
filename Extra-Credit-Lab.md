For today's lab we created a network with a firewall. After building the network, we started by configuring the firewall. First we added a hostname using # hostname ASA. After this we set a password using # enable password MyPassword. We then configured the inside and outsides of the firewall. To configure the outside we used the following commands:
# int g1/1 
# ip address 10.1.1.1 255.255.255.252
# nameif outside
# security-level 0
# no shut
After this we configured the inside of the firewall using the following commands:
# int g1/2
# ip address 192.168.1.1 255.255.255.0
# nameif inside
# security-level 100
# no shut
We then verified the our configuration worked using the command 
# show int ip brief 
We then had to configure the DHCP for the inside of the firewall. 
# dhcp address 192.168.1.10-192.168.1.20 inside
# dhcp dns 8.8.8.8
# dhcpd option 3 ip 192.168.1.1
# dhcpd enable inside
After configuring the DHCP we were able to go to each PC and retrieve IP addresses through DHCP. We then had to tell the firewall where to route things with the command:
# route outside 0.0.0.0 0.0.0.0 10.1.1.2
We then had to configure the NAT on the firewall so that the PCs would be able to reach the firewall. We started by creating an object network:
# conf t
# object network INSIDE-NET
# subnet 192.168.1.0 255.255.255.0
# nat (inside,outside) dynamic interface
# exit
After all this configuration, we finally needed to configure the firewall to allow ICMP requests through. In order to do this we had to use a string of commands: 
# conf t
# class-map inspection_default
# match default-inspection-traffic
# exit
# policy-map global_policy
# class inspection_default
# inspect icmp
# exit
# service-policy global_policy global
I initially had an issue setting this up where I was being told that the network was already using various policies. In order to resolve this I had to use: 
# no service-policy global_policy global
# service-policy global_policy global
This effectively cleared the previously set policy and replaced it again. After this I was successfully able to ping the server from the various PCs.
