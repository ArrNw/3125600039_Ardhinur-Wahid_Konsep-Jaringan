# **LAPORAN KONSEP JARINGAN** 



<!-- Start of picture text -->
pens<br><!-- End of picture text -->

Nama : Ardhinur Wahid NRP : 3125600039 

Dosen Pengampu : <mark>Dr. Ferry Astika Saputra, ST, M.Sc</mark> 

**PROGRAM STUDI D4 TEKNIK INFORMATIKA POLITEKNIK ELEKTRONIKA NEGERI SURABAYA** 

**TAHUN 2026** 

# **1. Static Route** 

# Topologi-1 



<!-- Start of picture text -->
10.10.4.0/24<br>Fa0/1 Fa0/1<br>10.10.6.0/24<br>10.10.3.0/24 Fa0/0 2811 2811 Fa0/0<br>Fa0/0 R2 4 Fa0/0 10.10.8.0/24<br>10.10.1.0/24 Eth1/0 192.168.1.0/24 Eth1/0 Eth1/1 Fa0<br>Fa0 Eth1/1<br>PC-PTPC0 2811P1Fa0/1 Fa0/1 2811R6 PC-PTPC1<br>Fa0/1<br>10.10.2.0/24 Fa0/1 10.10.7.0/24<br>Fa0/0 Fa0/0<br>2811 2811<br>R3 R5<br>10.10.5.0/24<br>PC0<br>Physical Config Desktop Programming Attributes<br>Command Prompt X<br>Cisco Packet Tracer PC Command Line 1.0<br>C:\>ping 10.10.8.2<br>Pinging 10.10.8.2 with 32 bytes of data:<br>Reply from 10.10.8.2: bytes=32 time=1ms TTL=126<br>Reply from 10.10.8.2: bytes=32 time=5msTTL=126<br>Reply from 10.10.8.2: bytes=32 time=4ms TTL=126<br>Reply from 10.10.8.2: bytes=32 time<1ms TTL=126<br>Ping statistics for 10.10.8.2:<br>Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),<br>Approximate round trip times in milli-seconds:<br>Minimum = 0ms, Maximum = 5ms, Average = 2ms<br>C: \><br>PC1<br>Physical Config Desktop Programming Attributes<br>Command Prompt X<br>Cisco Packet Tracer PC Command Line 1.0<br>c:\>ping 10.10.1.2<br>Pinging 10.10.1.2 with 32 bytes of data:<br>Reply from 10.10.1.2: bytes=32 time=22ms TTL=126<br>Reply from 10.10.1.2: bytes=32 time=2ms TTL=126<br>Reply from 10.10.1.2: bytes=32 time=3ms TTL=126<br>Reply from 10.10.1.2: bytes=32 time=8ms TTL=126<br>Ping statistics for 10.10.1.2:<br>Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),<br>Approximate round trip times in milli-seconds:<br>Minimum = 2ms, Maximum = 22ms, Average = 8ms<br>c:\><br><!-- End of picture text -->

# Table Routing 

R1 Physical Config CLI Attributes IOS Command Line Interface 

Router#show ip route Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2 E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP 

- i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area * - candidate default, U - per-user static route, o - ODR P - periodic downloaded static route 

Gateway of last resort is not set 

10.0.0.0/8 is variably subnetted, 11 subnets, 2 masks C 10.10.1.0/24 is directly connected, Ethernet1/1 L 10.10.1.1/32 is directly connected, Ethernet1/1 C 10.10.2.0/24 is directly connected, FastEthernet0/1 L 10.10.2.1/32 is directly connected, FastEthernet0/1 C 10.10.3.0/24 is directly connected, FastEthernet0/0 L 10.10.3.1/32 is directly connected, FastEthernet0/0 S 10.10.4.0/24 [1/0] via 10.10.3.2 S 10.10.5.0/24 [1/0] via 10.10.2.2 S 10.10.6.0/24 [1/0] via 10.10.3.2 S 10.10.7.0/24 [1/0] via 10.10.2.2 S 10.10.8.0/24 [1/0] via 192.168.1.1 

● 

# R2 

Router>en Router#show ip route Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2 E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP I - 1-  -  - 1 ' - - 1 - 1- area * - candidate default, U - per-user static route, o - ODR P - periodic downloaded static route 

Gateway of last resort is not set 

10.0.0.0/8 is variably subnetted, 10 subnets, 2 masks S 10.10.1.0/24 [1/0] via 10.10.3.1 S 10.10.2.0/24 [1/0] via 10.10.3.1 C 10.10.3.0/24 is directly connected, FastEthernet0/0 L 10.10.3.2/32 is directly connected, FastEthernet0/0 C 10.10.4.0/24 is directly connected, FastEthernet0/1 L 10.10.4.1/32 is directly connected, FastEthernet0/1 S 10.10.5.0/24 [1/0] via 10.10.3.1 S 10.10.6.0/24 [1/0] via 10.10.4.2 S 10.10.7.0/24 [1/0] via 10.10.4.2 S 10.10.8.0/24 [1/0] via 10.10.4.2 S 192.168.1.0/24 [1/0] via 10.10.3.1 

## R3 

Router>en Router#show ip route Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2 E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area * - candidate default, U - per-user static route, o - ODR P - periodic downloaded static route 

Gateway of last resort is not set 

10.0.0.0/8 is variably subnetted, 10 subnets, 2 masks S 10.10.1.0/24 [1/0] via 10.10.2.1 C 10.10.2.0/24 is directly connected, FastEthernet0/1 L 10.10.2.2/32 is directly connected, FastEthernet0/1 S 10.10.3.0/24 [1/0] via 10.10.2.1 S 10.10.4.0/24 [1/0] via 10.10.2.1 C 10.10.5.0/24 is directly connected, FastEthernet0/0 L 10.10.5.1/32 is directly connected, FastEthernet0/0 S 10.10.6.0/24 [1/0] via 10.10.5.2 S 10.10.7.0/24 [1/0] via 10.10.5.2 s 10.10.8.0/24 [1/0] via 10.10.5.2 

R4 

Router>en Router#show ip route Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2 E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP 

- i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area 

- - candidate default, U - per-user static route, o - ODR P - periodic downloaded static route 

Gateway of last resort is not set 

10.0.0.0/8 is variably subnetted, 10 subnets, 2 masks S 10.10.1.0/24 [1/0] via 10.10.4.1 S 10.10.2.0/24 [1/0] via 10.10.4.1 S 10.10.3.0/24 [1/0] via 10.10.4.1 C 10.10.4.0/24 is directly connected, FastEthernet0/1 L 10.10.4.2/32 is directly connected, FastEthernet0/1 S 10.10.5.0/24 [1/0] via 10.10.4.1 C 10.10.6.0/24 is directly connected, FastEthernet0/0 L 10.10.6.1/32 is directly connected, FastEthernet0/0 S 10.10.7.0/24 [1/0] via 10.10.6.2 S 10.10.8.0/24 [1/0] via 10.10.6.2 S 192.168.1.0/24 [1/0] via 10.10.6.2 

● 

## R5 

Router>en Router#show ip route Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2 E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area * - candidate default, U - per-user static route, o - ODR P - periodic downloaded static route 

Gateway of last resort is not set 

10.0.0.0/8 is variably subnetted, 10 subnets, 2 masks S 10.10.1.0/24 [1/0] via 10.10.5.1 S 10.10.2.0/24 [1/0] via 10.10.5.1 S 10.10.3.0/24 [1/0] via 10.10.5.1 S 10.10.4.0/24 [1/0] via 10.10.5.1 C 10.10.5.0/24 is directly connected, FastEthernet0/0 L 10.10.5.2/32 is directly connected, FastEthernet0/0 S 10.10.6.0/24 [1/0] via 10.10.7.1 C 10.10.7.0/24 is directly connected, FastEthernet0/1 L 10.10.7.2/32 is directly connected, FastEthernet0/1 S 10.10.8.0/24 [1/0] via 10.10.7.1 S 192.168.1.0/24 [1/0] via 10.10.7.1 

## R6 

Router>en Router#show ip route Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2 E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area * - candidate default, U - per-user static route, o - ODR P - periodic downloaded static route 

Gateway of last resort is not set 

10.0.0.0/8 is variably subnetted, 11 subnets, 2 masks S 10.10.1.0/24 [1/0] via 192.168.1.2 S 10.10.2.0/24 [1/0] via 10.10.7.2 S 10.10.3.0/24 [1/0] via 10.10.6.1 S 10.10.4.0/24 [1/0] via 10.10.6.1 S 10.10.5.0/24 [1/0] via 10.10.7.2 C 10.10.6.0/24 is directly connected, FastEthernet0/0 L 10.10.6.2/32 is directly connected, FastEthernet0/0 C 10.10.7.0/24 is directly connected, FastEthernet0/1 L 10.10.7.1/32 is directly connected, FastEthernet0/1 C 10.10.8.0/24 is directly connected, Ethernet1/1 L 10.10.8.1/32 is directly connected, Ethernet1/1 

# Topologi-2 



<!-- Start of picture text -->
Fa0<br>192.168.10.0/24<br>Fa0/1<br>Fa0/0Iter0<br>Fa0/0 10.252.10.240/24<br>Fa0/12811 Eth1/0<br>Router1<br>192.168.1.0/24 192.168.2.0/24<br>Fa0 Fa0<br>PC-PT PC-PT<br>PC3 PC4<br><!-- End of picture text -->



<!-- Start of picture text -->
PC2<br>Physical Config Desktop Programming Attributes<br>Command Prompt X<br>Cisco Packet Tracer PC Command Line 1.0<br>C:\>ping 192.168.1.2<br>Pinging 192.168.1.2 with 32 bytes of data:<br>Reply from 192.168.1.2: bytes=32 time<1ms TTL=126<br>Reply from 192.168.1.2: bytes=32 time<1msTTL=126<br>Reply from 192.168.1.2: bytes=32 time<1ms TTL=126<br>Reply from 192.168.1.2: bytes=32 time<1ms TTL=126<br>Ping statistics for 192.168.1.2:<br>Packets: Sent = 4, Received = 4, Lost = 0 (0%<br>loss),<br>Approximate round trip times in milli-seconds:<br>Minimum = 0ms, Maximum = Oms, Average = 0ms<br>C:\>ping 192.168.2.2<br>Pinging 192.168.2.2 with 32 bytes of data:<br>Reply from 192.168.2.2: bytes=32 time=1ms TTL=126<br>Reply from 192.168.2.2: bytes=32 time<1ms TTL=126<br>Reply from 192.168.2.2: bytes=32 time<1ms TTL=126<br>Reply from 192.168.2.2: bytes=32 time<1ms TTL=126<br>Ping statistics for 192.168.2.2:<br>Packets: Sent = 4, Received = 4, Lost = 0 (0%<br>loss),<br>Approximate round trip times in milli-seconds:<br>Minimum = Oms, Maximum = 1ms, Average = 0ms<br>C:\><br>Top<br><!-- End of picture text -->



<!-- Start of picture text -->
PC3<br>Physical Config Desktop Programming Attributes<br>Command Prompt X<br>Cisco Packet Tracer PC Command Line 1.0<br>C:\>ping 192.168.10.2<br>Pinging 192.168.10.2 with 32 bytes of data:<br>Reply from 192.168.10.2: bytes=32 time<1ms TTL=126<br>Reply from 192.168.10.2: bytes=32 time=4msTTL=126<br>Reply from 192.168.10.2: bytes=32 time=1ms TTL=126<br>Reply from 192.168.10.2: bytes=32 time<1ms TTL=126<br>Ping statistics for 192.168.10.2:<br>Packets: Sent = 4, Received = 4, Lost = 0 (0%<br>loss),<br>Approximate round trip times in milli-seconds:<br>Minimum = Oms, Maximum = 4ms, Average = 1ms<br>C:\>ping 192.168.2.2<br>Pinging 192.168.2.2 with 32 bytes of data:<br>Reply from 192.168.2.2: bytes=32 time<1ms TTL=127<br>Reply from 192.168.2.2: bytes=32 time=1ms TTL=127<br>Rep1 1>7 1 1:1...  127<br>Reply from 192.168.2.2: bytes=32 time<1ms TTL=127<br>Ping statistics for 192.168.2.2:<br>Packets: Sent = 4, Received = 4, Lost = 0 (0%<br>loss),<br>Approximate round trip times in milli-seconds:<br>Minimum = Oms, Maximum = 1ms, Average = 0ms<br>c:\>|<br>Top<br><!-- End of picture text -->



<!-- Start of picture text -->
PC4<br>Physical Config Desktop Programming Attributes<br>Command Prompt X<br>Cisco Packet Tracer PC Command Line 1.0<br>C:\>ping 192.168.10.2<br>Pinging 192.168.10.2 with 32 bytes of data:<br>Reply from 192.168.10.2: bytes=32 time=21ms TTL=126<br>Reply from 192.168.10.2: bytes=32 time<1ms TTL=126<br>Reply from 192.168.10.2: bytes=32 time<1ms TTL=126<br>Reply from 192.168.10.2: bytes=32 time<1ms TTL=126<br>Ping statistics for 192.168.10.2:<br>Packets: Sent = 4, Received = 4, Lost = 0 (0%<br>loss),<br>Approximate round trip times in milli-seconds:<br>Minimum = Oms, Maximum = 21ms, Average = 5ms<br>C:\>ping 192.168.1.2<br>Pinging 192.168.1.2 with 32 bytes of data:<br>Reply from 192.168.1.2: bytes=32 time=21ms TTL=127<br>Reply from 192.168.1.2: bytes=32 time=1ms TTL=127<br>Reply from 192.168.1.2: bytes=32 time<1ms TTL=127<br>Reply from 192.168.1.2: bytes=32 time<1ms TTL=127<br>Ping statistics for 192.168.1.2:<br>Packets: Sent = 4, Received = 4, Lost = 0 (0%<br>loss),<br>Approximate round trip times in milli-seconds:<br>Minimum = 0ms, Maximum = 21ms, Average = 5ms<br>c:\><br><!-- End of picture text -->



<!-- Start of picture text -->
Top<br><!-- End of picture text -->

# Table Routing 



<!-- Start of picture text -->
Router0<br>Router#show ip route<br>Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP<br>D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area<br>N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2<br>E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP<br>i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area<br>* - candidate default, U - per-user static route, o - ODR<br>P - periodic downloaded static route<br>Gateway of last resort is not set<br>1o  s     ks<br>C 10.252.10.0/24 is directly connected, FastEthernet0/0<br>L 10.252.10.242/32 is directly connected, FastEthernet0/0<br>S 192.168.1.0/24 [1/0] via 10.252.10.241<br>S 192.168.2.0/24 [1/0] via 10.252.10.241<br>192.168.10.0/24 is variably subnetted, 2 subnets, 2 masks<br>C 192.168.10.0/24 is directly connected, FastEthernet0/1<br>L 192.168.10.1/32 is directly connected, FastEthernet0/1<br>Router#<br>Copy Paste<br>Top<br>Router1<br>Router#show ip route<br>Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP<br>D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area<br>N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2<br>E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP<br>i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area<br>* - candidate default, U - per-user static route, o - ODR<br>P - periodic downloaded static route<br>Gateway of last resort is not set<br>10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks<br>C 10.252.10.0/24 is directly connected, FastEthernet0/0<br>L 10.252.10.241/32 is directly connected, FastEthernet0/0<br>192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks<br>C 192.168.1.0/24 is directly connected, FastEthernet0/1<br>L 192.168.1.1/32 is directly connected, FastEthernet0/1<br>192.168.2.0/24 is variably subnetted, 2 subnets, 2 masks<br>C 192.168.2.0/24 is directly connected, Ethernet1/0<br>L 192.168.2.1/32 is directly connected, Ethernet1/0<br>S 192.168.10.0/24 [1/0] via 10.252.10.242<br>Router#<br>Copy Paste<br>Top<br><!-- End of picture text -->

# **2. Static Route Beralih Metode RIP** 

# Topologi-1 



<!-- Start of picture text -->
10.10.4.0/24<br>Fa0/1 Fa0/1<br>10.10.6.0/24<br>10.10.3.0/24 Fa0/0 2811 2811 Fa0/0<br>R2(1) R4(1)<br>Fa0/0 Fa0/0 10.10.8.0/24<br>10.10.1.0/24 Eth1/0 192.168.1.0/24 Eth1/0 Eth1/1 Fa0<br>Fa0 Eth1/1 Fa0/1<br>PC0(1)PC-PT Fa0/12811 R6(1)2811 PC1(1)PC-PT<br>Fa0/1<br>10.10.2.0/24 10.10.7.0/24<br>Fa0/1<br>Fa0/0 Fa0/0<br>2811 2811<br>R3(1) 10.10.5.0/24 R5(1)<br>PC0(1)<br>Physical Config Desktop Programming Attributes<br>Command Prompt X<br>Cisco Packet Tracer PC Command Line 1.0<br>C:\>ping 10.10.8.2<br>Pinging 10.10.8.2 with 32 bytes of data:<br>Reply from 10.10.8.2: bytes=32 time=1ms TTL=124<br>Reply from 10.10.8.2: bytes=32 time<1ms TTL=124<br>Reply from 10.10.8.2: bytes=32 time<1ms TTL=124<br>Reply from 10.10.8.2: bytes=32 time=8ms TTL=124<br>Ping statistics for 10.10.8.2:<br>Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),<br>Approximate round trip times in milli-seconds:<br>Minimum = 0ms, Maximum = 8ms, Average = 2ms<br>c:\>|<br>PC1(1)<br>Physical Config Desktop Programming Attributes<br>Command Prompt X<br>Cisco Packet Tracer PC Command Line 1.0<br>C:\>ping 10.10.1.2<br>Pinging 10.10.1.2 with 32 bytes of data:<br>Reply from 10.10.1.2: bytes=32 time=21ms TTL=124<br>Reply from 10.10.1.2: bytes=32 time<1ms TTL=124<br>Reply from 10.10.1.2: bytes=32 time<1ms TTL=124<br>Reply from 10.10.1.2: bytes=32 time=11ms TTL=124<br>Ping statistics for 10.10.1.2:<br>Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),<br>Approximate round trip times in milli-seconds:<br>Minimum = 0ms, Maximum = 21ms, Average = 8ms<br>c:\><br><!-- End of picture text -->

# Table Routing 

## R1(1) 

Router#show ip route Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2 E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area * - candidate default, U - per-user static route, o - ODR P - periodic downloaded static route 

Gateway of last resort is not set 

10.0.0.0/8 is variably subnetted, 12 subnets, 3 masks R 10.0.0.0/8 [120/2] via 192.168.1.1, 00:00:42, Ethernet1/0 C 10.10.1.0/24 is directly connected, Ethernet1/1 L 10.10.1.1/32 is directly connected, Ethernet1/1 C 10.10.2.0/24 is directly connected, FastEthernet0/1 L 10.10.2.1/32 is directly connected, FastEthernet0/1 C 10.10.3.0/24 is directly connected, FastEthernet0/0 L 10.10.3.1/32 is directly connected, FastEthernet0/0 R 10.10.4.0/24 [120/1] via 10.10.3.2, 00:00:17, FastEthernet0/0 R 10.10.5.0/24[120/1] via 10.10.2.2, 00:00:05, FastEthernet0/1 R 10.10.6.0/24 [120/2] via 10.10.3.2, 00:00:17, FastEthernet0/0 R 10.10.7.0/24[120/2] via 10.10.2.2, 00:00:05, FastEthernet0/1 R 10.10.8.0/24 [120/3] via 10.10.3.2, 00:00:17, FastEthernet0/0 

### R2(1) 

Router#show ip route Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2 E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area * - candidate default, U - per-user static route, o - ODR P - periodic downloaded static route 

Gateway of last resort is not set 

10.0.0.0/8 is variably subnetted, 11 subnets, 2 masks R 10.0.0.0/24 [120/3] via 10.10.3.1, 00:02:14, FastEthernet0/0 R 10.10.1.0/24 [120/1] via 10.10.3.1, 00:00:15, FastEthernet0/0 R 10.10.2.0/24 [120/1] via 10.10.3.1, 00:00:15, FastEthernet0/0 C 10.10.3.0/24 is directly connected, FastEthernet0/0 L 10.10.3.2/32 is directly connected, FastEthernet0/0 C 10.10.4.0/24 is directly connected, FastEthernet0/1 L 10.10.4.1/32 is directly connected, FastEthernet0/1 R 10.10.5.0/24 [120/2] via 10.10.3.1, 00:00:15, FastEthernet0/0 R 10.10.6.0/24 [120/1] via 10.10.4.2, 00:00:24, FastEthernet0/1 R 10.10.7.0/24[120/2] via 10.10.4.2, 00:00:24, FastEthernet0/1 R 10.10.8.0/24 [120/2] via 10.10.4.2, 00:00:24, FastEthernet0/1 

### R3(1) 

Router#show ip route Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2 E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area 

- - candidate default, U - per-user static route, o - ODR P - periodic downloaded static route 

Gateway of last resort is not set 

10.0.0.0/8 is variably subnetted, 11 subnets, 2 masks R 10.0.0.0/24 is possibly down, routing via 10.10.2.1, FastEthernet0/1 R 10.10.1.0/24 [120/1] via 10.10.2.1, 00:00:13, FastEthernet0/1 C 10.10.2.0/24 is directly connected, FastEthernet0/1 L 10.10.2.2/32 is directly connected, FastEthernet0/1 R 10.10.3.0/24 [120/1] via 10.10.2.1, 00:00:13, FastEthernet0/1 R 10.10.4.0/24 [120/2] via 10.10.2.1, 00:00:13, FastEthernet0/1 C 10.10.5.0/24 is directly connected, FastEthernet0/0 L 10.10.5.1/32 is directly connected, FastEthernet0/0 R 10.10.6.0/24 [120/2] via 10.10.5.2, 00:00:04, FastEthernet0/0 R 10.10.7.0/24 [120/1] via 10.10.5.2, 00:00:04, FastEthernet0/0 R 10.10.8.0/24 [120/2] via 10.10.5.2, 00:00:04, FastEthernet0/0 

### R4(1) 

Router#show ip route 

Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2 E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area 

* - candidate default, U - per-user static route, o - ODR P - periodic downloaded static route 

Gateway of last resort is not set 

10.0.0.0/8 is variably subnetted, 11 subnets, 2 masks R 10.0.0.0/24 is possibly down, routing via 10.10.6.2, FastEthernet0/0 R 10.10.1.0/24 [120/2] via 10.10.4.1, 00:00:03, FastEthernet0/1 R 10.10.2.0/24 [120/2] via 10.10.4.1, 00:00:03, FastEthernet0/1 R 10.10.3.0/24 [120/1] via 10.10.4.1, 00:00:03, FastEthernet0/1 C 10.10.4.0/24 is directly connected, FastEthernet0/1 L 10.10.4.2/32 is directly connected, FastEthernet0/1 R 10.10.5.0/24 [120/2] via 10.10.6.2, 00:00:02, FastEthernet0/0 C 10.10.6.0/24 is directly connected, FastEthernet0/0 L 10.10.6.1/32 is directly connected, FastEthernet0/0 R 10.10.7.0/24 [120/1] via 10.10.6.2, 00:00:02, FastEthernet0/0 R 10.10.8.0/24 [120/1] via 10.10.6.2, 00:00:02, FastEthernet0/0 

### R5(1) 

Router#show ip route 

Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2 E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP 

- i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area 

- - candidate default, U - per-user static route, o - ODR P - periodic downloaded static route 

Gateway of last resort is not set 

10.0.0.0/8 is variably subnetted, 11 subnets, 2 masks 

R 10.0.0.0/24 is possibly down, routing via 10.10.5.1, FastEthernet0/0 R 10.10.1.0/24 [120/2] via 10.10.5.1, 00:00:21, FastEthernet0/0 R 10.10.2.0/24 [120/1] via 10.10.5.1, 00:00:21, FastEthernet0/0 R 10.10.3.0/24 [120/2] via 10.10.5.1, 00:00:21, FastEthernet0/0 R 10.10.4.0/24 [120/2] via 10.10.7.1, 00:00:08, FastEthernet0/1 C 10.10.5.0/24 is directly connected, FastEthernet0/0 L 10.10.5.2/32 is directly connected, FastEthernet0/0 R 10.10.6.0/24 [120/1] via 10.10.7.1, 00:00:08, FastEthernet0/1 C 10.10.7.0/24 is directly connected, FastEthernet0/1 L 10.10.7.2/32 is directly connected, FastEthernet0/1 R 10.10.8.0/24 [120/1] via 10.10.7.1, 00:00:08, FastEthernet0/1 

### R6(1) 

Router#show ip route Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2 E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP 

i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area 

- - candidate default, U - per-user static route, o - ODR P - periodic downloaded static route 

Gateway of last resort is not set 

10.0.0.0/8 is variably subnetted, 12 subnets, 2 masks R 10.0.0.0/24 is possibly down, routing via 10.10.7.2, FastEthernet0/1 R 10.10.1.0/24 [120/3] via 10.10.7.2, 00:00:02, FastEthernet0/1 [120/3] via 10.10.6.1, 00:00:14, FastEthernet0/0 R 10.10.2.0/24 [120/2] via 10.10.7.2, 00:00:02, FastEthernet0/1 R 10.10.3.0/24 [120/2] via 10.10.6.1, 00:00:14, FastEthernet0/0 R 10.10.4.0/24 [120/1] via 10.10.6.1, 00:00:14, FastEthernet0/0 R 10.10.5.0/24 [120/1] via 10.10.7.2, 00:00:02, FastEthernet0/1 C 10.10.6.0/24 is directly connected, FastEthernet0/0 L 10.10.6.2/32 is directly connected, FastEthernet0/0 C 10.10.7.0/24 is directly connected, FastEthernet0/1 L 10.10.7.1/32 is directly connected, FastEthernet0/1 

# Topologi-2 



<!-- Start of picture text -->
Fa0<br>192.168.10.0/24<br>Fa0/1<br>Fa0/0br0(1)<br>10.252.10.240/24<br>Fa0/0<br>Fa0/12811 Eth1/0<br>Router1(1)<br>192.168.1.0/24 192.168.2.0/24<br>Fa0 Fa0<br>PC-PT PC-PT<br>PC3(1) PC4(1)<br><!-- End of picture text -->



<!-- Start of picture text -->
PC2(1)<br>Physical Config Desktop Programming Attributes<br>Command Prompt<br>Cisco Packet Tracer PC Command Line 1.0<br>C:\>ping 192.168.1.2<br>Pinging 192.168.1.2 with 32 bytes of data:<br>Reply from 192.168.1.2: bytes=32 time<1ms TTL=126<br>Rep1 7 1 :1...12  126<br>Reply from 192.168.1.2: bytes=32 time<1ms TTL=126<br>Reply from 192.168.1.2: bytes=32 time<1ms TTL=126<br>Ping statistics for 192.168.1.2:<br>Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),<br>Approximate round trip times in milli-seconds:<br>Minimum = 0ms, Maximum = Oms, Average = 0ms<br>C:\>ping 192.168.2.2<br>Pinging 192.168.2.2 with 32 bytes of data:<br>Reply from 192.168.2.2: bytes=32 time=4ms TTL=126<br>Reply from 192.168.2.2: bytes=32 time<1ms TTL=126<br>Reply from 192.168.2.2: bytes=32 time<1ms TTL=126<br>Reply from 192.168.2.2: bytes=32 time<1ms TTL=126<br>Ping statistics for 192.168.2.2:<br>Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),<br>Approximate round trip times in milli-seconds:<br>Minimum = Oms, Maximum = 4ms, Average = 1ms<br>C:\><br>Top<br><!-- End of picture text -->



<!-- Start of picture text -->
PC3(1)<br>Physical Config Desktop Programming Attributes<br>Command Prompt<br>Cisco Packet Tracer PC Command Line 1.0<br>C:\>ping 192.168.10.2<br>Pinging 192.168.10.2 with 32 bytes of data:<br>Reply from 192.168.10.2: bytes=32 time<1ms TTL=126<br>Reply from 192.168.10.2: bytes=32 time<1ms TTL=126<br>Reply from 192.168.10.2: bytes=32 time<1ms TTL=126<br>Reply from 192.168.10.2: bytes=32 time<1ms TTL=126<br>Ping statistics for 192.168.10.2:<br>Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),<br>Approximate round trip times in milli-seconds:<br>Minimum = Oms, Maximum = Oms, Average = Oms<br>C:\>ping 192.168.2.2<br>Pinging 192.168.2.2 with 32 bytes of data:<br>Reply from 192.168.2.2: bytes=32 time=4ms TTL=127<br>Rep 17 1  :1...1  127<br>Reply from 192.168.2.2: bytes=32 time<1ms TTL=127<br>Reply from 192.168.2.2: bytes=32 time<1ms TTL=127<br>Ping statistics for 192.168.2.2:<br>Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),<br>Approximate round trip times in milli-seconds:<br>Minimum = 0ms, Maximum = 4ms, Average = 1ms<br>c:\>|<br>Top<br>PC4(1)<br>Physical Config Desktop Programming Attributes<br>Command Prompt X<br>Cisco Packet Tracer PC Command Line 1.0<br>C:\>ping 192.168.10.2<br>Pinging 192.168.10.2 with 32 bytes of data:<br>Reply from 192.168.10.2: bytes=32 time=26ms TTL=126<br>Reply from 192.168.10.2: bytes=32 time<1ms TTL=126<br>Reply from 192.168.10.2: bytes=32 time<1ms TTL=126<br>Reply from 192.168.10.2: bytes=32 time<1ms TTL=126<br>Ping statistics for 192.168.10.2:<br>Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),<br>Approximate round trip times in milli-seconds:<br>Minimum = 0ms, Maximum = 26ms, Average = 6ms<br>C:\>ping 192.168.1.2<br>Pinging 192.168.1.2 with 32 bytes of data:<br>Reply from 192.168.1.2: bytes=32 time=24ms TTL=127<br>Reply from 192.168.1.2: bytes=32 time<1ms TTL=127<br>Reply from 192.168.1.2: bytes=32 time<1ms TTL=127<br>Reply from 192.168.1.2: bytes=32 time<1ms TTL=127<br>Ping statistics for 192.168.1.2:<br>Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),<br>Approximate round trip times in milli-seconds:<br>Minimum = 0ms, Maximum = 24ms, Average = 6ms<br>C:\><br>Top<br><!-- End of picture text -->

# Table Routing 



<!-- Start of picture text -->
Router0(1)<br>Router#show ip route<br>Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP<br>D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area<br>N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2<br>E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP<br>i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area<br>* - candidate default, U - per-user static route, o - ODR<br>P - periodic downloaded static route<br>Gateway of last resort is not set<br>10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks<br>C 10.252.10.0/24 is directly connected, FastEthernet0/0<br>L 10.252.10.242/32 is directly connected, FastEthernet0/0<br>R 192.168.1.0/24 [120/1] via 10.252.10.241, 00:00:20, FastEthernet0/0<br>R 192.168.2.0/24 [120/1] via 10.252.10.241, 00:00:20, FastEthernet0/0<br>192.168.10.0/24 is variably subnetted, 2 subnets, 2 masks<br>C 192.168.10.0/24 is directly connected, FastEthernet0/1<br>L 192.168.10.1/32 is directly connected, FastEthernet0/1<br>Router#<br>Copy Paste<br>Top<br>Router1(1)<br>Router#show ip route<br>Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP<br>D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area<br>N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2<br>E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP<br>i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area<br>* - candidate default, U - per-user static route, o - ODR<br>P - periodic downloaded static route<br>Gateway of last resort is not set<br>10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks<br>C 10.252.10.0/24 is directly connected, FastEthernet0/0<br>L 10.252.10.241/32 is directly connected, FastEthernet0/0<br>192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks<br>C 192.168.1.0/24 is directly connected, FastEthernet0/1<br>L 192.168.1.1/32 is directly connected, FastEthernet0/1<br>192.168.2.0/24 is variably subnetted, 2 subnets, 2 masks<br>C 192.168.2.0/24 is directly connected, Ethernet1/0<br>L 192.168.2.1/32 is directly connected, Ethernet1/0<br>R 192.168.10.0/24 [120/1] via 10.252.10.242, 00:00:16, FastEthernet0/0<br>Router#<br>Copy Paste<br>Top<br><!-- End of picture text -->

# **Link Drive Cisco:** 

https://drive.google.com/drive/folders/1ukLuOnLtF0uPHSISXD4mlFf3P1af EWri?usp=sharing 

# **3. Penjelasan simbol pada flags** 

|**Simbol**<br>**Flag**|**Kepanjangan**<br>**/ Istilah**|**Penjelasan & Fungsi**|**Contoh Kasus**|
|---|---|---|---|
|**U**|**Up**|Rute aktif dan antarmuka<br>(_interface_) sedang berjalan<br>normal.|Rute subnet<br>lokal yang<br>terhubung<br>langsung.|
|**G**|**Gateway**|Paket menuju tujuan harus<br>dilewatkan melalui<br>router/gateway (_next-hop_).|Akses internet<br>atau jaringan<br>eksternal via<br>router.|
|**H**|**Host**|Rute spesifik ke satu alamat<br>IP perangkat tunggal<br>(_netmask_ /32atau<br>255.255.255.255).|Interface<br>_loopback_<br>(127.0.0.1) atau<br>rute statis per-<br>host.|
|**R**|**Reinstate**|Rute<br>dikembalikan/dipulihkan<br>kembali untuk routing<br>dinamis.|Penggunaan<br>algoritma routing<br>dinamis tertentu.|
|**D**|**Dynamic**|Rute dibuat atau dipasang<br>secara otomatis oleh<br>daemon routing atau via<br>protokol ICMP_redirect_.|Menerima paket<br>_ICMP redirect_<br>dari router lokal.|
|**M**|**Modified**|Rute telah dimodifikasi<br>secara dinamis oleh protokol<br>routing atau pesan ICMP<br>_redirect_.|Rute yang<br>dialihkan<br>jalurnya secara<br>otomatis saat<br>terjadi<br>perubahan<br>topologi.|
|**A**|**Addrconf**|Rute dipasang melalui<br>konfigurasi alamat otomatis<br>(_stateless_<br>_autoconfiguration_).|Sering<br>ditemukan pada<br>konfigurasi<br>otomatis IPv6<br>(SLAAC).|
|**C**|**Cache**|Entri rute berasal dari<br>_routing cache_kernel (bukan<br>tabel statis permanen).|Cache rute<br>sementara di|



|**Simbol**<br>**Flag**|**Kepanjangan**<br>**/ Istilah**|**Penjelasan & Fungsi**|**Contoh Kasus**|
|---|---|---|---|
||||sistem operasi<br>Linux terdahulu.|
|**!**|**Reject**|Rute bertipe penolakan;<br>paket menuju target ini akan<br>langsung di-_drop_atau<br>ditolak.|Rute_blackhole_<br>atau isolasi<br>subnet tertentu.|



