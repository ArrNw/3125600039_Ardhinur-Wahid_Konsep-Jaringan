###### **LAPORAN KONSEP JARINGAN** 



<!-- Start of picture text -->
pens<br><!-- End of picture text -->

Nama : Ardhinur Wahid NRP : 3125600039 Dosen Pengampu : <mark>Dr. Ferry Astika Saputra, ST, M.Sc</mark> 

**PROGRAM STUDI D4 TEKNIK INFORMATIKA POLITEKNIK ELEKTRONIKA NEGERI SURABAYA** 

**TAHUN 2026** 

###### **Modul 1 : Routing Basic** 

###### Routing 

adalah proses pemilihan jalur untuk lalu lintas satu jaringan atau beberapa jaringan. Keputusan routing diambil oleh router 

Fungsi dasar router yaitu menghubungkan berbagai jaringan untuk komunikasi data. 



<!-- Start of picture text -->
Host 1 Host 2<br>Source Destination<br><!-- End of picture text -->

###### Cara kerja routing 

routing meneruskan paket unicast berdasarkan alamat tujuan paket. 



<!-- Start of picture text -->
OSPF / IS-IS BGP table<br>OSPF / IS-IS Static<br>process routing BGP process<br>RIB (Routing Information Base) Network 2<br>FIB (Forwarding Information Base)<br>Router<br><!-- End of picture text -->

###### **Routing Information Base (RIB)** 

###### Rute 

adalah sepotong informasi yang menggambarkan kemungkinan jalur untuk meneruskan paket oleh router menuju jaringan tujuan. 



<!-- Start of picture text -->
Router2<br>Router5<br>Router3 Router4 Destination<br><!-- End of picture text -->

Contoh rute IPv4: 

**<mark>Destination Network</mark>** **<u><mark>Next Hop Address</mark></u>** **<mark>Interface</mark>** **<u><mark>10.2.2.0/24</mark></u>** <u><mark>10.1.0.2 GigabitEthernet1</mark></u> 



<!-- Start of picture text -->
10.1.0.2<br>Router1 GigabitEthernet1 Router2 Router5<br>Destination<br>10.2.2.0/24<br>Destination Network  Next Hop Address Interface<br>2001:db8:2:2::/64  fe80::253:ff:fe11:201  GigabitEthernet1<br><!-- End of picture text -->



<!-- Start of picture text -->
fe80::253:ffe11:201<br>Router1 GigabitEthernet1 Router2 Router5<br>Destination<br>2001:db8:2:2::/64<br><!-- End of picture text -->

Routing Information Base (RIB) atau Tabel routing 

adalah kabel data yang disimpan pada router dan berisi rute ke berbagai jaringan (connected routes, static routes, dynamic routes dan informasi metrik lainnya) 

Informasi metrik dalam rute RIB: 



<!-- Start of picture text -->
Hop Count Routing Information Protocol (RIP)<br>OSPF Cost Open Shortest Path First (OSPF)<br>IS-IS Metric Intermediate System to Intermediate System (IS-IS)<br>Bandwidth<br>Enhanced Interior Gateway Routing Protocol (EIGRP)<br>Delay<br>AS Path<br>Border Gateway Protocol (BGP)<br>BGP MED<br><!-- End of picture text -->

Contoh RIB: 

• Cisco IOS 

##### IPv4 Unicast 

###### “show ip route” command 



<!-- Start of picture text -->
R1#show ip route<br>Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP<br>D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area<br>N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2<br>E1 - OSPF external type 1, E2 - OSPF external type 2<br>i - IS-IS, su - IS-IS summary, L1 - IS-IS level-1, L2 - IS-IS level-2<br>ia - IS-IS inter area, * - candidate default, U - per-user static route<br>o - ODR, P - periodic downloaded static route, H - NHRP, 1 - LISP<br>a - application route<br>+ - replicated route, % - next hop override, p - overrides from PfR<br>Gateway of last resort is not set<br>10.0.0.0/8 is variably subnetted, 24 subnets, 3 masks<br>10.0.0.1/32 is directly connected, Loopback0<br>10.0.0.2/32 [110/20] via 10.1.0.2, 00:00:37, GigabitEthernet1<br>10.0.0.3/32[110/20] via 10.1.0.6, 00:00:47, GigabitEthernet2<br>10.0.0.4/32[110/20] via 10.1.0.10, 00:00:47, GigabitEthernet3<br>10.0.0.5/32[110/30] via 10.1.0.10, 00:00:37, GigabitEthernet3<br>[110/30] via 10.1.0.6, 00:00:37, GigabitEthernet2<br>0 10.0.0.6/32[110/30] via 10.1.0.10, 00:00:47, GigabitEthernet3<br>[110/30] via 10.1.0.6, 00:00:47, GigabitEthernet2<br>10.0.255.0/24 is directly connected, GigabitEthernet8<br>10.0.255.1/32 is directly connected, GigabitEthernet8<br>10.1.0.0/30 is directly connected, GigabitEthernet1<br>(snipped)<br><!-- End of picture text -->

##### IPv6 Unicast 

###### • “show ipv6 route” command 



<!-- Start of picture text -->
R1#show ipv6 route<br>IPv6 Routing Table - default - 25 entries<br>Codes: C - Connected, L - Local, S - Static, U - Per-user Static route<br>B - BGP, R - RIP, H - NHRP, I1 - ISIS L1<br>I2 - ISIS L2, IA - ISIS interarea, IS - ISIS summary, D - EIGRP<br>EX - EIGRP external, ND - ND Default, NDp - ND Prefix, DCE - Destination<br>NDr - Redirect, RL - RPL, O - OSPF Intra, OI - OSPF Inter<br>OE1 - OSPF ext 1, OE2 - OSPF ext 2, ON1 - OSPF NSSA ext 1<br>ON2 - OSPF NSSA ext 2, la - LISP alt, 1r - LISP site-registrations<br>1d - LISP dyn-eid, lA - LISP away, a - Application<br>LC2001:DB8::1/128 [0/0]<br>via Loopbacke, receive<br>2001:DB8::2/128 [110/10]<br>via FE80::253:FF:FE11:201, GigabitEthernet1<br>0 2001:DB8::3/128 [110/10]<br>via FE80::253:FF:FE11:301, GigabitEthernet2<br>0 2001:DB8::4/128 [110/10]<br>via FE80::253:FF:FE11:401, GigabitEthernet3<br>0 2001:DB8::5/128 [110/20]<br>via FE80::253:FF:FE11:301, GigabitEthernet2<br>via FE80::253:FF:FE11:401, GigabitEthernet3<br>2001:DB8::6/128 [110/20]<br>via FE80::253:FF:FE11:301, GigabitEthernet2<br>via FE80::253:FF:FE11:401, GigabitEthernet3<br>2001:DB8:1::/127 [0/0]<br>(snipped)<br><!-- End of picture text -->

###### • Juniper Junos OS 

#### IPv4 Unicast 

###### “show route table inet.0” command 

#### IPv6 Unicast 

###### • “show route table inet6.0” command 



<!-- Start of picture text -->
apnic@R1> show route table inet.0 apnic@R1> show route table inet6.0<br>inet.0: 27 destinations, 27 routes (27 active, 0 holddown, 0 hidden) inet6.0: 32 destinations, 32 routes (32 active, 0 holddown, 0 hidden)<br>+ = Active Route, - = Last Active, * = Both + = Active Route, - = Last Active, * = Both<br>10.0.0.1/32 *[Direct/0] 00:03:55 2001:db8::1/128 *[Direct/0] 00:04:48<br>> via lo0.0 > via lo0.0<br>10.0.0.2/32 *[OSPF/10] 00:02:04, metric 20 2001:db8::2/128 *[OSPF3/10] 00:02:58, metric 20<br>> to 10.1.0.2 via ge-0/0/0.0 > to fe80::253:ff:fe12:202 via ge-0/0/0.0<br>10.0.0.3/32 *[OSPF/10] 00:01:44, metric 20 2001:db8::3/128 *[OSPF3/10] 00:02:38, metric 20<br>> to 10.1.0.6 via ge-0/0/1.0 > to fe80::253:ff:fe12:302 via ge-0/0/1.0<br>10.0.0.4/32 *[OSPF/10] 00:01:29, metric 20 2001:db8::4/128 *[OSPF3/10] 00:02:33, metric 20<br>> to 10.1.0.10 via ge-0/0/2.0 > to fe80::253:ff:fe12:402 via ge-0/0/2.0<br>10.0.0.5/32 *[OSPF/10] 00:01:29, metric 30 2001:db8::5/128 *[OSPF3/10] 00:02:23, metric 30<br>to 10.1.0.6 via ge-0/0/1.0 to fe80::253:ff:fe12:302 via ge-0/0/1.0<br>to 10.1.0.10 via ge-0/0/2.0 to fe80::253:ff:fe12:402 via ge-0/0/2.0<br>10.0.0.6/32 *[OSPF/10] 00:01:19, metric 30 2001:db8::6/128 *[OSPF3/10] 00:02:18, metric 30<br>to 10.1.0.6 via ge-0/0/1.0 to fe80::253:ff:fe12:302 via ge-0/0/1.0<br>> to 10.1.0.10 via ge-0/0/2.0 to fe80::253:ff:fe12:402 via ge-0/0/2.0<br>10.0.255.0/24 *[Direct/0] 00:43:22 2001:db8:1::/127 *[Direct/0] 00:04:37<br>> via fxp0.0 > via ge-0/0/0.0<br>10.0.255.1/32 *[Local/0] 00:43:22 2001:db8:1::/128 *[Local/0] 00:04:37<br>Local via fxp0.0 Local via ge-0/0/0.0<br>10.1.0.0/30 *[Direct/0] 00:03:55 2001:db8:1:1::/127 *[Direct/0] 00:04:37<br>> via ge-0/0/0.0 > via ge-0/0/1.0<br>(snipped) (snipped)<br><!-- End of picture text -->

###### • Mikrotik Router OS 

### IPv4 Unicast 

###### “/ip route print” command 

### IPv6 Unicast 

###### • “/ipv6 route print” command 



<!-- Start of picture text -->
[apnic@R1] > /ip route print [apnic@R1] > /ipv6 route print<br>Flags: X - disabled, A - active, D - dynamic, Flags: X - disabled, A - active, D - dynamic, C - connect, S - static,<br>connect, S - static, r - rip, b - bgp, o - ospf, m- mme, r - rip, o - ospf, b - bgp, U - unreachable<br>blackhole, U - unreachable, P - prohibit DST-ADDRESS GATEWAY DISTANCE<br>DST-ADDRESS PREF-SRC GATEWAY DISTANCE 2001:db8::1/128 BR-LOOPBACK<br>10.0.0.1/32 10.0.0.1 BR-LOOPBACK θ Flags 2001:db8::2/128 fe80::253:ff:fe13:201... 110<br>10.0.0.2/32 10.1.0.2 110 2001:db8::3/128 fe80::253:ff:fe13:301... 110<br>10.0.0.3/32 10.1.0.6 110 2001:db8::4/128 fe80::253:ff:fe13:401... 110<br>AD 10.0.0.4/3210.0.0.5/32 10.1.0.1010.1.0.6 110110 2001:db8::5/128 fe80::253:ff:fe13:401...fe80::253:ff:fe13:301... 110<br>10.1.0.10 ADO 2001:db8::6/128 fe80::253:ff:fe13:401.. 110<br>ADO 10.0.0.6/32 10.1.0.6 110 fe80::253:ff:fe13:301...<br>10.1.0.10 2001:db8:1::/126 ether1 θ<br>10.0.255.0/24 10.0.255.1 ether8 θ 2001:db8:1:1::/126 ether2<br>10.1.0.0/30 10.1.0.1 ether1 θ 2001:db8:1:2::/126 ether3<br>10.1.0.4/30 10.1.0.5 ether2 θ 2001:db8:1:3::/126 fe80::253:ff:fe13:201... 110<br>10.1.0.8/30 10.1.0.9 ether3 θ fe80::253:ff:fe13:301...<br>10 ADo 10.1.0.12/30 10.1.0.6 110 10 ADO 2001:db8:1:4::/126 fe80::253:ff:fe13:401... 110<br>10.1.0.2 fe80::253:ff:fe13:201...<br>11ADO 10.1.0.16/30 10.1.0.2 110 11 ADO 2001:db8:1:5::/126 fe80::253:ff:fe13:401... 110<br>10.1.0.10 fe80::253:ff:fe13:301...<br>12ADO 10.1.0.20/30 10.1.0.6 110 2001:db8:1:6::/126 fe80::253:ff:fe13:301... 110<br>10.1.0.10 2001:db8:1:7::/126 fe80::253:ff:fe13:301... 110<br>13ADo 10.1.0.24/30 10.1.0.6 110 2001:db8:1:8::/126 fe80::253:ff:fe13:401... 110<br>14ADO 10.1.0.28/30 10.1.0.6 110 2 3 14 15ååå 2001:db8:1:9::/126 fe80::253:ff:fe13:401... 110<br>(snipped) (snipped)-..<br><!-- End of picture text -->

###### Forwarding Information Base (FIB) 

adalah tabel data ringkas dan kompatibel dengan perangkat hardware yang digunakan oleh router dalam proses penerusan paket aktual. 

###### Isi FIB: 



<!-- Start of picture text -->
All active routes from RIB<br>RIB (Routing table) Policy-Based Routing (PBR)<br>rules<br>FIB (Forwarding table)<br>Load sharing methods<br>Router<br>Each platform may have proprietary<br>features and optimizations<br><!-- End of picture text -->

###### Cara melihat FIB: 

- Cisco IOS 

##### IPv4 Unicast 

###### “show ip cef” command 

|R1#show ip cef<br>Prefix<br>|Next Hop<br>|Interface<br>|
|---|---|---|
|10.0.0.1/32<br>|<br>receive<br>|Loopback0<br>|
|10.0.0.2/32|10.1.0.2|GigabitEthernet1<br>|
|10.0.0.3/32<br>|10.1.0.6<br>|GigabitEthernet2<br>|
|10.0.0.4/32<br>|10.1.0.10<br>|GigabitEthernet3<br>|
|10.0.0.5/32|10.1.0.6|GigabitEthernet2<br>|
||10.1.0.10<br>|GigabitEthernet3<br>|
|10.0.0.6/32<br>10.1.0.0/30<br>|10.1.0.6<br>10.1.0.10<br>attached<br>|GigabitEthernet2<br>GigabitEthernet3<br>GigabitEthernet1<br>|
|10.1.0.0/32|receive|GigabitEthernet1|
|(snipped)|||



##### IPv6 Unicast 

###### • “show ipv6 cef” command 

R1#show ipv6 cef 2001:DB8::1/128 receive for Loopback0 2001:DB8::2/128 nexthop FE80::253:FF:FE11:201 GigabitEthernet1 2001:DB8::3/128 nexthop FE80::253:FF:FE11:301 GigabitEthernet2 2001:DB8::4/128 nexthop FE80::253:FF:FE11:401 GigabitEthernet3 2001:DB8::5/128 nexthop FE80::253:FF:FE11:301 GigabitEthernet2 nexthop FE80::253:FF:FE11:401 GigabitEthernet3 2001:DB8::6/128 nexthop FE80::253:FF:FE11:301 GigabitEthernet2 nexthop FE80::253:FF:FE11:401 GigabitEthernet3 --- (snipped) 

- Juniper Junos OS 

#### IPv4 Unicast 

###### “show route forwarding-table family inet” command 



<!-- Start of picture text -->
apnic@R1> show route forwarding-table family inet<br>Routing table: default.inet<br>Internet:<br>Destination Type RtRef Next hop Type IndexNhRef Netif<br>0.0.0.0/32Default permperm rjctdscd 3634<br>10.0.0.1/32 intf e10.0.0.1 10oc[ 594<br>10.0.0.2/32 user 10.1.0.2 ucst 695 ge-0/0/0.0<br>10.0.0.3/32 user e10.1.0.6 ucst 600 ge-0/0/1.0<br>10.0.0.4/32 user 0 10.1.0.10 ucst 601 ge-0/0/2.0<br>10.0.0.5/32 user θ ulst 262144<br>10.1.0.6 ucst 600 ge-0/0/1.0<br>10.1.0.10 ucst 601 ge-0/0/2.0<br>10.0.0.6/32 user ulst 262144<br>10.1.0.610.1.0.10 ucstucst 601600 ge-0/0/2.0ge-0/0/1.0<br>10.1.0.0/30 intf rslv 552 ge-0/0/0.0<br>….- (snipped)<br><!-- End of picture text -->

##### IPv6 Unicast 

- “show route forwarding-table family inet6” command 



<!-- Start of picture text -->
apnic@R1> show route forwarding-table family inet6<br>Routing table: default.inet6<br>Internet6:<br>Destination Type RtRef Next hop Type IndexNhRef Netif<br>Default2001:db8::1/128::/128 permintfperm 02001:db8::1 loclrjctdscd 5954244 111<br>2001:db8::2/128 user 0 fe80::253:ff:fe12:202<br>ucst 604 ge-0/0/0.0<br>2001:db8::3/128 user 0 fe80::253:ff:fe12:302<br>ucst 605 7 ge-0/0/1.0<br>2001:db8::4/128 user 0 fe80::253:ff:fe12:402<br>ucst 606 ge-0/0/2.0<br>2001:db8::5/128 user ulst 262147<br>fe80::253:ff:fe12:302<br>ucst 605 ge-0/0/1.0<br>fe80::253:ff:fe12:402<br>2001:db8::6/128 user θ ucstulst 262147606 7 ge-0/0/2.0<br>fe80::253:ff:fe12:302<br>ucst 605 ge-0/0/1.0<br>fe80::253:ff:fe12:402<br>ucst 606 ge-0/0/2.0<br>-- (snipped) …<br><!-- End of picture text -->

###### Longest Prefix Match 

- Satu alamat tujuan cocok dengan lebih dari satu entri di forwarding tabel. 

- Router akan memilih dan menggunakan entri yang paling spesifik untuk meneruskan paket. 

   - Entri yang paling spesifik adalah dengan mask subnet terpanjang di antara entri yang cocok, entri ini cocok dengan jumlah terbesar bit alamat awal dari alamat tujuan. 

IPv4: 



<!-- Start of picture text -->
Destination<br>IP = 10.2.2.2<br>Network 1 Network 2<br>FIB<br>(Forwarding table)<br>There are 2 10.2.2.0/24 Subnet Mask length =24 Longer!<br>entries matched,<br>which one should 10.0.0.0/8 Subnet Mask length =8<br>the Router use?<br><!-- End of picture text -->

Sehingga 10.2.2.0/24 yang lebih spesifik dan di pilih untuk paket forwarding ke tujuan 10.2.2.2. 

IPv6: 



<!-- Start of picture text -->
Destination IP =<br>2001:db8:2:2::2<br>Network 1 Network 2<br>FIB<br>(Forwarding table)<br>2001:db8:2:2::/64 Subnet Mask length =64 Longer!<br>2001:db8::/32 Subnet Mask length =32<br><!-- End of picture text -->

Sehingga 2001:db8:2:2::/64 yang lebih spesifik dan dipilih untuk paket forwarding ke tujuan 2001:db8:2:2::2. 

###### **Connected Routes** 

adalah jaringan yang langsung terpasang ke salah satu interface router. 

- Rute terhubung otomatis dibuat oleh router jika alamat IPv4 atau IPv6 dikonfigurasikan pada interface router aktif 

- Rute terhubung menunjukkan bahwa jaringan tertentu langsung terhubung ke router `o` Dapat dijangkau via salah satu interface router 

   - Tanpa ada alamat hop berikutnya untuk rute terhubung 

Contoh topologi jaringan: 

IPv4: 



<!-- Start of picture text -->
10.1.0.0/30<br>GigabitEthernet1 GigabitEthernet1<br>R1 R2<br>Destination Network  Next Hop Address Interface<br>10.1.0.0/30  - GigabitEthernet1<br><!-- End of picture text -->

Setelah alamat IPv4 10.1.0.1/30 dikonfigurasikan pada interface GigabitEthernet1 R1, R1 akan otomatis membuat rute terhubung IPv4 dalam tabel routing IPv4. Rute terhubung ini menunjukkan bahwa jaringan 10.1.0.0/30 dapat dijangkau via GigabitEthernet1. 

IPv6: 



<!-- Start of picture text -->
10.1.0.0/30<br>::0 2001:db8:1::/127 ::1<br>GigabitEthernet1 GigabitEthernet1<br>R1 R2<br>Destination Network  Next Hop Address  Interface<br>2001:db8:1::/127  - GigabitEthernet1<br><!-- End of picture text -->

alamat IPv6 2001:db8:1::/127 dikonfigurasi pada antarmuka GigabitEthernet1 milik R1, R1 secara otomatis akan membuat rute terhubung (connected route) 2001:db8:1::/127 di dalam tabel peruteannya (routing table) 

Static Routes 

adalah rute statis dikonfigurasi secara manual oleh administrator jaringan. Untuk memberi tahu router mengenai lompatan berikutnya (next hop) dalam penerusan paket menuju jaringan tujuan tertentu. 

Nilai konfigurasi: 

- Destination Network 

- Next Hop Address 

- Interface 

Contoh: 



<!-- Start of picture text -->
10.1.0.0/30 2 10.2.2.0/24<br>2001:db8:1::/127 ::1 :1 2001:db8:2:2::/64<br>GigabitEthernet1 GigabitEthernet1 GigabitEthernet7 I<br>R1 R2 H2<br><!-- End of picture text -->

R1 mengetahui jaringan terhubung langsung, tetapi R1 tidak tau jjaringan lainnya setelah R2, jadi R1 tidak akan dapat meneruskan paket ke jaringan tersebut. 

|**Destination Network**|**Next Hop Address**|**Interface**|
|---|---|---|
|**10.1.0.0/3**|-|GigabitEthernet1|
|**2001:db8:1::/127**|-|GigabitEthernet1|



Konfigurasi statik route: 



<!-- Start of picture text -->
Destination Network Next Hop Address<br>Cisco IOS<br><!-- End of picture text -->

R1(config)# ip route 10.2.2.0 255.255.255.0 10.1.0.2 R1(config)# ipv6 route 2001:db8:2:2::/64 2001:db8:1::1 



<!-- Start of picture text -->
10.1.0.0/30 10.2.2.0/24<br>2001:db8:1::/127 ::1 2001:db8:2:2::/64<br>-010/0 ge-0/0/0 ge-0/0/6 1<br>R2 H2<br>Juniper Junos OS<br><!-- End of picture text -->

apnic@R1# set routing-options static route 10.2.2.0/24 nexthop 10.1.0.2 apnic@R1# set routing-options rib inet6.0 static route 2001:db8:2:2::/64 next-hop 2001:db8:1::1 



<!-- Start of picture text -->
10.1.0.0/30 10.2.2.0/24<br>2001:db8:1::/126 ::1 2001:db8:2:2::/64<br>ether1 ether7<br>R1 R2 H2<br><!-- End of picture text -->

###### MikroTik RouterOS 

[apnic@R1] > /ip route add dst-address=10.2.2.0/24 gateway=10.1.0.2 [apnic@R1] > /ipv6 route add dst-address=2001:db8:2:2::/64 gateway=2001:db8:1::2 

###### Routing Protocols 

adalah bahasa yang digunakan oleh sebuah _router_ untuk berkomunikasi dengan router lainnya guna saling bertukar informasi mengenai jaringan secara dinamis. 

###### **Jenis Dynamic Routing Protocols:** 



<!-- Start of picture text -->
Dynamic Routing Protocols<br>RIPv1 IGRP OSPFv2 BGP<br>RIPv2 EIGRP OSPFv3<br>RIPng IS-IS<br><!-- End of picture text -->

Classification Dynamic Routing Protocols 

- **IGP (** **_Interior Gateway Protocol_ )** : Digunakan untuk bertukar informasi perutean ( _routing_ ) antarperute ( _router_ ) di dalam satu _Autonomous System_ (AS) yang sama. 

- **EGP (** **_Exterior Gateway Protocol_ )** : Digunakan untuk bertukar informasi perutean antar- _Autonomous System_ (AS) yang berbeda. 

###### **Definisi** **_Autonomous System_ (AS):** 

_Autonomous System_ (AS) adalah kumpulan jaringan dan perute yang berada di bawah kendali satu entitas (organisasi/pengelola) yang menerapkan kebijakan perutean yang seragam terhadap jaringan-jaringan lainnya. 



<!-- Start of picture text -->
Dynamic Routing Protocols<br>IGP EGP<br>(Interior Gateway Protocol) (Exterior<br>RIPv1 IGRP OSPFv2<br>BGP<br>RIPv2 EIGRP OSPFv3<br>RIPng IS-IS<br><!-- End of picture text -->

Contoh: 



<!-- Start of picture text -->
IGP & EGP (中)<br>深<br>AS65000 Exterior Gateway Protocol AS65001<br>Interior Gateway Protocols Interior Gateway Protocols<br>RIPv1/RIPv2/RIPng RIPv1/ RIPv2/ RIPng<br>IGRP/EIGRP IGRP/EIGRP<br>OSPFv2/OSPFv3 OSPFv2/OSPFv3<br>IS-IS IS-IS<br>Dasar Algooritma:<br>Dynamic Routing Protocols<br>IGP EGP<br>(Interior Gateway Protocol) (Exterior Gateway Protocol)<br>Distance-Vector Protocol Link-State Protocol Path-Vector Protocol<br>RIPv1 IGRP OSPFv2<br>BGP<br>RIPv2 EIGRP OSPFv3<br>RIPng IS-IS<br><!-- End of picture text -->

karakteristik dari **Distance-Vector Routing Protocols** 

|**Karakteristik**|**Penjelasan (Distance-Vector)**|
|---|---|
|**Dissemination**(Penyebaran<br>Informasi)|Memperbarui jarak (_distance_) berdasarkan informasi jarak dari<br>perute tetangga (_neighbor_).|
|**Topology**<br>(Pemahaman<br>Topologi)|Melihat gambaran jaringan hanya berdasarkan sudut pandang<br>perute tetangga (_"routing by rumor"_).|
|**Algorithm**(Algoritma)|Menggunakan algoritma**Bellman-Ford Shortest Path**.|
|**Updates**<br>(Pembaruan<br>Informasi)|Mengirimkan pembaruan tabel rute secara penuh dan berkala<br>(_periodic full updates_).|
|**Convergence**(Konvergensi)|Cenderung lambat (_slow_) dalam mencapai keselarasan tabel<br>rute di seluruh jaringan.|
|**Loops**(Peluang Terjadinya|Rentan terhadap masalah_routing loops_.|



|**Karakteristik**|**Penjelasan (Distance-Vector)**|
|---|---|
|Loop)||
||• RIPv1 (RFC1058)|
||• RIPv2 (RFC2453)|
|**Protocols**(Contoh Protokol)|• IGRP (_Cisco Proprietary_)|
||• EIGRP (RFC7868)|



###### karakteristik dari **Link-State Routing Protocols** 

|**Karakteristik**|**Penjelasan (Link-State)**|
|---|---|
|**Dissemination**<br>(Penyebaran Informasi)|Membanjiri (_floods_) informasi topologi ke seluruh perute (_routers_)<br>di dalam domain perutean.|
|**Topology**<br>(Pemahaman<br>Topologi)|Memiliki sudut pandang yang sama dan utuh mengenai<br>keseluruhan topologi jaringan (_common view of entire topology_).|
|**Algorithm**(Algoritma)|Menggunakan algoritma jalur terpendek**Dijkstra**(_Dijkstra's_<br>_Shortest Path_).|
|**Updates**<br>(Pembaruan<br>Informasi)|Pembaruan hanya dikirimkan sebagian dan dipicu oleh adanya<br>perubahan kondisi/peristiwa (_event-triggered partial updates_).|
|**Convergence**<br>(Konvergensi)|Proses mencapai keselarasan tabel rute berlangsung cepat (_fast_).|
|**Loops**<br>(Peluang<br>Terjadinya Loop)|Lebih tidak rentan terhadap terjadinya perulangan rute (_less_<br>_subjected to routing loops_).|
||• OSPFv2 (RFC2328)|
|**Protocols**<br>(Contoh<br>Protokol)|• OSPFv3 (RFC5340)|



|**Karakteristik**|**Penjelasan (Link-State)**|
|---|---|
||• IS-IS (RFC1195)|



###### karakteristik dari **Path-Vector Routing Protocols** 

|**Karakteristik**|**Penjelasan (Path-Vector)**|
|---|---|
|**Dissemination**(Penyebaran<br>Informasi)|Memperbarui jalur (_paths_) berdasarkan jalur yang diterima dari<br>perute rekanan (_peer's paths_).|
|**Topology**<br>(Pemahaman<br>Topologi)|Melihat topologi jaringan hanya berdasarkan sudut pandang<br>rekanan (_peer's perspective_).|
|**Algorithm**(Algoritma)|Menggunakan kebijakan lokal untuk menentukan peringkat<br>jalur (_local policy to rank paths_).|
|**Updates**<br>(Pembaruan<br>Informasi)|Menggunakan pembaruan bertahap (_incremental updates_) yang<br>hanya dikirim saat ada perubahan.|
|**Convergence**(Konvergensi)|Proses konvergensi berlangsung lambat (_slow_).|
|**Loops**(Peluang Terjadinya<br>Loop)|Tidak mengalami perulangan rute antar-AS (_no inter-AS_<br>_routing loops_).|
|**Protocols**(Contoh Protokol)|• BGP (RFC4271)|



###### tabel perbandingan **Distance-Vector vs. Link-State vs. Path-Vector** : 

|**Karakteristik**|**Distance-Vector**|**Link-State**|**Path-Vector**|
|---|---|---|---|
|**Dissemination**<br>(Penyebaran<br>Informasi)|Memperbarui<br>jarak berdasarkan<br>jarak dari tetangga<br>(_neighbor_).|Menyebarkan<br>(_floods_)<br>informasi<br>topologi<br>ke<br>semua<br>router<br>dalam<br>domain perutean.|Memperbarui jalur<br>(_paths_) berdasarkan<br>informasi jalur dari<br>rekan (_peer_).|
|**Topology**<br>(Pemahaman<br>Topologi)|Berdasarkan sudut<br>pandang<br>router<br>tetangga.|Memiliki<br>pandangan<br>umum yang utuh terhadap<br>seluruh topologi jaringan.|Berdasarkan sudut<br>pandang<br>router<br>rekan (_peer_).|
|**Algorithm**|Bellman-Ford|Dijkstra's Shortest Path.|Kebijakan<br>lokal|



|**Karakteristik**|**Distance-Vector**|**Link-State**|**Path-Vector**|
|---|---|---|---|
|(Algoritma)|Shortest Path.||untuk menentukan<br>peringkat<br>rute<br>(_local_<br>_policy_<br>_to_<br>_rank paths_).|
|**Updates**<br>(Pembaruan<br>Informasi)|Pembaruan penuh<br>secara<br>berkala<br>(_periodic_<br>_full_<br>_updates_).|Pembaruan parsial yang<br>dipicu<br>oleh<br>suatu<br>kejadian/perubahan (_event-_<br>_triggered partial updates_).|Pembaruan<br>bertahap<br>(_incremental_<br>_updates_).|
|**Convergence**<br>(Kecepatan<br>Konvergensi)|Lambat (_slow_).|Cepat (_fast_).|Lambat (_slow_).|
|**Loops**(Peluang<br>Terjadinya Loop)|Rentan<br>terhadap<br>_routing loops_.|Kurang rentan terhadap<br>_routing loops_.|Tidak ada_routing_<br>_loops_antar-AS (_no_<br>_inter-AS_<br>_routing_<br>_loops_).|
||•<br>RIPv1<br>(RFC1058)|||
|**Protocols**<br>(Contoh<br>Protokol)|•<br>RIPv2<br>(RFC2453)<br>•<br>IGRP<br>(Cisco<br>Proprietary)|• OSPFv2 (RFC2328)<br>• OSPFv3 (RFC5340)<br>• IS-IS (RFC1195)|• BGP (RFC4271)|
||•<br>EIGRP<br>(RFC7868)|||



###### Routing Protocols Supporting IPv4: 



<!-- Start of picture text -->
RIPv1 IGRP OSPFv2<br>BGP<br>RIPv2 EIGRP OSPFv3<br>IS-IS<br><!-- End of picture text -->

Routing Protocols Supporting IPv6: 



<!-- Start of picture text -->
BGP<br>EIGRP OSPFv3<br>RIPng IS-IS<br><!-- End of picture text -->

# **Modul 2: Static Routes** 

Default Routes 

sebuah rute yang menetapkan aturan penerusan paket ( _packet forwarding rule_ ) yang digunakan ketika tidak ada rute spesifik yang ditemukan untuk suatu alamat tujuan tertentu. 

Rute default ( _default route_ ) juga dikenal sebagai **_gateway of last resort_** , yang umumnya digunakan untuk perutean ke internet. 

Default Route Format: 



<!-- Start of picture text -->
Destination networkSubnet mask length<br>IPv4 default route 0.0.0.0<br>IPv6 default route<br>Internet<br>R1 R2 H2<br>FIB<br>IPv4 Default Route 0.0.0.0/0<br>IPv6 Default Route ::/0<br><!-- End of picture text -->

Contoh Rute default statik (Cisco IOS) 



<!-- Start of picture text -->
10.1.0.0/30 10.2.2.0/24<br>::0 2001:db8:1::/127 2001:db8:2:2::/64<br>Internet<br>GigabitEthernet1 GigabitEthe GigabitEthernet7 1<br>R1 R2 H2<br><!-- End of picture text -->

- R1 terhubung ke Internet. 

- R2 akan merutekan lalu lintas ke Internet melalui R1 menggunakan rute _default_ statis ( _static default routes_ ): 

   - Rute _default_ IPv4: 0.0.0.0/0 dengan alamat _next hop_ 10.1.0.1. 

- Rute _default_ IPv6: ::/0 dengan alamat _next hop_ 2001:db8:1::. 

Cisco IOS R2(config)# ip route 0.0.0.0 0.0.0.0 10.1.0.1 R2(config)# ipv6 route ::/0 2001:db8:1:: 

Contoh Rute default statik (Junipe Junos OS) 



<!-- Start of picture text -->
2001:db8:1::/12710.1.0.0/30 ::1 2001:db8:2:2::/6410.2.2.0/24 2<br>Internet ge-0/0/0 ge /0/0 ge-0/0/6<br>R1 R2 H2<br><!-- End of picture text -->

- R1 terhubung ke Internet. 

- R2 akan merutekan lalu lintas ke Internet melalui R1 menggunakan rute _default_ statis ( _static default routes_ ): 

   - Rute _default_ IPv4: 0.0.0.0/0 dengan alamat _next hop_ 10.1.0.1. 

   - Rute _default_ IPv6: ::/0 dengan alamat _next hop_ 2001:db8:1::. 

Juniper Junos OS apnic@R2# set routing-options static route 0.0.0.0/0 nexthop 10.1.0.1 apnic@R2# set routing-options rib inet6.0 static route ::/0 Administrator next-hop 2001:db8:1:: 

Contoh Rute default statik (MikroTik RouterOS) 



<!-- Start of picture text -->
10.1.0.0/30 10.2.2.0/24<br>Internet ether1 2001:db8:1::/126 ::2 ethe::1 2001:db8:2:2::/64 11<br>R1 R2 H2<br><!-- End of picture text -->

- R1 terhubung ke Internet. 

- R2 akan merutekan lalu lintas ke Internet melalui R1 menggunakan rute _default_ statis ( _static default routes_ ): 

   - Rute _default_ IPv4: 0.0.0.0/0 dengan alamat _next hop_ 10.1.0.1. 

   - Rute _default_ IPv6: ::/0 dengan alamat _next hop_ 2001:db8:1::. 

###### MikroTik RouterOS 

[apnic@R2] > /ip route add dst-address=0.0.0.0/0 gateway=10.1.0.1 [apnic@R2] > /ipv6 route add dst-address=::/0 gateway=2001:db8:1::1 [apnic@R2] > /ip route add gateway=10.1.0.1 Administrator [apnic@R2] > /ipv6 route add gateway=2001:db8:1::1 

###### Black Hole Routes 

- **_Black Holes_** merujuk pada titik atau lokasi dalam jaringan tempat lalu lintas data dibuang secara diam-diam ( _silently discarded_ ) tanpa memberi tahu pengirim ( _sender_ ). 

- **Rute** **_Black Hole_** adalah rute jaringan yang tidak mengarah ke mana pun ( _goes nowhere_ ); setiap paket yang cocok dengan rute ini akan dibuang dan tidak diteruskan ( _discarded rather than forwarded_ ). 

   - Juga dikenal sebagai **Rute Kosong (** **_Null routes_ )** . 

Destination Operation 10.2.2.100/32 Discard 

###### **Contoh Penerapan Rute** **_Black Hole_ (** **_Example of Black Hole Routes_ )** 

- **_Black Hole filtering_** : 

   - Membuang paket di tingkat _routing_ ( _routing level_ ) berdasarkan alamat tujuan ( _destination address_ ). 

   - Berfungsi menyerupai _firewall_ sederhana dengan kapabilitas terbatas ( _very limited firewall_ ). 



<!-- Start of picture text -->
Victim host: 10.2.2.100<br>Internet<br>R1<br>Destination Operation<br>Black Hole route 10.2.2.100/32 Discard<br>Discard the<br>packets!<br><!-- End of picture text -->

- **Target (** **_Victim host_ )** : Perangkat dengan alamat IP 10.2.2.100 di dalam jaringan internal sedang menjadi target lalu lintas (misalnya serangan DDoS/trafik berbahaya). 

- • **Aksi pada Perute (R1)** : 

   - Ditambahkan rute _Black Hole_ pada tabel perutean dengan tujuan 10.2.2.100/32 dan status aksi **Discard** . 

   - Setiap paket dari Internet yang ditujukan ke host tersebut langsung dibuang ( _discarded_ ) oleh R1, sehingga lalu lintas berbahaya tidak membebani jaringan lokal maupun perangkat korban. 

###### **Contoh Rute Black Hole Statis pada Cisco IOS (** **_Static Black Hole Route Example_ )** 



<!-- Start of picture text -->
10.1.0.0/30 10.2.2.0/24 Victim: 10.2.2.100<br>2001:db8:1::/127 2001:DB8:2:2::/64 2001:db8:2:2::100<br>bitEthernet1 GigabitEthernet1<br>R1 R2<br><!-- End of picture text -->

###### **1. Konfigurasi Rute Biasa ke R2** 

Konfigurasi rute statis untuk mengarahkan lalu lintas jaringan menuju 10.2.2.0/24 dan 2001:db8:2:2::/64 melalui router R2: 

R1(config)# ip route 10.2.2.0 255.255.255.0 10.1.0.2 R1(config)# ipv6 route 2001:db8:2:2::/64 2001:db8:1::1 

###### **2. Konfigurasi Rute Black Hole (** **_Null0_ )** 

Konfigurasi rute _black hole_ untuk membuang lalu lintas yang ditujukan ke host yang tidak tepercaya ( _untrusted host_ ) atau korban serangan (10.2.2.100 dan 2001:db8:2:2::100): 

R1(config)# ip route 10.2.2.100 255.255.255.255 Null0 R1(config)# ipv6 route 2001:db8:2:2::100/128 Null0 

###### **3. Menonaktifkan Pesan Kesalahan ICMP** 

Bertujuan untuk mencegah router mengirimkan pesan balasan _ICMP unreachable_ kepada pengirim paket (agar paket dibuang secara senyap / _silently discarded_ ): 

R1(config)# interface Null0 R1(config-if)# no ip unreachables R1(config-if)# no ipv6 unreachables 

**Contoh Rute Black Hole Statis pada Juniper Junos OS (** **_Static Black Hole Route Example_ )** 



<!-- Start of picture text -->
10.1.0.0/30 10.2.2.0/24 Victim: 10.2.2.100<br>::0 2001:db8:1::/127 2001:DB8:2:2::/64 2001:db8:2:2::100<br>R1 R2<br><!-- End of picture text -->

###### **1. Konfigurasi Rute Biasa ke R2** 

Mengonfigurasi rute statis untuk mengarahkan lalu lintas jaringan menuju 10.2.2.0/24 dan 2001:db8:2:2::/64 ke router R2: 

apnic@R1# set routing-options static route 10.2.2.0/24 next-hop 10.1.0.2 apnic@R1# set routing-options rib inet6.0 static route 2001:db8:2:2::/64 next-hop 2001:db8:1::1 

###### **2. Konfigurasi Rute Black Hole (** **_Discard_ )** 

Mengonfigurasi rute _black hole_ untuk membuang lalu lintas yang ditujukan ke host yang tidak tepercaya ( _untrusted host_ ) atau korban serangan (10.2.2.100 dan 2001:db8:2:2::100): 

apnic@R1# set routing-options static route 10.2.2.100/32 discard apnic@R1# set routing-options rib inet6.0 static route 2001:db8:2:2::100/128 discard 

**Contoh Rute Black Hole Statis pada MikroTik RouterOS (** **_Static Black Hole Route Example_ )** 



<!-- Start of picture text -->
Victim: 10.2.2.100<br>10.1.0.0/30<br>2001:db8:1::/126 2001:db8:2:2::100<br>ether1<br>R1 R2 只<br><!-- End of picture text -->

###### **1. Konfigurasi Rute Biasa ke R2** 

Mengonfigurasi rute statis untuk mengarahkan lalu lintas jaringan menuju 10.2.2.0/24 dan 2001:db8:2:2::/64 ke router R2: 

[apnic@R1] > /ip route add dst-address=10.2.2.0/24 gateway=10.1.0.2 [apnic@R1] > /ipv6 route add dst-address=2001:db8:2:2::/64 gateway=2001:db8:1::2 

###### **2. Konfigurasi Rute Black Hole (** **_Discard Traffic_ )** 

Mengonfigurasi rute _black hole_ untuk membuang lalu lintas yang ditujukan ke host yang tidak tepercaya atau target serangan (10.2.2.100 dan 2001:db8:2:2::100): 

[apnic@R1] > /ip route add dst-address=10.2.2.100/32 type=blackhole [apnic@R1] > /ipv6 route add dst-address=2001:db8:2:2::100/128 type=unreachable 

###### **Rute Statis Mengambang (** **_Floating Static Route_ )** 

- **Rute statis mengambang (** **_floating static route_ )** adalah rute statis yang dikonfigurasikan dengan nilai _Administrative Distance_ (AD) yang lebih tinggi dibandingkan rute statis lainnya atau rute dinamis. 

- Dapat digunakan sebagai jalur cadangan ( _backup_ ) untuk rute lain yang memiliki nilai AD lebih rendah. 

- Ketika jalur utama ( _primary path_ ) tidak tersedia atau terputus, lalu lintas jaringan dapat dialihkan secara otomatis melalui jalur cadangan ( _backup path_ ). 

###### **Administrative Distance pada Rute Statis (** **_Administrative Distance of Static Routes_ )** 

- Secara _default_ , rute statis memiliki nilai _Administrative Distance_ (AD) yang sangat rendah, yang berarti rute statis lebih diprioritaskan ( _more preferred_ ) dibandingkan protokol perutean lainnya. 

- Nilai _Administrative Distance_ dapat disesuaikan atau diubah secara manual oleh administrator jaringan ( _network administrator_ ). 

###### **Perbandingan Nilai AD pada Berbagai Sistem Operasi Router:** 

|**Protokol (Protocol)**|**Cisco IOS**|**Juniper Junos OS**|**MikroTik RouterOS**|
|---|---|---|---|
|**Connected**|0|0|0|
|**Static**|**1**|**5**|**1**|
|**eBGP**|20|170|20|
|**OSPF (Internal)**|110|10|110|
|**OSPF (External)**|110|150|110|
|**IS-IS (Level-1 Internal)**|_(lanjutan)_|_(lanjutan)_|_(lanjutan)_|



###### **Contoh Penerapan Rute Statis Mengambang (** **_Floating Static Route Example_ )** 

- **Rute statis mengambang (** **_floating static route_ )** adalah rute statis yang dikonfigurasikan dengan nilai _Administrative Distance_ (AD) yang lebih tinggi daripada rute statis lainnya atau rute dinamis. 



<!-- Start of picture text -->
Status Destination Interface<br>Inactive 10.2.2.0/24 GigabitEthernet1<br>Active 10.2.2.0/24 GigabitEthernet2 Floating static route<br>Primary Path<br>x<br>bitEthernet2 GigabitEthernet7<br>R1 Backup Path R2 H2<br>Destination<br>• Dalam kondisi normal, lalu lintas dari R1 menuju subnet 10.2.2.0/24 (host tujuan H2) akan<br>melewati jalur utama ( Primary Path ) melalui antarmuka GigabitEthernet1 karena memiliki<br>nilai AD lebih rendah (AD = 1).<br><!-- End of picture text -->

- Ketika jalur utama mengalami gangguan atau terputus ( _tanda silang merah_ ), rute dengan AD = 1 berubah status menjadi **Inactive** . 

- Secara otomatis, rute statis mengambang dengan AD = 2 melalui GigabitEthernet2 beralih menjadi **Active** ( _Backup Path_ ), sehingga paket data tetap dapat sampai ke tujuan tanpa gangguan pemutusan jaringan yang lama. 

**Contoh Rute Statis Mengambang IPv4 pada Cisco IOS (** **_Floating Static Route IPv4 Example_ )** 



<!-- Start of picture text -->
Primary Path<br>10.1.0.0/30<br>GigabitEthernet1 GigabitEthernet1 10.2.2.0/24<br>GigabitEthernet2 GigabitEthernet2 GigabitEthernet7<br>10.1.0.4/30<br>Backup Path<br>R1 R2 H2<br><!-- End of picture text -->

R1 akan merutekan lalu lintas ke subnet 10.2.2.0/24 melalui dua rute: 

- **Rute statis normal (** **_normal static route_ )** : 

   - Nilai _Administrative Distance_ : 1 (secara _default_ ). 

   - _Next hop_ : 10.1.0.2 (jalur utama / _Primary Path_ ). 

- **Rute statis mengambang (** **_floating static route_ )** : 

`o` Nilai _Administrative Distance_ : 2. 

- _Next hop_ : 10.1.0.6 (jalur cadangan / _Backup Path_ ). 

###### **Sintaks Konfigurasi Cisco IOS:** 

R1(config)# ip route 10.2.2.0 255.255.255.0 10.1.0.2 R1(config)# ip route 10.2.2.0 255.255.255.0 10.1.0.6 2 

- Baris pertama menetapkan jalur utama dengan _next hop_ 10.1.0.2 tanpa menyertakan nilai jarak di akhir, sehingga otomatis bernilai AD = 1. 

- Baris kedua menambahkan angka 2 di ujung perintah untuk mengatur nilai AD = 2, menjadikannya _floating static route_ yang hanya aktif jika jalur pertama tidak tersedia. 

**Contoh Rute Statis Mengambang IPv6 pada Cisco IOS (** **_Floating Static Route IPv6 Example_ )** 



<!-- Start of picture text -->
Primary Path<br>10.1.0.0/30<br>2001:db8:1::/127 .1 10.2.2.0/24<br>GigabitEthernet1 GigabitEthernet1 ::1 2001:db8:2:2::/64 ::2<br>GigabitEthernet2 GigabitEthernet2 GigabitEthernet7<br>2001:db8:1:1::/127 :1<br>R1 Backup Path10.1.0.4/30 .6 R2 H2<br><!-- End of picture text -->

R1 akan merutekan lalu lintas ke prefix IPv6 2001:db8:2:2::/64 melalui dua rute: 

- **Rute statis normal (** **_normal static route_ )** : 

   - Nilai _Administrative Distance_ : 1 (nilai _default_ ). 

   - _Next hop_ : 2001:db8:1::1 (jalur utama / _Primary Path_ ). 

- **Rute statis mengambang (** **_floating static route_ )** : 

   - Nilai _Administrative Distance_ : 2. 

`o` _Next hop_ : 2001:db8:1:1::1 (jalur cadangan / _Backup Path_ ). 

###### **Sintaks Konfigurasi Cisco IOS:** 

R1(config)# ipv6 route 2001:db8:2:2::/64 2001:db8:1::1 R1(config)# ipv6 route 2001:db8:2:2::/64 2001:db8:1:1::1 2 

- Perintah pertama menentukan rute utama tanpa mencantumkan nilai jarak di akhir, sehingga secara _default_ bernilai AD = 1. 

- Perintah kedua menambahkan angka 2 di akhir perintah untuk menetapkan AD = 2, menjadikannya _floating static route_ yang hanya akan aktif apabila rute utama mengalami kegagalan. 

**Contoh Rute Statis Mengambang IPv4 pada Juniper Junos OS (** **_Floating Static Route IPv4 Example_ )** 



<!-- Start of picture text -->
Primary Path<br>10.1.0.0/30<br>ge-0/0/0 ge-0/0/0 10.2.2.0/24<br>ge-0/0/1 ge-0/0/1 ge-0/0/6 1<br>10.1.0.4/30<br>Backup Path<br>R1 R2 H2<br><!-- End of picture text -->

R1 akan merutekan lalu lintas jaringan ke subnet 10.2.2.0/24 melalui dua pilihan rute: 

- **Rute statis normal (** **_normal static route_ )** : 

   - Nilai _Route Preference_ (sebutan _Administrative Distance_ di Junos OS): 5 (nilai bawaan / _default_ ). 

   - _Next hop_ : 10.1.0.2 (jalur utama / _Primary Path_ ). 

- **Rute statis mengambang (** **_floating static route_ )** : 

   - Nilai _Route Preference_ : 6. 

   - _Next hop_ : 10.1.0.6 (jalur cadangan / _Backup Path_ ). 

###### **Sintaks Konfigurasi Juniper Junos OS:** 

apnic@R1# set routing-options static route 10.2.2.0/24 next-hop 10.1.0.2 apnic@R1# set routing-options static route 10.2.2.0/24 next-hop 10.1.0.6 preference 6 

- Perintah baris pertama menentukan rute utama tanpa mencantumkan nilai preferensi, sehingga otomatis menggunakan nilai bawaan preference 5. 

- Perintah baris kedua menambahkan parameter preference 6 di ujungnya agar rute memiliki prioritas lebih rendah dari rute utama, sehingga berfungsi sebagai jalur cadangan yang hanya aktif saat rute utama putus. 

**Contoh Rute Statis Mengambang IPv6 pada Juniper Junos OS (** **_Floating Static Route IPv6 Example_ )** 



<!-- Start of picture text -->
Primary Path<br>10.1.0.0/30 .2<br>2001:db8:1::/127 :1 10.2.2.0/24<br>ge-0/0/0 ge-0/0/0 2001:db8:2:2::/64<br>ge-0/0/1 ge-0/0/1 ge-0/0/6<br>2001:db8:1:1::/127 ::1<br>10.1.0.4/30 .6<br>R1 Backup Path R2 H2<br><!-- End of picture text -->

R1 akan merutekan lalu lintas jaringan ke prefix IPv6 2001:db8:2:2::/64 melalui dua jalur rute: 

- **Rute statis normal (** **_normal static route_ )** : 

   - Nilai _Route Preference_ : 5 (nilai bawaan / _default_ ). 

   - _Next hop_ : 2001:db8:1::1 (jalur utama / _Primary Path_ ). 

- **Rute statis mengambang (** **_floating static route_ )** : 

   - Nilai _Route Preference_ : 6. 

   - _Next hop_ : 2001:db8:1:1::1 (jalur cadangan / _Backup Path_ ). 

###### **Sintaks Konfigurasi Juniper Junos OS:** 

apnic@R1# set routing-options rib inet6.0 static route 2001:db8:2:2::/64 next-hop 2001:db8:1::1 apnic@R1# set routing-options rib inet6.0 static route 2001:db8:2:2::/64 next-hop 2001:db8:1:1::1 preference 6 

- Perintah baris pertama memasukkan rute utama ke dalam tabel _Routing Information Base_ IPv6 (rib inet6.0) tanpa mendefinisikan preferensi khusus, sehingga otomatis memakai nilai default preference 5. 

- Perintah baris kedua menambahkan parameter preference 6 di akhir baris agar prioritasnya lebih rendah dibandingkan rute utama, sehingga berfungsi sebagai jalur cadangan yang hanya akan aktif saat jalur utama tidak tersedia. 

**Contoh Rute Statis Mengambang IPv4 pada MikroTik RouterOS (** **_Floating Static Route IPv4 Example_ )** 



<!-- Start of picture text -->
Primary Path<br>10.1.0.0/30 .2<br>ether1 10.2.2.0/24<br>ether2 ether7<br>10.1.0.4/30 .6<br>Backup Path<br>R1 R2 H2<br><!-- End of picture text -->

R1 akan merutekan lalu lintas ke subnet 10.2.2.0/24 melalui dua rute: 

- **Rute statis normal (** **_normal static route_ )** : 

`o` Nilai _Distance_ : 1 (nilai bawaan / _default_ ). 

`o` _Next hop_ : 10.1.0.2 (jalur utama / _Primary Path_ ). 

- **Rute statis mengambang (** **_floating static route_ )** : 

   - Nilai _Distance_ : 2. 

`o` _Next hop_ : 10.1.0.6 (jalur cadangan / _Backup Path_ ). 

###### **Sintaks Konfigurasi MikroTik RouterOS:** 

[apnic@R1] > /ip route add dst-address=10.2.2.0/24 gateway=10.1.0.2 [apnic@R1] > /ip route add dst-address=10.2.2.0/24 distance=2 gateway=10.1.0.6 

- Perintah pertama membuat rute statis utama tanpa menentukan parameter distance, sehingga secara otomatis menggunakan nilai bawaan distance=1. 

- Perintah kedua menambahkan parameter distance=2, sehingga rute tersebut memiliki nilai jarak administratif yang lebih tinggi dan berfungsi sebagai rute cadangan ( _floating static route_ ) yang baru aktif saat jalur utama terputus. 

###### **Contoh Rute Statis Mengambang IPv6 pada MikroTik RouterOS (** **_Floating Static Route IPv6 Example_ )** 



<!-- Start of picture text -->
Primary Path<br>10.1.0.0/30<br>2001:db8:1::/126 10.2.2.0/24<br>ether1 2001:db8:2:2::/64 ::2<br>ether2 ether7 1<br>2001:db8:1:1::/126 ::2<br>10.1.0.4/30 .6<br>R1 Backup Path R2 H2<br><!-- End of picture text -->

R1 akan merutekan lalu lintas jaringan ke prefix IPv6 2001:db8:2:2::/64 melalui dua rute: 

- **Rute statis normal (** **_normal static route_ )** : 

   - Nilai _Distance_ : 1 (nilai bawaan / _default_ ). 

   - _Next hop_ : 2001:db8:1::2 (jalur utama / _Primary Path_ ). 

- **Rute statis mengambang (** **_floating static route_ )** : `o` Nilai _Distance_ : 2. 

`o` _Next hop_ : 2001:db8:1:1::2 (jalur cadangan / _Backup Path_ ). 

###### **Sintaks Konfigurasi MikroTik RouterOS:** 

[apnic@R1] > /ipv6 route add dst-address=2001:db8:2:2::/64 gateway=2001:db8:1::2 

[apnic@R1] > /ipv6 route add dst-address=2001:db8:2:2::/64 distance=2 gateway=2001:db8:1:1::2 

- Perintah pertama menambahkan rute statis IPv6 utama tanpa parameter distance, sehingga secara otomatis menggunakan nilai _default_ distance=1. 

- Perintah kedua menyertakan parameter distance=2, yang membuat rute ini memiliki prioritas lebih rendah dan bertindak sebagai rute cadangan ( _floating static route_ ) yang hanya akan aktif apabila jalur utama terputus. 

###### **Equal-Cost Multi-Path (ECMP)** 

- **Equal-Cost Multi-Path (ECMP)** adalah mekanisme penerusan ( _forwarding mechanism_ ) untuk merutekan paket ke satu tujuan yang sama melalui beberapa jalur yang memiliki biaya/metrik setara ( _equal cost_ ). 

   - Bertujuan untuk mencapai pembagian beban lalu lintas tautan ( _link load sharing_ ) yang terdistribusi secara hampir merata. 

###### **Contoh Penerapan ECMP (** **_Example of ECMP_ )** 



<!-- Start of picture text -->
R3<br>Source R1 深 ZN 深R5<br>R2 Destination<br>R4<br><!-- End of picture text -->

- **Equal-Cost Multi-Path (ECMP)** adalah mekanisme penerusan ( _forwarding_ ) untuk merutekan paket menuju satu tujuan yang sama melalui beberapa jalur yang memiliki biaya ( _cost_ ) setara. 

   - Bertujuan untuk mencapai pembagian beban lalu lintas tautan ( _link load sharing_ ) yang terdistribusi secara hampir merata. 

###### **Ilustrasi Topologi Jaringan:** 

- **Sumber (** **_Source_ )** : Router R1. 

- **Tujuan (** **_Destination_ )** : Router R6. 

- **Jalur ECMP (Garis Kuning)** : Terdapat dua jalur berbeda dari R1 menuju R6 dengan metrik/biaya yang sama: 

   1. **Jalur 1** : R1 -> R3 -> R6 

   2. **Jalur 2** : R1 -> R4 -> R6 

- Karena kedua rute memiliki _cost_ yang setara, router R1 tidak memilih salah satu saja, melainkan membagi beban lalu lintas ( _load balancing/load sharing_ ) secara paralel ke kedua jalur tersebut menuju R6. 

###### **Equal-Cost Multi-Path (ECMP)** 

###### • **Ketersediaan ECMP** : 

   - ECMP tersedia untuk perutean statis ( _static routing_ ) maupun perutean dinamis ( _dynamic routing_ ). 

   - Banyak digunakan pada protokol OSPF dan IS-IS. 

   - BGP mendukung fitur ECMP, tetapi secara _default_ hanya menggunakan satu jalur terbaik ( _single best path_ ). 

   - Sebagian protokol perutean dinamis tidak mendukung fitur multipath ( _MultiPath_ ). 

- **Algoritma Pembagian Beban (** **_Load Sharing Algorithm_ )** : 

   - Algoritma pembagian beban nyata ( _actual load sharing_ ) dapat berbeda-beda antar-platform perutean, seperti: 

      - § Berbasis per paket ( _per packet_ ). 

      - § Berbasis per aliran data ( _per flow_ ) berdasarkan sumber/tujuan ( _source/destination_ ). 

      - § Menggunakan parameter lainnya. 

###### **Pembagian Beban Berbasis Per Paket pada ECMP (** **_Per Packet Load Sharing in ECMP_ )** 

- Gambar tersebut memperlihatkan contoh pembagian beban berbasis per paket ( _per packet load sharing_ ) dalam mekanisme ECMP. 



<!-- Start of picture text -->
Destination Next hop<br>R3<br>R6<br>R4 R3<br>R1 3 R5<br>深<br>R2 R6<br>深<br>R4<br><!-- End of picture text -->

###### **Cara Kerja Alur Paket:** 

- Karena tujuan R6 memiliki dua jalur dengan biaya yang sama (menuju R3 dan R4), router R1 membagi trafik dengan mengirimkan setiap paket secara bergantian (roundrobin) melintasi kedua jalur: 

   - **Paket 1** diteruskan ke jalur atas menuju **R3** . 

   - **Paket 2** diteruskan ke jalur bawah menuju **R4** . 

   - **Paket 3** kembali diteruskan ke jalur atas menuju **R3** . 

   - **Paket 4** yang berikutnya akan dikirimkan melalui jalur bawah menuju **R4** . 

- Mekanisme ini membagi beban tautan secara merata per setiap paket data yang dikirimkan. 

###### **Pembagian Beban Berbasis Per Aliran pada ECMP (** **_Per Flow Load Sharing in ECMP_ )** 

- Gambar tersebut menyajikan contoh pembagian beban berbasis per aliran ( _per flow load sharing_ ) dalam mekanisme ECMP. 

- Setiap aliran paket ( _flow_ ) memiliki alamat sumber ( _source_ ) dan alamat tujuan ( _destination_ ) yang sama. 



<!-- Start of picture text -->
Destination Next hop<br>R3<br>R6<br>R4 R3<br>R1 R5<br>R2 R6<br>R4<br><!-- End of picture text -->

###### **Cara Kerja Alur Paket (** **_Traffic Flow_ ):** 

- Berbeda dengan metode per paket ( _per packet_ ) yang memecah paket bergantian secara _round-robin_ , metode **per flow** mengelompokkan paket-paket yang berasal dari sesi percakapan/koneksi yang sama ke satu jalur yang konsisten: 

   - **Aliran 1 (Kotak Hijau)** : Seluruh paket dalam aliran ini dilewatkan melalui jalur atas (R1 -> R3 -> R6). 

   - **Aliran 2 (Kotak Oranye)** : Seluruh paket dalam aliran ini dilewatkan melalui jalur bawah (R1 -> R4 -> R6). 

- **Keuntungan Utama** : Mencegah masalah paket tiba di luar urutan ( _out-of-order packets_ ) yang sering terjadi pada protokol seperti TCP jika menggunakan metode per paket, karena semua paket dalam satu sesi komunikasi selalu melintasi jalur transmisi yang sama. 

###### **Pembagian Beban ECMP (** **_ECMP Load Sharing_ )** 

- **Variasi Algoritma** : Algoritma pembagian beban aktual ( _actual load sharing algorithms_ ) dapat berbeda-beda di antara berbagai platform perangkat _routing_ . 

- **Contoh Penerapan Vendor** : 

   - **MikroTik RouterOS** : Untuk IPv4, ECMP menggunakan metode berbasis per aliran ( _per flow_ ) berdasarkan pasangan alamat sumber dan tujuan ( _source/destination pair_ ) untuk membagi beban trafik, dan jalur-jalur ECMP diperbarui ( _refreshed_ ) setiap 10 menit. 

   - **Juniper Junos SRX** : Fitur ECMP tidak aktif secara bawaan ( _not enabled by default_ ). 

###### **Contoh ECMP Statis IPv4 pada Cisco IOS (** **_Static ECMP IPv4 Example_ )** 



<!-- Start of picture text -->
10.1.0.0/30<br>GigabitEthernet1 GigabitEthernet1 10.2.2.0/24<br>GigabitEthernet2 GigabitEthernet2 GigabitEthernet7<br>10.1.0.4/30<br>R1 R2 H2<br><!-- End of picture text -->

- **Perilaku Perutean (** **_Routing Behavior_ )** : 

   - R1 akan melakukan pembagian beban ( _load sharing_ ) di antara kedua antarmuka yang terhubung ke R2 saat merutekan lalu lintas ke subnet 10.2.2.0/24. 

   - _Next hop_ IPv4 yang digunakan adalah 10.1.0.2 dan 10.1.0.6. 

###### **Sintaks Konfigurasi Cisco IOS:** 



<!-- Start of picture text -->
Destination network Next Hop<br>Cisco IOS<br>R1(config)# ip route 10.2.2.0 255.255.255.0 10.1.0.2<br>R1(config)# ip route 10.2.2.0 255.255.255.0 10.1.0.6<br><!-- End of picture text -->

Administrator 

- **Jaringan Tujuan (** **_Destination network_ )** : 10.2.2.0 255.255.255.0 (10.2.2.0/24). 

- **Next Hop** : Dikonfigurasikan menuju dua alamat IP antarmuka milik R2, yaitu 10.1.0.2 (via GigabitEthernet1) dan 10.1.0.6 (via GigabitEthernet2). 

- Karena kedua entri rute statis memiliki tujuan yang identik dan nilai jarak administratif ( _Administrative Distance_ ) yang sama secara _default_ (AD = 1) tanpa ditentukan nilai jarak lain di ujung perintah, router Cisco IOS secara otomatis mengaktifkan mekanisme ECMP untuk membagi beban trafik ( _load balancing_ ) melintasi kedua tautan tersebut. 

###### **Contoh ECMP Statis IPv6 pada Cisco IOS (** **_Static ECMP IPv6 Example_ )** 



<!-- Start of picture text -->
10.1.0.0/30 .2<br>2001:db8:1::/127 ::1 10.2.2.0/24<br>GigabitEthernet1 GigabitEthernet1 ::1 2001:db8:2:2::/64<br>GigabitEthernet2 GigabitEthernet2 GigabitEthernet7 1<br>2001:db8:1:1::/127 ::1<br>10.1.0.4/30 .6<br>R1 R2 H2<br><!-- End of picture text -->

- **Perilaku Perutean (** **_Routing Behavior_ )** : 

   - R1 akan melakukan pembagian beban ( _load sharing_ ) di antara kedua antarmuka yang terhubung ke R2 saat merutekan lalu lintas ke prefix tujuan 2001:db8:2:2::/64. 

   - _Next hop_ IPv6 yang digunakan adalah 2001:db8:1::1 dan 2001:db8:1:1::1. 

###### **Sintaks Konfigurasi Cisco IOS:** 



<!-- Start of picture text -->
Destination network Next Hop<br>Cisco IOS<br>R1(config)# ipv6 route 2001:db8:2:2::/64 2001:db8:1::1<br>R1(config)# ipv6 route 2001:db8:2:2::/64 2001:db8:1:1::1<br><!-- End of picture text -->

Administrator 

- **Jaringan Tujuan (** **_Destination network_ )** : 2001:db8:2:2::/64. 

- **Next Hop** : Dikonfigurasikan menuju dua antarmuka R2, yaitu 2001:db8:1::1 (melalui link GigabitEthernet1) dan 2001:db8:1:1::1 (melalui link GigabitEthernet2). 

- Karena kedua entri rute statis IPv6 memiliki prefix tujuan yang identik dan nilai jarak administratif bawaan yang sama (AD = 1) tanpa ditentukan nilai jarak tambahan di ujung perintah, router Cisco IOS secara otomatis mengaktifkan mekanisme ECMP untuk membagi beban lalu lintas secara paralel ke kedua jalur tersebut. 

###### **Contoh ECMP Statis IPv4 pada Juniper Junos OS (** **_Static ECMP IPv4 Example_ )** 



<!-- Start of picture text -->
10.1.0.0/30<br>ge-0/0/0 ge-0/0/0 10.2.2.0/24<br>ge-0/0/1 ge-0/0/1 ge-0/0/6 1<br>10.1.0.4/30 .6<br>R1 R2 H2<br><!-- End of picture text -->

- **Perilaku Perutean (** **_Routing Behavior_ )** : 

   - R1 akan melakukan pembagian beban lalu lintas ( _load sharing_ ) di antara kedua antarmuka yang terhubung ke R2 saat merutekan trafik ke subnet tujuan 10.2.2.0/24. 

   - _Next hop_ IPv4 yang digunakan adalah 10.1.0.2 (melalui link ge-0/0/0) dan 10.1.0.6 (melalui link ge-0/0/1). 

###### **Sintaks Konfigurasi Juniper Junos OS:** 

Juniper Junos OS apnic@R1# set routing-options static route 10.2.2.0/24 next-hop 10.1.0.2 apnic@R1# set routing-options static route 10.2.2.0/24 next-hop 10.1.0.6 Administrator 

- **Jaringan Tujuan (** **_Destination network_ )** : 10.2.2.0/24. 

- **Next Hop** : Dikonfigurasikan menuju dua antarmuka R2 secara terpisah. 

- Karena kedua entri rute statis merujuk ke tujuan yang sama dengan nilai preferensi bawaan yang setara (Route Preference = 5) tanpa ada penyesuaian nilai preferensi cadangan, Junos OS akan mengelompokkannya sebagai rute multipath berbiaya sama (ECMP). 

###### **Contoh ECMP Statis IPv6 pada Juniper Junos OS (** **_Static ECMP IPv6 Example_ )** 



<!-- Start of picture text -->
10.1.0.0/30 .2<br>::0 2001:db8:1::/127 ::1 .1 10.2.2.0/24<br>ge-0/0/0 ge-0/0/0 ::1 2001:db8:2:2::/64 ::2<br>ge-0/0/1 ge-0/0/1 ge-0/0/6<br>2001:db8:1:1::/127 ::1<br>R1 10.1.0.4/30 .6 R2 H2<br><!-- End of picture text -->

- **Perilaku Perutean (** **_Routing Behavior_ )** : 

- R1 akan melakukan pembagian beban lalu lintas ( _load sharing_ ) di antara kedua antarmuka yang terhubung ke R2 saat merutekan trafik ke prefix IPv6 tujuan 2001:db8:2:2::/64. 

- _Next hop_ IPv6 yang digunakan adalah 2001:db8:1::1 (melalui link ge-0/0/0) dan 2001:db8:1:1::1 (melalui link ge-0/0/1). 

###### **Sintaks Konfigurasi Juniper Junos OS:** 

Juniper Junos OS apnic@R1# set routing-options rib inet6.0 static route <1> apnic@R1# set routing-options rib inet6.0 static route2001:db8:2:2::/64 next-hop 2001:db8:1::1 Administrator 2001:db8:2:2::/64 next-hop 2001:db8:1:1::1 

- **Jaringan Tujuan (** **_Destination network_ )** : 2001:db8:2:2::/64 yang dimasukkan ke dalam tabel routing IPv6 (rib inet6.0). 

- **Next Hop** : Dikonfigurasikan terpisah ke dua antarmuka R2. 

- Karena kedua entri rute statis IPv6 memiliki prefix tujuan yang sama dengan nilai preferensi bawaan yang identik (preference 5) tanpa adanya pengaturan preferensi tambahan, Junos OS akan memperlakukannya sebagai pasangan rute ECMP untuk membagi beban trafik secara seimbang. 

###### **Contoh ECMP Statis IPv4 pada MikroTik RouterOS (** **_Static ECMP IPv4 Example_ )** 



<!-- Start of picture text -->
10.1.0.0/30<br>ether1 10.2.2.0/24 .2<br>ether2 ether2 ether7 1<br>10.1.0.4/30 .6<br>R1 R2 H2<br><!-- End of picture text -->

- **Perilaku Perutean (** **_Routing Behavior_ )** : 

   - R1 akan melakukan pembagian beban lalu lintas ( _load sharing_ ) di antara kedua antarmuka yang terhubung ke R2 saat merutekan trafik ke subnet tujuan 10.2.2.0/24. 

   - _Next hop_ IPv4 yang digunakan adalah 10.1.0.2 (melalui interface ether1) dan 10.1.0.6 (melalui interface ether2). 

###### **Sintaks Konfigurasi MikroTik RouterOS:** 



<!-- Start of picture text -->
MikroTik RouterOS<br>[apnic@R1] > /ip route add dst-address=10.2.2.0/24<br>gateway=10.1.0.2,10.1.0.6<br>Administrator Next Hops<br><!-- End of picture text -->

- **Jaringan Tujuan (** **_Destination network_ )** : 10.2.2.0/24. 

- **Next Hops** : Pada MikroTik RouterOS, konfigurasi ECMP dapat dilakukan cukup dalam satu baris perintah dengan memisahkan beberapa alamat IP _gateway_ menggunakan tanda koma (,), yaitu gateway=10.1.0.2,10.1.0.6. 

###### **Contoh ECMP Statis IPv6 pada MikroTik RouterOS (** **_Static ECMP IPv6 Example_ )** 



<!-- Start of picture text -->
10.1.0.0/30<br>2001:db8:1::/126 10.2.2.0/24<br>ether1 ether1 2001:db8:2:2::/64<br>ether2 ether2 ether7 111<br>2001:db8:1:1::/126 ::2深<br>R1 10.1.0.4/30 .6 R2 H2<br><!-- End of picture text -->

- **Perilaku Perutean (** **_Routing Behavior_ )** : 

   - R1 akan melakukan pembagian beban ( _load sharing_ ) di antara kedua antarmuka yang terhubung ke R2 saat merutekan lalu lintas ke prefix tujuan 2001:db8:2:2::/64. 

   - _Next hop_ IPv6 yang digunakan adalah 2001:db8:1::2 (melalui interface ether1) dan 2001:db8:1:1::2 (melalui interface ether2). 

###### **Sintaks Konfigurasi MikroTik RouterOS:** 

MikroTik RouterOS [apnic@R1] > /ipv6 route add dst-address=2001:db8:2:2::/64 gateway=2001:db8:1::2,2001:db8:1:1::2 Administrator 

- **Jaringan Tujuan (** **_Destination network_ )** : 2001:db8:2:2::/64. 

- **Next Hops** : Sama seperti implementasi IPv4 di RouterOS, konfigurasi ECMP IPv6 cukup dilakukan dalam satu baris dengan menggabungkan beberapa alamat _gateway_ yang dipisahkan oleh tanda koma (,), yaitu gateway=2001:db8:1::2,2001:db8:1:1::2. 

# **Modul 3: OSPF Basics** 

###### **Open Shortest Path First (OSPF)** 



<!-- Start of picture text -->
深<br>AS65000<br>深<br>OSPF<br><!-- End of picture text -->

- sebuah protokol perutean dinamis 

- menggunakan algoritma _link-state_ 

- sebuah _Interior Gateway Protocol_ (IGP) 

###### **OSPFv2 & OSPFv3** 

- **OSPFv2** (RFC 2328): `o` Untuk perutean IPv4 

- **OSPFv3** : 

   - (RFC 5340) Awalnya untuk perutean IPv6 

`o` (RFC 5838) Sekarang mendukung IPv4 dan IPv6 

- § Beberapa vendor belum mengimplementasikannya 

###### **Fitur-fitur OSPF (** **_Features of OSPF_ )** 

- OSPF adalah protokol perutean _link-state_ . 

- Router yang menjalankan OSPF menggunakan paket Hello secara berkala untuk memelihara hubungan tetangga ( _maintain neighbors_ ). 

- Router yang menjalankan OSPF mengirimkan pembaruan terpicu ( _triggered updates_ ) secara langsung saat terjadi perubahan. 

- OSPF mendukung perutean hierarki ( _hierarchical routing_ ). 

###### **Bagaimana OSPF Bekerja? (** **_How OSPF Works?_ )** 

1. Bertukar informasi topologi dengan tetangga lainnya ( _Exchange topology information with other neighbors_ ). 

2. Membangun peta topologi untuk jaringan ( _Build topology map for the network_ ). 3. Menghitung dan mencari tahu jalur-jalur terbaik ( _Calculate and find out the best paths_ ). 

###### **Struktur Data OSPF (** **_OSPF Data Structures_ )** 

- **Tabel Tetangga OSPF (** **_OSPF Neighbor Table_ )** 

   - Daftar semua router tetangga yang dikenali; disebut juga tabel kedekatan ( _adjacency table_ ). 

## OSPF Neighbors 

- **Tabel Topologi OSPF (** **_OSPF Topology Table_ )** 

   - Daftar semua router beserta informasi tautannya ( _link information_ ); disebut juga basis data status tautan ( _link state database_ ). 

### OSPF Topology 

- **Tabel Perutean OSPF (** **_OSPF Routing Table_ )** 

`o` Daftar jalur terbaik ( _best paths_ ) menuju setiap tujuan. 



<!-- Start of picture text -->
Destination Next hop<br>10.0.0.2/32 R2<br>10.0.0.3/32 R3<br>10.0.0.4/32 R4<br>o … ….<br><!-- End of picture text -->

###### **Tipe Paket OSPF** 

|**Tipe**<br>**(Type)**|**Nama**<br>**Name)**|**Paket**|**(Packet**|**Fungsi Paket (Packet Function)**|
|---|---|---|---|---|
|**Type 1**|Hello|||Menemukan/memelihara<br>tetangga<br>(_Discover/maintain neighbors_)|
|**Type 2**|Databa<br>(DBD)|se<br>De<br>|scription|Meringkas isi basis data (_Summarize database_<br>_contents_)|
|**Type 3**|Link<br>(LSR)|State<br>|Request|Mengunduh basis data (_Database download_)|
|**Type 4**|Link<br>(LSU)|State<br>|Update|Memperbarui basis data (_Database update_)|
|**Type 5**|Link<br>(LSAck|State<br>)|<br>Ack|Pengakuan_flooding_(_Flooding acknowledgment_)|



###### **OSPF Router ID** 

- _Router ID_ adalah angka 32-bit yang mengidentifikasi router secara unik di dalam _Autonomous System_ . 



<!-- Start of picture text -->
My Router ID My Router ID<br>is 10.0.0.1. is 10.0.0.2.<br>10.0.0.1/32 10.0.0.2/32<br>Loopback0 Loopback0<br>10.2.1.0/24 10.1.0.0/30 10.2.2.0/24<br>GigabitEthernet7 GigabitEthernet1 GigabitEthernet1 GigabitEthernet7 11<br>OSPF Routing Domain<br>H1 R1 R2 H2<br><!-- End of picture text -->

- _Router ID_ dapat ditambahkan secara manual; langkah ini direkomendasikan. 

- Jika tidak, router akan memilihnya secara otomatis. 

   - **Cisco IOS** : IPv4 Loopback tertinggi > IPv4 antarmuka aktif tertinggi ( _Highest Loopback IPv4 > Highest active interface IPv4_ ) 

   - **Juniper Junos OS** : IPv4 Loopback terendah > IPv4 antarmuka fisik terendah ( _Lowest Loopback IPv4 > Lowest physical interface IPv4_ ) 

   - **MikroTik RouterOS** : IPv4 antarmuka aktif terendah ( _Lowest active interface IPv4_ ) 

###### **OSPF Interfaces** 

- Interface router yang berpartisipasi dalam domain perutean OSPF ( _OSPF routing domain_ ). 



<!-- Start of picture text -->
OSPF<br>Interfaces<br>Loopbacko Loopback0<br>GigabitEthernet7<br>H1 R1 OSPF Routing Domain R2 H2<br><!-- End of picture text -->

###### **_Active Interface_** 

- Mengirimkan paket Hello. Membentuk keterhubungan tetangga ( _adjacencies_ ). Mengirimkan pembaruan ( _updates_ ). 

- Mengiklankan jaringan dari antarmuka ini melalui OSPF. 

###### **_Passive Interface_** 

- Tidak mengirim atau mendengarkan paket Hello. 

- Mengiklankan jaringan dari antarmuka ini melalui OSPF. 

- Untuk antarmuka _Loopback_ router atau antarmuka yang menghadap ke pengguna akhir ( _end-users_ ). 



<!-- Start of picture text -->
Passive Passive<br>Interface Interface<br>H1 R1 R2 H2<br>Active<br>Interface<br><!-- End of picture text -->

###### **Tipe Jaringan OSPF** 

- Domain perutean OSPF dapat terdiri dari berbagai jenis tautan jaringan. 

- Berbagai Tipe Jaringan telah diperkenalkan untuk mengoptimalkan kinerja OSPF berdasarkan media fisik dari setiap Antarmuka OSPF. 

   - _Broadcast_ 

   - _Point-to-point_ 

   - _Non-Broadcast Multiple Access_ (NBMA) 

   - _Point-to-multipoint_ 

###### **Operasi OSPF (** **_OSPF Operations_ )** 

1. Ucapkan "Halo" ( _Say "Hello"_ ) 2. Menjadi tetangga ( _Become neighbors_ ) 

3. Bertukar informasi topologi ( _Exchange topology information_ ) 

4. Membangun peta topologi ( _Build topology map_ ) 

5. Menemukan jalur-jalur terbaik ( _Find the best paths_ ) 

###### **Tujuan mengonfigurasi OSPF (** **_Purpose of configuring OSPF_ )** : 



<!-- Start of picture text -->
10.0.0.1/32 10.0.0.2/32<br>Loopback0 Loopback0<br>10.2.1.0/24 10.1.0.0/30 10.2.2.0/24<br>1 GigabitEthernet7 GigabitEthernet7 1<br>H1 R1 OSPF Routing Domain R2 H2<br><!-- End of picture text -->

- Untuk mengiklankan IP _Loopback_ milik sendiri, dan jaringan LAN ke router lain ( _To advertise one's own Loopback IP, and the LAN network to another router_ ). 

###### **1. Ucapkan "Halo" (** **_Say "Hello"_ )** 

- Router mengirimkan paket Hello secara berkala pada Antarmuka Aktifnya ( _Router sends Hello packets periodically on its Active Interface_ ). 



<!-- Start of picture text -->
Hello! I am 10.0.0.1. Hello! I am 10.0.0.2.<br>Here is some basic Here is some basic<br>information about me information about me<br>and the neighbors and the neighbors<br>known by me. known by me.<br>10.0.0.1/32 10.0.0.2/32<br>Loopback0 Loopback0<br>10.2.1.0/24 10.1.0.0/30 10.2.2.0/24 .2<br>GigabitEthernet7 GigabitEthernet7<br>OSPF Routing Domain<br>H1 R1 R2 H2<br><!-- End of picture text -->

###### **2. Menjadi tetangga (** **_Become neighbors_ )** 

Router pada tautan yang sama setuju untuk membentuk hubungan tetangga ketika persyaratan keterhubungan ( _adjacency requirements_ ) terpenuhi. 



<!-- Start of picture text -->
Looks like our Yes! Our configurations<br>configurations are are matched, let's try to<br>matched, let's try to become neighbors and<br>become neighbors and form adjacency!<br>form adjacency!<br>10.0.0.1/32 10.0.0.2/32<br>Loopback0 Loopback0<br>10.2.1.0/24 10.1.0.0/30 10.2.2.0/24<br>GigabitEthernet7 GigabitEthernet1 GigabitEthernet1 GigabitEthernet7 11<br>H1 R1 OSPF Routing Domain R2 H2<br><!-- End of picture text -->

###### **3. Bertukar informasi topologi (** **_Exchange topology information_ )** 

- Melakukan pemeriksaan sinkronisasi LSDB (paket DBD) ( _Performs LSDB synchronization check (DBD packets)_ ) 

- • Meminta LSA tertentu dari tetangga (paket LSR) ( _Requests specific LSAs from neighbor (LSR packets)_ ) 

- Mengirimkan LSA yang diminta ke tetangga (paket LSU) ( _Sends the requested LSAs to neighbor (LSU packets)_ ) 



<!-- Start of picture text -->
These networks are These networks are<br>connected to me: connected to me:<br>• 10.0.0.1/32 10.0.0.2/32<br>10.1.0.0/30 10.1.0.0/30<br>10.2.1.0/24 10.2.2.0/24<br>10.0.0.1/32 10.0.0.2/32<br>Loopback0 Loopback0<br>10.2.1.0/24 10.1.0.0/30 10.2.2.0/24<br>GigabitEthernet7 GigabitEthernet7 1<br>OSPF Routing Domain<br>H1 R1 R2 H2<br><!-- End of picture text -->

###### **4. Membangun peta topologi (** **_Build topology map_ )** 

Setiap router membangun peta topologinya untuk jaringan berdasarkan LSA yang diterima ( _Each router builds its topology map for the network based on the received LSAs_ ). 



<!-- Start of picture text -->
10.0.0.1's 10.0.0.1/32 10.0.0.1's 10.0.0.1/32<br>networks:10.1.0.0/30 (to 10.0.0.2) networks:10.1.0.0/30 (to 10.0.0.2)<br>10.2.1.0/24 10.2.1.0/24<br>10.0.0.2's 10.0.0.2/32 10.0.0.2's10.0.0.2/32<br>networks:10.1.0.0/30 (to 10.0.0.1) networks:10.1.0.0/30 (to 10.0.0.1)<br>10.2.2.0/24 10.2.2.0/24<br>10.0.0.1/32 10.0.0.2/32<br>Loopback0 Loopback0<br>10.2.1.0/24 10.1.0.0/30 10.2.2.0/24<br>1 GigabitEthernet7 GigabitEthernet1 GigabitEthernet7<br>OSPF Routing Domain<br>H1 R1 R2 H2<br><!-- End of picture text -->

###### **5. Menemukan jalur-jalur terbaik (** **_Find the best paths_ )** 

Setiap router menjalankan algoritma _Shortest Path First_ (SPF) untuk menghitung jalur-jalur terbaik dan menambahkannya ke dalam tabel peruteannya ( _Each router runs Shortest Path First (SPF) algorithm to calculate the best paths and add to its routing table_ ). 



<!-- Start of picture text -->
(SPF... SPF...) (SPF... SPF...)<br>10.0.0.1/32 connectedRouting table: • 10.0.0.2/32 connectedRouting table:<br>10.1.0.0/30 connected 10.1.0.0/30 connected<br>10.2.1.0/24 connected 10.2.2.0/24 connected<br>10.0.0.2/32 via 10.1.0.2 10.0.0.1/32 via 10.1.0.1<br>10.2.2.0/24 via 10.1.0.2 10.2.1.0/24 via 10.1.0.1<br>10.0.0.1/32 10.0.0.2/32<br>Loopback0 Loopback0<br>10.2.1.0/24 10.1.0.0/30 10.2.2.0/24<br>GigabitEthernet7 GigabitEthernet7<br>H1 R1 OSPF Routing Domain R2 H2<br><!-- End of picture text -->

###### **Area OSPF (** **_OSPF Areas_ )** 

- Suatu Area adalah pengelompokan logis dari jaringan dan router yang saling bersambungan ( _contiguous_ ) yang memiliki pengidentifikasi Area ( _Area identifier_ ), atau ID Area ( _Area ID_ ) yang sama. 



<!-- Start of picture text -->
深 深<br>OSPF<br>Area Area Routing<br>Domain<br>深<br><!-- End of picture text -->

###### **ID Area OSPF (** **_OSPF Area ID_ )** 

- ID Area ( _Area ID_ ) adalah angka 32-bit dan dapat ditulis dalam notasi desimal bertitik ( _dotted decimal notation_ ). 

   - Area 0.0.0.0 (Area 0) adalah Area _Backbone_ ; harus saling bersambungan ( _contiguous_ ). 

   - Area-area lainnya adalah Area _Non-backbone_ ; harus terhubung ke _Backbone_ . 



<!-- Start of picture text -->
深 深<br>OSPF<br>Area 0.0.0.0 Area<br>Routing<br>(Backbone) 0.0.0.1 Domain<br><!-- End of picture text -->

###### **Router OSPF (** **_OSPF Router_ )** 

- Semua router di Area yang sama memiliki tabel topologi yang sama untuk Area tempat mereka berada 

- Router yang terhubung ke beberapa Area memiliki tabel topologi terpisah untuk masingmasing Area 

###### **Router OSPF: IR dan BR (** **_OSPF Router: IR and BR_ )** 

- _Internal Router_ (IR) hanya terhubung ke satu Area saja 

- Router yang memiliki antarmuka ke area backbone dikenal sebagai _Backbone Router_ , atau BR. 



<!-- Start of picture text -->
I know all I know all<br>networks inrouters and all IR/BR routers and allnetworks in<br>Area 0.0.0.0. Area 0.0.0.1.<br>Area 0.0.0.0 BR Area IR OSPF<br>(Backbone) 0.0.0.1 DomainRouting<br>Non-OSPF Router BR 深<br>IR/BR BR IR<br><!-- End of picture text -->

###### **Router OSPF: ABR (** **_OSPF Router: ABR_ )** 

- _Area Border Router_ (ABR) terhubung ke beberapa Area. `o` Mampu melakukan penyaringan rute dan perangkuman rute. `o` Bertanggung jawab atas perutean Antar-Area. 



<!-- Start of picture text -->
through the ABR.in Area 0.0.0.0.I know networksof other AreasI know all routersand all networks IR/BR 深0.0.0.0 and Area 0.0.0.1.I know all routers and allnetworks in both Area深 through the ABR.in Area 0.0.0.1.I know networksof other AreasI know all routersand all networks<br>Area 0.0.0.0 IR OSPF<br>(Backbone) BR/ABRArea 0.0.0.1 RoutingDomain<br>Non-OSPF Router BR 深 深<br>IR/BR BR/ABR IR<br><!-- End of picture text -->

###### **Router OSPF: ASBR (** **_OSPF Router: ASBR_ )** 

- _Autonomous System Boundary Router_ (ASBR) mendistribusikan ulang jaringan eksternal ke dalam OSPF. 

- Rute statis, rute terhubung langsung, atau rute dinamis yang diketahui oleh protokol perutean lain. 



<!-- Start of picture text -->
IR/BR<br>Area 0.0.0.0 OSPF<br>(Backbone) BR/ABRArea 0.0.0.1 RoutingDomain<br>Non-OSPF Router BR/ASBR<br>IR/BR BR/ABR<br><!-- End of picture text -->

###### **Open Shortest Path First (OSPF)** 

- OSPF adalah sebuah _Interior Gateway Protocol_ (IGP). `o` Perutean di dalam satu _Autonomous System_ 



<!-- Start of picture text -->
深 深<br>tocol (EGP)<br>AS65000 BGP AS65001<br>深<br>OSPFv2/OSPFv3 OSPFv2/OSPFv3<br><!-- End of picture text -->

**Peran OSPF dalam Jaringan Penyedia Layanan (** **_Role of OSPF in Service Provider Networks_ )** 



<!-- Start of picture text -->
Internal BGP (IBGP)<br>AS65000<br>OSPFv2/OSPFv3<br><!-- End of picture text -->

###### **Perutean di dalam jaringan inti (** **_Routing within the core network_ ).** 

- Menangani keterjangkauan dasar antar- _Loopback_ router 

   - Untuk menjalankan _Border Gateway Protocol_ (BGP) dan _Multiprotocol Label Switching_ (MPLS) ( _For running Border Gateway Protocol (BGP) and Multiprotocol Label Switching (MPLS)_ ) 

- Tidak membawa rute pelanggan dan rute Internet `o` Rute-rute ini ditangani oleh BGP 

###### **Area 0 tunggal yang datar (** **_Single flat Area 0_ ) umumnya digunakan.** 

- BGP dan MPLS memerlukan rute host untuk setiap _Loopback_ router 

- Fitur-fitur MPLS tingkat lanjut memerlukan visibilitas topologi dari seluruh jaringan inti 

###### **Disetel untuk konvergensi yang cepat.** 

- Untuk memenuhi persyaratan waktu aktif ( _uptime_ ) yang ditentukan dalam perjanjian tingkat layanan (SLA). 

###### **Peran OSPF dalam Jaringan Perusahaan** 



<!-- Start of picture text -->
Area<br>0.0.0.0<br>Area<br>0.0.0.1<br>Routing the entire network for smalland mid-size networks:<br>OSPFv2/ OSPFv3<br><!-- End of picture text -->

###### **Merutekan seluruh jaringan untuk jaringan skala kecil dan menengah.** 

- Rute LAN 

- Rute WAN ke kantor cabang / pusat data 

- Rute _default_ ke Internet 

###### **Dapat dibagi menjadi beberapa Area.** 

- Perangkuman rute 

- Perhitungan SPF yang lebih cepat 

- Pengurangan pembaruan rute 

###### **Jaringan yang lebih besar dapat menjalankan BGP.** 

- Mirip dengan Jaringan Penyedia Layanan 

###### **OSPFv2** 

- Didefinisikan dalam RFC2328. 

- Berjalan di atas transport IPv4. `o` Protokol IPv4 89 

- Hanya mendukung IPv4. 

- Mendukung Autentikasi Sederhana dan Autentikasi MD5. `o` MD5 lebih disukai 

###### **Pemberitahuan Status Tautan OSPFv2 (LSA)** 

###### • Menggunakan 7 jenis LSA. 

|**Kode Tipe**|**Nama**|
|---|---|
|1|LSA Router|
|2|LSA Jaringan|
|3|LSA Ringkasan Jaringan|
|4|LSA Ringkasan ASBR|
|5|LSA Eksternal AS|
|6|LSA Keanggotaan Grup|
|7|LSA Eksternal NSSA|



###### **Contoh Konfigurasi** 

- Kami akan menunjukkan cara melakukan konfigurasi dasar OSPFv2 pada platform berikut: 

   - Cisco IOS 

   - Juniper Junos OS 

   - MikroTik RouterOS 

###### **Contoh: OSPFv2 untuk IPv4** 



<!-- Start of picture text -->
10.0.0.1/32 10.0.0.2/32<br>Loopback0 Loopback0<br>10.2.1.0/24 10.1.0.0/30 10.2.2.0/24<br>GigabitEthernet7 GigabitEthernet7<br>OSPF Backbone Area<br>H1 R1 (0.0.0.0) R2 H2<br><!-- End of picture text -->

###### **Tujuan mengonfigurasi OSPF:** 

   - Untuk mengiklankan IP _Loopback_ milik sendiri, serta jaringan LAN ke router lainnya. 

- **Contoh: OSPFv2 untuk IPv4 (Cisco IOS)** 

###### **Konfigurasi OSPFv2 pada R1:** 

1. Tetapkan alamat IPv4 _Loopback_ 10.0.0.1 sebagai ID Router OSPFv2. 

2. Jalankan protokol perutean OSPFv2 pada antarmuka GigabitEthernet1 dengan Area 0.0.0.0. 

3. Iklankan jaringan dari antarmuka Loopback0 dan GigabitEthernet7 ke dalam Area 0.0.0.0 (Atur sebagai Antarmuka Pasif). 

###### **Perintah Konfigurasi Terminal:** 

R1#conf t Enter configuration commands, one per line. End with CNTL/z. R1(config)#router ospf 1 R1(config-router)#router-id 10.0.0.1 R1(config-router)#passive-interface loopback0 R1(config-router)#passive-interface gigabitethernet7 R1(config-router)#exit R1(config)#interface gigabitethernet1 R1(config-if)#ip ospf 1 area 0.0.0.0 R1(config-if)#interface loopback0 R1(config-if)#ip ospf 1 area 0.0.0.0 R1(config-if)#interfac gigabitethernet7 R1(config-if)#ip ospf 1 area 0.0.0.0 R1(config-if)#end 

###### **Konfigurasi OSPFv2 serupa pada R2:** 

###### **Perintah Konfigurasi Terminal:** 

R2#conf Enter configuration commands, one per line. End with cNTL/z. R2(config)#router ospf 1 R2(config-router)#router-id 10.0.0.2 R2(config-router)#passive-interface loopback0 R2(config-router)#passive-interface gigabitethernet7 R2(config-router)#exit R2(config)#interface gigabitethernet1 R2(config-if)#ip ospf 1 area 0.0.0.0 R2(config-if)#interface loopback0 R2(config-if)#ip ospf 1 area 0.0.0.0 R2(config-if)#interface gigabitethernet7 R2(config-if)#ip ospf 1 area 0.0.0.0 R2(config-if)# 

###### **Verifikasi Konfigurasi OSPFv2:** 

- show ip ospf interface brief 

- show ip ospf neighbor 

- show ip ospf database 

- show ip route 

###### **Contoh: OSPFv2 untuk IPv4 (Juniper Junos OS)** 

###### **Konfigurasi OSPFv2 pada R1:** 

1. Tetapkan alamat IPv4 _Loopback_ 10.0.0.1 sebagai ID Router OSPFv2. 

2. Jalankan protokol perutean OSPFv2 pada antarmuka ge-0/0/0.0 dengan Area 0.0.0.0. 

3. Iklankan jaringan dari antarmuka lo0.0 dan ge-0/0/6.0 ke dalam Area 0.0.0.0 (Atur sebagai Antarmuka Pasif). 

###### **Perintah Konfigurasi Terminal:** 

apnic@R1# set routing-options router-id 10.0.0.1 apnic@R1# set protocols ospf area 0.0.0.0 interface ge-0/0/0.0 apnic@R1# set protocols ospf area 0.0.0.0 interface lo0.0 passive apnic@R1# set protocols ospf area 0.0.0.0 interface ge-0/0/6.0 passive apnic@R1# commit commit complete 

###### **Konfigurasi OSPFv2 serupa pada R2:** 

###### **Perintah Konfigurasi Terminal:** 

apnic@R2# set routing-options router-id 10.0.0.2 apnic@R2# set protocols ospf area 0.0.0.0 interface ge-0/0/0.0 apnic@R2# set protocols ospf area 0.0.0.0 interface lo0.0 passive apnic@R2# set protocols ospf area 0.0.0.0 interface ge-0/0/6.0 passive apnic@R2# commit commit complete 

###### **Verifikasi Konfigurasi OSPFv2:** 

- show ospf overview 

- show ospf interface 

- show ospf neighbor 

- show ospf database 

- show route table inet.0 

###### **Contoh: OSPFv2 untuk IPv4 (MikroTik RouterOS)** 

###### **Konfigurasi OSPFv2 pada R1:** 

1. Tetapkan alamat IPv4 _Loopback_ 10.0.0.1 sebagai ID Router OSPFv2. 

2. Jalankan protokol perutean OSPFv2 pada antarmuka ether1 dengan Area _Backbone_ . 

3. Iklankan jaringan dari BR-LOOPBACK dan ether7 ke dalam Area _Backbone_ (Atur sebagai Antarmuka Pasif). 

###### **Perintah Konfigurasi Terminal:** 

[apnic@R1] > /routing ospf instance set default router-id=10.0.0.1 [apnic@R1] > /routing ospf network add network=10.1.0.0/24 area=backbone [apnic@R1] > /routing ospf network add network=10.0.0.1 area=backbone [apnic@R1] > /routing ospf network add network=10.2.1.0/24 area=backbone [apnic@R1] > /routing ospf interface add interface=BR-LOOPBACK passive=yes 

[apnic@R1] > /routing ospf interface add interface=ether7 passive=yes [apnic@R1] > 

###### **Konfigurasi OSPFv2 serupa pada R2:** 

###### **Perintah Konfigurasi Terminal:** 

[apnic@R2] > /routing ospf instance set default router-id=10.0.0.2 [apnic@R2] > /routing ospf network add network=10.0.0.2 area=backbone [apnic@R2] > /routing ospf network add network=10.1.0.0/24 area=backbone [apnic@R2] > /routing ospf network add network=10.2.2.0/24 area=backbone [apnic@R2] > /routing ospf interface add interface=BR-LOOPBACK passive=yes [apnic@R2] > /routing ospf interface add interface=ether7 passive=yes [apnic@R2] > 

###### **Verifikasi Konfigurasi OSPFv2:** 

- /routing ospf instance print status 

- /routing ospf interface print status 

- /routing ospf neighbor print 

- /routing ospf lsa print 

- /ip route print 

###### **OSPFv3** 

- Didefinisikan dalam RFC5340. 

- Berjalan di atas transport IPv6. `o` Protokol IPv6 89 

- Awalnya hanya mendukung IPv6. 

- Diperluas oleh RFC5838 untuk mendukung _Address Families_ . 

   - Dapat digunakan untuk merutekan IPv4 maupun IPv6 

   - Bidang kendali ( _control plane_ ) hanya berjalan di atas transport IPv6 

   - Belum diimplementasikan pada beberapa platform 

- Tidak memiliki autentikasi bawaan, melainkan menggunakan IPsec untuk autentikasi. 

###### **Pemberitahuan Status Tautan OSPFv3 (LSA)** 

- Menggunakan 8 jenis LSA. 

|**Kode Tipe**|**Nama**|
|---|---|
|0x2001|LSA Router|
|0x2002|LSA Jaringan|
|0x2003|LSA Prefiks Antar-area|
|0x2004|LSA Router Antar-area|
|0x4005|LSA Eksternal AS|
|0x2007|LSA Tipe-7|
|0x0008|LSA Tautan|
|0x2009|LSA Prefiks Intra-area|



###### **Contoh Konfigurasi** 

- Kami akan menunjukkan cara melakukan konfigurasi dasar OSPFv3 pada platform berikut: 

   - Cisco IOS 

   - Juniper Junos OS 

   - MikroTik RouterOS 

###### **Contoh: OSPFv3 untuk IPv6** 



<!-- Start of picture text -->
10.0.0.1/32, 2001:DB8::1/128 10.0.0.2/32,2001:DB8::2/128<br>Loopback0 Loopback0<br>::2 2001:DB8:2:1::/64 ::1 2001:DB8:1::/127 :1 ::1 2001:DB8:2:2::/64 ::2<br>11111 GigabitEthernet7 GigabitEthernet1 GigabitEthernet1 GigabitEthernet7<br>OSPF Backbone Area<br>H1 R1 (0.0.0.0) R2 H2<br><!-- End of picture text -->

###### **Tujuan mengonfigurasi OSPF:** 

- Untuk mengiklankan IP _Loopback_ milik sendiri, serta jaringan LAN ke router lainnya. 

###### **Langkah-langkah Konfigurasi:** 

1. **Langkah 1:** Tetapkan alamat IPv4 _Loopback_ sebagai ID Router OSPFv3. 

2. **Langkah 2:** Jalankan protokol perutean OSPFv3 pada antarmuka GigabitEthernet1 dengan Area 0.0.0.0. 

3. **Langkah 3:** Iklankan jaringan dari antarmuka Loopback0 dan antarmuka GigabitEthernet7 ke dalam Area 0.0.0.0 serta atur keduanya sebagai Antarmuka Pasif. 

###### **Konfigurasi OSPFv3 pada R1:** 

1. Tetapkan alamat IPv4 _Loopback_ 10.0.0.1 sebagai ID Router OSPFv3. 2. Jalankan protokol perutean OSPFv3 pada antarmuka GigabitEthernet1 dengan Area 0.0.0.0. 

3. Iklankan jaringan dari antarmuka Loopback0 dan GigabitEthernet7 ke dalam Area 0.0.0.0 (Atur sebagai Antarmuka Pasif). 

###### **Perintah Konfigurasi Terminal:** 

R1#conf t 

R1(config)#ipv6 router ospf 1 R1(config-rtr)#router-id 10.0.0.1 R1(config-rtr)#passive-interface loopback0 R1(config-rtr)#passive-interface gigabitethernet7 R1(config-rtr)#exit R1(config)#interface gigabitethernet1 R1(config-if)#ipv6 ospf 1 area 0.0.0.0 R1(config-if)#interface loopback0 R1(config-if)#ipv6 ospf 1 area 0.0.0.0 R1(config-if)#interface gigabitethernet7 R1(config-if)#ipv6 ospf 1 area 0.0.0.0 R1(config-if)#end 

###### **Konfigurasi OSPFv3 serupa pada R2:** 

###### **Perintah Konfigurasi Terminal:** 

###### R2#conf t 

R2(config)#ipv6 router ospf 1 R2(config-rtr)#router-id 10.0.0.2 R2(config-rtr)#passive-interface loopback0 R2(config-rtr)#passive-interface gigabitethernet7 R2(config-rtr)#exit R2(config)#interface gigabitethernet1 R2(config-if)#ipv6 ospf 1 area 0.0.0.0 R2(config-if)#interface loopback0 R2(config-if)#ipv6 ospf 1 area 0.0.0.0 R2(config-if)#interface gigabitethernet7 R2(config-if)#ipv6 ospf 1 area 0.0.0.0 R2(config-if)#end R2# 

###### **Verifikasi Konfigurasi OSPFv3:** 

- show ipv6 ospf interface brief 

- show ipv6 ospf neighbor 

- show ipv6 ospf database 

- show ipv6 route 

###### **Contoh: OSPFv3 untuk IPv6 (Juniper Junos OS)** 

###### **Konfigurasi OSPFv3 pada R1:** 

1. Tetapkan alamat IPv4 _Loopback_ 10.0.0.1 sebagai ID Router OSPFv3. 

2. Jalankan protokol perutean OSPFv3 pada antarmuka ge-0/0/0.0 dengan Area 0.0.0.0. 

3. Iklankan jaringan dari antarmuka lo0.0 dan ge-0/0/6.0 ke dalam Area 0.0.0.0 (Atur sebagai Antarmuka Pasif). 

###### **Perintah Konfigurasi Terminal:** 

apnic@R1# set routing-options router-id 10.0.0.1 apnic@R1# set protocols ospf3 area 0.0.0.0 interface ge-0/0/0.0 apnic@R1# set protocols ospf3 area 0.0.0.0 interface lo0.0 passive apnic@R1# set protocols ospf3 area 0.0.0.0 interface ge-0/0/6.0 passive apnic@R1# commit commit complete 

###### **Konfigurasi OSPFv3 serupa pada R2:** 

###### **Perintah Konfigurasi Terminal:** 

[edit] apnic@R2# set routing-options router-id 10.0.0.2 [edit] apnic@R2# set protocols ospf3 area 0.0.0.0 interface ge-0/0/0.0 [edit] apnic@R2# set protocols ospf3 area 0.0.0.0 interface lo0.0 passive [edit] apnic@R2# set protocols ospf3 area 0.0.0.0 interface ge-0/0/6.0 passive [edit] apnic@R2# commit 

###### **Verifikasi Konfigurasi OSPFv3:** 

- show ospf3 overview 

- show ospf3 interface 

- show ospf3 neighbor 

- show ospf3 database 

- show route table inet6.0 

###### **Contoh: OSPFv3 untuk IPv6 (MikroTik RouterOS)** 

###### **Konfigurasi OSPFv3 pada R1:** 

1. Tetapkan alamat IPv4 _Loopback_ 10.0.0.1 sebagai ID Router OSPFv3. 

2. Jalankan protokol perutean OSPFv3 pada antarmuka ether1 dengan Area _Backbone_ . 

3. Iklankan jaringan dari BR-LOOPBACK dan ether7 ke dalam Area _Backbone_ (Atur sebagai Antarmuka Pasif). 

###### **Perintah Konfigurasi Terminal:** 

[apnic@R1] > /routing ospf-v3 instance set default router-id=10.0.0.1 

[apnic@R1] > /routing ospf-v3 interface add area=backbone interface=ether1 

[apnic@R1] > /routing ospf-v3 interface add area=backbone interface=BR-LOOPBACK passive=yes 

[apnic@R1] > /routing ospf-v3 interface add area=backbone interface=ether7 passive=yes [apnic@R1] > 

###### **Konfigurasi OSPFv3 serupa pada R2:** 

###### **Perintah Konfigurasi Terminal:** 

###### Plaintext 

[apnic@R2] > /routing ospf-v3 instance set default router-id=10.0.0.2 

[apnic@R2] > /routing ospf-v3 interface add area=backbone interface=ether1 

[apnic@R2] > /routing ospf-v3 interface add area=backbone interface=BR-LOOPBACK passive=yes 

[apnic@R2] > /routing ospf-v3 interface add area=backbone interface=ether7 passive=yes [apnic@R2] > 

###### **Verifikasi Konfigurasi OSPFv3:** 

- /routing ospf-v3 instance print status 

- /routing ospf-v3 interface print status 

- /routing ospf-v3 neighbor print 

- /routing ospf-v3 lsa print 

- /ipv6 route print 

# **Modul 4: IS-IS Basics** 

###### **IS-IS Protocol** 



<!-- Start of picture text -->
IS-IS Protocol<br>Intermediate System to Intermediate System<br>(SI-SI)<br>深<br>a dynamic routing protocol<br>uses link-state algorithm<br>an Interior Gateway Protocol (IGP) IS-IS<br><!-- End of picture text -->

Merupakan protocol routing dinamis yang menggunakan algoritma link-state yang merupakan satu tipe interior gateway protocol (IGP). 

###### **Fitur IS-IS** 



<!-- Start of picture text -->
IS-IS is a link-state routing protocol.<br>IS-IS packets are directly encapsulated in Layer 2.<br>Routers which run IS-IS use periodical Hello packets to<br>maintain neighbors.<br>Routers which run IS-IS send triggered updates instantly<br>when change occurs.<br>IS-IS supports hierarchical routing.<br><!-- End of picture text -->

- IS-IS adalah protokol perutean _link-state_ . 

- Paket IS-IS dienkapsulasi secara langsung pada Layer 2. 

- Router yang menjalankan IS-IS tidak mengirim routing table lengkap secara berkala. Melainkan menggunakan paket _Hello_ berkala untuk memelihara hubungan tetangga ( _neighbors_ ). 

- Router yang menjalankan IS-IS mengirimkan pembaruan pemicu ( _triggered updates_ ) secara instan ketika terjadi perubahan. 

- IS-IS mendukung perutean hierarkis, di mana kita dapat membagi seluruh jaringan menjadi area yang lebih kecil. untuk menyederhanakan administrasi dan mengoptimalkantraffic dan pemanfaatan sumber daya. 

###### **Sejarah IS-IS** 

- IS-IS ditetapkan di dalam ISO/IEC 10589 sebagai standar internasional dalam referensi desain OSI. 

- IETF mempublikasikan ulang IS-IS dalam RFC1142. 

- RFC ini kemudian ditandai sebagai "Historis" oleh RFC7142, karena menyebabkan kebingungan akibat IETF mempublikasikan ulang draf, alih-alih versi final dari standar ISO. 

- IS-IS adalah protokol perutean antar _Intermediate Systems_ . Dalam konteks OSI, _Intermediate System_ (IS) merujuk pada router, berbeda dengan _End System_ (ES) yang merujuk pada komputer _host_ terakhir ( _end-host_ ). 



<!-- Start of picture text -->
Router 深 End-Host<br>Intermediate System End System<br>(IS) (ES)<br>IS-IS<br><!-- End of picture text -->

###### Perkembangan IS-IS 



<!-- Start of picture text -->
Initially designed for routing the RFC5120 defined Multi Topology<br>called CLNS.ISO-developed OSI protocol stack routing in IS-IS• Allows non-identical IPv4 and IPv6<br>• CLNS: Connectionless-mode Network topologies<br>Service • Requires Wide metric defined in RFC5305<br>RFC1195 added IPv4 support.<br>RFC5308 added IPv6 support.<br>• Known as Integrated IS-IS<br><!-- End of picture text -->

- Awalnya dirancang untuk merutekan _stack_ protokol OSI yang dikembangkan oleh ISO yang disebut **CLNS** ( _Connectionless-mode Network Service_ ). 

- Kemudian mendapat dukungan dari IPv4 dalam RFC1195. Sehingga implementasi TCP/IP dikenal sebagai integrated IS-IS. 

- Pada RFC5120 ditetapkan routing Multi-topologi dalam IS-IS yang memungkinkan topologi IPv4 dan IPv6 yang tidak identic. 

- konfigurasi ini memerlukan kemampuan metrik yang lebar yang ditetapkan pada RFC5308. 

- Terakhir, dukungan IPv6 ditambahkan ke dalam RFC5308. 

###### **Keterangan:** 

ISO: International Organization for Standardization IEC: International Electrotechnical Commission OSI: Open Systems Interconnection IETF: Internet Engineering Task Force RFC: Request For Comment 

###### **Pengantar Singkat Alur  Kerja IS-IS** 



<!-- Start of picture text -->
日<br>IS-IS Routing Domain<br><!-- End of picture text -->

1. Menukar informasi topologi dengan router yang berdekatan (tetangga). Informasi topologi ini dikenal sebagai Link-State Protocol Data Unit (LSP). 

2. Kemudian IS-IS membangun peta topologi untuk jaringan yang dikenal sebagai Link-State Database (LSDB). 

3. Dari LSDB IS-IS akan menghitung dan mencari jalur terbaik untuk setiap jaringan tujuan menggunakan jalur terpendek (algoritma SPF). 

IS-IS menyimpan informasi ini dalam 3 table data di router 



<!-- Start of picture text -->
IS-IS Neighbor Table IS-IS Topology Table IS-IS Routing Table<br>List of all recognized List of all routers and their List of the best paths to<br>neighboring routers; also link information; also each destination.<br>called adjacency table. called link state database.<br>IS-IS Neighbors IS-IS Topology Destination Next hop<br>R2 10.0.0.2/32 R2<br>R3 10.0.0.3/32 R3<br>R4 10.0.0.4/32 R4<br>… … …<br><!-- End of picture text -->

###### 1. Pada Neighbor Table: 

Berisi daftar semua router tetangga yang dikenali; disebut juga sebagai tabel adjensi. 

###### 2. Pada Topology Table: 

Berisi daftar semua router dan informasi tautannya ( _link information_ ); disebut juga sebagai basis data status tautan (LSDB). 

###### 3. Pada Routing Table: 

Berisi daftar jalur terbaik menuju ke setiap tujuan yang sudah dihitung oleh IS-IS. 

###### **Area IS-IS dan Router** 

Domain IS-IS dapat dipecah menjadi lebih kecil yang biasa disebut area. Tujuan dari menerapkan area yakni untuk membatasi propagasi rute dan mengurangi jumlah sumber daya yang diperlukan oleh setiap router untuk me- _maintain LSDB-_ nya. 

Area 49.0000 



<!-- Start of picture text -->
IS-IS<br>Routing<br>Domain<br><!-- End of picture text -->

Area 49.0001 Area 49.0002 

Area merupakan pengelompokan logika jaringan dan router yang berdampingan yang memiliki pengidentifikasian Aea ID yang sama. Area ID memiliki Panjang 1-13 byte yang ditulis dalam Heksadesimal. Area ID yang umum digunakan dalam IS-IS 49.XXXX. 

Dalam 49.XXXX,angka “49” merupakan Authority and Format Identifier (AFI) untuk private addresses. mirip dengan ruang Alamat IP yang ada pada RFC1918. Sedangkan “XXXX” Adalah nomor area. 

Tidak seperti OSPF, area IS-IS berbasis per-router bukan per interface. Artinya secara umum seluruh router akan berada pada satu area. Seperti yang ada pada gambar di atas, di mana seluruh router  terletak di area yang sama. Dan setiap router yang berada pada satu area memiliki table topologi IS-IS yang sama. 

###### **Tingkatan IS-IS** 

IS-IS memiliki 2 tingkat hierarki 

-level 2 digunakan untuk backbone jaringan. 

- level 1 digunakan untuk area IS-IS lainnya. 

IS-IS tidak benar-benar memiliki area backbone seperti OSPF. Namun, backbone disini merupakan kumpulan router berkemampuan level-2 yang berdampingan. 

Router IS-IS dapat berupa: 

Hanya level 1 (L1), hanya level 2 (L2), atau bahkan level 1-2 (L1L2). 

Kemampuan/fitur tiap level router: 

L1: 

- Akan membentuk kedekatan dengan router L1 atau L1L2 lain yang berada di area yang sama. 

- Hanya akan membuat LSP level 1 dan memiliki LSDB level 1 untuk topologi areanya. L2: 

- Akan membentuk kedekatan dengan router L2 atau L1L2 lain (tidak terpengaruh dengan area). 

- Hanya akan membuat LSP level 2 dan memiliki LSDB level 2 untuk keperluan routing antar area. 

L1L2: 

- Merupakan kombinasi dari L1 dan L2. Di mana ia akan membentuk kedekatan level 1 dengan L1 atau L1L2 lain di area yang sama. dan membentuk kedekatan level 2 untuk L1L2 yang berada di luar area atau untuk L2. 

- Dapat membuat LSP level 1 dan level 2. 

- LSDB yang dimiliki terpisah antara level 1 dan level 2. 

Praktik Umum: 

- Router yang berada di Backbone adalah router level 2 (L2). 

- Router yang berada di area lain merupakan router level 1 (L1). 

- Sedangkan router yang berada di tepi area Adalah router level 1-2 (L1L2). 



<!-- Start of picture text -->
I have information of<br>I know routers and routers and networks I know routers and<br>networks in Area of other Areas in my networks in Area<br>49.0001. Level-2 LSDB. 49.0002.<br>For routing to other For routing to other<br>Areas, I need help from Areas, I need help from<br>L1L2 routers in my Area. 深 L1L2 routers in my Area.<br>L1L2 L2 L1L2 IS-IS<br>Area 49.0000 Routing<br>Domain<br>L1 L1<br>Area 49.0001 深 Area 49.0002<br>L1L2 L2 L1L2<br><!-- End of picture text -->

###### **a. Router Level 1 (L1):** 

- Beroperasi di dalam area tunggal (contoh: **Area 49.0001** atau **Area 49.0002** ). 

- Mengetahui router dan jaringan di dalam area mereka sendiri. 

- Untuk melakukan perutean ke area lain, router L1 memerlukan bantuan dari router L1/L2 yang berada di area yang sama. 

###### **b. Router Level 1-2 (L1/L2):** 

- Berfungsi sebagai penghubung antar area (perbatasan area). 

- Memelihara basis data status tautan (LSDB) baik untuk tingkat 1 maupun tingkat 2. 

###### **c. Router Level 2 (L2):** 

- Membentuk _backbone_ routing domain IS-IS (contoh: **Area 49.0000** ). 

- Memiliki informasi mengenai router dan jaringan dari area-area lain di dalam basis data LSDB Level-2 mereka. 

###### **IS-IS NET (Network Identity Title)** 

- Setiap router IS-IS diidentifikasikan oleh sebuah Network Entity Title (NET). 

- NET memiliki fungsi yang mirip dengan _Router ID_ pada protokol perutean lainnya. 

- NET merupakan jenis alamat _Network Service Access Point_ (NSAP). Alamat NSAP didefinisikan dalam ISO/IEC 8348, dan merupakan label pengenal untuk _Service Access Point_ (SAP) yang digunakan dalam perutean OSI. Kurang lebih sama dengan Alamat IP yang digunalan dalam protocol internet. 

###### **Struktur Alamat NSAP** 



<!-- Start of picture text -->
NSAP<br>IDP DSP<br>AFI IDI HO-DSP ID SEL<br>Area Address System Identifier NSAP<br>Selector<br>IDP: Initial Domain Part<br>DSP: Domain Specific Part HO-DSP: High-order DSP<br>AFI:Authority and Format Identifier ID: System Identifier<br>IDI: Initial Domain Identifier SEL: NSAP Selector<br><!-- End of picture text -->

NSAP terdiri dari 2 bagian: 

- IDP à  terdiri dari AFI dan IDI. 

- DSP à  terdiri dari HO-DSP, ID, dan SEL. 

kemudian AFI, IDI, dan HO-DSP membentuk area address. 

###### **Struktur NET pada IS-IS** 

- NET adalah jenis alamat _Network Service Access Point_ (NSAP) dengan _NSAP Selector_ yang disetel ke 0. 

- NET direpresentasikan dalam bentuk heksadesimal dan memiliki panjang variabel antara 8 hingga 20 byte, yang terbagi menjadi tiga bagian utama: 

1-13 bytes 6 bytes 1 byte Area ID System ID NSEL 

49.0000.0100.0000.0001.00 

- Area ID (1–13 byte): Menentukan identifikasi area jaringan. 

- System ID (6 byte): Mengidentifikasi router secara unik di dalam area tersebut. 

- NSEL / NSAP Selector (1 byte): Berfungsi sebagai pemilih layanan (selalu bernilai 00 untuk entitas jaringan router IS-IS). 

###### **Pembuatan NAT** 

Dalam membuat NAT kita harus mengetahui terlebih dahulu di lokasi area router berada. 

- Yang pertama adalah Area ID, biasanya diawali “49” dan diikuti 2 byte nomor area. 

- Dilanjut System ID. Setiap router harus memiliki system ID yang unik. ID ini dapat dibuat berdasarkan Alamat MAC atau Alamat Loopback. 

Contoh membuat ID system dari Loopback IPv4: 

##### IPv4 Address 

### 10.0.0.1 

1. Tambahkan 0 di awal tiap octet IP sampai  3 digit: menjadi à 010.000.000.001 

2. Hilangkan tiga “.” menjadi à 010000000001 

3. tambahkan tanda “.” setiap 4 digit angka menjadi à 0100.0000.0001 

Sehingga terbentuklah system ID dari Loopback IPv4 yakni 0100.0000.0001 

- Bagian terakhir NAT (NSEL): berguna untuk mengidentifikasi proses pada perangkat dari port atau soket di TCP/IP. Selalu berupa “00” dalam IS-IS NET. 

###### **Topologi Jaringan IS-IS** 



<!-- Start of picture text -->
10.0.0.1/32 10.0.0.2/32<br>Loopback0 Loopback0<br>.2 10.2.1.0/24 10.1.0.0/30 10.2.2.0/24<br>11 GigabitEthernet7 GigabitEthernet7 1<br>IS-IS Routing Domain<br>H1 R1 Area 49.0000 R2 H2<br>49.0000.0100.0000.0001.00 49.0000.0100.0000.0002.00<br><!-- End of picture text -->

- **Domain Perutean & Area:** Domain IS-IS berada dalam satu area tunggal yaitu **Area 49.0000** . 

- **Perangkat Router & NET (Network Entity Title):** 

   - **R1:** Memiliki _Loopback0_ 10.0.0.1/32, antarmuka penghubung GigabitEthernet1 dengan subnet 10.1.0.0/30 (alamat .1), antarmuka lokal GigabitEthernet7 terhubung ke H1 (10.2.1.0/24), serta NET 49.0000.0100.0000.0001.00. 

   - **R2:** Memiliki _Loopback0_ 10.0.0.2/32, antarmuka penghubung GigabitEthernet1 dengan subnet 10.1.0.0/30 (alamat .2), antarmuka lokal GigabitEthernet7 terhubung ke H2 (10.2.2.0/24), serta NET 49.0000.0100.0000.0002.00. 

- **Koneksi Host:** 

   - **H1:** Terhubung ke R1 dengan alamat IP 10.2.1.2/24 (gateway pada R1 10.2.1.1). 

   - `o` **H2:** Terhubung ke R2 dengan alamat IP 10.2.2.2/24 (gateway pada R2 10.2.2.1). 

###### **CARA KERJA IS-IS** 

Dalam terminology IS-IS, paket dirujuk sebagai PDU (protocol data unit). Di mana paket IS-IS dibagi dalam tiga kategori: 

|Category|Function|Packet Type|Type Number|
|---|---|---|---|
|IS-IS Hello PDU<br>(IIH)|Discovers, builds, and<br>maintains IS-IS<br>|LAN Level-1 Hello<br>LAN Level-2 Hello|15<br>16|
||neighbors|Point-to-point Hello|17|
|Link-State PDU<br>(LSP)|Distributes routing<br>information between IS-<br>IS routers|Level-1 LSP<br>Level-2 LSP|18<br>20|
|||Level-1 Complete SNP (CSNP)|24|
|Sequence Number <br>PDU<br>(SNP)|Provides mechanism to<br>synchronize LSDBs<br>between IS-IS routers|Level-2 Complete SNP (CSNP)<br>Level-1 Partial SNP (PSNP)|25<br>26|
|||Level-2 Partial SNP (PSNP)|27|



###### **IS-IS Interfaces** 



<!-- Start of picture text -->
IS-IS<br>Interfaces<br>Loopback0<br>GigabitEthernet7<br>IS-IS Routing Domain<br>H1 R1 Area 49.0000 R2 H2<br><!-- End of picture text -->

Merupakan interface router yang berpartisipasi di domain routing IS-IS. 

Tipe Interface sendiri ada 2 macam: 

1. Aktif: 

- Mengirim IIH untuk menemukan Neighbor, Membentuk kedekatan, dan Memberikan update pada Neighbors. 

- Jaringan yang berada pada interface ini akan di- _advertise_ ke IS-IS. 

2. Pasif: 

- Tidak mengirim dan mendengarkan IIH. 

- Jaringan yang berada pada interface ini akan di- _advertise_ ke IS-IS. 

- Sebagian besar Loopback dan Interface yang menghadap pengguna harus dikonfigurasi ke interface pasif jika ingin di- _advertise_ ke IS-IS. 

Ilustrasi: 



<!-- Start of picture text -->
Passive Passive<br>Interface Interface<br>Loopback0<br>GigabitEthernet7<br>H1 R1 R2 H2<br>Active<br>Interface<br><!-- End of picture text -->

###### **Jenis Jaringan IS-IS (IS-IS Network Types)** 

- Domain perutean IS-IS dapat terdiri dari berbagai jenis tautan jaringan ( _network links_ ). 

- Berbagai jenis jaringan telah diperkenalkan untuk mengoptimalkan kinerja IS-IS berdasarkan media fisik dari setiap antarmuka IS-IS: 

   - Broadcast 

   - Point-to-point 

- Setiap jenis jaringan memiliki konfigurasi bawaan dan perilaku yang sedikit berbeda. 

###### **Style Metrik Pada IS-IS** 

Ada 2 gaya metrik: Narrow dan Wide. 

|Maximum value for link metric|Narrow metric<br>(Default metric style)<br>63|Wide metric<br>(Defined in RFC5305)<br>16,777,215 (224-1)|
|---|---|---|
|Maximum value for path metric|1023|4,261,412,864 (232-225)|



Wide metrik mendukung rentang metrik yang jauh lebih besar. 

Kedua ujung kedekatan IS-IS harus menggunakan metrik yang sama. 

Operasi IS-IS dapat disederhanakan dengan memecah operasi menjadi lima Langkah utama: 

- 1.Menyapa (Say “Hello”) 

2. Menjadi Tetangga. 

3. Bertukar Info Topologi. 

4. Membangun Peta Topologi 

5. Cari Jaluur Terbaik. 

###### Contoh Topologi: 

###### **1. Ucapkan "Hello!" (Say "Hello!")** 

- Setiap router mengirimkan paket _Hello_ secara berkala pada antarmuka aktifnya: 

   - _LAN Level-1 IIH_ untuk jaringan _broadcast_ Level-1. 

   - _LAN Level-2 IIH_ untuk jaringan _broadcast_ Level-2. 

   - _Point-to-point IIH_ untuk jaringan _point-to-point_ . 

###### **Ilustrasi Pertukaran Paket Hello pada Topologi:** 

- **R1:** Mengirimkan pesan _Hello_ yang memperkenalkan dirinya sebagai 0100.0000.0001 beserta informasi dasar miliknya. 

- **R2:** Mengirimkan pesan _Hello_ yang memperkenalkan dirinya sebagai 0100.0000.0002 beserta informasi dasar miliknya. 



<!-- Start of picture text -->
Hello! I am Hello! I am<br>0100.0000.0001. Here 0100.0000.0002. Here<br>is some basic is some basic<br>information about me. information about me.<br>10.0.0.1/32 10.0.0.2/32<br>Loopback0 Loopback0<br>2 10.2.1.0/24 10.1.0.0/30 10.2.2.0/24<br>GigabitEthernet7<br>IS-IS Routing Domain<br>H1 R1 Area 49.0000 R2 H2<br>49.0000.0100.0000.0001.00 49.0000.0100.0000.0002.00<br><!-- End of picture text -->

###### **2. Menjadi Tetangga (Become neighbors)** 

- Router pada tautan yang sama setuju untuk membentuk hubungan tetangga ketika persyaratan adjensi terpenuhi: 

   - Mendukung Level IS-IS yang sama. 

   - System ID bersifat unik satu sama lain. 

   - Area yang sama dalam hal adjensi Level-1. 

   - Autentikasi yang sama (jika dikonfigurasi). 

###### **Ilustrasi Negosiasi Adjensi pada Topologi:** 

- **R1:** Menyatakan bahwa konfigurasi mereka cocok dan mengajak untuk mencoba menjadi tetangga serta membentuk adjensi. 

- **R2:** Menyetujui bahwa konfigurasi mereka cocok serta sepakat untuk membentuk tetangga dan adjensi. 



<!-- Start of picture text -->
Looks like our<br>Yes! Our configurations<br>configurations are are matched, let's try to<br>matched, let's try to become neighbors and<br>become neighbors and form adjacency!<br>form adjacency!<br>10.0.0.1/32 10.0.0.2/32<br>Loopback0 Loopback0<br>10.2.1.0/24 10.1.0.0/30 10.2.2.0/24<br>GigabitEthernet7 GigabitEthernet1 GigabitEthernet7<br>IS-IS Routing Domain<br>H1 R1 Area 49.0000 R2 H2<br>49.0000.0100.0000.0001.00 49.0000.0100.0000.0002.00<br><!-- End of picture text -->

**3. Menukar Informasi Topologi (Exchange topology information)** 

- Melakukan pemeriksaan sinkronisasi basis data LSDB menggunakan CSNP ( _Complete Sequence Number PDU_ ). 

- Mengirimkan LSP ( _Link-State PDU_ ) yang hilang dan tidak ada di dalam CSNP yang diterima. 

- Meminta LSP tertentu dari tetangga menggunakan PSNP ( _Partial Sequence Number PDU_ ). 

###### **Ilustrasi Pertukaran Informasi pada Topologi:** 

- **R1:** Mengumumkan jaringan yang terhubung kepadanya (10.0.0.1/32, 10.1.0.0/30, dan 10.2.1.0/24). 

- **R2:** Mengumumkan jaringan yang terhubung kepadanya (10.0.0.2/32, 10.1.0.0/30, dan 10.2.2.0/24). 



<!-- Start of picture text -->
These networks are These networks are<br>connected to me: connected to me:<br> 10.0.0.1/32 10.0.0.2/32<br>10.1.0.0/30 10.1.0.0/30<br>10.2.1.0/24 10.2.2.0/24<br>10.0.0.1/32 10.0.0.2/32<br>Loopback0 Loopback0<br>10.2.1.0/24 10.1.0.0/30 10.2.2.0/24 .2<br>1 GigabitEthernet7 GigabitEthernet7<br>IS-IS Routing Domain<br>H1 R1 Area 49.0000 R2 H2<br>49.0000.0100.0000.0001.00 49.0000.0100.0000.0002.00<br><!-- End of picture text -->

**4. Membangun Peta Topologi (Build topology map)** 

- Setiap router membangun peta topologi untuk jaringan berdasarkan LSP ( _Link-State PDU_ ) yang diterima. 

###### **Ilustrasi Peta Topologi pada Masing-Masing Router:** 

- **R1:** Mengompilasi informasi jaringan dari `0100.000 



<!-- Start of picture text -->
0100.0000.0001's networks: 0100.0000.0001's networks:<br>10.0.0.1/32 10.0.0.1/32<br>10.1.0.0/30 (to 0100.0000.0002) 10.1.0.0/30 (to 0100.0000.0002)<br>10.2.1.0/24 10.2.1.0/24<br>0100.0000.0002's networks: 0100.0000.0002's networks:<br>10.0.0.2/32 10.0.0.2/32<br>10.1.0.0/30 (to 0100.0000.0001) 10.1.0.0/30 (to 0100.0000.0001)<br>10.2.2.0/24 10.2.2.0/24<br>10.0.0.1/32 10.0.0.2/32<br>Loopback0 Loopback0<br>2 10.2.1.0/24 10.1.0.0/30 10.2.2.0/24<br>GigabitEthernet7 GigabitEthernet1 GigabitEthernet7<br>IS-IS Routing Domain<br>H1 R1 Area 49.0000 R2 H2<br>49.0000.0100.0000.0001.00 49.0000.0100.0000.0002.00<br><!-- End of picture text -->

   **5. Mencari Jalur Terbaik (find the best paths)** 

- Setiap router menjalankan Algoritma SPF untuk menghitung dan menemukan jalur terbaik lalu jalur tersebut ditambahkan ke routing table. 



<!-- Start of picture text -->
(SPF... SPF...) (SPF... SPF...)<br>Routing table: Routing table:<br>• 10.0.0.1/32 connected • 10.0.0.2/32 connected<br>10.1.0.0/30 connected • 10.1.0.0/30 connected<br>10.2.1.0/24 connected 10.2.2.0/24 connected<br>10.0.0.2/32 via 10.1.0.2 10.0.0.1/32 via 10.1.0.1<br>10.2.2.0/24 via 10.1.0.2 10.2.1.0/24 via 10.1.0.1<br>10.0.0.1/32 10.0.0.2/32<br>Loopback0 Loopback0<br>10.2.1.0/24 10.1.0.0/30 10.2.2.0/24<br>GigabitEthernet7 GigabitEthernet7<br>IS-IS Routing Domain<br>H1 R1 Area 49.0000 R2 H2<br>49.0000.0100.0000.0001.00 49.0000.0100.0000.0002.00<br><!-- End of picture text -->

###### **Peran IS-IS dalam Jaringan** 

Merupakan IGP (Interior Gateway Protocol) yang bertanggung jawab atas routing dalam suatu system otonom. Routing antar system otonom yang berbeda akan ditangani oleh EGP (Exterior Gateway Protocol) bisa disebut juga sebagai BGP (Border Gateway Protocol). 



<!-- Start of picture text -->
深 深 深<br>AS65000 BGP AS65001<br>深<br>Interior Gateway Protocol (IGP)<br>IS-IS IS-IS<br><!-- End of picture text -->

Dalam layanan penyedia jaringan, IS-IS umumnya digunakan untuk **routing dalam jaringan inti** dengan menangani keterjangkauan yang mendasari antara Alamat loopback router untuk keperluan BGP dan MPLS (Multiprotocol Label Switching).Pada inti penyedia layanan, IS-IS tidak membawa rute pelanggan dan internet, karena rute ini akan ditangani oleh BGP. 

Satu instans protocol dapat digunakan untuk merutekan IPv4 dan IPv6 sehingga dapat meminimalisir terjadinya overhead sekaligus menyederhanakan transisi ke IPv6 pada inti penyedia layanan. 

Single flat level-2 umumnya disebarkan karena BGP dan MPLS keduanya memerlukan rute host untuk setiap router loopback. Beberapa fitur MPLS advanced juga memerlukan visibilitas topologi dari seluruh jaringan inti. 

Digunakan untuk konvergensi cepat untuk memenuhi persyaratan waktu kerjayang ditetapkan pada  perjanjian level layanan, atau SLA, yaitu komitmen penyedia layanan pada pelanggan. 

Penggunaan IS-IS tersebar luas di lingkungan penyedia layanan, namun jarang digunakan untuk keperluan jaringan lainnya. Hal ini dikarenakan sifat OSPF lebih dikenal dan memiliki dukungan yang lebih luas. 

###### **Konfigurasi IS-IS untuk IPv4** 

###### **Contoh Konfigurasi (** **_Configuration Examples_ )** 

- Materi ini akan menunjukkan cara melakukan konfigurasi dasar IS-IS untuk IPv4 ( _We will show you how to do basic IS-IS for IPv4 configuration_ ) pada platform berikut: `o` **Cisco IOS** 

   - **Juniper Junos OS** 



<!-- Start of picture text -->
10.0.0.1/32 10.0.0.2/32<br>Loopback0 Loopback0<br>10.2.1.0/24 10.1.0.0/30 10.2.2.0/24<br>111 GigabitEthernet7 GigabitEthernet7<br>IS-IS Level-2<br>H1 R1 Area 49.0000 R2 H2<br><!-- End of picture text -->

###### **Tujuan Mengonfigurasi IS-IS (** **_Purpose of configuring IS-IS_ )** 

- Mengiklankan alamat IP _Loopback_ milik sendiri serta jaringan LAN ke router lain ( _To advertise one's own Loopback IP, and the LAN network to another router_ ). 

###### **Contoh: IS-IS untuk IPv4 pada Cisco IOS (** **_Example: IS-IS for IPv4 Cisco IOS_ )** 

###### **Langkah Konfigurasi IS-IS IPv4 pada Router R1** 

1. **Menetapkan NET IS-IS (** **_Set IS-IS NET_ ):** Menentukan identitas jaringan router ( _Network Entity Title_ ) di bawah proses perutean. 

2. **Mengatur router sebagai Level-2 saja (** **_Set the router as a Level-2-only router_ ):** Membatasi operasi perutean router hanya pada tingkat backbone Level-2. 

3. **Mengiklankan jaringan Loopback0 dan GigabitEthernet7 ke dalam IS-IS (** **_Advertise networks of Loopback0 and GigabitEthernet7 into IS-IS_ ):** Menjadikan antarmuka tersebut pasif ( _passive-interface_ ) agar rutenya disebarkan tanpa mengirim paket _hello_ ISIS ke host. 

4. **Menjalankan IS-IS Level-2 saja pada GigabitEthernet1 (** **_Run Level-2-only IS-IS on GigabitEthernet1_ ):** Mengaktifkan pemrosesan IS-IS pada tautan interkoneksi ke router tetangga (R2). 

Konfigurasi Serupa IS-IS untuk IPv4 pada Router R2 

###### **Verifikasi Konfigurasi IS-IS (** **_Verify IS-IS configuration_ )** 

Daftar perintah yang dapat digunakan untuk memeriksa status dan operasional IS-IS: 

- show isis protocol 

- show clns interface GigabitEthernet1 

- show isis neighbors 

- show isis database 

- show ip route isis 

- show ip route 

**Contoh: IS-IS untuk IPv4 pada Juniper Junos OS (** **_Example: IS-IS for IPv4 Juniper Junos OS_ )** 



<!-- Start of picture text -->
10.0.0.1/32 10.0.0.2/32<br>lo0 lo0<br>10.2.1.0/24 10.1.0.0/30 10.2.2.0/24<br>ge-0/0/6 ge-0/0/0 IS-IS Level-2 ge-0/0/0 ge-0/0/6<br>H1 R1 Area 49.0000 R2 H2<br><!-- End of picture text -->

**Langkah Konfigurasi IS-IS IPv4 pada Router R1 (** **_R1's IS-IS for IPv4 configuration_ ):** 

1. **Menetapkan NET IS-IS / Alamat ISO (** **_Set IS-IS NET (ISO address)_ ).** 

2. **Mengaktifkan Keluarga Alamat ISO (** **_ISO Address Family_ ) untuk seluruh antarmuka IS-IS (** **_Enable ISO Address Family for all IS-IS Interfaces_ ).** 

3. **Mengatur router sebagai router Level-2 saja (** **_Set the router as a Level-2-only router_ ).** 

4. **Menjalankan IS-IS pada ge-0/0/0.0 (** **_Run IS-IS on ge-0/0/0.0_ ).** 

5. **Mengiklankan jaringan lo0.0 dan ge-0/0/6.0 ke dalam IS-IS (** **_Advertise networks of lo0.0 and ge-0/0/6.0 into IS-IS_ ).** 

Konfigurasi Serupa IS-IS untuk IPv4 pada Router R2 

###### **Verifikasi Konfigurasi IS-IS (** **_Verify IS-IS configuration_ )** 

Perintah CLI pada Junos OS untuk memverifikasi operasional IS-IS: 

- show isis overview 

- show isis interface ge-0/0/0.0 

- show isis adjacency 

- show isis database 

- show route table inet.0 protocol isis 

###### **Konfigurasi IS-IS untuk IPv6** 

###### **Contoh Konfigurasi (** **_Configuration Examples_ )** 

- Materi ini akan menunjukkan cara melakukan konfigurasi dasar IS-IS untuk IPv6 ( _We will show you how to do basic IS-IS for IPv6 configuration_ ) pada platform berikut: `o` **Cisco IOS** 

   - **Juniper Junos OS** 



<!-- Start of picture text -->
10.0.0.1/32,2001:DB8:1/128 10.0.0.2/32,2001:DB8::2/128<br>Loopback0 Loopback0<br>10.2.1.0/24 10.1.0.0/30 10.2.2.0/24<br>2001:DB8:2:1::/64 2001:DB8:1::/127 2001:DB8:2:2::/64<br>GigabitEthernet7 GigabitEthernet7<br>IS-IS Level-2<br>H1 R1 Area 49.0000 R2 H2<br><!-- End of picture text -->

###### **Tujuan Konfigurasi IS-IS (** **_Purpose of configuring IS-IS_ ):** 

- Mengiklankan alamat IP _Loopback_ router sendiri dan jaringan LAN ke router lain dalam domain IGP ( _To advertise one's own Loopback IP, and the LAN network to another router_ ). 

###### **Tahapan Konfigurasi IS-IS IPv6 pada R1 (Cisco IOS)** 

1. **Menetapkan NET IS-IS (** **_Set IS-IS NET_ ):** Menentukan identitas router dalam area ISIS. 

2. **Mengatur router sebagai Level-2 saja (** **_Set the router as a Level-2-only router_ ):** Membatasi pertukaran rute pada backbone Level-2. 

3. **Menggunakan metrik lebar (** **_Use wide metric_ ):** Memungkinkan dukungan TLV metrik panjang 24-bit yang diperlukan untuk IPv6 dan _traffic engineering_ . 

4. **Mengaktifkan Multi Topology IS-IS untuk IPv6 (** **_Enable Multi Topology IS-IS for IPv6_ ):** Memisahkan kalkulasi SPF antara topologi IPv4 dan IPv6. 

5. **Mengiklankan jaringan Loopback0 dan GigabitEthernet7 ke dalam IS-IS (** **_Advertise networks of Loopback0 and GigabitEthernet7 into IS-IS_ ):** Mendaftarkan antarmuka sebagai mode pasif. 

6. **Menjalankan IS-IS Level-2 saja pada GigabitEthernet1 (** **_Run Level-2-only IS-IS on GigabitEthernet1_ ):** Mengaktifkan perutean IPv6 IS-IS pada tautan interkoneksi antarrouter. 

Konfigurasi Serupa IS-IS untuk IPv6 pada Router R2 

###### **Verifikasi Konfigurasi IS-IS (** **_Verify IS-IS configuration_ )** 

Daftar perintah pada Cisco IOS untuk memeriksa operasional IS-IS IPv6: 

- show isis protocol 

- show clns interface GigabitEthernet1 

- show isis neighbors 

- show isis database 

- show ipv6 route isis 

- show ipv6 route 

###### **Contoh: IS-IS untuk IPv6 pada Juniper Junos OS** 

**Langkah Konfigurasi IS-IS IPv6 pada Router R1 (** **_R1's IS-IS for IPv6 configuration_ )** : 

1. **Menetapkan NET IS-IS / Alamat ISO (** **_Set IS-IS NET (ISO address)_ ).** 2. **Mengaktifkan Keluarga Alamat ISO (** **_ISO Address Family_ ) untuk seluruh antarmuka IS-IS (** **_Enable ISO Address Family for all IS-IS Interfaces_ ).** 

3. **Mengatur router sebagai router Level-2 saja (** **_Set the router as a Level-2-only router_ ).** 

4. **Menggunakan metrik lebar (** **_Use wide metric_ ).** 

5. **Mengaktifkan dukungan IPv6 untuk topologi (** **_Enable IPv6 support for topology_ ).** 

6. **Menjalankan IS-IS pada antarmuka ge-0/0/0.0 (** **_Run IS-IS on ge-0/0/0.0_ ).** 

7. **Mengiklankan jaringan lo0.0 dan ge-0/0/6.0 ke dalam IS-IS (** **_Advertise networks of lo0.0 and ge-0/0/6.0 into IS-IS_ ).** 

Konfigurasi Serupa IS-IS untuk IPv6 pada Router R2 

###### **Verifikasi Konfigurasi IS-IS (** **_Verify IS-IS configuration_ )** 

Daftar perintah CLI pada Junos OS untuk memverifikasi operasional IS-IS IPv6: 

- show isis overview 

- show isis interface ge-0/0/0.0 

- show isis adjacency 

- show isis database 

- show route table inet6.0 protocol isis 

# **Modul 5: BGP Basics** 

###### **Apa itu Autonomous System (AS)?** 

- Berdasarkan **RFC 1930** , Autonomous System (AS) adalah kumpulan satu atau beberapa prefiks IP yang saling terhubung dan dijalankan oleh satu atau lebih operator jaringan, yang memiliki **SATU KEBIJAKAN PERUTEAN (** **_ROUTING POLICY_ ) YANG TUNGGAL DAN TERDEFINISI SECARA JELAS** . 

###### **Autonomous System Number (ASN)** 

- Berdasarkan **RFC 1930** , sebuah AS memiliki nomor yang unik secara global (sering disebut sebagai ASN atau _Autonomous System Number_ ). Nomor ini digunakan untuk pertukaran informasi perutean eksterior (antar-AS yang bertetangga) sekaligus sebagai pengenal ( _identifier_ ) bagi AS itu sendiri. 

|Type<br>2-byte only ASN|Range<br>0 - 65535|
|---|---|
|<br>4-byte only ASN|65,536 - 4,294,967,295|



###### **Border Gateway Protocol (BGP)** 

- **Border Gateway Protocol (BGP)** adalah protokol perutean ( _routing protocol_ ) yang digunakan untuk mempertukarkan informasi perutean antar- _Autonomous System_ (AS) yang berbeda. 

- BGP adalah satu-satunya protokol perutean ( _routing protocol_ ) yang mampu menangani tabel perutean global ( _global routing table_ ) Internet. 

- BGP diklasifikasikan sebagai protokol _path vector_ (RFC 1322). 



<!-- Start of picture text -->
梁<br>深<br>AS65000 AS65001<br>BGP<br>深<br><!-- End of picture text -->

###### **BGP-4 dan MP-BGP** 

- **BGP versi 4 (BGP-4)** seperti yang dijelaskan dalam **RFC 4271** adalah versi BGP saat ini. 

   - Awalnya hanya mendukung IPv4. 

- Kemudian diperluas oleh **RFC 4760** untuk mendukung protokol lapisan jaringan ( _network layer_ ) lainnya, seperti **IPv6** dan **MPLS L3VPN** . 

   - Dikenal sebagai **Multiprotocol BGP (MP-BGP)** . 

   - Mendukung banyak _Address Families_ (keluarga alamat). 

###### **Apa itu Path Vector Routing Protocol?** 

- Protokol perutean _path vector_ digunakan untuk menjangkau berbagai _Autonomous System_ (AS) yang berbeda. 

- Protokol ini mendefinisikan suatu rute sebagai kumpulan dari sejumlah AS yang dilewati dari AS sumber ( _source AS_ ) menuju AS tujuan ( _destination AS_ ). 

#### AS_PATH example: 

### 64512 65001 65000 

###### **Implementasi Path Vector pada BGP** 

- **AS65000 memunculkan (** **_originates_ ) dan mengiklankan prefiks 172.18.1.0/24** . 



<!-- Start of picture text -->
Prepends 65000 to the path Receives<br>of prefix 172.18.1.0/24 prefix 172.18.1.0/24<br>AS_PATH: 65000 AS_PATH: 65000<br>AS65000深 AS65001深<br>172.18.1.0/24<br>AS64512 Prepends 65001 to the path<br>of prefix 172.18.1.0/24<br>AS_PATH: 65001 65000<br>Receives<br>prefix 172.18.1.0/24<br>AS_PATH: 65001 65000<br><!-- End of picture text -->

- **BGP memperlakukan seluruh Autonomous System (AS) sebagai satu titik tunggal di dalam jalur (** **_single point in the path_ )** . 

- **Prefiks diiklankan bersama daftar ASN di sepanjang jalur yang dilalui, yang disebut sebagai AS Path** . 

- **BGP menyembunyikan topologi internal jaringan milik suatu AS dari AS lainnya** . 

- **BGP tidak menjamin perutean bebas** **_loop_ (** **_loop-free routing_ ) di dalam internal suatu AS** . Tugas ini ditangani oleh protokol IGP (seperti OSPF atau IS-IS). 



<!-- Start of picture text -->
•<br>AS65000 memunculkan ( originates ) dan mengiklankan prefiks 172.18.1.0/24 .<br>Prepends 65000 to the path Receives<br>of prefix 172.18.1.0/24 prefix 172.18.1.0/24<br>AS_PATH: 65000 AS_PATH: 65000<br>AS65000深 深 AS65001深<br>172.18.1.0/24<br>Rejects prefix 172.18.1.0/24 AS64512 Prepends 65001 to the path<br>due to own ASN is in the path of prefix 172.18.1.0/24<br>AS_PATH: 64512 65001 65000 AS_PATH: 65001 65000<br>Loop prevention Prepends 64512 to the path Receives<br>of prefix 172.18.1.0/24 prefix 172.18.1.0/24<br>AS_PATH: 64512 65001 65000 AS_PATH: 65001 65000<br><!-- End of picture text -->

###### **IBGP & EBGP** 

- Terdapat dua jenis _BGP peers_ : `o` **Internal BGP (IBGP)** dan **External BGP (EBGP)** 

###### **Berdasarkan RFC 4271:** 

- _Peer_ yang berada di dalam **AS yang berbeda** disebut sebagai _external peer_ (EBGP). 

- _Peer_ yang berada di dalam **AS yang sama** disebut sebagai _internal peer_ (IBGP). 

- Internal BGP dan External BGP umumnya disingkat masing-masing sebagai **IBGP** dan **EBGP** . 

###### **Contoh IBGP (Example of IBGP)** 

- **Internal BGP (IBGP)** 



<!-- Start of picture text -->
AS65000<br>R1 R2<br>Peering between routers within the same AS:<br>Internal BGP (IBGP)<br><!-- End of picture text -->

###### **Contoh EBGP (Example of EBGP)** 

- **External BGP (EBGP)** 



<!-- Start of picture text -->
AS65000 AS65001<br>R1 R2 R3 R4<br>External BGP (EBGP)rent ASes<br>ering between routers within the same AS: Peering between routers within the same AS<br>Internal BGP (IBGP) Internal BGP (IBGP)<br><!-- End of picture text -->

###### **Karakteristik EBGP (** **_Features of EBGP_ )** 

- Hubungan tetangga EBGP ( _EBGP neighbor relationship_ ) hampir selalu dibentuk antar- _peer_ yang terhubung langsung secara fisik ( _directly connected peers_ ). 



<!-- Start of picture text -->
AS65000 AS65001<br>GigabitEthernet1 GigabitEthernet1<br>10.1.1.1/30 10.1.1.2/30<br>R2 R3<br>My neighbor Peering between routers from different ASes My neighbor<br>is 10.1.1.2 External BGP (EBGP) is 10.1.1.1<br><!-- End of picture text -->

###### **Karakteristik EBGP (** **_Features of EBGP_ )** 

- **Konfigurasi** **_multi-hop_ (** **_Multi-hop configuration_ ) diperlukan jika router** **_peer_ tidak terhubung secara langsung (** **_not directly connected_ )** . AS65000 AS65001 External BGP (EBGP) 

- **Pengumuman EBGP (** **_EBGP advertisement_ ):** 

   - **Menambahkan ASN sendiri ke AS Path (** **_Prepends own ASN to AS Path_ )** . 

   - **Secara** **_default_ ,** **_next hop_ diubah menjadi "diri sendiri" (** **_By default, next hop is changed to "self"_ )** . 

- **Tidak boleh menjalankan IGP antar-** **_peer_ EBGP (** **_Should never run an IGP between EBGP peers_ )** . 



<!-- Start of picture text -->
Prepends 65000 to the path<br>AS65000 Changes NEXTHOP to be 10.1.1.1 AS65001<br>GigabitEthernet110.1.1.1/30 GigabitEthernet110.1.1.2/30<br>R2 R3<br>external BGP (EBGP)<br><!-- End of picture text -->

###### **Karakteristik IBGP (** **_Features of IBGP_ )** 

- **IBGP tidak mengharuskan sesama** **_peer_ terhubung secara langsung (** **_directly connected_ ):** 

   - Biasanya dibangun antar-alamat _Loopback_ . 

   - IGP (seperti OSPF atau IS-IS) yang menangani konektivitas jaringan dasarnya ( _underlying connectivity_ ). 



<!-- Start of picture text -->
AS65000<br>My neighboris 10.0.0.4 10.0.0.1/32Loopback0 10.0.0.4/32Loopback0 My neighbor is 10.0.0.1<br>R1 R4<br>彩彩<br>IBGP between R1 and R4<br><!-- End of picture text -->

###### **Pengumuman IBGP (** **_IBGP advertisement_ ):** 

- **AS Path tidak dimanipulasi (** **_AS Path is not manipulated_ )** . Router internal tidak menambahkan ASN miliknya ke atribut AS_PATH saat mengumumkan rute ke sesama _peer_ IBGP. 

- **Secara** **_default_ ,** **_next hop_ tidak berubah (** **_By default, next hop is unchanged_ )** . Nilai atribut _next hop_ tetap mempertahankan IP dari router batas ( _edge router_ atau pengiklan awal) tanpa diubah menjadi alamat IP router pengirim lokal. 

**IBGP membutuhkan topologi** **_full mesh_ antar-** **_BGP peers_ (** **_IBGP requires a full mesh of BGP peers_ )** : 

- Sebuah router akan mengiklankan kembali prefiks yang dipelajari dari _EBGP peers_ ke _IBGP peers_ -nya ( _A router re-advertises prefixes learned from EBGP peers to its IBGP peers_ ). 

- Sebuah router **TIDAK** mengiklankan kembali prefiks yang dipelajari dari _IBGP peers_ ke _IBGP peers_ lainnya ( _A router does NOT re-advertise prefixes learned from IBGP peers to its IBGP peers_ ). 



<!-- Start of picture text -->
深<br>PeInternal BGP (iBGP)<br><!-- End of picture text -->

###### **Transport BGP (** **_BGP Transport_ )** 

- **BGP beroperasi dengan mempertukarkan** **_Network Layer Reachability Information_ (NLRI)** . 

   - NLRI mencakup serangkaian atribut BGP ( _BGP attributes_ ) dan satu atau lebih prefiks yang terkait dengan atribut-atribut tersebut. 

- **BGP menggunakan** **_port_ TCP 179 sebagai protokol transportnya (** **_BGP uses TCP port 179 as the transport protocol_ )** . 

- **Pertukaran seluruh tabel perutean awal antar-** **_peer_ (** **_Initial full routing table exchange between peers_ )** . 

- **Pembaruan bertahap (** **_incremental updates_ ) setelah pertukaran awal dilakukan (** **_Incremental updates after the initial exchange_ )** . 



<!-- Start of picture text -->
BGP Peer<br>via TCP Port 179 深<br>Full routing table<br>Incremental updates<br><!-- End of picture text -->

###### **Tipe Pesan BGP (** **_BGP Message Types_ )** 

Terdapat empat tipe pesan ( _Four message types_ ): 

- **OPEN** 

   - Pesan pertama yang dikirim setelah koneksi TCP berhasil dibangun, berisi kode kapabilitas ( _capability codes_ ). 

   - Dikonfirmasi oleh pesan KEEPALIVE. 

- **KEEPALIVE** 

   - Hanya terdiri dari _message header_ , tidak memuat data. 

   - Dikirim untuk mengonfirmasi pesan OPEN, atau dipertukarkan antar- _peer_ secara berkala agar _Hold Timer_ tidak kedaluwarsa ( _expire_ ). 

- **UPDATE** 

   - Berisi pembaruan rute yang sebenarnya ( _actual route updates_ ), memuat informasi NLRI ( _Network Layer Reachability Information_ ) serta atribut jalur ( _path attributes_ ). 

- **NOTIFICATION** 

`o` Dikirim ketika terdeteksi kondisi kesalahan ( _error condition_ ). 

###### **BGP Router ID** 

- **Setiap router BGP diidentifikasi oleh angka 32-bit unik yang ditulis dalam notasi desimal bertitik (** **_dotted decimal notation_ )** . 

- **Dapat dikonfigurasi secara manual, atau dipilih secara otomatis oleh router (** **_Can be manually configured, or automatically selected by the router_ ):** 

   - **Cisco IOS:** IPv4 _Loopback_ tertinggi > IPv4 antarmuka aktif tertinggi ( _Highest Loopback IPv4 > Highest active interface IPv4_ ). 

   - **Juniper Junos OS:** IPv4 _Loopback_ terendah > IPv4 antarmuka fisik terendah ( _Lowest Loopback IPv4 > Lowest physical interface IPv4_ ). 

   - **MikroTik RouterOS:** IPv4 antarmuka aktif terendah ( _Lowest active interface IPv4_ ). 



<!-- Start of picture text -->
My Router ID My Router ID<br>is 10.0.0.1. is 172.16.0.1.<br>10.0.0.1/32, 2001:DB8::1/128 172.16.0.1/32,2406:6400::1/128<br>Loopback0 Loopback0<br>10.2.1.0/24 172.20.0.0/30 172.18.1.0/24 .2<br>2001:DB8:2:1::/64 11 2406:6400:4::/127 ::0 1 2406:6400:2:1::/64 ::2<br>111 GigabitEthernet7 GigabitEthernet6 GigabitEthernet6 GigabitEthernet7<br>AS64512 AS65000<br>H1 10.0.0.0/8 R1 BGP Session ISP1 172.16.0.0/13 S1<br>2001:DB8::/32 2406:6400::/32<br><!-- End of picture text -->

###### **BGP Peer** 

- **Router BGP tidak melakukan penemuan otomatis (** **_auto-discovery_ ) untuk tetangga (** **_peers/neighbors_ )** . 

- **BGP peer dikonfigurasi secara manual (** **_manually configured_ ):** 

   - Alamat _peer_ lokal dan ASN ( _Local peer address and ASN_ ). 

   - Alamat _peer_ remote dan ASN ( _Remote peer address and ASN_ ). 

   - Otentikasi jika diperlukan ( _Authentication (if necessary)_ ). 



<!-- Start of picture text -->
I have a BGP peer: I have a BGP peer:<br>172.20.0.1 from 172.20.0.2 from<br>AS65000. AS64512.<br>10.0.0.1/32, 2001:DB8::1/128 172.16.0.1/32,2406:6400::1/128<br>Loopback0 Loopback0<br>10.2.1.0/24 172.20.0.0/30 172.18.1.0/24<br>2001:DB8:2:1::/64 ::1 2406:6400:4::/127 2406:6400:2:1::/64<br>GigabitEthernet7 GigabitEthernet6 GigabitEthernet6 GigabitEthernet7<br>H1 AS6451210.0.0.0/8 R1 BGP ISP1 172.16.0.0/13AS65000 S1<br>2001:DB8::/32 2406:6400::/32<br><!-- End of picture text -->

###### **Kapabilitas BGP (** **_BGP Capabilities_ )** 

- **Router BGP mengiklankan kode kapabilitas yang didukung di dalam pesan OPEN (** **_BGP router advertises supported capability codes in the OPEN message_ ):** 

   - _Route refresh_ 

   - _Multi-protocol extension_ 

   - _4-byte ASN support_ (dukungan ASN 4-byte) 

- **Jika kapabilitas yang diterima tidak didukung oleh** **_remote peer_ , router tersebut akan mengirim balik pesan NOTIFICATION (** **_If the received capability is not supported by a remote peer, it sends back a NOTIFICATION message_ ).** 

- **Router BGP kemudian mencoba untuk melakukan** **_peering_ tanpa kapabilitas yang tidak didukung tersebut (** **_BGP routers attempt to peer without the unsupported capability_ ).** 

###### **Pembentukan Sesi BGP (** **_BGP Session Establishment_ )** 



<!-- Start of picture text -->
AS65000 AS65001<br>梁 TCP Session Established<br>OPEN with 4-byte ASN Capability<br>NOTIFICATION: Unsupported Capabllities<br>OPEN without Capability<br>KEEPALIVE<br>UPDATE<br><!-- End of picture text -->

###### **Jaringan BGP (** **_BGP Network_ )** 

- **Sebuah** **_BGP network_ menandakan prefiks BGP yang harus dimunculkan/diinisiasi (** **_originated_ ) oleh router tersebut (** **_A BGP network indicates a BGP prefix that should be originated by the router_ )** . 

- **Secara** **_default_ , prefiks tersebut hanya diiklankan jika rute terkait yang cocok (** **_corresponding route_ ) ada di dalam tabel perutean (** **_By default, the prefix is advertised only if corresponding route is present in the routing table_ )** . 

- Biasanya prefiks BGP berupa subnet atau rute agregasi ( _aggregated routes_ ), bukan rute host individual ( _individual host routes_ ): 

   - Untuk mengurangi jumlah rute di dalam tabel perutean BGP ( _To reduce the number of routes in BGP routing table_ ). 

   - Prefiks IPv4 yang lebih panjang dari /24 dan prefiks IPv6 yang lebih panjang dari /48 umumnya tidak akan diterima di Internet ( _IPv4 prefixes longer than /24 and IPv6 prefixes longer than /48 generally won't be accepted on the Internet_ ). 



<!-- Start of picture text -->
My BGP networks: My BGP networks:<br>10.0.0.0/8 (aggregation) 172.16.0.0/13 (aggregation)<br>10.2.1.0/24 (subnet) 172.18.1.0/24 (subnet)<br>2001:DB8::/32 (aggregation) 2406:6400::/32 (aggregation)<br>2001:DB8:2:1::/64 (subnet) 2406:6400:2:1::/64 (subnet)<br>10.0.0.1/32,2001:DB8::1/128 172.16.0.1/32,2406:6400::1/128<br>Loopback0 Loopback0<br>2 10.2.1.0/24 172.20.0.0/30 .1 172.18.1.0/24<br>::2 2001:DB8:2:1::/64 ::1 2406:6400:4::/127 ::0 2406:6400:2:1::/64<br>GigabitEthernet7 GigabitEthernet6 GigabitEthernet6 GigabitEthernet7<br>AS64512 AS65000<br>H1 10.0.0.0/8 R1 BGP Session ISP1 172.16.0.0/13 S1<br>2001:DB8::/32 2406:6400::/32<br><!-- End of picture text -->

###### **Jalur Terbaik BGP (** **_BGP Best Path_ )** 

###### **Apa itu jalur terbaik BGP (** **_What is BGP best path?_ )** 

- Jalur terbaik ( _best path_ ) adalah jalur yang dipilih oleh BGP untuk digunakan di dalam RIB ( _Routing Information Base_ / tabel perutean). 

###### **Bagaimana cara menentukan jalur terbaik (** **_How to decide the best path?_ )** 

- BGP menggunakan atribut-atribut jalur ( _path attributes_ ) untuk menentukan _best path_ . `o` Administrator dapat mengonfigurasi kebijakan perutean ( _routing policy_ ) untuk memengaruhi proses pemilihan tersebut. 

   - Jalur terbaik mungkin bukan merupakan rute terpendek ( _shortest path_ ), melainkan jalur yang paling sesuai berdasarkan kebijakan perutean yang diterapkan. 

###### **Lebih Lanjut tentang Jalur Terbaik BGP (** **_More about BGP Best Path_ )** 

- **Secara** **_default_ , BGP memasang satu jalur terbaik tunggal (** **_single best path_ ) untuk setiap tujuan (** **_By default, BGP installs single best path for each destination_ )** . 

- **BGP hanya menyebarkan (** **_propagate_ ) jalur terbaik ke sesama** **_peer_ (** **_BGP propagates only the best path to the peers_ )** . 

- **BGP Multipath adalah fitur yang memungkinkan BGP memasang beberapa jalur terbaik ketika memiliki metrik yang sama (** **_BGP Multipath is a feature that allows BGP to install multiple best paths when they have the same metrics_ )** : 

   - Digunakan untuk pembagian beban trafik ( _load sharing_ ) melalui beberapa _next hop_ sekaligus ( _For load sharing over multiple next hops_ ). 

###### **Peran BGP di Jaringan Penyedia Layanan (** **_Role of BGP in a Service Provider's Network_ )** 

- **Mengarahkan perutean Internet (** **_Routing the Internet_ ):** 

   - **EBGP** menangani perutean antar-AS yang berbeda di Internet ( _EBGP handles routing between different ASes on the Internet_ ). 

   - **IBGP** menangani rute pelanggan ( _customer routes_ ) serta rute Internet di dalam masing-masing AS ( _IBGP handles customer routes and Internet routes within each AS_ ). 

   - BGP berjalan sebagai protokol persinyalan ( _signaling protocol_ ) untuk layanan MPLS ( _BGP runs as a signaling protocol for MPLS services_ ): 

- **Layer 3 VPN (VPNv4, VPNv6)** 

- **Layer 2 VPN (VPLS, EVPN)** 

###### **Hubungan antar-AS di Internet (** **_Relationships between ASes on the Internet_ )** 

- **Penyedia Transit (** **_Transit Provider_ ):** 

   - Menyediakan akses Internet ke Pelanggan Transit ( _Provides Internet access to Transit Customers_ ). 

   - Biasanya melalui kontrak berbayar ( _Usually with a paid contract_ ). 

- **Pelanggan Transit (** **_Transit Customer_ ):** 

   - Memperoleh akses Internet dari Penyedia Transit ( _Gets Internet access from Transit Providers_ ). 

   - Biasanya melalui kontrak berbayar ( _Usually with a paid contract_ ). 

- **Peering (** **_Peering_ ):** 

   - Dua AS saling bertukar trafik satu sama lain ( _Two ASes exchange traffic with each other_ ). 

   - Biasanya tidak dikenakan biaya ( _Usually free of charge_ / _settlement-free_ ). 

###### **Peran BGP di Jaringan Enterprise (** **_Role of BGP in an Enterprise Network_ )** 

- **BGP digunakan untuk perutean ke Internet saat mendapatkan layanan IP Transit dari Penyedia Layanan Internet (** **_Internet Service Provider_ / ISP) (** **_BGP is used for routing to the Internet when getting IP Transit from the Internet Service Provider (ISP)_ ).** 

###### **Tipe Konektivitas Enterprise ke ISP:** 

1. **Single-Homed:** 

   - Terhubung ke satu ISP hanya dengan satu jalur/tautan ( _Connected to one ISP with only one link_ ). 

   - Ditunjukkan dengan satu tautan antara AS64512 dan ISP1. 

2. **Dual-Homed:** 

   - Terhubung ke satu ISP dengan dua jalur/tautan ( _Connected to one ISP with two links_ ). 

   - Ditunjukkan dengan dua tautan paralel antara AS64512 dan ISP1 untuk redundansi atau pemisahan beban. 

3. **Multi-Homed:** 

   - Terhubung ke lebih dari satu ISP ( _Connected to multiple ISPs_ ). 

   - Sering kali diimplementasikan menggunakan ASN publik ( _Often implemented with a public ASN_ ). 

   - Ditunjukkan dengan keterhubungan AS64512 ke ISP1 dan ISP2 secara bersamaan untuk menjaga keandalan jaringan tingkat tinggi ( _high availability_ ). 

###### **Opsi Tabel Perutean IP Transit (** **_IP Transit Routing Table Options_ )** 

- **Full routes (Rute Penuh):** 

   - Pelanggan menerima seluruh tabel perutean global Internet ( _The customer receives the global routing table of the Internet_ ). 

   - Menyediakan kapabilitas pembagian beban secara penuh ( _Provides full load sharing capability_ ). 

   - Membutuhkan kapasitas ruang memori yang besar ( _Requires large memory space_ ). 

   - Diilustrasikan dengan tumpukan dokumen tebal antara AS64512 dan ISP1. 

- **Partial routes (Rute Sebagian):** 

   - Pelanggan hanya menerima prefiks-prefiks tertentu/spesifik dari ISP ( _The customer receives only specific prefixes from the ISP_ ). 

   - Menyediakan kapabilitas pembagian beban yang terbatas ( _Provides limited load sharing capability_ ). 

   - Diilustrasikan dengan dokumen tipis (beberapa lembar rute saja) antara AS64512 dan ISP1. 

- **Default route (Rute Default):** 

   - Pelanggan menerima _BGP default route_ dari ISP, atau mengarahkan _static default route_ ke ISP ( _The customer receives a BGP default route from the ISP, or points a static default route to the ISP_ ). 

   - Semua trafik unggah/keluar Internet ( _upload traffic_ ) akan dikirimkan ke satu tautan tunggal atau ke satu ISP ( _All Internet upload traffic will be sent to a single link or a single ISP_ ). 

   - Menggunakan rute default: **IPv4 0.0.0.0/0** dan **IPv6 ::/0** . 

###### **Peran BGP di Jaringan Enterprise (** **_Role of BGP in Enterprise Networks_ )** 

- **Pada jaringan yang lebih kecil, biasanya hanya EBGP yang dibutuhkan untuk mengakses Internet (** **_In smaller networks, normally only EBGP is needed for accessing the Internet_ )** . 

   - Perutean di dalam AS ( _intra-AS routing_ ) ditangani oleh IGP ( _Intra-AS routing is taken care of by IGP_ ): 

      - § OSPF, EIGRP 

- **Jaringan yang lebih besar mungkin menjalankan IBGP, jika IGP mereka tidak cukup terukur/skalabel (** **_Larger networks may run IBGP, in case their IGP is not scalable_ )** . 

###### **Penjelasan pada Diagram:** 

- **Global Internet:** Menjadi tujuan akhir lalu lintas data melalui penyedia layanan ( **ISP1** dan **ISP2** ). 

- **Koneksi EBGP (Transit):** Ditunjukkan dengan garis putus-putus merah dari router batas pada jaringan enterprise ( **AS64512** ) menuju ke **ISP1** dan **ISP2** . 

- **Koneksi EBGP (Peering):** Ditunjukkan dengan garis putus-putus merah horizontal antara **ISP1** dan **ISP2** . 

- **Koneksi IBGP:** Ditunjukkan dengan garis putus-putus ungu di dalam domain **AS64512** , yang menghubungkan router-router internal ketika rute-rute eksternal atau skala jaringan terlalu besar untuk dimuat langsung ke dalam protokol IGP. 

###### Konfigurasi BGP IPv4 Cisco IOS 

###### **Contoh: IPv4 IBGP & EBGP (** **_Example: IPv4 IBGP & EBGP_ )** 

###### **Konfigurasi AS64512** 

- **Router R1:** 

###### `o` **Menginisiasi prefiks (** **_Originates prefixes_ ):** 

- § 10.0.0.0/8 ( _aggregate_ ) 

- § 10.2.1.0/24 ( _LAN_ ) 

`o` **IBGP ke R2** ( _Loopback peering_ ) `o` **EBGP ke R101** 

- **Router R2:** 

`o` **Menginisiasi prefiks (** **_Originates prefixes_ ):** § 10.0.0.0/8 ( _aggregate_ ) 

- § 10.2.2.0/24 ( _LAN_ ) 

`o` **IBGP ke R1** ( _Loopback peering_ ) `o` **EBGP ke R201** 

###### **Konfigurasi AS65000** 

- **Router R101:** 

###### `o` **Menginisiasi prefiks (** **_Originates prefixes_ ):** 

- § 172.16.0.0/13 ( _aggregate_ ) 

- § 172.18.1.0/24 ( _LAN_ ) 

`o` **EBGP ke R1 dan R201** 

###### **Konfigurasi AS65001** 

- **Router R201:** 

   - **Menginisiasi prefiks (** **_Originates prefixes_ ):** 

      - § 172.24.0.0/13 ( _aggregate_ ) 

      - § 172.26.1.0/24 ( _LAN_ ) 

   - **EBGP ke R2 dan R101** 



<!-- Start of picture text -->
AS65000 AS65001<br>172.16.0.0/13 172.24.0.0/13<br>172.18.1.0/24 172.16.0.1/32 172.26.1.0/24 172.24.0.1/32<br>Loopback0 Loopback0<br>R101 172.20.0.4/30 R201<br>EBGP<br>EBGP! 172.20.0.0/30 172.28.0.0/30 EBGP<br>10.0.0.1/32 10.0.0.2/32<br>Loopback0 Loopback0<br>R1 10.1.0.0/30<br>IBGP<br>AS64512<br>10.2.1.0/24 10.0.0.0/8 10.2.2.0/24<br><!-- End of picture text -->

**Catatan Prasyarat:** IGP telah dikonfigurasi, dan seluruh antarmuka _Loopback_ sudah saling terhubung ( _reachability to each other_ ). 

Konfigurasi _Address Family_ BGP IPv4 Unicast pada Juniper Junos OS 

###### **Konfigurasi AS64512** 

- **Router R1:** 

   - **Menginisiasi prefiks (** **_Originates prefixes_ ):** 

      - § 10.0.0.0/8 ( _aggregate_ ) 

      - § 10.2.1.0/24 ( _LAN_ ) 

   - **IBGP ke R2** ( _Loopback peering_ ) 

   - `o` **EBGP ke R101** 

- **Router R2:** 

   - **Menginisiasi prefiks (** **_Originates prefixes_ ):** § 10.0.0.0/8 ( _aggregate_ ) 

      - § 10.2.2.0/24 ( _LAN_ ) 

`o` **IBGP ke R1** ( _Loopback peering_ ) `o` **EBGP ke R201** 

###### **Konfigurasi AS65000** 

- **Router R101:** 

   - **Menginisiasi prefiks (** **_Originates prefixes_ ):** § 172.16.0.0/13 ( _aggregate_ ) 

      - § 172.18.1.0/24 ( _LAN_ ) 

`o` **EBGP ke R1 dan R201** 

###### **Konfigurasi AS65001** 

- **Router R201:** 

   - **Menginisiasi prefiks (** **_Originates prefixes_ ):** § 172.24.0.0/13 ( _aggregate_ ) 

      - § 172.26.1.0/24 ( _LAN_ ) 

   - **EBGP ke R2 dan R101** 



<!-- Start of picture text -->
AS65000 AS65001<br>172.16.0.0/13 172.24.0.0/13<br>172.18.1.0/24 172.26.1.0/24<br>172.16.0.1/32 172.24.0.1/32<br>Loopback0<br>R101 172.20.0.4/30 R201<br>EBGP<br>EBGP 172.20.0.0/30 172.28.0.0/30 EBGP<br>10.0.0.1/32 10.0.0.2/32<br>Loopback0 Loopback0<br>R1 10.1.0.0/30<br>IBGP<br>AS64512<br>10.2.1.0/24 10.0.0.0/8 10.2.2.0/24<br><!-- End of picture text -->

**Prasyarat Jaringan:** IGP telah dikonfigurasi, dan seluruh alamat _Loopback_ sudah saling terhubung ( _IGP has been configured, all Loopbacks have reachability to each other_ ). 

Konfigurasi _Address Family_ BGP IPv4 Unicast pada Mikrotik RouterOS 

**Contoh: IPv4 IBGP & EBGP (** **_Example: IPv4 IBGP & EBGP_ )** 

###### **Konfigurasi AS64512** 

- **Router R1:** 

`o` **Menginisiasi prefiks (** **_Originates prefixes_ ):** 

§ 10.0.0.0/8 ( _aggregate_ ) 

§ 10.2.1.0/24 ( _LAN_ ) 

`o` **IBGP ke R2** ( _Loopback peering_ ) 

`o` **EBGP ke R101** 

- **Router R2:** 

`o` **Menginisiasi prefiks (** **_Originates prefixes_ ):** 

§ 10.0.0.0/8 ( _aggregate_ ) 

§ 10.2.2.0/24 ( _LAN_ ) `o` **IBGP ke R1** ( _Loopback peering_ ) `o` **EBGP ke R201** 

###### **Konfigurasi AS65000** 

- **Router R101:** 

   - **Menginisiasi prefiks (** **_Originates prefixes_ ):** 

§ 172.16.0.0/13 ( _aggregate_ ) § 172.18.1.0/24 ( _LAN_ ) 

`o` **EBGP ke R1 dan R201** 

###### **Konfigurasi AS65001** 

- **Router R201:** 

`o` **Menginisiasi prefiks (** **_Originates prefixes_ ):** § 172.24.0.0/13 ( _aggregate_ ) § 172.26.1.0/24 ( _LAN_ ) 

`o` **EBGP ke R2 dan R101** 



<!-- Start of picture text -->
AS65000 AS65001<br>172.16.0.0/13 172.24.0.0/13<br>172.18.1.0/24 172.26.1.0/24<br>172.16.0.1/32 172.24.0.1/32<br>Loopback0<br>R101 172.20.0.4/30 R201<br>EBGP<br>EBGP 172.20.0.0/30 172.28.0.0/30 EBGP<br>10.0.0.1/32 10.0.0.2/32<br>Loopback0<br>R1 10.1.0.0/30<br>IBGP<br>AS64512<br>10.2.1.0/24 10.0.0.0/8 10.2.2.0/24<br><!-- End of picture text -->

Konfigurasi _Address Family_ BGP IPv6 Unicast pada Cisco IOS 

**Contoh: IPv6 IBGP & EBGP (** **_Example: IPv6 IBGP & EBGP_ )** 

###### **Konfigurasi AS65000** 

- **Router R101:** 

   - **Menginisiasi prefiks (** **_Originates prefixes_ ):** § 2406:6400::/32 ( _aggregate_ ) 

      - § 2406:6400:2:1::/64 ( _LAN_ ) 

   - **EBGP ke R1 dan R201** 

###### **Konfigurasi AS65001** 

- **Router R201:** 

   - **Menginisiasi prefiks (** **_Originates prefixes_ ):** § 2406:6401::/32 ( _aggregate_ ) 

   - § 2406:6401:2:1::/64 ( _LAN_ ) 

   - **EBGP ke R2 dan R101** 



<!-- Start of picture text -->
AS65000 AS65001<br>2406:6400::/32 2406:6401:2:1:/6412406:6401::/32172.24.0.1/32<br>R101<br>EBGP! EBGP<br>10.0.0.2/32<br>R1<br>AS64512<br>2001:db8::/32 2001:db8:2:2:/64<br><!-- End of picture text -->

Konfigurasi _Address Family_ BGP IPv6 Unicast pada Juniper Junos OS 

###### **Contoh: IPv6 IBGP & EBGP (** **_Example: IPv6 IBGP & EBGP_ )** 

###### **Konfigurasi AS64512** 

- **Router R1:** `o` **Menginisiasi prefiks (** **_Originates prefixes_ ):** 

§ 2001:db8::/32 ( _aggregate_ ) 

§ 2001:db8:2:1::/64 ( _LAN_ ) 

`o` **IBGP ke R2** ( _Loopback peering_ ) 

`o` **EBGP ke R101** 

- **Router R2:** 

   - **Menginisiasi prefiks (** **_Originates prefixes_ ):** § 2001:db8::/32 ( _aggregate_ ) 

§ 2001:db8:2:2::/64 ( _LAN_ ) 

- **IBGP ke R1** ( _Loopback peering_ ) 

`o` **EBGP ke R201** 

###### **Konfigurasi AS65000** 

- **Router R101:** 

   - **Menginisiasi prefiks (** **_Originates prefixes_ ):** § 2406:6400::/32 ( _aggregate_ ) 

      - § 2406:6400:2:1::/64 ( _LAN_ ) 

`o` **EBGP ke R1 dan R201** 

###### **Konfigurasi AS65001** 

- **Router R201:** 

   - **Menginisiasi prefiks (** **_Originates prefixes_ ):** § 2406:6401::/32 ( _aggregate_ ) 

      - § 2406:6401:2:1::/64 ( _LAN_ ) 

   - **EBGP ke R2 dan R101** 



<!-- Start of picture text -->
AS65000 AS65001<br>2406:6400::/32 2406:6401::/32<br>2406:6400:2:1::/64172.16.0.1/32 2406:6401:2:1::/64172.24.0.1/32<br>2406:6400::1/128 2406:6401::1/128<br>Loopback0<br>R101 2406:6400:4:1::/127 R201<br>EBGP<br>EBGP! 2406:6400:4::/127 2406:6401:4::/127 EBGP<br>10.0.0.1/32 10.0.0.2/32<br>2001:db8::1/128 2001:db8::2/128<br>Loopback0<br>R1<br>AS64512<br>2001:db8:2:1::/64 2001:db8::/32 2001:db8:2:2::/64<br><!-- End of picture text -->

Konfigurasi _Address Family_ BGP IPv6 Unicast pada Mikrotik RouterOS 

**Contoh: IPv6 IBGP & EBGP (** **_Example: IPv6 IBGP & EBGP_ )** 

###### **Konfigurasi AS64512** 

- **Router R1:** 

   - **Menginisiasi prefiks (** **_Originates prefixes_ ):** § 2001:db8::/32 ( _aggregate_ ) 

§ 2001:db8:2:1::/64 ( _LAN_ ) `o` **IBGP ke R2** ( _Loopback peering_ ) `o` **EBGP ke R101** 

- **Router R2:** 

   - **Menginisiasi prefiks (** **_Originates prefixes_ ):** § 2001:db8::/32 ( _aggregate_ ) 

§ 2001:db8:2:2::/64 ( _LAN_ ) 

- **IBGP ke R1** ( _Loopback peering_ ) 

- `o` **EBGP ke R201** 

###### **Konfigurasi AS65000** 

- **Router R101:** 

   - **Menginisiasi prefiks (** **_Originates prefixes_ ):** 

      - § 2406:6400::/32 ( _aggregate_ ) 

      - § 2406:6400:2:1::/64 ( _LAN_ ) 

   - **EBGP ke R1 dan R201** 

###### **Konfigurasi AS65001** 

- **Router R201:** 

   - **Menginisiasi prefiks (** **_Originates prefixes_ ):** § 2406:6401::/32 ( _aggregate_ ) 

      - § 2406:6401:2:1::/64 ( _LAN_ ) 

   - **EBGP ke R2 dan R101** 



<!-- Start of picture text -->
AS65000 AS65001<br>2406:6400::/32 2406:6401::/32<br>2406:6400:2:1::/64172.16.0.1/32 2406:6401:2:1:/64 172.24.0.1/32<br>2406:6401::1/128<br>BR-LOOPBACK<br>R101 406:6400:4:1::/126 R201<br>EBGP! 2406:6400:4:/126 2406:6401:4:/126 EBGP<br>10.0.0.1/32 10.0.0.2/32<br>2001:db8::1/128 2001:db8::2/128<br>BR-LOOPBACK<br>2001:db8:2:1::/64 AS645122001:db8::/32 2001:db8:2:2:/64<br><!-- End of picture text -->

