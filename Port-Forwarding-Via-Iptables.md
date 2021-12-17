-----------------**Port Forwarding Via Iptables Oracle**--------------------------



> **$ sudo iptables -L**

Then saved the rules to a file so I could add the relevant ones back later 

****$ sudo iptables-save > ~/iptables-rules****

Then ran these rules to effectively disable iptables by allowing all traffic through:  

> **$ iptables -P INPUT ACCEPT**  
> **$ iptables -P OUTPUT ACCEPT**  
> **$ iptables -P FORWARD ACCEPT**      
> **$ iptables -F**

To clear all iptables rules at once, run this command:  

> **$ iptables --flush**


