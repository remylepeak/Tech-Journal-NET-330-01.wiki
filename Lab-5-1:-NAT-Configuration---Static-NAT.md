NAT Interfaces: 
Straight-forward commands to set up NAT interfaces; enable, config t. Select  specific interface with interface fastethernet 0/0 or interface serial 0/0/0. Ip address .... followed by no shutdown.

Static NAT:
Must define interfaces before the rule; set fastEthernet to inside and serial interface to outside;  ip nat inside and ip nat outside, respectively. The static rule is : ip nat inside source static 10.0.0.2 50.0.0.1.