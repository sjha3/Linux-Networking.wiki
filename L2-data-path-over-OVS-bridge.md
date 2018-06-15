#### One VM was already present there. I created another VM using virt-clone using first vm's image.
	root@bn20-210:/etc/libvirt/qemu# virsh list  --all
	 Id    Name                           State
	----------------------------------------------------
	 2     sumit_vm                       running
	 
	 
	root@bn20-210:/etc/libvirt/qemu# virt-clone --original sumit_vm --name sumit_vm-clone --auto-clone
	ERROR    Domain with devices to clone must be paused or shutoff.
	
Shut down sumit_vm at this error and then give this command again.
	
	root@bn20-210:/etc/libvirt/qemu# virt-clone --original sumit_vm --name sumit_vm-clone --auto-clone
	Allocating 'sumit_vm-clone.img'                                                                                                         |  16 GB  00:00:13

	Clone 'sumit_vm-clone' created successfully.
	root@bn20-210:/etc/libvirt/qemu# virsh list  --all
	 Id    Name                           State
	----------------------------------------------------
	 -     sumit_vm                       shut off
	 -     sumit_vm-clone                 shut off

	root@bn20-210:/etc/libvirt/qemu# ovs-vsctl show
	33773424-4ae2-405c-b5da-57da0b4607af
		Bridge sum-br
			Port sum-br
				Interface sum-br
					type: internal
			Port "vnet0"
				Interface "vnet0"
			Port "vnet1"
				Interface "vnet1"
		ovs_version: "2.5.4"


#### Assign IP addresses to VMs in same subnet
		
#### VM1 route		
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
	[root@localhost ~]# ip route
	10.0.0.0/24 dev eth0 proto kernel scope link src 10.0.0.2

#### VM2 Route:

	root@localhost ~]# ip addr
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

	[root@localhost ~]# ip route
	10.0.0.0/24 dev eth0 proto kernel scope link src 10.0.0.3


#### Route at Hypervisor
	root@bn20-210:/etc/libvirt/qemu# ip route
	default via 152.46.23.254 dev eth1
	10.0.0.0/24 dev sum-br  proto kernel  scope link  src 10.0.0.1
	10.25.0.0/20 dev eth0  proto kernel  scope link  src 10.25.11.204
	152.46.16.0/21 dev eth1  proto kernel  scope link  src 152.46.20.210
	169.254.0.0/16 dev eth0  scope link  metric 1000
	192.168.122.0/24 dev virbr0  proto kernel  scope link  src 192.168.122.1 linkdown


#### Ping VM2 from VM1
	[root@localhost ~]# ping 10.0.0.3 -c 5
	PING 10.0.0.3 (10.0.0.3) 56(84) bytes of data.
	64 bytes from 10.0.0.3: icmp_seq=1 ttl=64 time=2.06 ms
	64 bytes from 10.0.0.3: icmp_seq=2 ttl=64 time=1.00 ms
	64 bytes from 10.0.0.3: icmp_seq=3 ttl=64 time=0.880 ms
	64 bytes from 10.0.0.3: icmp_seq=4 ttl=64 time=0.664 ms
	64 bytes from 10.0.0.3: icmp_seq=5 ttl=64 time=0.993 ms

NOTE : Before starting the ping, no packets were seen at sum-br. After starting ping, I saw following packets.
#### TCPDUMP at sum-br 
	tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
	listening on sum-br, link-type EN10MB (Ethernet), capture size 262144 bytes
	08:40:05.436577 IP 10.0.0.1.37430 > 10.0.0.2.22: Flags [P.], seq 3564670048:3564670092, ack 3038039708, win 391, options [nop,nop,TS val 197362851 ecr 504386], length 44
	08:40:05.439005 IP 10.0.0.2.22 > 10.0.0.1.37430: Flags [P.], seq 1:53, ack 44, win 620, options [nop,nop,TS val 529128 ecr 197362851], length 52
	08:40:05.439056 IP 10.0.0.1.37430 > 10.0.0.2.22: Flags [.], ack 53, win 391, options [nop,nop,TS val 197362852 ecr 529128], length 0
	08:40:06.299274 IP 10.0.0.1.37430 > 10.0.0.2.22: Flags [P.], seq 44:80, ack 53, win 391, options [nop,nop,TS val 197363067 ecr 529128], length 36
	08:40:06.300149 IP 10.0.0.2.22 > 10.0.0.1.37430: Flags [P.], seq 53:89, ack 80, win 620, options [nop,nop,TS val 529989 ecr 197363067], length 36
	08:40:06.300237 IP 10.0.0.1.37430 > 10.0.0.2.22: Flags [.], ack 89, win 391, options [nop,nop,TS val 197363067 ecr 529989], length 0
	08:40:06.548793 IP 10.0.0.1.37430 > 10.0.0.2.22: Flags [P.], seq 80:116, ack 89, win 391, options [nop,nop,TS val 197363129 ecr 529989], length 36
	08:40:06.549493 IP 10.0.0.2.22 > 10.0.0.1.37430: Flags [P.], seq 89:125, ack 116, win 620, options [nop,nop,TS val 530239 ecr 197363129], length 36
	08:40:06.549523 IP 10.0.0.1.37430 > 10.0.0.2.22: Flags [.], ack 125, win 391, options [nop,nop,TS val 197363130 ecr 530239], length 0
	08:40:06.799847 IP 10.0.0.1.37430 > 10.0.0.2.22: Flags [P.], seq 116:152, ack 125, win 391, options [nop,nop,TS val 197363192 ecr 530239], length 36
	08:40:06.800731 IP 10.0.0.2.22 > 10.0.0.1.37430: Flags [P.], seq 125:161, ack 152, win 620, options [nop,nop,TS val 530490 ecr 197363192], length 36
	08:40:06.800820 IP 10.0.0.1.37430 > 10.0.0.2.22: Flags [.], ack 161, win 391, options [nop,nop,TS val 197363192 ecr 530490], length 0
	08:40:07.454627 IP 10.0.0.1.37430 > 10.0.0.2.22: Flags [P.], seq 152:188, ack 161, win 391, options [nop,nop,TS val 197363356 ecr 530490], length 36
	08:40:07.455705 IP 10.0.0.2.22 > 10.0.0.1.37430: Flags [P.], seq 161:197, ack 188, win 620, options [nop,nop,TS val 531145 ecr 197363356], length 36
	08:40:07.455793 IP 10.0.0.1.37430 > 10.0.0.2.22: Flags [.], ack 197, win 391, options [nop,nop,TS val 197363356 ecr 531145], length 0
	08:40:07.823931 IP 10.0.0.1.37430 > 10.0.0.2.22: Flags [P.], seq 188:224, ack 197, win 391, options [nop,nop,TS val 197363448 ecr 531145], length 36
08:40:07.824738 IP 10.0.0.2.22 > 1

These are TCP and SSH packets as seen on wireshark. Why ?? (Maybe due to some VCL setting)

#### Flow hit at OVS
	root@bn20-210:/etc/libvirt/qemu# ovs-appctl bridge/dump-flows sum-br
	duration=729430s, n_packets=4872, n_bytes=439451, priority=0,actions=NORMAL
	table_id=254, duration=729430s, n_packets=0, n_bytes=0, priority=2,recirc_id=0,actions=drop
	table_id=254, duration=729430s, n_packets=0, n_bytes=0, priority=0,reg0=0x1,actions=controller(reason=no_match)
	table_id=254, duration=729430s, n_packets=0, n_bytes=0, priority=0,reg0=0x2,actions=drop
	table_id=254, duration=729430s, n_packets=0, n_bytes=0, priority=0,reg0=0x3,actions=drop
