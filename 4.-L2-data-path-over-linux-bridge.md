#### Add another interface of these VMs to default linux bridge

	root@bn20-210:/etc/libvirt/qemu/networks# vi linux-br.xml
	root@bn20-210:/etc/libvirt/qemu/networks# virsh net-define linux-br.xml
	Network linux-br defined from linux-br.xml

	root@bn20-210:/etc/libvirt/qemu/networks# virsh net-start linux-br
	Network linux-br started

	root@bn20-210:/etc/libvirt/qemu/networks# virsh net-list --all
	 Name                 State      Autostart     Persistent
	----------------------------------------------------------
	 default              active     yes           yes
	 linux-br             active     no            yes
	 sum-br               active     no            yes
	 
	 
	 added another interface to sumit_vm in default bridge 
	 
		 <interface type='network'>
		  <mac address='52:54:00:e3:a1:e4'/>
		  <source network='default'/>
		  <model type='virtio'/>
		  <address type='pci' domain='0x0000' bus='0x00' slot='0x09' function='0x0'/>
		</interface>


	root@bn20-210:/etc/libvirt/qemu# virsh define sumit_vm.xml
	Domain sumit_vm defined from sumit_vm.xml

	root@bn20-210:/etc/libvirt/qemu# virsh start sumit_vm
	Domain sumit_vm started

	root@bn20-210:/etc/libvirt/qemu# virsh domiflist sumit_vm-clone
	Interface  Type       Source     Model       MAC
	-------------------------------------------------------
	vnet1      bridge     sum-br     virtio      52:54:00:63:8e:74

	root@bn20-210:/etc/libvirt/qemu# virsh domiflist sumit_vm
	Interface  Type       Source     Model       MAC
	-------------------------------------------------------
	vnet0      bridge     sum-br     virtio      52:54:00:e3:a1:e3
	vnet2      network    default    virtio      52:54:00:e3:a1:e4

#### On starting VM, eth1 gets IP addr in subnet of default network.
	
	[root@localhost ~]# ip addr
	1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
		link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
		inet 127.0.0.1/8 scope host lo
		   valid_lft forever preferred_lft forever
		inet6 ::1/128 scope host
		   valid_lft forever preferred_lft forever
	2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
		link/ether 52:54:00:e3:a1:e3 brd ff:ff:ff:ff:ff:ff
		inet 10.0.0.2/24 scope global eth0
		   valid_lft forever preferred_lft forever
	3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
		link/ether 52:54:00:e3:a1:e4 brd ff:ff:ff:ff:ff:ff
		inet 192.168.122.88/24 brd 192.168.122.255 scope global noprefixroute dynamic eth1
		   valid_lft 3128sec preferred_lft 3128sec
		inet6 fe80::3802:accb:6149:1301/64 scope link noprefixroute
		   valid_lft forever preferred_lft forever
	[root@localhost ~]# ip route
	default via 192.168.122.1 dev eth1 proto dhcp metric 100
	10.0.0.0/24 dev eth0 proto kernel scope link src 10.0.0.2
	192.168.122.0/24 dev eth1 proto kernel scope link src 192.168.122.88 metric 100

#### Repeat the same for sumit_vm-clone
	
	root@bn20-210:/etc/libvirt/qemu# virsh domiflist sumit_vm-clone
	Interface  Type       Source     Model       MAC
	-------------------------------------------------------
	vnet1      bridge     sum-br     virtio      52:54:00:63:8e:74
	vnet3      network    default    virtio      52:54:00:63:8e:74

	[root@localhost ~]# ip addr
	1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
		link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
		inet 127.0.0.1/8 scope host lo
		   valid_lft forever preferred_lft forever
		inet6 ::1/128 scope host
		   valid_lft forever preferred_lft forever
	2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
		link/ether 52:54:00:63:8e:74 brd ff:ff:ff:ff:ff:ff
		inet 10.0.0.3/24 scope global eth0
		   valid_lft forever preferred_lft forever
	3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
		link/ether 52:54:00:63:8e:74 brd ff:ff:ff:ff:ff:ff
		inet 192.168.122.78/24 brd 192.168.122.255 scope global noprefixroute dynamic eth1
		   valid_lft 3483sec preferred_lft 3483sec
		inet6 fe80::c04:45eb:c80:7745/64 scope link noprefixroute
		   valid_lft forever preferred_lft forever

		   		 
	[root@localhost ~]# ip route
	default via 192.168.122.1 dev eth1 proto dhcp metric 100
	10.0.0.0/24 dev eth0 proto kernel scope link src 10.0.0.3
	192.168.122.0/24 dev eth1 proto kernel scope link src 192.168.122.78 metric 100


	[root@localhost ~]# ping 192.168.122.78
	PING 192.168.122.78 (192.168.122.78) 56(84) bytes of data.
	64 bytes from 192.168.122.78: icmp_seq=1 ttl=64 time=1.80 ms
	64 bytes from 192.168.122.78: icmp_seq=2 ttl=64 time=0.440 ms
	64 bytes from 192.168.122.78: icmp_seq=3 ttl=64 time=0.510 ms
	64 bytes from 192.168.122.78: icmp_seq=4 ttl=64 time=0.802 ms

#### Route at hypervisor
	root@bn20-210:/etc/libvirt/qemu# ip route
	default via 152.46.23.254 dev eth1
	10.0.0.0/24 dev sum-br  proto kernel  scope link  src 10.0.0.1
	10.25.0.0/20 dev eth0  proto kernel  scope link  src 10.25.11.204
	152.46.16.0/21 dev eth1  proto kernel  scope link  src 152.46.20.210
	169.254.0.0/16 dev eth0  scope link  metric 1000
	192.168.122.0/24 dev virbr0  proto kernel  scope link  src 192.168.122.1

