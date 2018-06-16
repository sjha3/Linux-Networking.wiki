### IP Tables

    iptables -t nat -A POSTROUTING -p icmp -s 172.168.122.32 -j MAQUERADE

MASQUERADE is an iptables target that can be used instead of SNAT target (source NAT) 
when external ip of the inet interface is not known at the moment of writing the rule 
(when server gets external ip dynamically).