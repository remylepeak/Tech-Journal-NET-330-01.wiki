The following set of commands is used to enable to the interfaces of the routers

Router>enable
Router#configure terminal
Router(config)#hostname R1
R1(config)#interface fastethernet 0/0
R1(config-if)#ip address 10.0.0.1 255.0.0.0
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip address 20.0.0.2 255.0.0.0
R1(config-if)#no shutdown
R1(config-if)#exit

You must configure IP routing for NAT to work, and they must be the specific IP addresses to work
R1(config)#ip route 30.0.0.0 255.0.0.0 20.0.0.1
R0(config)#ip route 50.0.0.0 255.0.0.0 20.0.0.2

In order to set NAT to be static, you must implement the following code
R1(config)#interface fastEthernet 0/0
R1(config-if)#ip nat inside
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip nat outside
R1(config-if)#exit

Next, this rule will define the specific NAT so you can visit the webpage
R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1