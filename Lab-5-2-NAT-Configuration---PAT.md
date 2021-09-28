Configure PAT:
First define the inside and outside interfaces; interface fastethernet 0/0 or serial 0/0/0, followed by ip nat inside or ip nat outside. 
Next, you need to create an address pool to chose from; ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0. 
Then create an access list to define internal IP's; access-list 1 permit 192.168.0.0 0.0.0.255.
Finally assign the pool and access-list rule with a NAT statement; ip nat inside source list 1 pool test overload.
Show ip nat translations is the command to view the NAT Table.