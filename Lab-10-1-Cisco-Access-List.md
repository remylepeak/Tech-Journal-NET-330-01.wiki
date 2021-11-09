(config)# ip access-list extended MYACL
(config-nacl-myacl)# deny tcp host 10.0.0.2 host 10.0.1.2 eq 80 
(config-nacl-myacl)# deny tcp 10.0.0.0 0.0.0.255 10.0.1.0 0.0.0.255 eq 23 
(config-nacl-myacl)# permit ip any any
(config)# interface fastEthernet 0/0 
(config-if)# ip access-group MYACL in

For bonus assignments, I set up the ISP server and mail Web access to the mail server.