Remember this table for any upcoming assingments with this lab.
VLAN	VLAN_NAME	Hosts Needed	Network	Netmask	Router Address	
1	Management	250	10.17.10.0	/24	10.17.10.1	
100	FacStaff	200	10.17.11.0	/24	10.17.11.1	
110	Student	        450	10.17.8.0	/23	10.17.8.1	
130	StuLab1	        35	10.17.12.0	/26	10.17.12.1	
140	StuLab2	        35	10.17.12.64	/26	10.17.12.65	
200	StuWireless	900	10.17.0.0	/22	10.17.0.1	
210	FSWireless	650	10.17.4.0	/22	10.17.4.1	

Follow these subnets when configuring the pools for the network. 
ip helper-address is a great piece of code to set up IP addresses on the specific network.