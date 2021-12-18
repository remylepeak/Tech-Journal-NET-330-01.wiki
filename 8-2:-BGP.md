You will need to set up BGP on each router individually. Apply these commands for each network 

Router bgp <AS_Number_for_Router>,neighbor <peer.ip> remote-as <Number>, network <> mask <>.

Run sh ip route at the end to see the connected interfaces/networks and addresses. 