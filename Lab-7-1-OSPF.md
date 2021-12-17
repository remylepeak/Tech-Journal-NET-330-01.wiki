First, you have to make sure all the devices, routers, and PCs for this lab, are configured properly with the given table from the lab. 

Next create an OSPF instance on each router... router ospf 1

Then add the connected interfaces for OSPF

network 10.10.1.0 0.0.0.255 area 0

network 10.10.1.20 0.0.0.255 area 0

network 10.10.1.32 0.0.0.255 area 0

Do this for each router and OSPF should be configured