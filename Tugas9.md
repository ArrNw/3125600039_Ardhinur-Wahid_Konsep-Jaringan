# **LAPORAN KONSEP JARINGAN** 



<!-- Start of picture text -->
pens<br><!-- End of picture text -->

Nama : Ardhinur Wahid NRP : 3125600039 

Dosen Pengampu : <mark>Dr. Ferry Astika Saputra, ST, M.Sc</mark> 

**PROGRAM STUDI D4 TEKNIK INFORMATIKA POLITEKNIK ELEKTRONIKA NEGERI SURABAYA** 

**TAHUN 2026** 

### LATIHAN FORMATIF 

# Diskusi cepat: pilih TCP atau UDP 

> Q1 Transfer file yang harus lengkap dan terurut: mana yang sesuai? 

> Q2 ¿osi s d s e - n  d n 

> Q3 Mengapa DNS lazim memakai UDP namun tetap mendukung TCP? 

Jawab dengan kebutuhan aplikasi, bukan menghafal “UDP pasti lebih cepat”. 

Data Communication — Chapter 23 | Materi Sarjana 

12 

- Q1 : TCP, Memiliki mekanisme penomoran urutan ( _sequence number_ ), pengakuan ( _ACK_ ), dan pengiriman ulang otomatis agar file tidak rusak. 

- Q2 : Tidak perlu diulang karena menggunakan UDP. Data posisi lama langsung usang dan digantikan posisi baru di detik berikutnya; pengulangan data justru memicu lag atau stuttering. 

- Q3 : UDP **,** Untuk kueri standar berukuran kecil agar cepat dan tanpa proses handshake. TCP **,** Dipakai saat ukuran jawaban melebihi kapasitas datagram UDP atau untuk replikasi data antar-server. 

### LATIHAN FORMATIF 

# Latihan UDP: jawab dalam 2 menit 



<!-- Start of picture text -->
Q1 Payload UDP 1.200 byte. Berapa nilai Length dalam header UDP?<br>Q2 Apakah UDP otomatis mengirim ulang datagram jika hilang?<br>Q3 Header mana yang memuat port tujuan, dan mengapa port diperlukan?<br>Q4 Apakah sebuah DNS query harus selalu menggunakan UDP?<br><!-- End of picture text -->

Data Communication — Chapter 23 | Materi Sarjana 

21 

- Q1 : 1.208 byte, Rumus: UDP Length = Header UDP (8 byte) + Payload (1.200 byte) UDP Length = 8 byte + 1.200 byte = 1.208 byte 

- Q2 : Tidak, UDP bersifat _unreliable_ dan tidak memiliki mekanisme pengakuan maupun pengiriman ulang otomatis. 

- Q3 : Header Transport Layer (UDP/TCP), Port diperlukan untuk proses _demultiplexing_ , yaitu mengarahkan data ke aplikasi atau proses yang tepat di host tujuan 

- Q4 : Tidak, DNS juga dapat menggunakan TCP jika respons berukuran lebih dari 512 byte atau saat melakukan replikasi basis data ( _Zone Transfer_ ). 



<!-- Start of picture text -->
KOMUNIKASI DATA<br>Latihan handshake: hitung ACK<br>Client memulai Pertanyaan<br>Client →Server ACK pada respons server berapa?<br>SYN, SEQ = 700<br>ACK pada respons terakhir client berapa?<br>Server → Client<br>SYN + ACK, SEQ = 4.000<br>Gunakan aturan: SYN menggunakan satu nomor sequence.<br>Data Communication — Chapter 23 | Materi Sarjana<br><!-- End of picture text -->



<!-- Start of picture text -->
28<br><!-- End of picture text -->

## **ACK pada respons server berapa?** 

- ® ACK = 701, Server menerima paket SYN dari client dengan SEQ = 700, sehingga server membalas dengan ACK = 700 + 1 = 701. 

## **ACK pada respons terakhir client berapa?** 

- ® ACK = 4.001, Client menerima balasan SYN + ACK dari server dengan SEQ = 4.000, sehingga client mengirim ACK final sebesar 4.000 + 1 = 4.001 (dengan SEQ = 701). 

KOMUNIKASI DATA 

# Lab 1 — TCP: amati handshake 

Terminal A: python3 -m http.server 8000 

Terminal B: curl -v http://127.0.0.1:8000/ 

Tangkap traffic pada loopback; filter tcp.port == 8000. 

Identifikasi SYN, SYN/ACK, ACK dan urutan SEQ/ACK. 

■ Lihat FIN/ACK pada akhir sesi (bergantung koneksi aplikasi). 

Data Communication — Chapter 23 | Materi Sarjana 

46 

## Hasil Pengerjaan: 



<!-- Start of picture text -->
ainuntoyyibah — Python -m http.server 8000 —72×5<br>ainuntoyyibah@tkjnyell ~ % python3 -m http.server 8000<br>Serving HTTP on :: port 8000 (http://[::]:8000/) ...<br>- // 1 1::1 1//0-  1:020<br>ainuntoyyibah—-zsh—76×53<br>Last login: Thu Nov 5 10:59:47 on ttys000<br>[(base) ainuntoyyibah@tkjnyell ~ %<br>((base) ainuntoyyibah@tkjnyel1 ~ % curl -v http://127.0.0.1:8000/<br>Trying 127.0.0.1:8000...<br>* Connected to 127.0.0.1 (127.0.0.1) port 8000<br>* using HTTP/1.x<br>> GET / HTTP/1.1<br>> Host: 127.0.0.1:8000<br>> User-Agent: curl/8.12.1<br>> Accept: */*<br>Request completely sent off<br>* HTTP 1.0, assume close after body<br>< HTTP/1.0 200 OK<br>< Server: SimpleHTTP/0.6 Python/3.12.4<br>< Date: Thu, 05 Nov 2026 04:58:09 GMT<br>Content-type: text/html; charset=utf-8<br>Content-Length: 4416<br><!-- End of picture text -->



<!-- Start of picture text -->
a a a亚<br>tcp.port ==8000 x →  +<br>Time Source Destination ProtocolLength Info<br>126 172.561810 127.0.0.1 127.0.0.1 TCP 68 49847 → 8000 [SYN] Seq=0 Win=65535 Len=0 MSS=16344 WS=64 TSval=2471675143 TSecr=0 SACK_PERM<br>127172.561932 127.0.0.1 127.0.0.1 TCP 68 8000 → 49847 [SYN, ACK] Seq=0 Ack=1 Win=65535 Len=0 MSS=16344 WS=64 TSval=81789080 TSecr=2471675143 S_<br>128 172.561950 127.0.0.1 127.0.0.1 TCP 56 49847 → 8000 [ACK] Seq=1 Ack=1 Win=408256 Len=0 TSval=2471675143 TSecr=81789080<br>129 172.561963 127.0.0.1 127.0.0.1 TCP 56 [TCP Window Update] 8000 → 49847 [ACK] Seq=1 Ack=1 Win=408256 Len=0 TSval=81789080 TSecr=2471675143<br>130 172.562108 127.0.0.1 127.0.0.1 HTTP 134 GET / HTTP/1.1<br>131 172.562136 127.0.0.1 127.0.0.1 TCP 56 8000 → 49847 [ACK] Seq=1 Ack=79 Win=408192 Len=0 TSval=81789080 TSecr=2471675143<br>132 172.571072 127.0.0.1 127.0.0.1 TCP 212 8000 → 49847 [PSH, ACK] Seq=1 Ack=79 Win=408192 Len=156 TSval=81789090 TSecr=2471675143 [TCP PDU reas.<br>133 172.571123 127.0.0.1 127.0.0.1 TCP 5649847 → 8000 [ACK] Seq=79 Ack=157 Win=488128 Len=0 TSval=2471675153 TSecr=81789090<br>134 172.571135 127.0.0.1 127.0.0.1 HTTP 4472 HTTP/1.0 200 0K (text/html)<br>135 172.571139 127.0.0.1 127.0.0.1 TCP 56 49847 → 8000 [ACK] Seq=79 Ack=4573 Win=403712 Len=0 TSval=2471675153 TSecr=81789090<br>136 172.571158 127.0.0.1 127.0.0.1 TCP 56 8000 → 49847 [FIN, ACK] Seq=4573 Ack=79 Win=408192 Len=0 TSval=81789090 TSecr=2471675153<br>137 172.571170 127.0.0.1 127.0.0.1 TCP 56 49847 → 8000 [ACK] Seq=79 Ack=4574 Win=403712 Len=0 TSval=2471675153 TSecr=81789090<br>138 172.571940 127.0.0.1 127.0.0.1 TCP 56 49847 → 8000 [FIN, ACK] Seq=79 Ack=4574 Win=403712 Len=0 TSval=2471675153 TSecr=81789090<br>139 172.571999 127.0.0.1 127.0.0.1 TCP 56 8000 → 49847 [ACK) Seq=4574 Ack=80 Win=408192 Len=0 TSval=81789090 TSecr=2471675153<br><!-- End of picture text -->



<!-- Start of picture text -->
Frame 126: Packet, 68 bytes on wire (544 bits), 68 bytes captured (544 bits) on interfac<br>Null/Loopback<br>Internet Protocol Version 4, Src: 127.0.0.1, Dst: 127.0.0.1 45 7 601 00673452 04007 035 80<br>Transmission Control Protocol, Src Port: 49847, Dst Port: 8000, Seq: 0, Len: 0 0048270 0 6682<br>wireshark_LoopbackE3Q0X3.pcapng Packets: 187 - Displayed: 14 (7.5%) Profile: Default<br><!-- End of picture text -->

## Langkah & Hasil Analisis Wireshark: 

- Three-Way Handshake: 

   - Frame 1 (Client -> Server): Flag [SYN], Seq = 0 (relatif) dari port 49847 ke port 8000. Client menginisiasi koneksi. 

   - Frame 2 (Server -> Client): Flag [SYN, ACK], Seq = 0, Ack = 1. Server menyetujui koneksi dan mengakui nomor urut client (0 + 1 = 1). 

   - Frame 3 (Client -> Server): Flag [ACK], Seq = 1, Ack = 1. Client mengonfirmasi respons server, status koneksi resmi ESTABLISHED. 

- Transfer Data HTTP: Client mengirim GET / HTTP/1.1, lalu server membalas dengan HTTP/1.0 200 OK ([PSH, ACK]). 

- Penutupan Koneksi (Teardown): Diakhiri dengan pertukaran segmen [FIN, ACK] dan dibalas dengan [ACK] dari masing-masing pihak untuk menutup sesi TCP secara tertib. 

KOMUNIKASI DATA 

# Lab 2 — UDP: kirim datagram lokal 



<!-- Start of picture text -->
Terminal A (receiver) Terminal B (sender)<br>Jalankan udp_receiver.py yang disediakan dalam Jalankan udp_sender.py. Kirim datagram “halo-udp” ke<br>paket. Receiver membuka UDP port 9999 dan 127.0.0.1:9999. Filter Wireshark: udp.port == 9999.<br>mencetak data yang diterima.<br>Amati Length UDP, source/destination port, dan perbedaannya dengan handshake TCP.<br>Data Communication — Chapter 23 | Materi Sarjana 47<br>Hasil Pengerjaan:<br>UDP—-zsh-80×24 UDP--zsh-80×24<br>(base) ainuntoyyibah@tkjnyell UDP % python3 udp_receiver.py (base) ainuntoyyibah@tkjnyell UDP % python3 udp_sender.py<br>[UDP receiver] Listening on 127.0.0.1:9999 (30 s timeout) [UDP sender] Sent 8 payload bytes to 127.0.0.1:9999<br>From 127.0.0.1:64416 | length=8 bytes | data=b'halo-udp' Expected UDP length for this example: 8 + 8 = 16 bytes<br>(base) ainuntoyyibah@tkjnyell UDP % (base) ainuntoyyibah@tkjnyell UDP %<br>a a I<br>udp.port == 9999 × →  +<br>No. Time Source Destination ProtocolLengt Info<br>17 10.459247 127.0.0.1 127.0.0.1 UDP 40 64416 → 9999 Len=8<br>Frame 17: Packet, 40 bytes on wire (320 bits), 48 bytes captured (320 bits) on interfaceInternet Protocol Version 4, Src: 127.0.0.1, Dst: 127.0.0.1Nulqoo/1lck 0020 68 617f02006c 6f 2d 75 64 7000 00 017f4500 00 240010 00 8c b4 00 00 40 11 00 00 halo-udp<br>User Datagram Protocol, Src Port: 64416, Dst Port: 9999<br>Data (8 bytes)<br>Loopback: l0: live capture in progress> Packets: 36 · Displayed: 1 (2.8%) Profile: Default<br><!-- End of picture text -->

Langkah & Hasil Analisis Wireshark: 

- Karakteristik Connectionless: Tidak ada proses three-way handshake (SYN, SYN/ACK, ACK) maupun penutupan sesi (FIN). Datagram langsung ditransmisikan seketika dari sender ke receiver. 

- Port yang Digunakan: 

   - Source Port: 64416 (port ephemeral dinamis yang dialokasikan sistem operasi). 

   - `o` Destination Port: 9999 (port tujuan tempat udp_receiver.py mendengarkan). 

- Perhitungan Panjang Datagram (UDP Length): 

- UDP Length = Header UDP (8 byte) + Payload Data (8 byte) = 16 byte 

- Catatan: String data yang dikirim adalah "halo-udp" (8 byte). 

- Analisis Tambahan: Saat receiver belum aktif/timeout, OS mengirim respons ICMP Destination unreachable (Port unreachable) karena belum ada socket yang listening pada port tujuan tersebut. 



<!-- Start of picture text -->
LATIHAN FORMATIF<br><!-- End of picture text -->

# Evaluasi formatif terintegrasi 



<!-- Start of picture text -->
Q1 TCP SEQ=2.500 dengan payload 800 byte. Berapa ACK yang diharapkan?<br>Q2 Pada rwnd = 3.000 B dan cwnd = 2.400 B, berapa batas window?<br>Q3 Kapan koneksi TCP berada dalam status ESTABLISHED?<br>Q4 Bagaimana menunjukkan bahwa UDP tidak membangun handshake transport?<br>Data Communication — Chapter 23 | Materi Sarjana 49<br><!-- End of picture text -->

- Q1 : ACK = 3.300, Perhitungan: ACK = SEQ + Panjang Payload = 2.500 + 800 = 3.300. Nomor ACK kumulatif selalu menunjukkan nomor urut byte berikutnya yang diharapkan oleh penerima. 

- Q2 : 2.400 Byte, Perhitungan: Send Window ≈ min(rwnd, cwnd) = min(3.000, 2.400) = 2.400 Byte. Pengirim dibatasi oleh nilai minimum antara kapasitas buffer penerima dan daya tampung jaringan. 

- Q3 : Status ESTABLISHED tercapai setelah tahapan three-way handshake berhasil diselesaikan sepenuhnya: 

   - Pada sisi Client: Sesaat setelah menerima paket [SYN, ACK] dari server dan mengirimkan paket balasan [ACK]. 

   - Pada sisi Server: Sesaat setelah menerima paket balasan [ACK] terakhir tersebut dari client. 

- Q4 : Pada observasi packet trace Lab 2, terlihat bahwa pengirim langsung mentransmisikan datagram berisi payload data pada paket pertama tanpa ada pertukaran flag sinkronisasi (SYN, SYN/ACK, ACK) sebelum data dikirim. Selain itu, jika port penerima belum terbuka, datagram tetap dikirim tanpa negosiasi awal. 

