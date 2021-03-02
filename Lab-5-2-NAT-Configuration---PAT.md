To enable PAT you must first define the inside and outside rules for NAT with the following code:
In order to set NAT to be static, you must implement the following code
R1(config)#interface fastEthernet 0/0
R1(config-if)#ip nat inside
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip nat outside
R1(config-if)#exit

Next, you must create a pool for the clients on the network. In this case, I used the following code based on the requirements...
R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0

Next, you create an access list. This defines what IP addresses can be used and what cannot be used based on the network type
R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255

Finally, you assign the pool and access list to an interface with the NAT statement
R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255