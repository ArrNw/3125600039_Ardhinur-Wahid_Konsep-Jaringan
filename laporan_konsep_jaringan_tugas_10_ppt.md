##### **Politeknik Elektronika Negeri Surabaya** 

**EVOLUSI PROTOKOL HTTP HTTP/0.9 HINGGA HTTP/3.0 Pergeseran TCP ke QUIC serta dampaknya pada aplikasi internet modern** 

**3125600039 - ARDHINUR WAHID D4 Teknik Informatika B** 

### **PENDAHULUAN** 

**HTTP adalah protokol lapisan aplikasi untuk komunikasi antara klien (browser) dan server. Perkembangan internet membuat kebutuhan pertukaran data semakin besar: dari dokumen sederhana menjadi multimedia dan aplikasi terdistribusi. Tujuan evolusi HTTP meningkatkan efisiensi bandwidth, mengurangi latensi, memperkuat keamanan, dan mendukung banyak komunikasi bersamaan. Fokus perubahan besar bukan hanya format pesan HTTP, tetapi juga lapisan transpor: dari TCP menuju QUIC di atas UDP.** 

### **EVOLUSI HTTP: VERSI AWAL** 

#### **HTTPHTTP/0.9 (1991)** 

#### **HTTP/1.0 (1996)** 

**HTTP/1.1 (1997)** 

- **Versi sangat sederhana • Hanya mendukung GET • Mengirim dokumen** 

- **HTML mentah** 

- **Belum memiliki header** 

- **dan status code** 

- **Koneksi ditutup setelah** 

- **dokumen selesai** 

- **Memperkenalkan HTTP Header** 

- **Ada Content-Type dan** 

- **Content-Length** 

- **Memiliki status code,** 

- **misalnya 200 dan 404** 

- **Mendukung POST dan** 

- **HEAD** 

- **Koneksi umumnya** 

- **dibuat ulang untuk setiap transaksi** 

- **Persistent Connection / Keep-Alive** 

- **Mendukung Pipelining** 

- **Chunked Transfer** 

- **Encoding** 

- **Cache Control lebih** 

- **terperinci** 

**• Masih memiliki masalah Head-of-Line Blocking di lapisan aplikasi** 





<!-- Start of picture text -->
EVOLUSI HTTP: HTTP/2 DAN HTTP/3<br><!-- End of picture text -->

#### **HTTP/2 (2015)** 

#### **HTTP/3 (2022)** 

- Menggunakan binary framing • Multiplexing: banyak stream dalam satu koneksi TCP 

   - Menggunakan QUIC di atas UDP 

   - TLS 1.3 terintegrasi dalam QUIC 

   - Stream independen pada lapisan transpor 

- HPACK untuk kompresi header 

   - Menggunakan QPACK untuk kompresi 

- Mendukung stream prioritization dan Server Push 

###### header 

   - Mendukung 1-RTT, 0-RTT untuk koneksi yang dilanjutkan, dan Connection Migration 

- Masih dapat mengalami TCP Head-of-Line Blocking ketika paket hilang 







<!-- Start of picture text -->
MENGAPA HTTP/2 MASIH MEMILIKI<br><!-- End of picture text -->





<!-- Start of picture text -->
HAMBATAN?<br><!-- End of picture text -->

**TCP Head-of-Line Blocking** HTTP/2 mengirim banyak stream melalui satu koneksi TCP. Jika satu paket TCP hilang, TCP menahan data berikutnya sampai paket yang hilang diterima ulang. Akibatnya, beberapa stream pada koneksi yang sama dapat ikut tertunda. 

#### **Ilustrasi sederhana** 

Bayangkan beberapa kendaraan berada pada satu jalur. Jika kendaraan paling depan berhenti, kendaraan di belakang ikut tertahan. Pada HTTP/2, kehilangan paket TCP dapat menghambat seluruh stream yang memakai koneksi tersebut. 





<!-- Start of picture text -->
TCP DAN QUIC: PERBEDAAN DASAR<br><!-- End of picture text -->

#### **QUIC** 

**TCP** 

- Protokol transport yang andal dan berurutan 

   - Protokol transport modern yang berjalan di atas UDP 

- Memerlukan proses TCP Three-Way Handshake 

   - Keandalan, kontrol kemacetan, dan stream dikelola oleh QUIC 

- TLS dinegosiasikan sebagai lapisan terpisah pada penggunaan HTTPS konvensional • Pada satu koneksi, kehilangan paket dapat menahan pengiriman data berikutnya 

   - TLS 1.3 terintegrasi dalam proses handshake 

   - Kehilangan paket pada satu stream tidak otomatis menghentikan stream lain 

- Digunakan oleh HTTP/0.9 sampai HTTP/2 

- Digunakan oleh HTTP/3 







<!-- Start of picture text -->
ISTILAH PENTING PADA TCP DAN QUIC<br><!-- End of picture text -->



#### **Handshake** 

#### **RTT** 

**0-RTT** 

#### **Multiplexing** 

#### **QPACK** 

#### **Connection ID** 





## 空 



<!-- Start of picture text -->
PERBANDINGAN TCP DAN QUIC<br><!-- End of picture text -->



|**Aspek**|**TCP / HTTP/2**|**QUIC / HTTP/3**|
|---|---|---|
|**Protokol dasar**|TCP|QUIC di atas UDP|
|**Keamanan**|TLS terpisah pada HTTPS|TLS 1.3 terintegrasi|
|**Multiplexing**|HTTP/2: stream di satu koneksi TCP|Stream independen di QUIC|
|**Kehilangan paket**|Dapat menahan seluruh koneksi TCP|Dampak ant stream dapat diisolasi|
|**Kompresi header**|HPACK (HTTP/2)|QPACK (HTTP/3)|
|**Mobilitas**|Terikat kombinasi IP dan port|Dibantu Connection ID|







### **PENERAPAN HTTP/3 PADA STREAMING** 

**Adaptive Bitrate Streaming menyesuaikan kualitas audio/video berdasarkan kondisi jaringan; contoh teknologi yang disebutkan adalah MPEG-DASH dan HLS.** 

**Packet Loss dapat menyebabkan jeda pemutaran (rebuffering). Stream QUIC yang independen membantu agar kehilangan paket pada satu stream tidak otomatis menghambat stream lain.** 

**Connection Migration membantu sesi streaming tetap berjalan saat perangkat berpindah dari Wi-Fi ke jaringan seluler.** 

**Playback Startup Delay dapat dikurangi melalui proses koneksi yang lebih cepat, termasuk 0-RTT ketika sesi sebelumnya dilanjutkan.** 

### **PENERAPAN HTTP/3 PADA MICROSERVICES** 

**Microservices membagi aplikasi besar menjadi layanan-layanan kecil yang saling berkomunikasi, misalnya layanan pengguna, produk, pesanan, dan pembayaran.** 

**Tail Latency adalah keterlambatan pada sebagian kecil permintaan yang sangat lambat; HTTP/3 dapat membantu mengurangi hambatan komunikasi.** 

**Multiplexing dan QPACK membantu menangani banyak komunikasi API dan mengurangi redundansi pada HTTP Header.** 

**Zero-Trust menekankan verifikasi dan perlindungan setiap komunikasi. TLS 1.3 pada QUIC mendukung enkripsi, tetapi bukan satu-satunya syarat Zero-Trust.** 





<!-- Start of picture text -->
KESIMPULAN<br><!-- End of picture text -->



- HTTP berevolusi dari protokol sederhana untuk dokumen HTML menjadi protokol yang mendukung aplikasi internet kompleks. 

- HTTP/2 memperkenalkan multiplexing, tetapi masih menggunakan TCP sehingga kehilangan paket dapat menimbulkan TCP Head-of-Line Blocking. 

- HTTP/3 menggunakan QUIC di atas UDP, mengintegrasikan TLS 1.3, dan memisahkan stream pada lapisan transport. 

- Keunggulan tersebut bermanfaat untuk streaming multimedia dan komunikasi antarlayanan pada microservices. 

- HTTP/3 dirancang untuk meningkatkan efisiensi, mengurangi latensi, memperkuat keamanan, dan mendukung mobilitas koneksi. 

# **Politeknik Elektronika Negeri Surabaya TERIMA KASIH** 

