# **LAPORAN KONSEP JARINGAN** 



<!-- Start of picture text -->
pens<br><!-- End of picture text -->

Nama : Ardhinur Wahid NRP : 3125600039 

Dosen Pengampu : <mark>Dr. Ferry Astika Saputra, ST, M.Sc</mark> 

**PROGRAM STUDI D4 TEKNIK INFORMATIKA POLITEKNIK ELEKTRONIKA NEGERI SURABAYA** 

**TAHUN 2026** 

## **1. Pendorong Lahirnya HTTP/3** 

Pendorong utama lahirnya HTTP/3 adalah **keterbatasan mendasar pada protokol transport TCP** ( _Transmission Control Protocol_ ) yang digunakan oleh HTTP/1.1 dan HTTP/2. Meskipun HTTP/2 berhasil mengatasi _Head-of-Line (HoL) blocking_ di lapisan aplikasi melalui _multiplexing_ , masalah tersebut tetap terjadi di lapisan transport (TCP). Ketika satu paket data hilang di jaringan, TCP menahan seluruh aliran data ( _stream_ ) yang lain hingga paket yang hilang tersebut dikirim ulang. 

Selain itu, kebutuhan internet modern menuntut: 

- **Latensi yang sangat rendah** untuk aplikasi _real-time_ dan mobile. 

- **Koneksi yang tahan terhadap perpindahan jaringan** ( _network migration_ ), misalnya saat pengguna berpindah dari Wi-Fi ke jaringan seluler (4G/5G) tanpa memutus sesi yang sedang berjalan. 

- **Keamanan bawaan yang lebih cepat** , dengan menggabungkan proses _handshake_ koneksi dan enkripsi secara bersamaan. 

## **2. Latar Belakang (Background) HTTP/3** 

HTTP/3 berawal dari proyek eksperimental Google pada tahun 2012 bernama **QUIC** ( _Quick UDP Internet Connections_ ). Insinyur Google menyadari bahwa memperbarui TCP secara global sangat sulit karena sifat TCP yang tertanam langsung di dalam kernel sistem operasi dan perangkat keras perantara ( _middlebox_ seperti _router_ dan _firewall_ ) yang sering memblokir modifikasi paket TCP baru. 

Untuk memotong hambatan tersebut, Google membangun QUIC di atas protokol **UDP** ( _User Datagram Protocol_ ) yang bersifat _connectionless_ dan ringan, lalu menanamkan fitur keandalan ( _reliability_ ), kontrol kemacetan ( _congestion control_ ), dan enkripsi TLS 1.3 langsung di dalam ruang aplikasi ( _user space_ ). Pada tahun 2022, IETF ( _Internet Engineering Task Force_ ) secara resmi menstandarisasi HTTP yang berjalan di atas QUIC ini sebagai **HTTP/3** (RFC 9114). 

## **3. Kelemahan HTTP/2** 

Meskipun HTTP/2 membawa peningkatan besar dibanding HTTP/1.1, protokol ini masih memiliki beberapa kelemahan krusial: 

- **TCP Head-of-Line (HoL) Blocking:** HTTP/2 menggabungkan banyak _stream_ ke dalam satu koneksi TCP tunggal. Jika satu paket hilang (misalnya pada jaringan dengan _packet loss_ 2%), seluruh _stream_ yang tidak berkaitan ikut tertahan menunggu retransmisi TCP, sehingga performa HTTP/2 justru bisa lebih lambat daripada HTTP/1.1 pada jaringan yang tidak stabil. 

- **Waktu Handshake yang Lama:** Membuka koneksi aman (HTTPS) pada HTTP/2 membutuhkan _handshake_ TCP (1 RTT) ditambah _handshake_ TLS (1–2 RTT) secara berurutan sebelum data aplikasi bisa dikirim. 

- **Keterikatan Koneksi pada Alamat IP:** Koneksi TCP diidentifikasi oleh pasangan alamat IP dan _port_ . Jika pengguna berpindah jaringan (IP berubah), koneksi terputus total dan harus mengulang proses _handshake_ dari awal. 

- **Ossification (Kekakuan Jaringan):** Header TCP tidak terenkripsi, sehingga perangkat _middlebox_ sering kali menginspeksi dan menolak fitur-fitur pembaruan TCP baru. 

## **4. Hubungan Konten per Versi HTTP dan Contoh Aplikasinya** 

Setiap generasi HTTP dirancang menyesuaikan kompleksitas konten web pada zamannya, yang memengaruhi jenis aplikasi yang didukungnya: 

|**Versi**<br>**HTTP**|**Karakteristik**<br>**Konten Web**|**Mekanisme**<br>**Pengiriman**|**Contoh Aplikasi /**<br>**Kasus Penggunaan**|
|---|---|---|---|
|**HTTP/1.0**<br>**& 1.1**|Halaman<br>statis<br>berbasis<br>teks,<br>gambar<br>berukuran<br>kecil, dan struktur<br>dokumen<br>sederhana.|Satu permintaan per<br>koneksi<br>TCP<br>(HTTP/1.0)<br>atau<br>koneksi<br>persisten<br>berurutan<br>dengan<br>_pipelining_<br>terbatas<br>(HTTP/1.1).|Blog teks awal, portal<br>berita<br>statis<br>lama,<br>REST API sederhana,<br>dan<br>perangkat<br>IoT<br>berdaya rendah.|
|**HTTP/2**|Halaman<br>web<br>modern yang kaya<br>aset (puluhan file<br>CSS, JS, font, dan<br>gambar<br>beresolusi<br>tinggi dalam satu<br>halaman).|_Multiplexing_(banyak<br>_stream_paralel dalam<br>satu koneksi TCP),<br>kompresi<br>header<br>(HPACK), dan format<br>biner.|Aplikasi<br>web<br>interaktif (_Single Page_<br>_Application_<br>seperti<br>Gmail,<br>dashboard<br>admin),<br>_e-commerce_<br>modern, dan layanan<br>_streaming_<br>adaptif<br>(DASH/HLS)<br>pada<br>jaringan kabel yang<br>stabil.|
|**HTTP/3**|Konten<br>dinamis<br>berkecepatan tinggi,<br>komunikasi<br>dua<br>arah_real-time_, dan<br>akses<br>dominan<br>melalui<br>perangkat<br>bergerak (_mobile_).|Berjalan di atas UDP<br>menggunakan<br>protokol<br>QUIC;<br>_stream_<br>independen<br>tanpa<br>TCP<br>HoL<br>_blocking_,<br>enkripsi<br>TLS 1.3 terintegrasi,<br>dan_Connection ID_<br>untuk<br>migrasi<br>jaringan.|Platform video dan<br>_live_<br>_streaming_<br>(YouTube,<br>Netflix),<br>media sosial_mobile-_<br>_first_<br>(Instagram,<br>TikTok),<br>aplikasi<br>rapat virtual berbasis<br>web,<br>dan<br>layanan<br>_cloud gaming_.|



