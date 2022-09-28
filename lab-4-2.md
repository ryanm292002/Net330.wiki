Lab was basically a mix of previous labs, adding a DHCP and DNS server to a couple of different vlans. 

**Configure ports to be on vlan:**

`(config)interface range FastEthernet 0/x-y` (let's you configure multiple ports at one time)

`(config-if-range)switchport access vlan x` (defines the vlan for all ports in the range)

**turn on routing:**

`(config)ip routing`

**Add VLANs to Router:**

`(config)interface vlan 100`

**Add IP addresses (gateways) to VLAN interfaces,after running above command:**
`(config-if)ip address 10.25.100.1 255.255.255.0`

# DHCP

- Remember to turn DHCP Service "On" in the PT services window

**DHCP WONT WORK WITHOUT ip helper-address**

inside of an interface vlan ### (config-if):

`'ip helper-address ip of dhcp server'`

# DNS
- IP address from VLAN 1 assigned (same as DHCP server)
- enable dns in services
- Create A records: 'dhcp.station-number-word.com' with ip address of dhcp server for EX. 
-nslookup ip or hostname 
-make sure client can contact DNS server first if having problems




