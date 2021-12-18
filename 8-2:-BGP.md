You will need to set up BGP on each router individually. Apply these commands for each network 

Router bgp <AS_Number_for_Router>,neighbor <peer.ip> remote-as <Number>, network <> mask <>.

In addition to these commands on every router besides MTL, run more additional commands on BTV router. Make sure to be in BGP-config mode.

0.0.0.0 0.0.0.0 for 192.168.2.1, default-information originate, redistribute ospf 1

Run sh ip route at the end to see the connected interfaces/networks and addresses. 