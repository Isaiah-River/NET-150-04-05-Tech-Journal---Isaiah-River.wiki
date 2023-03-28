For today's lab we familiarized ourselves with DHCP and DNS servers. We created a basic network with a DNS server and a web server on a separate router from the PCs. After configuring the basics of the router/servers, we went into the DNS server, and under services we went to DNS and put in a name and the IP of our webserver. Afterwards I had to set up DHCP on my router connected to the computers. I did this by using the commands:
Router(config)#ip dhcp pool MY_LAN
Router(dhcp-config)#network 30.0.0.0 255.0.0.0
Router(dhcp-config)#default-router 30.0.0.1
Router(dhcp-config)#dns-server 10.0.0.2
After this I had to simply turn on DHCP on each of the computers which automatically assigned them IP addresses, subnet masks, and default gateways.