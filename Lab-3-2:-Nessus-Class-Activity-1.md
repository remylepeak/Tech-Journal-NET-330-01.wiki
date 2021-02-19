* Make sure Nessus is running, without it, you won't be able to get onto the GUI. 
 > sudo systemctl start nessusd
 > sudo systemctl status nessusd

* The network the targets are on are 192.168.124.0/24
* When configuring a new scan make sure all of the defaults are set unless specified otherwise
* The scan will depend on the size of the network, could take anywhere from 5 minutes to many hours?
* Creating a new scan is straightforward in the Nessus app, all you really need to know is the network you'll be scanning 