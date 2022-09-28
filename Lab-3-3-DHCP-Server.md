This lab was using a packet tracer file to get a dhcp server and use it to assign ips to end devices
# Helpful commands and tips
- Service tab - enable DHCP
- serverPool is where you configure the number of ips in each pool
- use subnet table to configure the proper start addresses and subnet masks, gate way is the router address for proper vlan in subnet table
- 'serverPool' is default pool and cant be removed, used for VLAN1 in this situation
- multi layer switch act as routers for vlans 
- DHCP requests cant get past a router without helper address

inside of an interface vlan ### (config-if): 

 'ip helper-address _ip of dhcp server_' 

REPEAT FOR EVERY VLAN 