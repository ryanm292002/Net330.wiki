Study VLSM table, understanding how to separate/ make subnets based on number of hosts

# Helpful commands and tips
Commands for configuring cisco CLI: 'en' to enable or get in the # mode, 'config t' to get into config mode.

Knowing what mode you are in is easy to see as its lined up next to the device name on the far left where you type inputs, its also easy to overlook what mode you are in. 

- (config)interface range FastEthernet 0/x-y (let's you configure multiple ports at one time)
- (config-if-range)switchport access vlan x (defines the vlan for all ports in the range)
- (config)ip routing (turns on routing on multilayer switches)
- (config)interface vlan 100 (brings you into vlan interface config mode)
- (config-if)ip address 10.25.100.1 255.255.255.0 (set the ip address of 10.25.100.1 for vlan 100 on a routing switch)
- (config-if) switchport mode access (or trunk, also have to be in a certain port)

Make sure you are using the correct assigned ports based on what VLAN the device is in, I just connected the devices based in numberical order so I started with Facstaff01 and assigned it the first port (Fastethernet 0/1) instead of using 0/4 which was a proper port on the 100 vlan, that caused some initial problems


