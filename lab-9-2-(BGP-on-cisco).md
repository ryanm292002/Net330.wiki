Configuring a router that's connecting to an outside network

need to set default route:
`default route 0.0.0.0 0.0.0.0 192.168.2.1`
while in ospf config:
`default-information originate`
in bgp config:
`redistribute ospf 1`

OSPF for internal routing (intra domain routing), BGP can be used across domains (inter domain routing)

# BGP config:
(make sure to know your AS number, very important to BGP)

`(#config) router bgp AS_number_forRouter`

next step is identifying neighbors (connected networks)
`(config-router) neighbor _ipOfPeer_ remote-as _as-numberofPeer_`

last step after identifying peer is advertising the networks of the router you are configuring
`(config-router) network 10.10.52.0 mask 255.255.255.0`



show routing table of router
`sh ip route`