NOTE/Tips: The router-to-router subnets only have two addresses (/30) - the "router acting as gateway" gets the first useable address - and the other router on that network gets the next (only other) useable address.  

- Configure routers with IP addresses
 `en
config t
interface FastEthernet0/0
ip address x.x.x.x 255.255.255.0 (ip then subnet mask)

`

# OSPF commands 

Step 1: creating the ospf instance 
`#(config) router ospf _instance_number_` (usually instance number is 1)
instance is more for the router youre working on, area has to be same number on all routers you are trying to connect 

Step 2: add directly connected networks to that router through OSPF network statements (use subnet wildcard and also area number, 0 is used in example)
wild card is basically the subnet mask in reverse, wild card for 255.255.255.252 is 0.0.0.3
`#(config-router) network 192.168.3.0 0.0.0.255 area 0`
