# LAPORAN KONSEP JARINGAN
## ANALISIS CARA KERJA TRACEROUTE DAN MEKANISME TTL

**Nama:** Ardhinur Wahid  
**NRP:** 3125600039  
**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc  
**Program Studi:** D4 Teknik Informatika  
**Institusi:** Politeknik Elektronika Negeri Surabaya  
**Tahun:** 2026  

---

## A. Tujuan Praktikum

1. Memahami mekanisme kerja perintah `traceroute` (`tracert`) dalam memetakan rute jaringan.
2. Membuktikan peran bidang *Time-to-Live* (TTL) pada header IPv4 dalam mencegah *infinite routing loop*.
3. Mengidentifikasi jenis-jenis pesan *Internet Control Message Protocol* (ICMP) yang dihasilkan selama proses penelusuran paket.
4. Mengamati adaptasi pelacakan rute pada skenario jalur langsung (*direct path*) dan jalur memutar (*indirect/redirected path*).

---

## B. Topologi dan Alokasi Pengalamatan IP

Topologi menggunakan konfigurasi segitiga dengan 3 unit Router Cisco dan 2 unit PC:

* **Topologi Segitiga:**
  * Router0 terhubung ke Router Atas (`10.10.20.0/30`)
  * Router Atas terhubung ke Router2 (`10.10.30.0/30`)
  * Router0 terhubung langsung ke Router2 (`10.10.10.0/30` - Link Bawah)
  * PC0 berada di jaringan lokal Router0 (`192.168.10.0/24`)
  * PC1 berada di jaringan lokal Router2 (`192.168.20.0/24`)

### Tabel Pengalamatan IP

| Perangkat | Port | Alamat IP | Subnet Mask | Keterangan Jalur |
| :--- | :--- | :--- | :--- | :--- |
| **PC0** | Fa0 | `192.168.10.10` | `255.255.255.0` | Gateway: `192.168.10.1` |
| **PC1** | Fa0 | `192.168.20.10` | `255.255.255.0` | Gateway: `192.168.20.1` |
| **Router0** | Fa0/0 | `192.168.10.1` | `255.255.255.0` | LAN PC0 |
| | Gig2/0 | `10.10.20.2` | `255.255.255.252` | Link Router0 $\leftrightarrow$ Router Atas |
| | Gig3/0 | `10.10.10.2` | `255.255.255.252` | Link Bawah Router0 $\leftrightarrow$ Router2 |
| **Router Atas** | Gig2/0 | `10.10.20.1` | `255.255.255.252` | Link Router Atas $\leftrightarrow$ Router0 |
| | Gig3/0 | `10.10.30.1` | `255.255.255.252` | Link Router Atas $\leftrightarrow$ Router2 |
| **Router2** | Fa0/0 | `192.168.20.1` | `255.255.255.0` | LAN PC1 |
| | Gig2/0 | `10.10.30.2` | `255.255.255.252` | Link Router2 $\leftrightarrow$ Router Atas |
| | Gig3/0 | `10.10.10.1` | `255.255.255.252` | Link Bawah Router2 $\leftrightarrow$ Router0 |

---

## C. Hasil Pengujian Traceroute

### 1. Skenario Jalur Langsung Bawah (3 Hops)

Pengujian pertama dilakukan dengan melewatkan paket langsung melalui link bawah (Router0 $\leftrightarrow$ Router2):

```text
C:\>tracert 192.168.20.10

Tracing route to 192.168.20.10 over a maximum of 30 hops:

  1     0 ms     0 ms     0 ms  192.168.10.1
  2     0 ms     0 ms     0 ms  10.10.10.1
  3     0 ms     0 ms     0 ms  192.168.20.10

Trace complete.
```

#### Analisis Alur Hop:
* **Hop 1 (`192.168.10.1`):** PC0 mengirimkan paket dengan $\text{TTL} = 1$. Sampai di Router0, nilainya dipotong menjadi 0 sehingga paket di-*drop* dan Router0 membalas dengan pesan **ICMP Time Exceeded (Type 11)**.
* **Hop 2 (`10.10.10.1`):** PC0 mengirimkan paket lagi dengan $\text{TTL} = 2$. Lolos dari Router0 ($\text{TTL} = 1$), lalu habis menjadi 0 di Router2. Router2 meng-*drop* paket dan membalas dengan **ICMP Time Exceeded (Type 11)**.
* **Hop 3 (`192.168.20.10`):** PC0 mengirimkan paket dengan $\text{TTL} = 3$. Paket berhasil menembus sampai ke perangkat tujuan (PC1) sebelum TTL habis, lalu PC1 membalas dengan **ICMP Echo Reply (Type 0)** yang menandakan pelacakan rute selesai (*Trace complete*).

---

### 2. Skenario Jalur Memutar Atas (4 Hops)

Pengujian kedua dilakukan dengan mengubah konfigurasi rute statis agar lalu lintas data melintasi Router Atas terlebih dahulu:

#### a. Pengujian Awal (Kendala Rute Balik)
```text
C:\>tracert 192.168.20.10

Tracing route to 192.168.20.10 over a maximum of 30 hops:

  1     0 ms    16 ms     0 ms  192.168.10.1
  2     0 ms     0 ms     0 ms  10.10.20.1
  3     0 ms     *        0 ms  10.10.30.2
  4     *        0 ms     *     Request timed out.

Trace complete.
```

> **Catatan:** Pada pengujian awal skenario memutar, hop 4 mengalami *Request timed out* karena rute balik pada Router2 masih terdapat entri ganda (*dual route*), sehingga paket balasan dari PC1 belum dapat kembali ke PC0 secara sempurna.

#### b. Pengujian Setelah Perbaikan Rute
Setelah tabel rute balik di Router2 diperbaiki, pelacakan rute memutar berhasil memetakan seluruh simpul secara utuh:

```text
C:\>tracert 192.168.20.10

Tracing route to 192.168.20.10 over a maximum of 30 hops:

  1     0 ms     0 ms     0 ms  192.168.10.1
  2     0 ms     0 ms     0 ms  10.10.20.1
  3     0 ms     0 ms     0 ms  10.10.30.2
  4     0 ms     0 ms     0 ms  192.168.20.10

Trace complete.
```

#### Analisis Alur Hop:
* **Hop 1 (`192.168.10.1`):** Gateway Router0 membalas dengan **ICMP Time Exceeded** saat $\text{TTL} = 1$.
* **Hop 2 (`10.10.20.1`):** Router Atas membalas dengan **ICMP Time Exceeded** saat paket $\text{TTL} = 2$ habis pada antarmukanya.
* **Hop 3 (`10.10.30.2`):** Router2 membalas dengan **ICMP Time Exceeded** saat paket $\text{TTL} = 3$ melintasi Router0, Router Atas, dan habis di Router2.
* **Hop 4 (`192.168.20.10`):** Paket $\text{TTL} = 4$ berhasil menembus ketiga router perantara dan diterima oleh host PC1, ditutup dengan balasan **ICMP Echo Reply (Type 0)** (*Trace complete*).

---

## D. Analisis dan Pembahasan

* **Manipulasi TTL Hop-by-Hop:** `traceroute` memanfaatkan kenaikan nilai TTL secara bertahap ($1, 2, 3, \dots$) untuk memaksa setiap router perantara membuang paket (*drop*) dan melaporkan keberadaannya ke pengirim melalui pesan **ICMP Time Exceeded (Type 11)**.
* **Pembedaan Peran Simpul:** Terdapat perbedaan respon antara router transit dan perangkat tujuan akhir; simpul transit menghasilkan **ICMP Type 11**, sementara perangkat tujuan akhir menghasilkan **ICMP Echo Reply (Type 0)**.
* **Representasi Jalur Fisik yang Akurat:** Perubahan konfigurasi rute statis langsung tercermin pada hasil `tracert`, dari 3 hop (jalur bawah) menjadi 4 hop (jalur memutar atas), membuktikan bahwa utilitas ini mampu membaca perubahan topologi dan jalur lalu lintas data secara dinamis dan presisi.