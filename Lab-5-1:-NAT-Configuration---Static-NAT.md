NAT Interfaces: 

Static NAT:
Must define interfaces before the rule; set fastEthernet to inside and serial interface to outside;  ip nat inside and ip nat outside, respectively. The static rule is : ip nat inside source static 10.0.0.2 50.0.0.1.