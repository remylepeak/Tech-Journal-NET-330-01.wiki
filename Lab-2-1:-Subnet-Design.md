Remember simple commands such as enable, which gets you into the config editing mode. Once you are in the config mode you can escalate with certain commands, like config, or exit with exit

When configuring ports for VLANS, the following commands help make the process much easier:
interface range FastEthernet 0/x-y
switchport access vlan x
 
Changing ports to trunk ports is very straight-forward, you just change it in the config section from access to trunk

These lines of code make enabling routing very easy:
ip routing
interface vlan x
ip address (ip address here) (subnet mask here)

This is my completed IP table for the lab
VLAN	VLAN_NAME	Hosts Needed	Network	Netmask	Router Address	
1	Management	250	10.17.10.0	/24	10.17.10.1	
100	FacStaff	200	10.17.11.0	/24	10.17.11.1	
110	Student	        450	10.17.8.0	/23	10.17.8.1	
130	StuLab1	        35	10.17.12.0	/26	10.17.12.1	
140	StuLab2	        35	10.17.12.64	/26	10.17.12.65	
200	StuWireless	900	10.17.0.0	/22	10.17.0.1	
210	FSWireless	650	10.17.4.0	/22	10.17.4.1	