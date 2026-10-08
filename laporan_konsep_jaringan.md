# LAPORAN KONSEP JARINGAN

**Nama:** Ardhinur Wahid  
**NRP:** 3125600039  
**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc  
**Program Studi:** D4 Teknik Informatika  
**Institusi:** Politeknik Elektronika Negeri Surabaya  
**Tahun:** 2026  

---

## TUGAS KONSEP JARINGAN

### 1. Mencatat tentang kabel UTP Cat 1 sampai Cat 9

| Kategori | Bandwidth Maks | Kecepatan Maks | Jarak Maks | Penggunaan |
| :--- | :--- | :--- | :--- | :--- |
| **Cat 1** | < 1 MHz | Hingga 1 Mbps | - | Jalur telepon analog tradisional (POTS/ISDN). Tidak cocok untuk transmisi data modern. |
| **Cat 2** | 4 MHz | 4 Mbps | 100 m | Jaringan Token Ring lama era 1980-an. |
| **Cat 3** | 16 MHz | 10 Mbps | 100 m | Standar awal 10BASE-T Ethernet dan sistem PABX telepon. |
| **Cat 4** | 20 MHz | 16 Mbps | 100 m | Token Ring 16 Mbps, cepat digantikan oleh Cat 5. |
| **Cat 5** | 100 MHz | 100 Mbps | 100 m | Standar Fast Ethernet (100BASE-TX). Sudah usang (*deprecated*). |
| **Cat 5e** | 100 MHz | 1 Gbps | 100 m | Minim crosstalk, mendukung Gigabit Ethernet dasar di rumah/kantor. |
| **Cat 6** | 250 MHz | 1 Gbps (10 Gbps hingga 37–55 m) | 100 m | Memiliki pemisah fisik (*spline*) antar-pasangan kawat untuk mengurangi interferensi. |
| **Cat 6a** | 500 MHz | 10 Gbps | 100 m | Mendukung kecepatan penuh 10 Gbps di sepanjang jarak standar 100 m. |
| **Cat 7** | 600 MHz | 10 Gbps (hingga 40 Gbps pada jarak pendek) | 100 m | Standar ISO/IEC (bukan TIA). Wajib berpelindung (*shielded* / S/FTP), menggunakan konektor GG45/TERA atau RJ-45 modifikasi. |
| **Cat 7a** | 1.000 MHz (1 GHz) | 10 Gbps+ | 100 m | *Augmented* Cat 7. Bandwidth lebih luas untuk multimedia/pusat data. |
| **Cat 8** | 2.000 MHz (2 GHz) | 25 Gbps / 40 Gbps | 30 m | Koneksi *switch-to-server* jarak pendek di Data Center. Wajib *shielded* (S/FTP). |
| **Cat 9** | - | - | - | Bukan standar resmi. Standar industri internasional saat ini hanya sampai Cat 8. |

> **Catatan:** Istilah UTP murni umumnya hanya sampai Cat 6. Untuk Cat 7 hingga Cat 8, konstruksi kabel wajib berpelindung (*Shielded*/STP/S-FTP) untuk meredam interferensi frekuensi tinggi.

---

### 2. Standar Wi-Fi yang ada (Cari tahu berapa a/b/g/n-nya)

| Generasi Wi-Fi | Kode IEEE 802.11 | Frekuensi Operasi | Kecepatan Maksimal Teoretis | Keterangan / Ciri Khas |
| :--- | :--- | :--- | :--- | :--- |
| **Legacy (Awal)** | 802.11 (polos) | 2.4 GHz | 2 Mbps | Standar Wi-Fi pertama (rilis 1997), sangat lambat. |
| **Wi-Fi 1** | 802.11b | 2.4 GHz | 11 Mbps | Standar pertama yang sukses diadopsi publik secara luas. |
| **Wi-Fi 2** | 802.11a | 5 GHz | 54 Mbps | Menggunakan frekuensi 5 GHz pertama kali (minim interferensi). |
| **Wi-Fi 3** | 802.11g | 2.4 GHz | 54 Mbps | Menggabungkan jangkauan luas 2.4 GHz dengan kecepatan 54 Mbps. |
| **Wi-Fi 4** | 802.11n | 2.4 GHz & 5 GHz | Hingga 600 Mbps | Mengenalkan teknologi MIMO (*multi-antena*) dan *Dual-Band*. |
| **Wi-Fi 5** | 802.11ac | 5 GHz | Hingga 6,9 Gbps (praktik ~1,3–3,5 Gbps) | Standar modern pita lebar 5 GHz untuk streaming HD & video. |
| **Wi-Fi 6 / 6E** | 802.11ax | 2.4 GHz, 5 GHz, & 6 GHz (6E) | Hingga 9,6 Gbps | Fitur OFDMA, sangat stabil meski banyak perangkat terhubung. |
| **Wi-Fi 7** | 802.11be | 2.4 GHz, 5 GHz, & 6 GHz | Hingga 46 Gbps | Fitur MLO (menggabungkan sinyal 2.4/5/6 GHz secara bersamaan). |
| **Wi-Fi 8** | 802.11bn | 2.4 GHz, 5 GHz, & 6 GHz | Hingga ~100 Gbps | Fokus utama pada *Ultra High Reliability* (kestabilan ekstrem). |

---

### 3. Mencari detail sejarah dan timeline internet

| Tahun / Periode | Peristiwa / Tonggak Sejarah | Tokoh / Lembaga Kunci | Peran & Dampak Utama |
| :--- | :--- | :--- | :--- |
| **1969** | Kelahiran ARPANET | Departemen Pertahanan AS (DARPA), Leonard Kleinrock | Jaringan komputer pertama berbasis *packet switching*. Pesan transmisi pertama yang dikirim antar-kampus (UCLA ke Stanford) adalah kata "LO" (karena sistem *crash* saat mengetik "LOGIN"). |
| **1971** | Penemuan Email & Simbol @ | Ray Tomlinson | Surat elektronik pertama berhasil dikirim melalui ARPANET; mempopulerkan simbol `@` untuk memisahkan nama pengguna (*username*) dan nama mesin komputer (*host*). |
| **1983** | Adopsi Resmi Protokol TCP/IP | Vinton Cerf & Robert Kahn | ARPANET resmi beralih dari protokol NCP ke TCP/IP pada 1 Januari 1983 (*Flag Day*). Momen ini diakui secara luas sebagai tanggal lahirnya arsitektur Internet global. |
| **1989–1991** | Penemuan World Wide Web (WWW) | Tim Berners-Lee (CERN) | Merancang bahasa HTML, protokol HTTP, alamat URL, dan *browser* pertama. Mengubah internet dari baris teks hitam-putih (*terminal/command line*) menjadi halaman visual interaktif. |
| **1995** | Komersialisasi & Era Dot-Com | Perusahaan Swasta & Publik | Larangan komersialisasi dicabut; internet terbuka penuh untuk bisnis. Lahir raksasa internet generasi awal seperti Amazon dan eBay (disusul peluncuran mesin pencari Google pada 1998). |
| **2004–2007** | Revolusi Web 2.0 & Smartphone | Mark Zuckerberg (Facebook), Steve Jobs (Apple) | Internet bergeser dari sekadar membaca (*read-only*) menjadi partisipasi interaktif pengguna (*user-generated content* / media sosial). Peluncuran iPhone (2007) membawa akses internet mobile ke saku setiap orang. |
| **2010-an – Sekarang** | Era Cloud, IoT, dan AI Terdistribusi | Industri Global | Internet bertransformasi menjadi infrastruktur raksasa yang menopang komputasi awan (*Cloud*), miliaran perangkat pintar (*Internet of Things*), jaringan seluler gigabit (5G), dan pemrosesan kecerdasan buatan (AI) secara *real-time*. |

---

### 4. Menginterpretasikan detail internet yang muncul pada Fast.com

*Hasil Pengujian:*
- **Download Speed:** `10 Mbps`
- **Upload Speed:** `27 Mbps`
- **Latensi (Tidak Dimuat / Unloaded):** `28 ms`
- **Latensi (Dimuat / Loaded):** `224 ms`
- **Klien:** `Sukolilo, ID 114.10.47.224`
- **Server:** `Singapore, SG | Tokyo, JP`
- **Volume Transfer Data Download:** `50 MB`
- **Volume Transfer Data Upload:** `120 MB`

#### Analisis Detail:

* **Download Speed**
  * **Nilai:** 10 Mbps
  * **Interpretasi & Analisis:** Kecepatan untuk mengunduh data atau menonton video. Kecepatan ini sudah cukup untuk streaming video Full HD (1080p) satu perangkat atau browsing lancar, namun tergolong pas-pasan jika dipakai mengunduh file besar atau berbagi ke banyak pengguna sekaligus.
* **Upload Speed**
  * **Nilai:** 27 Mbps
  * **Interpretasi & Analisis:** Kecepatan untuk mengirimkan data ke internet. Angka ini tergolong sangat bagus (bahkan lebih tinggi dari unduhannya), sehingga sangat memadai untuk kirim tugas, panggilan video (Zoom/Google Meet) kualitas HD, maupun *live streaming*.
* **Latensi: Tidak Dimuat (*Unloaded Latency*)**
  * **Nilai:** 28 ms
  * **Interpretasi & Analisis:** Waktu respons koneksi saat jaringan sedang kosong/santai. Nilai 28 ms masuk kategori bagus dan responsif (di bawah 50 ms), ideal untuk bermain game online maupun membuka halaman web tanpa jeda terasa.
* **Latensi: Dimuat (*Loaded Latency*)**
  * **Nilai:** 224 ms
  * **Interpretasi & Analisis:** Waktu respons koneksi saat jaringan sedang dipacu (ada proses *download/upload* berjalan). Lonjakan dari 28 ms ke 224 ms menunjukkan adanya gejala *Bufferbloat* (antrean router menumpuk). Artinya, jika ada yang sedang men-download file besar, pengguna lain akan merasakan lag atau panggilan video tersendat.
* **Klien**
  * **Nilai:** Sukolilo, ID (114.10.47.224)
  * **Interpretasi & Analisis:** Menunjukkan lokasi perangkat yang terdeteksi berada di Sukolilo, Indonesia, dengan alamat IP publik `114.10.47.224` (rentang IP milik penyedia layanan internet / ISP di Indonesia).
* **Server**
  * **Nilai:** Singapore, SG | Tokyo, JP
  * **Interpretasi & Analisis:** Menunjukkan server CDN pengujian Netflix terdekat yang merespons uji koneksi ini berada di Singapura dan Tokyo.
* **Volume Transfer Data Download**
  * **Nilai:** 50 MB
  * **Interpretasi & Analisis:** Total volume kuota/data yang diunduh dari server Fast.com untuk mengukur stabilitas dan kecepatan *download*.
* **Volume Transfer Data Upload**
  * **Nilai:** 120 MB
  * **Interpretasi & Analisis:** Total volume kuota/data yang diunggah dari perangkat ke server untuk mengukur stabilitas dan kecepatan *upload*.

---

## TUGAS BAB 1

### 1. Jelaskan pengertian jaringan komputer dengan menyebutkan empat unsur pokoknya.
Jaringan komputer adalah sistem interkoneksi antara dua atau lebih perangkat komputasi otonom yang saling terhubung untuk bertukar data dan berbagi sumber daya.

**Empat unsur pokok:**
* **Perangkat (*nodes*):** sebagai titik pemroses data.
* **Media transmisi:** sebagai jalur perambatan fisik maupun nirkabel.
* **Protokol:** sebagai aturan baku komunikasi.
* **Layanan atau data:** sebagai muatan informasi fungsional yang ditukarkan.

---

### 2. Apa yang dimaksud dengan perangkat otonom dalam definisi jaringan?
Perangkat otonom adalah sistem komputasi yang memiliki unit pemrosesan, memori, dan kendali sistem operasi mandiri. Setiap perangkat mampu mengambil keputusan dan memproses data secara independen, bukan sekadar terminal bisu yang sepenuhnya dikendalikan dan bergantung mutlak pada komputer induk.

---

### 3. Bedakan data, sinyal, dan paket.
* **Data:** Entitas informasi digital berbentuk biner (0 dan 1) yang membawa makna logis bagi aplikasi pengguna.
* **Sinyal:** Representasi fisik dari data tersebut (berupa tegangan listrik, pulsa cahaya, atau gelombang radio) agar dapat merambat melintasi media transmisi.
* **Paket:** Satuan potongan data pada lapisan jaringan yang telah dibungkus dengan header kendali, seperti alamat logis pengirim dan penerima.

---

### 4. Jelaskan perbedaan PAN, LAN, MAN, dan WAN tanpa hanya menggunakan ukuran jarak.
Perbedaan keempat jenis jaringan ini terletak pada kepemilikan, kendali administratif, dan jenis infrastrukturnya:
* **PAN (Personal Area Network):** Berfokus pada perangkat pribadi milik satu individu tanpa struktur formal.
* **LAN (Local Area Network):** Berada di bawah kendali satu otoritas privat (seperti kantor atau kampus) dengan infrastruktur berkecepatan tinggi.
* **MAN (Metropolitan Area Network):** Mengoneksikan beberapa fasilitas dalam lingkup kota dengan memanfaatkan penyedia jaringan bersama.
* **WAN (Wide Area Network):** Melintasi batas yurisdiksi kepemilikan yang beragam dan mengandalkan operator telekomunikasi publik dengan mekanisme perutean yang kompleks.

---

### 5. Apa perbedaan intranet, ekstranet, dan Internet publik?
* **Intranet:** Jaringan privat yang aksesnya tertutup dan dikhususkan hanya untuk anggota internal suatu organisasi.
* **Ekstranet:** Perluasan intranet privat yang dibuka secara terbatas, terkontrol, dan aman bagi pihak luar terpilih seperti vendor, mitra bisnis, atau pelanggan.
* **Internet Publik:** Jaringan global terbuka tanpa kepemilikan tunggal yang dapat diakses bebas oleh siapa saja di seluruh dunia.

---

### 6. Mengapa Wi-Fi tidak dapat disamakan dengan Internet?
Karena Wi-Fi hanyalah teknologi akses lokal nirkabel (spesifikasi IEEE 802.11) pada lapisan fisik dan data link untuk menghubungkan perangkat ke titik akses atau router lokal. Sementara itu, Internet adalah interkoneksi jaringan global skala dunia. Seseorang tetap dapat terhubung ke sinyal Wi-Fi lokal untuk bertukar berkas antarkomputer di ruangan yang sama meskipun router Wi-Fi tersebut tidak memiliki sambungan keluar ke Internet.

---

### 7. Jelaskan perbedaan client, server, dan peer.
* **Client:** Perangkat atau program yang berperan sebagai peminta layanan (*service requester*) kepada pihak lain.
* **Server:** Sistem yang terus aktif untuk mendengarkan, menyediakan, dan merespons permintaan sumber daya dari *client*.
* **Peer:** Simpul dalam arsitektur terdesentralisasi yang memiliki hak setara, bertindak sekaligus sebagai peminta (*client*) dan penyedia layanan (*server*) bagi node lainnya secara bersamaan.

---

### 8. Apa perbedaan bandwidth, throughput, dan goodput?
* **Bandwidth:** Kapasitas teoretis maksimum suatu jalur komunikasi dalam menyalurkan data per satuan waktu.
* **Throughput:** Kecepatan transfer data aktual yang benar-benar berhasil melintasi media tersebut dalam kondisi nyata, termasuk data aplikasi, paket rusak, dan *overhead*.
* **Goodput:** Laju data bersih muatan aplikasi (*useful payload*) yang sukses diterima sistem tujuan, di luar seluruh *overhead header* protokol jaringan dan transmisi ulang.

---

### 9. Sebutkan empat komponen nodal delay.
1. **Processing Delay ($d_{proc}$):** Waktu yang dibutuhkan prosesor router untuk memeriksa integritas header paket, memeriksa galat bit, dan menentukan rute keluaran.
2. **Queuing Delay ($d_{queue}$):** Waktu tunggu paket di antrean memori penyangga (*buffer*) router sebelum mendapatkan giliran untuk dipancarkan ke jalur keluar.
3. **Transmission Delay ($d_{trans}$):** Waktu yang dibutuhkan untuk memompa seluruh rangkaian bit paket ke dalam media transmisi ($L/R$, panjang paket dibagi kecepatan tautan).
4. **Propagation Delay ($d_{prop}$):** Waktu yang dihabiskan oleh satu bit sinyal untuk merambat secara fisik melalui media transmisi dari simpul pengirim ke simpul penerima ($d/s$, jarak fisik dibagi kecepatan rambat gelombang).

---

### 10. Mengapa Web tidak sama dengan Internet?
* **Internet:** Infrastruktur dasar jaringan global (meliputi perangkat keras fisik, kabel lintas benua, router, serta protokol perutean dan transportasi seperti IP dan TCP).
* **Web (World Wide Web):** Hanyalah salah satu bentuk layanan atau aplikasi yang berjalan di atas fondasi Internet tersebut menggunakan protokol HTTP/HTTPS untuk menyajikan dokumen hiperteks. Internet juga menopang banyak layanan independen lain di luar Web, seperti surat elektronik (SMTP/IMAP), komunikasi terminal jarak jauh (SSH), dan sistem penamaan domain (DNS).

---

### 11. Sebuah paket berukuran 1.000 byte dikirim melalui tautan 10 Mbps. Hitung transmission delay ideal paket tersebut. Jelaskan komponen delay yang belum tercakup.

**Perhitungan Transmission Delay:**
* Ukuran paket ($L$) = $1.000 \text{ byte} \times 8 = 8.000 \text{ bit}$
* Kecepatan tautan ($R$) = $10 \text{ Mbps} = 10 \times 10^6 \text{ bps} = 10.000.000 \text{ bps}$

$$d_{trans} = \frac{L}{R} = \frac{8.000 \text{ bit}}{10.000.000 \text{ bps}} = 0,0008 \text{ detik} = 0,8 \text{ ms}$$

**Komponen delay yang belum tercakup:**
* **Processing Delay ($d_{proc}$):** Waktu yang dibutuhkan router/switch untuk membaca header paket, memeriksa bit error, dan menentukan port keluaran.
* **Queuing Delay ($d_{queue}$):** Waktu tunggu paket di antrean buffer antarmuka sebelum dipancarkan ke media transmisi.
* **Propagation Delay ($d_{prop}$):** Waktu tempuh fisik sinyal merambat melintasi media dari titik pengirim ke titik penerima ($d/s$).

---

### 12. Sebuah kampus memiliki koneksi Internet 2 Gbps, tetapi pengguna di satu lantai hanya memperoleh throughput rendah. Susun sedikitnya lima hipotesis yang tidak langsung menyalahkan koneksi ISP.
1. **Interferensi dan Saturasi Sinyal Wi-Fi:** Kanal frekuensi (2.4 GHz atau 5 GHz) di lantai tersebut mengalami interferensi tinggi atau kepadatan klien (*overcrowded AP*), menurunkan laju data fisik.
2. **Degradasi Port/Kabel Uplink Switch Lantai:** Kabel UTP uplink dari switch lantai ke core switch mengalami penurunan negosiasi kecepatan (*fallback* dari 1 Gbps menjadi 100 Mbps) akibat kabel cacat atau konektor bermasalah.
3. **Pembatasan Bandwidth (QoS/Rate Limiting):** Terdapat aturan manajemen bandwidth atau per-IP QoS di router/firewall kampus yang membatasi alokasi kecepatan khusus untuk subnet lantai tersebut.
4. **Beban Resource Switch/AP Terlalu Tinggi:** Switch akses atau AP di lantai tersebut mengalami lonjakan CPU dan memori akibat *broadcast storm*, perulangan jaringan (*loop*), atau adanya perangkat terinfeksi malware/botnet.
5. **Ketidakcocokan Dupleks atau MTU (*Duplex Mismatch*):** Terjadi ketidakcocokan konfigurasi *half/full duplex* antara switch lantai dan perangkat gateway, yang memicu tingginya tabrakan (*collisions*) dan kesalahan frame.

---

### 13. Bandingkan kebutuhan jaringan untuk transfer berkas cadangan dan panggilan video. Metrik apa yang paling penting bagi masing-masing aplikasi?
* **Transfer Berkas Cadangan:**
  * Bersifat *delay-tolerant* (dapat mentolerir variasi waktu tunda) tetapi *loss-intolerant* (tidak boleh ada kehilangan data sekecil apa pun).
  * **Metrik paling penting:** *Throughput* / *Bandwidth* (kecepatan penyelesaian transfer data besar) dan *Packet Loss* = 0% (keutuhan dan integritas berkas).
* **Panggilan Video:**
  * Bersifat *real-time* dan sensitif terhadap waktu, tetapi *loss-tolerant* (mampu mentoleransi sedikit kehilangan paket audio/video tanpa memutus komunikasi).
  * **Metrik paling penting:** *Latency* (Delay) dan *Jitter* (variasi keterlambatan paket harus serendah mungkin agar suara dan video sinkron tanpa tersendat).

---

### 14. Sebuah organisasi mempunyai dua koneksi Internet dari dua operator. Keduanya melewati tiang dan jalur ducting yang sama. Evaluasi kualitas redundansinya.
Kualitas redundansinya **sangat buruk** karena memiliki *Single Point of Failure* (SPoF) pada tingkat fisik. Meskipun terdapat redundansi logis dan administratif dari dua ISP yang berbeda, pemakaian tiang dan pipa ducting yang sama membuat kedua saluran rentan terputus secara bersamaan jika terjadi insiden fisik (seperti tiang roboh, kabel tersangkut kendaraan, atau proyek galian yang memotong saluran ducting). Redundansi yang andal menuntut pemisahan jalur rute fisik secara independen (*path diversity*).

---

### 15. Jelaskan mengapa penambahan bandwidth tidak selalu mengurangi waktu akses ke server yang sangat jauh.
Komponen waktu akses ke server yang jauh secara geografis didominasi oleh *propagation delay* ($d_{prop} = d/s$), yaitu waktu rambat fisik sinyal dalam serat optik yang dibatasi oleh batas kecepatan cahaya ($\approx 200.000 \text{ km/s}$). Penambahan bandwidth hanya memperkecil waktu transmisi pemompaan data ke kabel ($d_{trans} = L/R$), tetapi tidak dapat mempercepat laju rambat sinyal melintasi ribuan kilometer kabel. Selain itu, protokol transport seperti TCP membutuhkan pertukaran konfirmasi bolak-balik yang lajunya sangat dibatasi oleh RTT (*Round-Trip Time*), bukan semata-mata besarnya pipa bandwidth.

---

### 16. Sebuah layanan tersedia 99,9% selama satu tahun. Hitung perkiraan maksimum durasi ketidaktersediaannya. Bandingkan dengan target 99,99%.

$$\text{Total waktu 1 tahun non-kabisat} = 365 \times 24 \text{ jam} = 8.760 \text{ jam} = 525.600 \text{ menit}$$

* **Target 99,9%:**
  * Toleransi *downtime* = $100\% - 99,9\% = 0,1\% = 0,001$
  * Durasi maksimum = $0,001 \times 8.760 \text{ jam} = 8,76 \text{ jam} = 8 \text{ jam } 45 \text{ menit } 36 \text{ detik}$
* **Target 99,99%:**
  * Toleransi *downtime* = $100\% - 99,99\% = 0,01\% = 0,0001$
  * Durasi maksimum = $0,0001 \times 525.600 \text{ menit} = 52,56 \text{ menit} = 52 \text{ menit } 34 \text{ detik}$

**Perbandingan:**  
Menaikkan target dari 99,9% ke 99,99% memangkas batas toleransi ketidaksediaan sistem hingga sepuluh kali lipat, dari hampir 9 jam *downtime* per tahun menjadi di bawah 1 jam (sekitar 52,5 menit).

---

### 17. Analisis kelebihan dan kelemahan client-server serta P2P untuk distribusi berkas berukuran besar kepada ribuan pengguna.
* **Client-Server:**
  * *Kelebihan:* Kontrol otorisasi, autentikasi pengguna, integritas berkas, dan monitoring performa terpusat serta mudah dikelola secara seragam.
  * *Kelemahan:* Terjadi *bottleneck* kapasitas unggah server; seiring bertambahnya ribuan pengguna secara simultan, bandwidth server terbagi habis hingga pengunduhan melambat drastis dan server menjadi titik kegagalan tunggal (*single point of failure*).
* **Peer-to-Peer (P2P):**
  * *Kelebihan:* Skalabilitas tinggi; setiap pengguna yang sedang mengunduh potongan berkas secara bersamaan bertindak sebagai pengunggah bagi pengguna lain, sehingga kapasitas agregat sistem otomatis bertambah saat pengguna bertambah.
  * *Kelemahan:* Kompleksitas koordinasi pengalamatan potongan file tinggi, sulit menjamin ketersediaan permanen, serta risiko keamanan distribusi malware atau manipulasi konten.

---

### 18. Berikan contoh ketika topologi fisik dan topologi logis pada jaringan kampus berbeda.
* **Jaringan Laboratorium Berbasis Star-Bus:** Secara fisik, seluruh komputer di laboratorium dicolokkan menggunakan kabel UTP ke satu perangkat perantara di rak server (membentuk fisik Star). Namun, secara logis sinyal diteruskan ke seluruh port sekaligus sehingga seluruh perangkat berbagi satu media transmisi dan domain tabrakan bersama.
* **Segmentasi VLAN di Gedung Kuliah:** Secara fisik, komputer dosen, staf, dan mahasiswa terhubung ke switch distribusi yang sama dengan kabel terpusat (topologi fisik Star/Tree). Namun, secara logis jaringan tersebut disekat menggunakan VLAN menjadi subnet-subnet yang terpisah secara virtual, di mana perangkat pada satu VLAN tidak dapat saling melihat broadcast dari VLAN lain tanpa melalui router Layer 3.

---

### 19. Rancang klasifikasi kebutuhan jaringan kampus untuk mahasiswa, staf administrasi, tamu, kamera pengawas, dan laboratorium riset. Jelaskan alasan segmentasi dan aturan komunikasi utamanya.

**Klasifikasi Kebutuhan & Aturan Komunikasi:**
* **Mahasiswa:** Kebutuhan lebar pita besar dan akses Internet umum.  
  *Aturan:* Diizinkan mengakses Internet dan portal akademik publik; dilarang mengakses jaringan manajemen, basis data finansial, atau subnet staf secara langsung.
* **Staf Administrasi:** Memerlukan akses ke server SIAKAD, data kepegawaian/keuangan, dan intranet.  
  *Aturan:* Akses keluar ke Internet dibatasi/difilter ketat; lalu lintas masuk dari subnet mahasiswa dan tamu diblokir penuh.
* **Tamu:** Akses Internet umum via captive portal.  
  *Aturan:* Terapkan *client isolation* dan blokir total rute menuju seluruh alamat IP privat internal kampus.
* **Kamera Pengawas:** Menuntut throughput unggah stabil dan konstan.  
  *Aturan:* Terisolasi total tanpa akses ke Internet publik, hanya diizinkan berkomunikasi ke server Network Video Recorder (NVR) dan ruang kontrol keamanan.
* **Laboratorium Riset:** Membutuhkan kapasitas transfer tinggi, latensi rendah, dan fleksibilitas port untuk eksperimen protokol.  
  *Aturan:* Ditempatkan di balik firewall tersendiri agar kegagalan uji coba atau lalu lintas eksperimen tidak meluap ke jaringan inti kampus.

**Alasan Segmentasi:**  
Mengecilkan domain siaran (*broadcast domain*), menghemat penggunaan sumber daya jaringan, serta mencegah pergerakan lateral jika salah satu perangkat (misalnya laptop mahasiswa atau perangkat IoT) terinfeksi malware.

---

### 20. Evaluasi pernyataan: "Jaringan internal tidak memerlukan enkripsi karena sudah dilindungi firewall." Gunakan prinsip kerahasiaan, integritas, dan ketersediaan.
Pernyataan tersebut keliru dan berbahaya, karena mengabaikan paradigma keamanan modern (*Zero Trust*):
* **Kerahasiaan (Confidentiality):** Firewall hanya menyaring lalu lintas perimeter batas luar. Jika jaringan internal tanpa enkripsi, penyerang yang berhasil menembus celah satu host dapat melakukan penyadapan paket (*sniffing*) untuk mencuri kata sandi, token sesi, atau data sensitif dalam bentuk teks polos.
* **Integritas (Integrity):** Tanpa enkripsi dan tanda tangan kriptografis saluran (seperti TLS), penyerang di dalam jaringan dapat melancarkan manipulasi paket (*man-in-the-middle*), mengubah isi respons sistem secara diam-diam, atau menyuntikkan data palsu antar-server.
* **Ketersediaan (Availability):** Tanpa kontrol komunikasi terenkripsi dan terotentikasi, malware internal dapat menyamar sebagai entitas sah, mengirimkan paket pembatalan/reset sesi palsu, atau mengeksploitasi antarmuka manajemen jaringan tanpa proteksi hingga memicu kelumpuhan sistem lokal.

---

### 21. Diskusikan mengapa Internet dapat berkembang tanpa otoritas teknis pusat tunggal. Jelaskan manfaat serta risikonya.
Internet menggunakan model koordinasi terdistribusi multipihak. Badan standar seperti IETF menyusun standar terbuka berbasis konsensus, ICANN mengoordinasikan alokasi nama dan nomor IP, sementara ribuan *Autonomous System* (AS) independen saling terhubung melalui protokol perutean BGP.

* **Manfaat:**
  * Mendorong inovasi bebas izin (*permissionless innovation*), di mana teknologi dan aplikasi baru dapat dikembangkan tanpa perlu birokrasi izin dari badan pusat.
  * Skalabilitas dan ketahanan tinggi; kegagalan pada satu penyedia jaringan atau simpul tertentu tidak melumpuhkan fungsi Internet global karena tidak adanya *single point of failure*.
* **Risiko:**
  * Lambatnya adopsi standar teknologi baru secara serentak karena tidak ada komando mutlak (misalnya transisi global menuju IPv6 yang membutuhkan waktu puluhan tahun).
  * Kerentanan perutean global, seperti pembajakan rute (*BGP hijacking*) atau insiden kebocoran rute (*route leak*) akibat salah konfigurasi di satu ISP yang berdampak pada jaringan di belahan dunia lain.

---

### 22. Bandingkan circuit switching dan packet switching untuk layanan suara. Jelaskan mengapa suara modern tetap dapat berjalan pada jaringan paket.
* **Perbandingan:**
  * **Circuit Switching:** Membentuk kanal transmisi fisik/frekuensi khusus yang terdedikasi sepanjang durasi panggilan; menjamin ketersediaan bandwidth penuh dan latensi konstan tanpa jitter, tetapi sangat boros karena kapasitas tetap terkunci saat terjadi jeda hening.
  * **Packet Switching:** Memecah aliran suara menjadi paket-paket kecil dan berbagi saluran bersama secara statistik; pemanfaatan kapasitas sangat efisien dan murah, namun rentan mengalami fluktuasi waktu tunda, antrean, dan kehilangan paket.
* **Mengapa Suara Modern Tetap Berjalan di Jaringan Paket:**  
  Layanan suara modern (VoIP/VoLTE) dapat berjalan andal berkat:
  1. **Mekanisme Quality of Service (QoS):** Pelabelan paket suara (misal DiffServ/DSCP) agar router memberikan prioritas antrean tertinggi dibanding trafik data biasa.
  2. **Jitter Buffer:** Memori penyangga di sisi penerima yang menahan paket sejenak guna meratakan interval kedatangan paket sebelum direkonstruksi menjadi audio utuh.
  3. **Codec Audio Cerdas:** Algoritma kompresi adaptif (seperti Opus) yang tahan terhadap kehilangan paket melalui teknik *packet loss concealment* (PLC).
  4. **Protokol Transport Ringan:** Penggunaan UDP dan RTP untuk meminimalkan delay *overhead*.

---

### 23. Ambil satu keluhan nyata atau hipotetis berupa "Internet lambat". Susun prosedur pengumpulan bukti, pengujian hipotesis, dan kriteria keberhasilan perbaikannya.
* **Kasus:** Mahasiswa di ruang perpustakaan mengeluhkan "Internet lambat saat mengakses portal perkuliahan".
* **Prosedur Pengumpulan Bukti:**
  * Wawancara waktu kejadian, cakupan pengguna (apakah hanya satu orang atau seluruh ruangan), dan media koneksi (Wi-Fi atau kabel).
  * Catat metrik teknis: jalankan uji kecepatan (*speedtest* untuk throughput, latency, dan jitter), lakukan ping bertahap (ke gateway lokal, DNS resolver, dan IP publik seperti `1.1.1.1`), serta jalankan `traceroute` untuk mendeteksi hop yang mengalami lonjakan latensi.
* **Pengujian Hipotesis:**
  * **Hipotesis 1 (Saturasi kanal Wi-Fi lokal):** Beralih dari Wi-Fi ke kabel LAN; jika performa seketika normal, masalah terletak pada kepadatan/interferensi AP Wi-Fi.
  * **Hipotesis 2 (Masalah DNS Resolver):** Akses portal langsung via alamat IP atau ganti resolver DNS ke IP publik tepercaya; jika akses lancar, server DNS lokal mengalami kelebihan beban atau salah konfigurasi.
  * **Hipotesis 3 (Kemacetan Uplink WAN):** Periksa dashboard monitoring router; jika utilisasi bandwidth uplink kampus mencapai 100%, terjadi bottleneck akibat unduhan masif atau serangan trafik.
* **Kriteria Keberhasilan:**
  * *Packet loss* ke gateway lokal dan internet kembali ke 0%.
  * Latensi RTT stabil sesuai baseline normal (<20 ms pada jaringan lokal) dengan jitter rendah.
  * Halaman portal akademik termuat secara utuh di bawah 2 detik tanpa timeout.

---

### 24. Kunjungi statistik IPv6 Google atau sumber pengukuran APNIC. Catat tanggal, definisi metrik, populasi yang diukur, dan nilai untuk Indonesia. Jelaskan mengapa angka dari dua sumber dapat berbeda.

* **Data Pengukuran:**
  * **Sumber:** APNIC Labs (IPv6 Measurement) & Google IPv6 Statistics.
  * **Tanggal:** 10 September 2026.
  * **Definisi Metrik:**
    * *Google:* Persentase pengguna yang mengakses produk Google melalui antarmuka IPv6 dibandingkan keseluruhan trafik Google.
    * *APNIC:* IPv6 Capable Rate (kemampuan perangkat dan jaringan klien mengambil aset pengujian via IPv6) dan IPv6 Preferred Rate (kecenderungan peramban memilih IPv6 dibanding IPv4 saat keduanya tersedia).
  * **Populasi:** Seluruh pengguna Internet yang terdeteksi dari alokasi IP kawasan Indonesia (Country Code ID).
  * **Nilai untuk Indonesia:** Tingkat adopsi/kemampuan IPv6 Indonesia berkisar di rentang 26% – 27%.
* **Alasan Perbedaan Angka:**  
  Metodologi dan sampel audiens keduanya berbeda:
  * Google mengukur populasi pengguna aktif layanan ekosistem Google (bergantung pada ketersediaan peering dan rute IPv6 ISP lokal langsung ke pusat data Google).
  * APNIC mengukur populasi acak secara aktif dengan menyisipkan skrip/iklan analitik terdistribusi di ribuan situs web pihak ketiga.
  * Mekanisme peramban seperti *Happy Eyeballs* (yang mendahulukan koneksi tercepat antara IPv4 dan IPv6) memengaruhi metrik apakah koneksi IPv6 benar-benar diprioritaskan saat pengujian berlangsung.

---

### 25. Buat argumen mengenai penggunaan satelit orbit rendah sebagai koneksi utama atau cadangan bagi kampus di wilayah terpencil. Nilai kinerja, biaya, ketergantungan cuaca, pengelolaan, dan keamanan.
Bagi kampus di wilayah 3T (terdepan, terluar, tertinggal), satelit orbit rendah (*Low Earth Orbit* / LEO seperti Starlink) sangat direkomendasikan sebagai koneksi utama jika jalur serat optik belum tersedia, atau sebagai koneksi cadangan prioritas tinggi jika sudah terdapat link radio terestrial:
* **Kinerja:** Memiliki latensi jauh lebih rendah (sekitar 25–50 ms) dibanding satelit GEO konvensional (~600 ms), dengan throughput unduh berkisar 100–220 Mbps yang memadai untuk perkuliahan daring dan konferensi video interaktif.
* **Biaya:** Biaya terminal dan langganan bulanan jauh lebih hemat dan efisien secara operasional dibanding biaya investasi modal (*capex*) pembangunan menara relai gelombang mikro atau penarikan kabel fiber optik ratusan kilometer.
* **Ketergantungan Cuaca:** Menghadapi potensi degradasi sinyal (*rain fade*) saat curah hujan tropis lebat atau badai pada frekuensi gelombang mikro pita Ku/Ka.
* **Pengelolaan:** Pemasangan sangat praktis (*plug-and-play* dengan antena swa-arah), tetapi administrator kampus tetap wajib memasang router manajemen untuk pembatasan kuota dan penataan antrean agar bandwidth tidak dimonopoli segelintir pengguna.
* **Keamanan:** Jalur transmisi nirkabel melintasi ruang terbuka, sehingga kampus wajib menerapkan enkripsi ujung-ke-ujung (seperti terowongan VPN IPsec atau WireGuard) dari router kampus ke jaringan pusat untuk menjamin kerahasiaan data akademik.

---

### 26. Jelaskan bagaimana otomatisasi jaringan dapat meningkatkan konsistensi sekaligus memperbesar dampak kesalahan. Usulkan kontrol teknis dan proses untuk mengurangi risiko tersebut.
* **Mekanisme:** Otomatisasi (memakai Ansible, skrip Python, atau CI/CD) meningkatkan konsistensi karena mengeliminasi galat pengetikan manual saat menyebarkan ribuan baris konfigurasi ke puluhan switch dan router secara seragam. Namun, otomatisasi memperbesar dampak kesalahan: apabila terdapat kesalahan logika kecil pada templat konfigurasi (misalnya salah sintaksis ACL atau loop rute BGP), skrip akan menyebarkan kekeliruan fatal tersebut ke seluruh perangkat jaringan dalam beberapa detik, berpotensi memicu pemadaman massal (*network-wide outage*).
* **Usulan Kontrol Teknis:**
  * **Simulasi & Validasi Pra-Penerapan:** Menguji skrip konfigurasi pada lingkungan *digital twin* atau validator logika jaringan (seperti Batfish atau GNS3/EVE-NG) sebelum disuntikkan ke perangkat produksi.
  * **Canary Deployment (Penerapan Bertahap):** Menerapkan konfigurasi otomatis ke sebagian kecil node uji (misal 5% perangkat di satu gedung) sebelum diterapkan secara bertahap ke seluruh kampus.
  * **Automated Rollback (Commit-Confirm):** Menggunakan perintah berbasis konfirmasi otomatis; jika perangkat kehilangan kontak kendali setelah perubahan diterapkan, sistem secara otomatis mengembalikan konfigurasi ke status sebelumnya (*last known good configuration*).
* **Usulan Kontrol Proses:**
  * **Penerapan Pola GitOps:** Seluruh perubahan templat konfigurasi wajib disimpan di sistem repositori kontrol versi (Git).
  * **Peer Review & Four-Eyes Principle:** Setiap perubahan kode otomasi wajib melalui mekanisme peninjauan dan persetujuan minimal oleh dua insinyur jaringan senior (*pull request approval*) sebelum otomatisasi dijalankan.