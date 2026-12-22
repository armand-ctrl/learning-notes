---
title: Cara Cepat Menghitung
tags:
  - jaringan-komputer
  - vlsm
  - subnetting
  - cheat-sheet
  - hands-on-exam
course: Jaringan Komputer
date: 2026-12-01
status: siap-ujian
---
# Cara Hitung Cepat Subnetting VLSM (Metode Block Size)

> [!abstract] Prinsip Utama
> Tidak perlu mengonversi bit ke biner satu per satu. Gunakan metode **Patokan Pangkat 2 (*Block Size*)** yang selalu diurutkan dari **kebutuhan host terbesar ke terkecil** agar blok IP tidak bertabrakan (*overlap*).

---

## 1. Tabel Patokan Kilat (Block Size)

Hafalkan baris **Ukuran Blok (*Block Size*)** karena angka tersebut langsung menentukan **kapasitas host** sekaligus **lompatan IP Network berikutnya**.

| Kebutuhan Host | Ukuran Blok (*Block Size*) | Host Valid (`Blok - 2`) | Prefix | Subnet Mask |
| :--- | :--- | :--- | :--- | :--- |
| `1` – `2` host | **4** | 2 | `/30` | `255.255.255.252` |
| `3` – `6` host | **8** | 6 | `/29` | `255.255.255.248` |
| `7` – `14` host | **16** | 14 | `/28` | `255.255.255.240` |
| `15` – `30` host | **32** | 30 | `/27` | `255.255.255.224` |
| `31` – `62` host | **64** | 62 | `/26` | `255.255.255.192` |
| `63` – `126` host | **128** | 126 | `/25` | `255.255.255.128` |

> [!tip] Rumus Kilat Subnet Mask
> Cukup kurangi angka **256** dengan **Ukuran Blok**:
> $$\text{Oktet Terakhir Mask} = 256 - \text{Block Size}$$
> - *Contoh:* Ukuran Blok **16** $\rightarrow 256 - 16 = \mathbf{240}$ (`255.255.255.240`).

---

## 2. Tiga Langkah Eksekusi di Kertas Coretan Ujian

### Langkah 1: Urutkan Terbesar ke Terkecil & Tambahkan Gateway
Selalu tambahkan **+1 alamat** pada setiap kebutuhan host klien untuk jatah **Default Gateway (Router)**.

### Langkah 2: Pilih Ukuran Blok Terkecil yang Cukup
Cocokkan total kebutuhan alamat (Host + Gateway) dengan kolom **Host Valid** (`Blok - 2`).

### Langkah 3: Lompatkan Angka Network & Tarik Batas Broadcast
1. Mulai blok pertama dari oktet terakhir **`.0`**.
2. **Network Berikutnya** = $\text{Network Saat Ini} + \text{Block Size}$.
3. **Broadcast Saat Ini** = $\text{Network Berikutnya} - 1$.
4. **Rentang IP Valid** = $(\text{Network} + 1)$ s/d $(\text{Broadcast} - 1)$.

---

## 3. Contoh Penerapan (Studi Kasus `172.16.50.0/24`)

**Kebutuhan Awal (Sudah Diurutkan):**
- **VLAN 10 (`Admin`):** 12 host + 1 gateway = **13 alamat** $\rightarrow$ pakai **Blok 16** (`/28`, mask `.240`).
- **VLAN 20 (`Finance`):** 6 host + 1 gateway = **7 alamat** $\rightarrow$ pakai **Blok 16** (`/28`, mask `.240`).
- **VLAN 30 (`HRD`):** 2 host + 1 gateway = **3 alamat** $\rightarrow$ pakai **Blok 8** (`/29`, mask `.248`).
- **VLAN 40 (`Guest_WiFi`):** 2 host + 1 gateway = **3 alamat** $\rightarrow$ pakai **Blok 8** (`/29`, mask `.248`).

| Segmen | Blok | Prefix & Mask | Network | IP Valid (Host & Gateway) | Broadcast |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **VLAN 10** | `+16` | `/28` (`.240`) | `172.16.50.0` | `.1` s/d `.14` | `172.16.50.15` |
| **VLAN 20** | `+16` | `/28` (`.240`) | `172.16.50.16` | `.17` s/d `.30` | `172.16.50.31` |
| **VLAN 30** | `+8` | `/29` (`.248`) | `172.16.50.32` | `.33` s/d `.38` | `172.16.50.39` |
| **VLAN 40** | `+8` | `/29` (`.248`) | `172.16.50.40` | `.41` s/d `.46` | `172.16.50.47` |

> [!warning] Jebakan Ujian yang Sering Terjadi
> - **Lupa menghitung Gateway:** Jika butuh 6 host, total alamat yang diperlukan adalah **7** (`6 host + 1 router`). Blok 8 (`/29`) hanya memiliki **6 alamat valid**, sehingga **tidak cukup** dan wajib naik ke **Blok 16 (`/28`)**.
> - **Menghitung dari kecil ke besar:** Menghitung Blok 8 dulu di `.0` lalu melompat ke Blok 16 di `.8` akan menyebabkan **IP Overlap** karena blok `/28` selalu kelipatan 16 (`.0`, `.16`, `.32`, dst.).


# Cara Cepat Mencari Network & Broadcast IP Address
---

tags:
  - jaringan-komputer
  - subnetting
  - network-address
  - broadcast-address
  - cheat-sheet
  - hands-on-exam
course: Jaringan Komputer
date: 2026-12-02
status: siap-ujian
---



> [!abstract] Prinsip Utama
> Gunakan metode **Kelipatan Blok (*Block Size*)** untuk menemukan alamat **Network** dan **Broadcast** dari sembarang alamat IP dan prefix/subnet mask secara instan tanpa perlu mengonversi bit ke biner.

---

## 1. Tiga Langkah Hitung Cepat

### Langkah 1: Tentukan "Oktet Menarik" & Ukuran Blok (*Block Size*)
- Lihat angka pada subnet mask yang **bukan `255` dan bukan `0`** (itulah **oktet menarik**).
- Hitung **Block Size** menggunakan rumus:
  $$\text{Block Size} = 256 - \text{Oktet Mask}$$
- Jika soal menggunakan prefix (CIDR), langsung pakai patokan kilat berikut:

| Prefix | Subnet Mask (Oktet Menarik) | Ukuran Blok (*Block Size*) |
| :--- | :--- | :--- |
| `/25` atau `/17` | `128` | **128** |
| `/26` atau `/18` | `192` | **64** |
| `/27` atau `/19` | `224` | **32** |
| `/28` atau `/20` | `240` | **16** |
| `/29` atau `/21` | `248` | **8** |
| `/30` atau `/22` | `252` | **4** |

### Langkah 2: Cari IP Network (Kelipatan Terdekat di Bawahnya)
1. Fokus pada angka di **oktet menarik** dari IP soal.
2. Cari **kelipatan dari Block Size yang paling dekat dan tidak melebihi** angka IP tersebut.
3. Oktet di sebelah kirinya disalin sama; oktet di sebelah kanannya (jika oktet menarik ada di tengah) otomatis menjadi **`0`**.

### Langkah 3: Cari IP Broadcast (Batas Tepat Sebelum Blok Berikutnya)
1. Tambahkan angka **Network** pada oktet menarik dengan $(\text{Block Size} - 1)$, atau ambil **kelipatan Block Size berikutnya lalu kurangi 1**.
2. Jika oktet menarik ada di oktet ke-3 (`/17`–`/23`), oktet ke-4 otomatis menjadi **`255`**.

---

## 2. Contoh Penerapan Langsung

> [!example] Contoh 1 — Oktet ke-4 (`172.16.50.37/29`)
> - **Oktet Menarik & Block Size:** Oktet ke-4 (`37`). Mask `/29` = `.248` $\rightarrow \text{Block Size} = 256 - 248 = \mathbf{8}$.
> - **Kelipatan 8 terdekat di bawah `37`:** $8 \times 4 = \mathbf{32}$ (karena $8 \times 5 = 40$ sudah lewat).
> - **Network IP:** **`172.16.50.32`**
> - **Broadcast IP:** $32 + 8 - 1 = \mathbf{39}$ $\rightarrow$ **`172.16.50.39`**
> - **Rentang Host Valid:** `.33` s/d `.38`

> [!example] Contoh 2 — Mask Desimal (`192.168.10.145` / `255.255.255.192`)
> - **Oktet Menarik & Block Size:** Oktet ke-4 (`145`). $\text{Block Size} = 256 - 192 = \mathbf{64}$.
> - **Kelipatan 64 terdekat di bawah `145`:** $64 \times 2 = \mathbf{128}$ (karena $64 \times 3 = 192$ sudah lewat).
> - **Network IP:** **`192.168.10.128`**
> - **Broadcast IP:** $128 + 64 - 1 = \mathbf{191}$ $\rightarrow$ **`192.168.10.191`**
> - **Rentang Host Valid:** `.129` s/d `.190`

> [!example] Contoh 3 — Oktet ke-3 (`10.20.75.100/20` / `255.255.240.0`)
> - **Oktet Menarik & Block Size:** Oktet ke-3 (`75`), karena mask `240` berada di oktet ke-3. $\text{Block Size} = 256 - 240 = \mathbf{16}$.
> - **Kelipatan 16 terdekat di bawah `75`:** $16 \times 4 = \mathbf{64}$.
> - **Network IP:** **`10.20.64.0`** *(oktet ke-4 direset menjadi `0`)*.
> - **Broadcast IP:** Oktet ke-3 menjadi $64 + 16 - 1 = \mathbf{79}$, oktet ke-4 mentok ke **`255`** $\rightarrow$ **`10.20.79.255`**.
> - **Rentang Host Valid:** `10.20.64.1` s/d `10.20.79.254`

---

## 3. Aturan Emas Pengecekan Ujian

> [!tip] Cek Cepat Angka Ganjil / Genap
> - **IP Network** pada oktet terakhir (untuk prefix `/25`–`/30`) **selalu bernilai GENAP** (`.0`, `.4`, `.8`, `.16`, `.32`, dst.).
> - **IP Broadcast** pada oktet terakhir (untuk prefix `/25`–`/30`) **selalu bernilai GANJIL** (`.3`, `.7`, `.15`, `.31`, `.39`, dst.).
> - IP Network dan IP Broadcast **tidak boleh** dipasang ke perangkat host (PC/Laptop/Router), kecuali menggunakan subnet point-to-point khusus `/31`.