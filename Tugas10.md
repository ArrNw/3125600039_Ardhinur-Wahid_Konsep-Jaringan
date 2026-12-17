# **LAPORAN KONSEP JARINGAN** 



<!-- Start of picture text -->
pens<br><!-- End of picture text -->

Nama : Ardhinur Wahid NRP : 3125600039 

Dosen Pengampu : <mark>Dr. Ferry Astika Saputra, ST, M.Sc</mark> 

**PROGRAM STUDI D4 TEKNIK INFORMATIKA POLITEKNIK ELEKTRONIKA NEGERI SURABAYA** 

**TAHUN 2026** 

## **Analisis Komparatif Evolusi Protokol HTTP (Versi 0.9 hingga 3.0), Pergeseran Arsitektur Lapisan Transpor, serta Implikasinya terhadap Aplikasi Internet Kontemporer** 

## **Pendahuluan** 

Sejak dirumuskan pertama kali oleh Tim Berners-Lee pada awal dekade 1990-an, _Hypertext Transfer Protocol_ (HTTP) telah berevolusi menjadi protokol lapisan aplikasi ( _application layer_ ) fundamental bagi arsitektur World Wide Web. Selama lebih dari tiga dekade, kompleksitas muatan ( _payload_ ) dan karakteristik lalu lintas jaringan internet mengalami transformasi signifikan—bergeser dari pertukaran dokumen hiperteks statis berukuran kecil menuju distribusi konten multimedia beresolusi tinggi secara waktu nyata ( _real-time_ ) serta orkestrasi sistem terdistribusi berskala masif. Guna merespons tuntutan efisiensi lebar pita ( _bandwidth_ ), reduksi latensi, dan penguatan keamanan kriptografis, badan standardisasi _Internet Engineering Task Force_ (IETF) secara bertahap merevisi spesifikasi HTTP mulai dari HTTP/0.9 hingga HTTP/3.0. Transformasi paling mendasar dalam lintasan evolusi tersebut tidak hanya terletak pada mekanisme pembingkaian ( _framing_ ) pesan di lapisan aplikasi, melainkan juga pada dekupel ( _decoupling_ ) protokol HTTP dari lapisan transpor tradisional berbasis _Transmission Control Protocol_ (TCP) menuju protokol _Quick UDP Internet Connections_ (QUIC) yang beroperasi di atas _User Datagram Protocol_ (UDP). 

## **1. Evolusi Spesifikasi Protokol HTTP: Dari HTTP/0.9 hingga HTTP/3.0** 

Perkembangan versi-versi protokol HTTP merepresentasikan upaya sistematis dalam mengeliminasi inefisiensi komunikasi klien-server dan hambatan konkurensi: 

- **HTTP/0.9 (1991) – Protokol Transfer Dokumen Minimalis:** Dikenal secara retrospektif sebagai protokol satu baris ( _one-line protocol_ ), HTTP/0.9 dirancang secara eksklusif untuk transmisi dokumen HTML mentah. Spesifikasi ini hanya mendukung satu metode permintaan (GET), tidak memiliki mekanisme _header_ metadata, kode status respons ( _status codes_ ), maupun negosiasi tipe konten. Terminasi koneksi dilakukan secara langsung oleh server segera setelah seluruh aliran dokumen selesai dikirimkan. 

- **HTTP/1.0 (1996 – RFC 1945) – Ekstensibilitas dan Representasi Metadata:** Seiring meningkatnya kompleksitas halaman web yang mengintegrasikan objek multimedia dan skrip, RFC 1945 memperkenalkan dukungan _HTTP Headers_ untuk pertukaran metadata (seperti Content-Type dan Content-Length), kode status numerik (misalnya 200 OK dan 404 Not Found), serta perluasan metode permintaan (POST dan HEAD). Kendati demikian, model komunikasi HTTP/1.0 bersifat _non-persistent_ : setiap transaksi permintaan-respons memerlukan inisiasi koneksi TCP terpisah, yang mengakibatkan akumulasi latensi akibat siklus _handshake_ berulang dan fase _slow-start_ pada setiap objek yang diunduh. 

- **HTTP/1.1 (1997 – RFC 2068; diperbarui melalui RFC 2616 dan RFC 9112) – Koneksi Persisten dan Pipelining:** Untuk mereduksi beban pembukaan koneksi berulang, HTTP/1.1 menetapkan koneksi persisten ( _persistent connections_ melalui mekanisme Keep-Alive) sebagai perilaku bawaan, memungkinkan satu kanal komunikasi digunakan kembali untuk beberapa transaksi secara sekuensial. Protokol ini juga memperkenalkan _HTTP Pipelining_ (pengiriman beberapa permintaan secara beruntun tanpa menunggu respons terlebih dahulu), _chunked transfer encoding_ , serta kontrol _caching_ yang terperinci. Namun, HTTP/1.1 tetap rentan terhadap fenomena 

_Head-of-Line (HoL) Blocking_ pada lapisan aplikasi; server diwajibkan mengirimkan respons secara ketat berdasarkan urutan permintaan ( _First-In, First-Out_ ), sehingga keterlambatan pemrosesan pada satu permintaan akan menahan seluruh antrean respons di belakangnya. 

- **HTTP/2 (2015 – RFC 7540; diperbarui melalui RFC 9113) – Pembingkaian Biner dan Multiplexing:** Berakar dari pengembangan protokol SPDY, HTTP/2 meninggalkan format teks ASCII dan mengadopsi lapisan pembingkaian biner ( _binary framing layer_ ). Inovasi krusialnya adalah kemampuan _multiplexing_ penuh, di mana puluhan hingga ratusan aliran data ( _streams_ ) independen dapat ditransmisikan secara dua arah dan konkuren di dalam satu koneksi tunggal. Selain itu, RFC 7541 memperkenalkan algoritma kompresi _header_ **HPACK** guna menekan redundansi metadata kontrol, di samping mekanisme _stream prioritization_ dan _Server Push_ . 

- **HTTP/3.0 (2022 – RFC 9114) – Pemetaan Semantik HTTP di Atas QUIC:** Meskipun HTTP/2 berhasil mengatasi _HoL Blocking_ pada lapisan aplikasi, performanya tetap dibatasi oleh semantik pengiriman berurutan dari protokol lapisan transpor di bawahnya. HTTP/3.0 mempertahankan semantik inti HTTP (metode, kode status, dan _header_ ), tetapi memetakannya secara langsung ke atas protokol transpor **QUIC** (RFC 9000), menggantikan tumpukan TCP dan _Transport Layer Security_ (TLS) konvensional. 

## **2. Analisis Komparatif Protokol Lapisan Transpor: TCP vs. QUIC** 

Perubahan arsitektural paling signifikan antara generasi HTTP terdahulu (HTTP/0.9–HTTP/2) dan HTTP/3.0 terletak pada desain lapisan transpor yang menopang keandalan, kontrol kemacetan ( _congestion control_ ), serta keamanan kanal komunikasi. 

|**Dimensi Teknis**|**HTTP/0.9**<br>**–**<br>**HTTP/1.1**|**HTTP/2**|**HTTP/3.0**|
|---|---|---|---|
|**Protokol**<br>**Transport Layer**|TCP (RFC 9293)|TCP (RFC 9293)|QUIC di atas UDP<br>(RFC 9000 / RFC<br>768)|
|**Mekanisme**<br>**Keamanan**|Opsional (TLS lapisan<br>terpisah)|De facto wajib (TLS<br>1.2 / 1.3 terpisah)|Terintegrasi<br>secara<br>wajib (TLS 1.3 – RFC<br>9001)|
|**Latensi Inisiasi**<br>**Koneksi**|1-RTT (TCP) + 1–2<br>RTT (TLS)|1-RTT (TCP) + 1–2<br>RTT (TLS)|1-RTT (koneksi awal)<br>atau**0-RTT**(resumsi<br>sesi)|
|**Arsitektur**<br>**Multiplexing**|Tidak<br>tersedia<br>(konkurensi via multi-<br>koneksi)|Lapisan aplikasi (di<br>atas<br>aliran<br>tunggal<br>TCP)|Lapisan<br>transpor<br>(_native_<br>_independent_<br>_streams_)|
|**Head-of-Line**<br>**(HoL) Blocking**|Terjadi<br>di<br>lapisan<br>aplikasi dan transpor|Tereliminasi<br>di<br>aplikasi,**persisten di**<br>**TCP**|**Tereliminasi**<br>**sepenuhnya**<br>di<br>aplikasi dan transpor|
|**Kompresi**<br>**Header**|Tidak tersedia|HPACK (RFC 7541)|QPACK (RFC 9204)|
|**Ketahanan**<br>**Mobilitas**<br>**Koneksi**|Terikat pada_4-tuple_<br>(IP<br>&<br>Port<br>sumber/tujuan)|Terikat pada_4-tuple_<br>(IP<br>&<br>Port<br>sumber/tujuan)|Independen<br>melalui<br>**Connection ID**|



Pada **HTTP/0.9 hingga HTTP/2** , transmisi bergantung sepenuhnya pada **TCP** , yang mengabstraksikan komunikasi jaringan sebagai satu aliran _byte_ tunggal yang terurut dan andal. Pada HTTP/2, seluruh _stream_ HTTP di-multiplex ke dalam satu koneksi TCP yang sama. Akibatnya, ketika terjadi kehilangan paket ( _packet loss_ ) di jaringan, tumpukan TCP pada kernel sistem operasi penerima menahan seluruh paket berikutnya di dalam _buffer_ hingga paket yang hilang berhasil ditransmisikan ulang. Kondisi ini menyebabkan seluruh _stream_ HTTP/2 yang berjalan di atas koneksi tersebut ikut terhenti, sebuah keterbatasan struktural yang dikenal sebagai **TCP Head-of-Line Blocking** . Lebih lanjut, pemisahan antara TCP _three-way handshake_ dan TLS _handshake_ menuntut sedikitnya dua hingga tiga kali _Round-Trip Time_ (RTT) sebelum _payload_ HTTP pertama dapat dipertukarkan. 

Sebaliknya, **HTTP/3.0** memanfaatkan **QUIC** yang dibangun di atas **UDP** . Karena UDP merupakan protokol _connectionless_ yang tidak memberlakukan pengurutan paket di tingkat kernel, QUIC mengimplementasikan mekanisme keandalan, deteksi kehilangan paket, dan kontrol kemacetan secara mandiri di ruang pengguna ( _user space_ ). Dalam arsitektur QUIC, setiap _stream_ dipisahkan secara logis di lapisan transpor; kehilangan paket pada satu _stream_ hanya menunda pemrosesan _stream_ yang bersangkutan tanpa menghambat pengiriman data pada _stream_ paralel lainnya. Selain itu, dengan mengintegrasikan negosiasi kriptografi **TLS 1.3** (RFC 9001) langsung ke dalam _handshake_ lapisan transpor, HTTP/3.0 memangkas waktu inisiasi koneksi baru menjadi **1-RTT** , serta memungkinkan pengiriman data aplikasi seketika pada **0-RTT** ( _Zero Round-Trip Time_ ) untuk koneksi ulang ke server yang pernah diakses sebelumnya. Untuk menjaga agar kompresi _header_ tidak memicu _HoL Blocking_ antar-aliran di lapisan transpor, HTTP/3.0 menggantikan HPACK dengan **QPACK** (RFC 9204). 

## **3. Keunggulan Strategis HTTP/3.0 pada Ekosistem Aplikasi Internet Modern** 

Karakteristik arsitektural HTTP/3.0 dan QUIC memberikan keunggulan performa yang signifikan bagi dua paradigma utama aplikasi internet kontemporer: 

## **A. Layanan Streaming Audio dan Video Berkecepatan Tinggi** 

Platform distribusi media modern (seperti layanan _streaming_ musik dan video definisi tinggi) mengandalkan protokol _Adaptive Bitrate Streaming_ (seperti MPEG-DASH dan HLS), yang membagi berkas media menjadi segmen-segmen kecil berdurasi singkat dan menyesuaikan kualitas bit secara dinamis berdasarkan kapasitas jaringan klien. 

- **Mitigasi Degradasi Kualitas akibat Packet Loss:** Pada jaringan nirkabel maupun seluler yang memiliki tingkat fluktuasi _packet loss_ dan _jitter_ tinggi, penggunaan HTTP/2 rentan memicu jeda pemutaran ( _rebuffering_ ) karena hilangnya satu segmen paket TCP membekukan aliran media sekaligus permintaan metadata antarmuka. Isolasi _stream_ pada QUIC memastikan bahwa kehilangan paket pada satu segmen tidak menginterupsi aliran segmen paralel lainnya, sehingga stabilitas pemutaran ( _Quality of Experience_ ) meningkat secara substansial. 

- **Connection Migration pada Lingkungan Mobilitas Tinggi:** Perangkat bergerak pengguna sering mengalami perubahan antarmuka jaringan secara dinamis, misalnya transisi dari jaringan Wi-Fi lokal menuju jaringan seluler 4G/5G. Pada arsitektur berbasis TCP, perubahan alamat IP klien memutus asosiasi _4-tuple_ (IP sumber, _port_ sumber, IP tujuan, _port_ tujuan), memaksa terminasi koneksi dan negosiasi ulang sesi dari awal. QUIC mengatasi hambatan ini melalui penggunaan pengenal koneksi kriptografis berupa **Connection ID** yang terpisah dari parameter lapisan jaringan (IP) 

dan transpor ( _port_ ), sehingga sesi _streaming_ dapat bermigrasi antar-jaringan secara mulus tanpa interupsi. 

- **Reduksi Latensi Awal Pemutaran (Playback Startup Delay):** Mekanisme _0-RTT resumption_ mempercepat inisiasi sesi saat pengguna memulai pemutaran media atau melakukan perpindahan posisi waktu ( _seeking_ ), sehingga waktu tunggu awal ( _time-tofirst-frame_ ) dapat ditekan ke titik minimal. 

## **B. Arsitektur Aplikasi Berbasis Microservices** 

Dalam paradigma pengembangan perangkat lunak modern, aplikasi berskala besar didekomposisi menjadi sekumpulan layanan otonom ( _microservices_ ) yang saling berkomunikasi melalui jaringan menggunakan antarmuka RESTful API maupun gRPC. Satu permintaan transaksi dari pengguna eksternal kerap memicu puluhan panggilan berantai ( _fanout requests_ ) antar-layanan di infrastruktur _backend_ . 

- **Pengendalian Latensi Ekor (** **_Tail Latency_ ):** Pada sistem terdistribusi dengan tingkat konkurensi tinggi, waktu respons keseluruhan sistem sangat sensitif terhadap persentil latensi tertinggi ( _p99 tail latency_ ) dari layanan subordinat. Dengan meniadakan _TCP HoL Blocking_ serta memangkas _handshake_ menjadi 1-RTT/0-RTT, HTTP/3.0 secara efektif mereduksi akumulasi latensi baik pada lalu lintas _north-south_ (antara klien seluler dan _API Gateway_ ) maupun _east-west_ (komunikasi internal antar-layanan). 

- **Efisiensi Multiplexing dan Kompresi QPACK pada Lalu Lintas API:** Arsitektur _microservices_ memproduksi volume pertukaran _header_ HTTP yang tinggi (seperti token otentikasi JWT, _tracing headers_ , dan metadata _routing_ ). Kemampuan QUIC dalam menangani ratusan _stream_ konkuren dalam satu koneksi tunggal— dikombinasikan dengan efisiensi kompresi _header_ bebas _HoL Blocking_ dari QPACK— menekan penggunaan memori serta beban komputasi CPU dalam manajemen soket koneksi di tengah siklus penskalaan otomatis ( _auto-scaling_ ) kontainer. 

- **Kepatuhan Keamanan Zero-Trust secara Bawaan:** Model keamanan _Zero-Trust_ pada infrastruktur _microservices_ mensyaratkan enkripsi menyeluruh ( _end-to-end encryption_ ) di seluruh jalur komunikasi internal maupun eksternal. Karena spesifikasi QUIC mewajibkan integrasi TLS 1.3 dan mengenkripsi hampir seluruh _header_ kontrol lapisan transpor (termasuk nomor paket dan sinyal konfirmasi), HTTP/3.0 memberikan perlindungan bawaan terhadap intersepsi lalu lintas maupun serangan injeksi koneksi tanpa memerlukan konfigurasi lapisan keamanan terpisah yang kompleks. 

## **Penutup** 

Lintasan evolusi dari HTTP/0.9 hingga HTTP/3.0 merefleksikan pergeseran paradigma rekayasa protokol internet: optimalisasi kinerja aplikasi modern tidak lagi dapat dicapai hanya melalui penyempurnaan sintaksis di lapisan aplikasi, melainkan menuntut rekonfigurasi menyeluruh pada fondasi lapisan transpor. Dengan mentransisikan beban kerja dari TCP ke protokol QUIC di atas UDP, HTTP/3.0 berhasil mengeliminasi hambatan klasik _Head-of-Line Blocking_ , mereduksi latensi negosiasi koneksi hingga 0-RTT, menyatukan standar enkripsi TLS 1.3 secara intrinsik, serta menyediakan ketahanan mobilitas melalui _Connection ID_ . Integrasi kapabilitas tersebut menjadikan HTTP/3.0 sebagai arsitektur komunikasi yang esensial dalam menopang reliabilitas layanan _streaming_ multimedia waktu nyata maupun kompleksitas sistem terdistribusi berbasis _microservices_ . 

## **Daftar Referensi Standar IETF (RFC)** 

1. **Berners-Lee, T., Fielding, R., & Frystyk, H. (1996).** _Hypertext Transfer Protocol -- HTTP/1.0_ (RFC 1945). Internet Engineering Task Force (IETF). 

2. **Fielding, R., Gettys, J., Mogul, J., Frystyk, H., Masinter, L., Leach, P., & BernersLee, T. (1999).** _Hypertext Transfer Protocol -- HTTP/1.1_ (RFC 2616). IETF. 

3. **Belshe, M., Peon, R., & Thomson, M. (2015).** _Hypertext Transfer Protocol Version 2 (HTTP/2)_ (RFC 7540). IETF. 

4. **Peon, R., & Ruellan, H. (2015).** _HPACK: Header Compression for HTTP/2_ (RFC 7541). IETF. 

5. **Iyengar, J., & Thomson, M. (Eds.). (2021).** _QUIC: A UDP-Based Multiplexed and Secure Transport_ (RFC 9000). IETF. 

6. **Thomson, M., & Turner, S. (Eds.). (2021).** _Using TLS to Secure QUIC_ (RFC 9001). IETF. 

7. **Fielding, R., Nottingham, M., & Reschke, J. (Eds.). (2022).** _HTTP/1.1_ (RFC 9112). IETF. 

8. **Thomson, M., & Benfield, C. (Eds.). (2022).** _HTTP/2_ (RFC 9113). IETF. 

9. **Bishop, M. (Ed.). (2022).** _HTTP/3_ (RFC 9114). IETF. 

10. **Krasic, C., Bishop, M., & Frindell, A. (Eds.). (2022).** _QPACK: Field Compression for HTTP/3_ (RFC 9204). IETF. 

11. **Eddy, W. (Ed.). (2022).** _Transmission Control Protocol (TCP)_ (RFC 9293). IETF. 

