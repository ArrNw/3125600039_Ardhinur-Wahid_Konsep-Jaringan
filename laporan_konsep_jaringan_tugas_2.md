# LAPORAN KONSEP JARINGAN

**Nama:** Ardhinur Wahid  
**NRP:** 3125600039  
**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc  
**Program Studi:** D4 Teknik Informatika  
**Institusi:** Politeknik Elektronika Negeri Surabaya  
**Tahun:** 2026  

---

## Latihan

---

### Level A — Ingatan dan Pemahaman

#### 1. Jelaskan alasan komunikasi jaringan disusun berlapis.
Komunikasi jaringan disusun berlapis karena melibatkan masalah yang sangat beragam: mengubah bit menjadi sinyal, mengatur penggunaan media, mengenali tujuan lokal, menentukan jalur antarsubnet, membedakan proses aplikasi, menangani kehilangan data, menyepakati format informasi, hingga menyediakan layanan yang dapat digunakan manusia. Apabila seluruh fungsi tersebut dirancang sebagai satu mekanisme besar, sistem akan sulit dikembangkan, diuji, dan diperbaiki.

Pendekatan berlapis membagi masalah komunikasi yang rumit tersebut menjadi sejumlah bagian modular yang masing-masing memiliki tanggung jawab jelas.

---

#### 2. Bedakan layanan, antarmuka, dan protokol.
* **Layanan:** Menjelaskan apa yang disediakan atau diberikan oleh sebuah lapisan kepada lapisan di atasnya.
* **Antarmuka:** Menjelaskan bagaimana lapisan di atas mengakses layanan dari lapisan di bawahnya pada sistem/host yang sama.
* **Protokol:** Aturan, format, dan tata cara komunikasi antara entitas sejawat (*peer entities*) pada lapisan yang sama di sistem yang berbeda.

---

#### 3. Sebutkan tujuh lapisan OSI dari bawah ke atas beserta fungsi utamanya.
* **Lapisan 1 – Physical:** Mengirim bit mentah melalui media fisik; mengatur sinyal listrik/optik/radio, konektor, modulasi, dan sinkronisasi.
* **Lapisan 2 – Data Link:** Mengirim frame pada satu tautan/jaringan lokal; menangani pengalamatan fisik (MAC), akses media (MAC), dan deteksi error (CRC).
* **Lapisan 3 – Network:** Menangani pengalamatan logis (IP) dan penentuan rute (*routing*) paket antarjaringan.
* **Lapisan 4 – Transport:** Menyediakan komunikasi logis antarsoket/proses aplikasi (*end-to-end*) via nomor port, keandalan data, serta kontrol aliran.
* **Lapisan 5 – Session:** Membuka, memelihara, menyinkronkan (*checkpoints*), dan menutup sesi dialog antardua aplikasi.
* **Lapisan 6 – Presentation:** Menstandarkan format data; menangani konversi sintaksis, pengodean karakter, enkripsi, dan kompresi data.
* **Lapisan 7 – Application:** Menyediakan antarmuka langsung dan protokol jaringan (seperti HTTP, DNS) untuk proses aplikasi pengguna.

---

#### 4. Sebutkan empat lapisan model TCP/IP.
* **Application:** Menyediakan layanan dan protokol jaringan tingkat tinggi bagi aplikasi pengguna (menggabungkan fungsi Application, Presentation, dan Session pada OSI).
* **Transport:** Menyediakan komunikasi logis antarsoket/proses aplikasi pada host yang berbeda (misalnya via TCP atau UDP).
* **Internet:** Mengatur pengalamatan logis (IP) serta pengantaran paket datagram melintasi berbagai jaringan/subnet.
* **Network Access / Link:** Menangani framing data, pengalamatan fisik lokal (MAC), serta transmisi bit pada media fisik jaringan lokal.

---

#### 5. Mengapa model TCP/IP kadang disajikan sebagai lima lapisan?
Model TCP/IP kadang disajikan sebagai lima lapisan karena banyak literatur memisahkan lapisan Network Access menjadi Data Link dan Physical. Pemisahan ini bertujuan mempermudah pembelajaran teknis, sehingga analisis transmisi bit dan karakteristik sinyal pada media fisik dapat dibedakan secara tegas dari mekanisme pembentukan frame, pengalamatan lokal, dan switching.

---

#### 6. Apa perbedaan frame, IP packet, TCP segment, dan UDP datagram?
* **Frame:** PDU pada Lapisan 2 yang berfungsi mengirim data pada satu tautan/jaringan lokal fisik menggunakan alamat perangkat keras lokal, serta umumnya diakhiri dengan trailer untuk deteksi eror transmisi.
* **IP Packet:** PDU pada Lapisan 3 yang mengatur pengalamatan logis global (*Source* dan *Destination IP*) serta penentuan rute (*routing*) agar data dapat berpindah melintasi berbagai subnet/jaringan heterogen.
* **TCP Segment:** PDU pada Lapisan 4 untuk protokol TCP. Bersifat berorientasi koneksi dan andal, memuat nomor port, *Sequence Number*, *Acknowledgment Number*, serta kendali aliran.
* **UDP Datagram:** PDU pada Lapisan 4 untuk protokol UDP. Bersifat nir-koneksi dan tanpa jaminan pengantaran/urutan, dengan format header ringkas.

---

#### 7. Definisikan header, trailer, dan payload.
* **Header:** Informasi kendali yang disisipkan di awal sebelum *payload*, memuat metadata seperti alamat asal, alamat tujuan, panjang data, dan tipe protokol.
* **Trailer:** Informasi kendali tambahan yang diletakkan di akhir setelah *payload*, umumnya difungsikan untuk verifikasi keutuhan data dan deteksi kesalahan transmisi.
* **Payload:** Data atau muatan inti yang dibawa oleh suatu paket/PDU, yang biasanya merupakan PDU dari lapisan tepat di atasnya.

---

#### 8. Jelaskan enkapsulasi dan dekapsulasi.
* **Enkapsulasi:** Proses penambahan informasi kendali pada data saat bergerak turun dari lapisan atas ke lapisan bawah pada sisi pengirim. Misalnya, data HTTP dibungkus dengan TCP header, kemudian dibungkus IP header, dan terakhir dibungkus Ethernet header beserta FCS trailer.
* **Dekapsulasi:** Proses pemeriksaan dan pelepasan informasi kendali lapis demi lapis saat data bergerak naik dari lapisan bawah menuju aplikasi pada sisi penerima.

---

#### 9. Apa fungsi multiplexing dan demultiplexing?
* **Multiplexing:** Menggabungkan beberapa aliran data dari berbagai proses/aplikasi yang berbeda agar dapat dikirim bersamaan melalui satu antarmuka jaringan dan protokol lapisan bawah yang sama (misalnya penambahan nomor port sumber pada Transport layer).
* **Demultiplexing:** Menguraikan dan mengarahkan data yang diterima dari lapisan bawah ke proses/aplikasi tujuan yang tepat berdasarkan identitas tertentu (seperti nomor port tujuan pada Transport layer atau EtherType pada Data Link layer).

---

#### 10. Mengapa OSI tidak boleh dianggap sebagai spesifikasi implementasi?
* **Bersifat Kerangka Teoretis/Konseptual:** Model referensi OSI dirancang sebagai arsitektur acuan konseptual untuk mendefinisikan apa fungsi yang harus ada pada setiap lapisan, bukan bagaimana fungsi tersebut harus diprogram atau diimplementasikan dalam bentuk perangkat lunak/keras secara nyata.
* **Tidak Efisien Jika Diterapkan Kaku:** Jika ketujuh lapisan OSI dipisahkan secara kaku dalam tumpukan sistem operasi, terjadi overhead kinerja dan pemrosesan yang sangat tinggi. Kenyataannya, protokol praktis seperti TCP/IP menggabungkan fungsi lapisan sesi, presentasi, dan aplikasi ke dalam satu lapisan aplikasi yang fleksibel di *user space* dengan prinsip berbasis pengujian nyata.

---

### Level B — Penerapan dan Analisis

#### 11. Petakan HTTP, TLS, TCP, UDP, QUIC, IPv6, ICMP, Ethernet, Wi-Fi, dan DNS ke model TCP/IP. Tandai protokol yang pemetaannya memerlukan penjelasan.

**Pemetaan Lapisan:**
* **Application Layer:** HTTP, DNS, $\text{TLS}^*$ (perlu penjelasan), $\text{QUIC}^*$ (perlu penjelasan)
* **Transport Layer:** TCP, UDP
* **Internet Layer:** IPv6, $\text{ICMP}^*$ (perlu penjelasan)
* **Network Access / Link Layer:** Ethernet, Wi-Fi (IEEE 802.11)

**Penjelasan Protokol Bertanda Khusus:**
* **TLS:** Berada di antara Transport dan Application; menyediakan enkripsi di ruang aplikasi sebelum data diserahkan ke TCP.
* **QUIC:** Berjalan di atas UDP, namun bertindak mandiri sebagai protokol transport modern (menyediakan kontrol kemacetan, retransmisi, dan multiplexing) sekaligus mengintegrasikan TLS 1.3.
* **ICMP:** Dienkapsulasi di dalam paket IP layaknya protokol transport, tetapi fungsinya adalah kendali, diagnosis, dan pelaporan eror untuk Lapisan Internet itu sendiri.

---

#### 12. Gambarkan enkapsulasi permintaan DNS melalui UDP, IPv4, dan Ethernet. Sebutkan pengenal yang digunakan pada setiap batas.

**Struktur Enkapsulasi:**
```text
[Ethernet Header] [IPv4 Header] [UDP Header] [DNS Query Payload] [Ethernet Trailer (FCS)]
```

**Pengenal (*Demultiplexing Keys*) pada Setiap Batas:**
* **Batas Ethernet $\rightarrow$ IPv4:** Kolom EtherType pada header Ethernet bernilai `0x0800` (menandai muatan adalah IPv4).
* **Batas IPv4 $\rightarrow$ UDP:** Kolom Protocol pada header IPv4 bernilai `17` (menandai muatan adalah UDP).
* **Batas UDP $\rightarrow$ DNS:** Kolom Destination Port pada header UDP bernilai `53` (mengarahkan data ke layanan DNS).
* **Tingkat Aplikasi (DNS):** Kolom Transaction ID (TxID) di dalam payload DNS untuk mencocokkan respons dengan kueri awal.

---

#### 13. Ulangi soal sebelumnya untuk HTTP/3 melalui QUIC. Jelaskan mengapa QUIC tetap dapat dianggap transport meskipun menggunakan UDP.

**Struktur Enkapsulasi:**
```text
[Ethernet Header] [IP Header] [UDP Header] [QUIC Header + Encrypted Frame (HTTP/3)] [Ethernet Trailer]
```

**Pengenal pada Setiap Batas:**
* **Ethernet $\rightarrow$ IP:** EtherType `0x0800` (IPv4) atau `0x86DD` (IPv6).
* **IP $\rightarrow$ UDP:** Protocol `17` (UDP).
* **UDP $\rightarrow$ QUIC:** Destination Port `443`.
* **$\text{QUIC} \rightarrow \text{HTTP/3}$:** Connection ID (CID) dan Stream ID untuk multiplexing frame stream data.

**Alasan QUIC Dianggap Transport:**  
UDP hanya difungsikan sebagai wadah transmisi datagram agar paket dapat melewati perangkat perantara Internet tanpa hambatan. Seluruh logika protokol transport seperti pembentukan koneksi, kontrol kemacetan, retransmisi paket hilang, dan multiplexing bebas *head-of-line blocking* dieksekusi secara mandiri oleh arsitektur QUIC.

---

#### 14. Dua host berada pada subnet berbeda. Jelaskan header mana yang berubah dan tetap ketika paket melewati satu router, dengan mengabaikan NAT.

* **Header yang Tetap:**
  * **Transport Header (TCP/UDP):** Source Port, Destination Port, Sequence Number, dan flag kendali tidak mengalami perubahan.
  * **IP Header:** Source IP Address dan Destination IP Address host asal dan tujuan tetap sama dari ujung ke ujung.
* **Header yang Berubah:**
  * **Data Link Header:** Berubah total pada setiap lompatan (*hop*). MAC Address asal berganti menjadi MAC antarmuka keluar router, dan MAC Address tujuan berganti menjadi MAC host tujuan (atau router berikutnya).
  * **IP Header:**
    * Nilai TTL (*Time to Live*) dikurangi satu oleh router.
    * Nilai IP Header Checksum dihitung ulang karena nilai TTL berubah.

---

#### 15. Jelaskan perubahan analisis apabila router tersebut juga melakukan NAT/PAT.

Jika router menjalankan NAT/PAT:
* **Perubahan pada IP Header:**
  * Source IP Address (arah keluar) diganti dari IP privat host lokal menjadi IP publik router.
  * Destination IP Address (arah masuk/balasan) diganti dari IP publik router ke IP privat host lokal.
  * IP Header Checksum dihitung ulang.
* **Perubahan pada Transport Header (TCP/UDP):**
  * Source Port dapat dimodifikasi oleh router ke nomor port baru yang dialokasikan pada tabel terjemahan (*NAT translation table*) untuk mencegah tabrakan port antar-klien internal.
  * TCP/UDP Checksum wajib dihitung ulang karena perhitungan checksum transport melibatkan *Pseudo-Header IP* (yang memuat IP asal/tujuan) serta nomor port yang telah dimodifikasi.

---

#### 16. Sebuah capture menunjukkan checksum TCP salah pada paket keluar, tetapi tidak ada gangguan komunikasi. Ajukan hipotesis yang berkaitan dengan NIC offload.

* **Hipotesis:** Fitur *TCP Checksum Offload* / *Hardware Offloading* aktif pada kartu jaringan (NIC) komputer pengirim.
* **Penjelasan:** Aplikasi penganalisis paket (seperti Wireshark) menangkap paket pada antarmuka sistem operasi sebelum paket tersebut dikirimkan ke perangkat keras NIC. Sistem operasi sengaja mengosongkan atau mengisi nilai sembarang pada kolom TCP Checksum untuk menghemat siklus komputasi CPU, menyerahkan kalkulasi checksum matematis ke prosesor perangkat keras NIC saat transmisi fisik. Karena paket ditangkap sebelum melewati NIC, penganalisis menandainya sebagai *Checksum Bad/Incorrect*, padahal checksum yang terkirim ke media jaringan sudah valid.

---

#### 17. Pengguna dapat membuka portal dengan alamat IP, tetapi tidak dengan nama. Gunakan model lapisan untuk menyusun diagnosis.

* **Status L1–L4 (Physical hingga Transport):** Normal, karena jalur fisik, perutean IP, dan koneksi port server terbukti terhubung saat dipanggil dengan IP.
* **Akar Masalah di Application Layer (DNS):** Kegagalan terjadi murni pada proses resolusi domain ke IP, yang bisa dipicu oleh IP DNS resolver klien salah/mati, port 53 (UDP/TCP) terblokir firewall, atau nama domain belum terdaftar/salah konfigurasi di server DNS.

---

#### 18. Ping ke server berhasil, tetapi HTTPS gagal. Susun sedikitnya enam hipotesis pada lapisan Transport hingga Application.

1. **Firewall memblokir port TCP 443 (Transport):** Paket ICMP (ping) diizinkan lewat, tetapi paket SYN untuk koneksi HTTPS di-*drop*.
2. **Web server mati / tidak aktif (Transport/Aplikasi):** Layanan web (Nginx/Apache) tidak berjalan di server, menghasilkan respons penolakan (TCP RST).
3. **Path MTU Discovery Blackhole (Network/Transport):** Paket ping kecil lolos, namun paket jabat tangan TLS yang besar tertahan karena melebihi MTU jaringan dan dibuang tanpa peringatan.
4. **Ketidakcocokan versi TLS / Cipher Suite (Presentation – TLS):** Klien dan server tidak memiliki kesepakatan versi enkripsi atau algoritma kriptografi yang cocok.
5. **Validasi sertifikat gagal (Presentation/Aplikasi):** Sertifikat SSL kedaluwarsa, tidak dipercaya, atau domain tidak cocok, sehingga peramban langsung memutus sesi.
6. **Kegagalan server aplikasi / reverse proxy (Aplikasi):** Server web mengalami *internal error* atau *bad gateway* (HTTP 500/502/504) saat memproses permintaan HTTPS.

---

#### 19. Bandingkan sesi aplikasi dengan koneksi TCP. Berikan contoh ketika sesi bertahan setelah koneksi berubah.

* **Perbedaan Singkat:** Koneksi TCP (Layer 4) bersifat teknis dan kaku terikat pada kombinasi IP dan nomor port; jika IP perangkat berubah, koneksi putus. Sebaliknya, sesi aplikasi (Layer 7) mengelola status pengguna (login, data belanja) melalui token atau cookie yang independen dari koneksi fisik.
* **Contoh:** Saat ponsel berpindah dari Wi-Fi ke sinyal data seluler, IP perangkat berganti dan koneksi TCP terputus. Namun, sesi aplikasi tetap bertahan karena aplikasi memakai *session token* (misal: JWT/Cookie), sehingga pengguna tidak ter-*logout* dan unduhan/video langsung menyambung kembali.

---

#### 20. Jelaskan mengapa enkripsi tidak dapat selalu ditempatkan secara mutlak pada Presentation layer.

* **Perlindungan Jalur Fisik (Layer 2 – MACsec):** Mencegah penyadapan kabel antar-switch dengan mengenkripsi seluruh frame termasuk header IP.
* **Perlindungan Jaringan Antar-Kantor (Layer 3 – IPsec):** Menyembunyikan seluruh topologi IP internal dan port untuk koneksi VPN router-ke-router.
* **Perlindungan Ujung-ke-Ujung Aplikasi (Layer 7):** Mengenkripsi muatan data tertentu (misal: PIN/data transaksi) di tingkat aplikasi agar server perantara atau basis data tidak dapat membacanya meski sesi TLS transport telah dibuka. Presentation layer tidak fleksibel untuk mengakomodasi seluruh skenario tersebut.

---

### Level C — Evaluasi dan Sintesis

#### 21. Evaluasi pernyataan: "Model OSI tidak lagi relevan karena Internet menggunakan TCP/IP." Susun argumen akademik yang membedakan model, protokol, dan kegunaan pedagogis.

Pernyataan tersebut **tidak tepat** secara akademik:
* **Model vs. Protokol:** TCP/IP adalah tumpukan protokol implementatif, sedangkan OSI adalah model acuan arsitektur konseptual. Kegagalan adopsi protokol OSI (seperti CLNP) tidak menghapus nilai analitis modelnya.
* **Kegunaan Pedagogis & Kosakata Industri:** OSI memberikan dekomposisi masalah yang terstruktur untuk pendidikan dan standarisasi bahasa teknis. Istilah modern seperti *Layer 2 switching*, *Layer 3 routing*, dan *Layer 7 inspection* semuanya berakar dari model referensi OSI.

---

#### 22. Analisis keuntungan dan kerugian strict layering. Kapan cross-layer information dapat membantu dan kapan ia merusak modularitas?

* **Keuntungan Strict Layering:** Menjamin modularitas tinggi, isolasi kegagalan, kemudahan standardisasi antarmuka, serta portabilitas kode aplikasi antar-media.
* **Kerugian Strict Layering:** Mengurangi efisiensi performa dan memicu *information hiding* yang kaku (misalnya TCP mengira paket hilang selalu karena kemacetan antrean, bukan akibat sinyal radio buruk).
* **Kapan Cross-Layer Membantu:** Pada jaringan nirkabel/bergerak (Wi-Fi, 5G), di mana data kondisi kanal fisik (*Signal-to-Noise Ratio*) langsung dibagikan ke Transport/Application untuk mengatur *bitrate streaming* secara adaptif.
* **Kapan Merusak Modularitas:** Ketika aplikasi bergantung langsung pada variabel perangkat keras tertentu, menyebabkan perangkat lunak menjadi kaku, rentan bug, dan sulit diperbarui ke arsitektur jaringan baru.

---

#### 23. Buat prosedur penelusuran gangguan untuk kasus video konferensi yang tersendat hanya pada Wi-Fi kampus saat jam sibuk. Hubungkan bukti pada sedikitnya empat lapisan.

* **Lapisan 1 (Physical):** Pindai spektrum RF; bukti berupa *channel utilization* $> 80\%$, interferensi tinggi pada pita 2.4/5 GHz, serta lonjakan *noise floor*.
* **Lapisan 2 (Data Link):** Ambil statistik Access Point; bukti berupa tingginya *frame retry rate* ($> 30\%$) dan tunda antrean akibat tabrakan CSMA/CA di jam sibuk.
* **Lapisan 3 (Network):** Jalankan pengujian ping dan MTR; bukti berupa lonjakan *jitter* (variasi latensi tinggi) dan hilangnya paket akibat *bufferbloat* pada router/AP.
* **Lapisan 4 (Transport):** Periksa lalu lintas RTP/UDP di Wireshark; bukti berupa *packet loss* UDP $> 5\%$ yang melampaui kemampuan pemulihan codec audio/video.

---

#### 24. Rancang skenario laboratorium perekaman paket yang menunjukkan Ethernet, IP, TCP atau UDP, TLS, dan protokol aplikasi tanpa mengumpulkan data sensitif.

* **Topologi & Konfigurasi:** Klien dan web server lokal di lingkungan terisolasi, menyajikan halaman statis teks *dummy* non-sensitif menggunakan sertifikat SSL/TLS lokal.
* **Langkah Kerja:** Jalankan Wireshark pada antarmuka klien dengan filter `host <ip_server_lokal> and port 443`, lalu minta berkas via terminal:
  ```bash
  curl -k https://<ip_server_lokal>/test.html
  ```
* **Bukti yang Diamati:**
  * **Ethernet:** MAC header.
  * **IP:** Header IP lokal.
  * **TCP:** *Three-way handshake* (SYN, SYN-ACK, ACK).
  * **TLS:** *Client Hello*, penawaran *cipher suite*, dan sertifikat server.
  * **Aplikasi:** Muatan berlabel *Encrypted Application Data* (isi data terlindungi dan tidak mengekspos informasi pribadi).

---

#### 25. Sebuah organisasi menggunakan VXLAN di atas UDP dan IPsec tunnel. Gambarkan kemungkinan urutan header dan jelaskan risiko MTU.

**Urutan Header:**
```text
[Outer Ethernet] [Outer IP (IPsec)] [ESP Header] [Underlay IP] [UDP (Port 4789)] [VXLAN] [Inner Ethernet] [Inner IP (VM)] [TCP/UDP Payload] [ESP Trailer/ICV]
```

**Risiko MTU:**  
VXLAN menambahkan beban header sebesar 50 byte, sedangkan IPsec mode tunnel menambah sekitar 50–70 byte. Jika MTU jaringan fisik adalah 1500 byte, kapasitas muatan efektif menyusut menjadi $\sim 1370$ byte. Paket VM berukuran 1500 byte dengan bit DF (*Don't Fragment*) akan langsung di-*drop* (*Path MTU Discovery Blackhole*). Solusinya adalah mengaktifkan *Jumbo Frames* ($\text{MTU} \ge 1600 \text{ byte}$) pada switch underlay atau menerapkan MSS Clamping.

---

#### 26. Bandingkan perlindungan MACsec, IPsec, TLS, dan enkripsi end-to-end aplikasi dari sisi cakupan kepercayaan dan titik terminasi.

| Protokol | Lapisan | Titik Terminasi | Cakupan Kepercayaan (*Trust Boundary*) | Objek yang Terlindungi |
| :--- | :--- | :--- | :--- | :--- |
| **MACsec** | Layer 2 | Hop-ke-hop (antar dua switch/kartu jaringan langsung) | Hanya sebatas kabel fisik lokal tunggal | Seluruh frame Ethernet; didekripsi di setiap perangkat perantara. |
| **IPsec** | Layer 3 | Gateway-ke-Gateway / Host-ke-Host | Antar-router/gateway VPN | Menyembunyikan IP host asli dan seluruh port/payload L4–L7 (mode tunnel). |
| **TLS** | Layer 4/7 | Klien ke Server Web (atau Reverse Proxy/CDN) | Antar-proses soket aplikasi | Mengamankan transmisi muatan aplikasi pengguna dengan server terminasi; IP dan port jaringan tetap terlihat oleh ISP. |
| **E2E Aplikasi** | Layer 7 | Antar-klien pengguna akhir secara langsung | Ujung-ke-ujung murni (*Zero-Trust Server*) | Isi payload data terlindungi mutlak; server transit/cloud tidak dapat membaca data mentah. |

---

#### 27. Jelaskan bagaimana firewall, proxy, dan load balancer menantang anggapan bahwa setiap perangkat hanya membaca header lapisannya.

* **Next-Generation Firewall (NGFW):** Berada di jalur transmisi, tetapi melakukan *Deep Packet Inspection* (DPI) hingga L7 untuk mendeteksi ancaman malware di dalam muatan data.
* **Reverse Proxy / WAF:** Berfungsi sebagai perantara yang menamatkan sesi TCP/TLS, membaca konten payload HTTP/JSON secara penuh, lalu membentuk koneksi baru ke server internal.
* **Layer 7 Load Balancer:** Membuka muatan aplikasi untuk memeriksa URL path, header HTTP, atau cookie sebelum menentukan tujuan perutean server backend.

---

#### 28. Gunakan prinsip end-to-end untuk mengevaluasi penempatan fungsi pemeriksaan integritas berkas pada router, transport, atau aplikasi.

* **Di Router (L2/L3):** Tidak mencukupi; checksum Ethernet/IP hanya memeriksa eror transmisi pada tautan kabel individual dan tidak mendeteksi kerusakan bit di memori router atau bug sistem internal.
* **Di Lapisan Transport (L4):** Checksum TCP hanya 16-bit sederhana dan tidak menjamin integritas berkas saat tersimpan di disk atau buffer memori OS.
* **Di Lapisan Aplikasi (L7):** Penempatan paling tepat. Aplikasi menghitung tanda tangan digital atau *cryptographic hash* (seperti SHA-256) dari berkas asli, sehingga penerima dapat memverifikasi keutuhan berkas secara menyeluruh dari awal pembuatan hingga penyimpanan akhir.

---

#### 29. Analisis potensi retry storm ketika aplikasi, service mesh, dan client sama-sama melakukan pengulangan. Jelaskan mengapa masalah ini bersifat lintas lapisan.

* **Mekanisme Retry Storm:** Ketika layanan backend lambat, Lapisan Aplikasi (klien HTTP) melakukan retry, Service Mesh (Envoy/Istio) melakukan retry internal, dan Lapisan Transport (TCP) mengulang segmen data yang belum ter-ACK. Jika masing-masing komponen mencoba ulang 3 kali, satu permintaan gagal dapat berlipat ganda menjadi puluhan permintaan, menciptakan badai lalu lintas (*traffic storm*) yang menumbangkan server yang sedang kritis (*cascading failure*).
* **Mengapa Bersifat Lintas Lapisan:** Masalah ini muncul karena loop kendali pada Transport (TCP timeout), Lapisan Sesi/Infrastruktur (Service mesh timeout), dan Lapisan Aplikasi berjalan sendiri-sendiri tanpa sinkronisasi status. Solusinya memerlukan strategi lintas batas seperti *exponential backoff with jitter*, pembatasan kuota retry, dan pola *circuit breaker*.

---

#### 30. Susun argumen apakah materi jaringan pemula sebaiknya memakai model OSI tujuh lapisan, TCP/IP empat lapisan, atau model lima lapisan. Nyatakan tujuan pembelajaran, manfaat, dan keterbatasan pilihan Anda.

* **Pilihan Terbaik:** Model Hibrida Lima Lapisan (Physical, Data Link, Network, Transport, Application).
* **Tujuan Pembelajaran:** Membangun pemahaman komprehensif yang menjembatani transmisi perangkat keras fisik hingga pemrograman aplikasi jaringan nyata.
* **Manfaat:**
  * Memperbaiki keterbatasan model TCP/IP 4-lapisan yang menggabungkan Physical dan Data Link menjadi satu, sehingga mahasiswa pemula dapat membedakan dengan tegas peran media sinyal (L1) dan mekanisme switching/framing MAC (L2).
  * Menghilangkan kerumitan teoretis dari pemisahan lapisan Session dan Presentation pada model OSI 7-lapisan yang jarang diimplementasikan secara terisolasi pada tumpukan protokol modern.
* **Keterbatasan:** Model lima lapisan merupakan model pengajaran pedagogis dan bukan standar resmi ISO/IETF, sehingga pengajar tetap perlu mengenalkan penomoran 7 lapisan OSI agar mahasiswa tidak asing dengan terminologi sertifikasi industri (misal: CCNA).