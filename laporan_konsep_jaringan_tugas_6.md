# LAPORAN KONSEP JARINGAN

## VARIABLE LENGTH SUBNET MASKING (VLSM)

**Nama:** Ardhinur Wahid  
**NRP:** 3125600039  
**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc  
**Program Studi:** D4 Teknik Informatika  
**Institusi:** Politeknik Elektronika Negeri Surabaya  
**Tahun:** 2026  

---

## Deskripsi Masalah

Sebuah kampus memiliki alokasi jaringan dasar **`10.252.108.0/24`** yang akan dibagi untuk empat segmen dengan kebutuhan host sebagai berikut:

| Segmen | Kebutuhan Host |
| :--- | :--- |
| **Laboratorium A** | 90 host |
| **Laboratorium B** | 60 host |
| **Administrasi** | 14 host |
| **Tautan Point-to-Point** | 4 endpoint |

---

## Analisis dan Perhitungan VLSM

Untuk setiap segmen ditentukan parameter jaringan:
* IP Network
* Host Pertama (*First Usable Host*)
* Host Terakhir (*Last Usable Host*)
* Broadcast Address
* Subnet Mask (Prefix baru)
* Rentang Host Terpakai

### Tabel Hasil Perhitungan Subnetting VLSM

| Kebutuhan Segmen | Network Address | Host Range (Usable) | Broadcast Address | Prefiks | Host Terpakai |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Lab A (90 host)** | `10.252.108.0` | `10.252.108.1` – `10.252.108.126` | `10.252.108.127` | `/25` | `10.252.108.1` – `10.252.108.90` |
| **Lab B (60 host)** | `10.252.108.128` | `10.252.108.129` – `10.252.108.190` | `10.252.108.191` | `/26` | `10.252.108.129` – `10.252.108.189` |
| **Admin (14 host)** | `10.252.108.192` | `10.252.108.193` – `10.252.108.206` | `10.252.108.207` | `/28` | `10.252.108.193` – `10.252.108.206` |
| **P2P (4 endpoint)** | `10.252.108.208` | `10.252.108.209` – `10.252.108.214` | `10.252.108.215` | `/29` | `10.252.108.209` – `10.252.108.212` |

---

### Rincian Alokasi Prefix

1. **Laboratorium A (Kebutuhan: 90 host):**
   * Formula: $2^h - 2 \ge 90 \implies h = 7$ bit host ($2^7 - 2 = 126$ host).
   * Prefix: $32 - 7 = /25$ (Netmask: `255.255.255.128`).
   * Blok ukuran: $128$ alamat.

2. **Laboratorium B (Kebutuhan: 60 host):**
   * Formula: $2^h - 2 \ge 60 \implies h = 6$ bit host ($2^6 - 2 = 62$ host).
   * Prefix: $32 - 6 = /26$ (Netmask: `255.255.255.192`).
   * Blok ukuran: $64$ alamat.

3. **Administrasi (Kebutuhan: 14 host):**
   * Formula: $2^h - 2 \ge 14 \implies h = 4$ bit host ($2^4 - 2 = 14$ host).
   * Prefix: $32 - 4 = /28$ (Netmask: `255.255.255.240`).
   * Blok ukuran: $16$ alamat.

4. **Tautan Point-to-Point (Kebutuhan: 4 endpoint):**
   * Formula: $2^h - 2 \ge 4 \implies h = 3$ bit host ($2^3 - 2 = 6$ host).
   * Prefix: $32 - 3 = /29$ (Netmask: `255.255.255.248`).
   * Blok ukuran: $8$ alamat.