Remember simple commands such as enable, which gets you into the config editing mode. Once you are in the config mode you can escalate with certain commands, like config, or exit with exit

When configuring ports for VLANS, the following commands help make the process much easier:
interface range FastEthernet 0/x-y, followed by
switchport access vlan x
 
Changing ports to trunk ports is very straight-forward, you just change it in the config section from access to trunk

These lines of code make enabling routing very easy:
ip routing, 
interface vlan x, 
ip address (ip address here) (subnet mask here)

This is my completed IP table for the lab
https://docs.google.com/spreadsheets/d/1ORN9-ub6dEU_HpViUyZ1b7wcYlLiH33gr5z0qYiXe40/edit#gid=0