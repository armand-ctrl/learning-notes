# Problem: Configure a Basic Switch Configuration
Solusi: Pertama lihat configure awal.
``` cisco
Switch> enable
Switch#
Switch# show running-config


```

Masuk ke configure terminal, lalu berikan nama.
```
Switch# configure terminal
Switch(config)# hostname S1
S1(config)# exit
S1#
```

Berikan password di console line (waktu login) dengan cara masuk ke config-mode lalu ke line console 0:
```
S1# configure terminal
Enter configuration commands, one per line. End with CNTL/Z.

S1(config)# line console 0
S1(config-line)# password letmein
S1(config-line)# login
S1(config-line)# exit
S1(config)# exit
%SYS-5-CONFIG_I: Configured from console by console

S1#
```
Password bisa dicek dengan cara exit ke user-EXEC mode.

> [!Q's]
> kenapa pakai login? 
> **mengaktifkan** proses pengecekan password saat ada orang yang masuk lewat kabel konsol.
> kenapa line console 0? angka lain menunjuk apa?
> **console** itu menunjuk nama lubang. karena hanya ada satu dan dimulai dari 0.

Berikan password ke privileged mode. (tanpa di enkripsi. tidak disarankan)
```
S1> enable
S1# configure terminal
S1(config)# enable password c1$c0
S1(config)# exit
%SYS-5-CONFIG_I: Configured from console by console

S1#
```

> [!NOTE]
> kedua password bisa dicek dengan:
> ```
> S1# show running-config
> ```
> 


ganti password dengan yang di enkripsi untuk password di privileged mode agar tidak plain text di "show running-config". syntax Ini akan mengganti password lama. Ini menjadi standar.
```
S1# config t
S1(config)# enable secret itsasecret
S1(config)# exit
S1#
```

> [!NOTE]
> Note: The enable secret password overrides the enable password. If both are configured on the switch, you must enter the enable secret password to enter privileged EXEC mode.
> 

lalu enkripsikan semua password.
```
S1# config t
S1(config)# service password-encryption
S1(config)# exit
```

Berikan Banner (message of the day (MOTD) banner.)
```
S1# config t
S1(config)# banner motd "This is a secure system. Authorized Access Only!"
S1(config)# exit
%SYS-5-CONFIG_I: Configured from console by console

S1#
```

Terakhir, Save and Verify Configuration Files to NVRAM.
```
S1# copy running-config startup-config
Destination filename [startup-config]?[Enter]
Building configuration...
[OK]
```


# Inter-VLAN Routing, VLSM & Wireless Security

---
title: Praktikum & Hands-On Inter-VLAN Routing (VLSM + Wireless Security)
tags:
  - jaringan-komputer
  - packet-tracer
  - vlan
  - vlsm
  - wireless-security
  - hands-on-exam
course: Jaringan Komputer
date: 2026-12-01
status: siap-ujian
---
> [!abstract] Ringkasan Topologi
> - **Network Dasar:** `192.172.137.0/24` dipecah dengan VLSM `/29` (`255.255.255.248`).
> - **Perangkat Inti:** 1x [[Cisco 2911]] (Router-on-a-Stick), 1x [[Cisco 2960]] (Switch Layer 2), 1x [[WRT300N]] (Mode Bridge/AP).
> - **Cakupan:** 5 VLAN kabel (`VLAN 10`–`50`) + 1 VLAN nirkabel (`VLAN 60` dengan `WPA2-PSK` & `MAC Filtering`).

---

## 1. Perencanaan Subnetting (VLSM `/29`)

Setiap VLAN membutuhkan minimal **2 Host + 1 Gateway Router = 3 alamat valid**. Prefix `/29` (`255.255.255.248`) menyediakan $2^3 - 2 = 6$ host valid per blok dengan kelipatan **8**.

| VLAN | Nama VLAN | Port Switch | Network | IP Host 1 | Gateway (`Router0`) | IP Host 2 | Broadcast |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **10** | `VLAN_10` | `Fa0/1 - 2` | `.0` | `.1` (`PC0`) | `.2` (`Gig0/0.10`) | `.6` (`PC1`) | `.7` |
| **20** | `VLAN_20` | `Fa0/3 - 4` | `.8` | `.9` (`PC2`) | `.10` (`Gig0/0.20`) | `.14` (`PC3`) | `.15` |
| **30** | `VLAN_30` | `Fa0/5 - 6` | `.16` | `.17` (`PC4`) | `.18` (`Gig0/0.30`) | `.22` (`PC5`) | `.23` |
| **40** | `VLAN_40` | `Fa0/7 - 8` | `.24` | `.25` (`PC6`) | `.26` (`Gig0/0.40`) | `.30` (`PC7`) | `.31` |
| **50** | `VLAN_50` | `Fa0/9 - 10` | `.32` | `.33` (`PC8`) | `.34` (`Gig0/0.50`) | `.38` (`PC9`) | `.39` |
| **60** | `VLAN_60` | `Fa0/11` (WiFi) | `.40` | `.41` (`HP0`) | `.42` (`Gig0/0.60`) | `.46` (`HP1`) | `.47` |

> [!tip] Rumus Cepat Ujian
> Semua perangkat di atas menggunakan **Subnet Mask** `255.255.255.248`. Pastikan alamat **Default Gateway** pada setiap PC/HP sama persis dengan alamat IP yang dipasang pada **Sub-interface Router** masing-masing VLAN.

---

## 2. Langkah Eksekusi Berurutan

### Tahap 1: Rangkai Topologi & Pengkabelan
- [ ] Taruh `Router 2911`, `Switch 2960`, `PC0`–`PC9`, `WRT300N`, dan `Smartphone0`–`1` di kanvas.
- [ ] Hubungkan `PC0`–`PC9` ke port `Fa0/1` sampai `Fa0/10` di `Switch0` (*Copper Straight-Through*).
- [ ] Hubungkan `Switch0` (`Gig0/1`) ke `Router0` (`Gig0/0`) untuk jalur **Trunk**.
- [ ] Hubungkan `Switch0` (`Fa0/11`) ke port **`Ethernet 1` (LAN)** pada `WRT300N`.

> [!warning] Jebakan Pengkabelan WRT300N
> **JANGAN** mencolokkan kabel dari Switch ke port **Internet (WAN)** pada `WRT300N`. Gunakan port **Ethernet 1–4 (LAN)** agar `WRT300N` bekerja sebagai *bridge/access point* murni dan tidak terblokir fitur routing/NAT bawaannya.

---

### Tahap 2: Konfigurasi `Switch0` (VLAN, Access & Trunk)

```
enable
configure terminal

! 1. Daftarkan seluruh ID & Nama VLAN
vlan 10
 name VLAN_10
vlan 20
 name VLAN_20
vlan 30
 name VLAN_30
vlan 40
 name VLAN_40
vlan 50
 name VLAN_50
vlan 60
 name VLAN_60
exit

! 2. Assign port Access sesuai koneksi kabel
interface range fa0/1 - 2
 switchport mode access
 switchport access vlan 10
interface range fa0/3 - 4
 switchport mode access
 switchport access vlan 20
interface range fa0/5 - 6
 switchport mode access
 switchport access vlan 30
interface range fa0/7 - 8
 switchport mode access
 switchport access vlan 40
interface range fa0/9 - 10
 switchport mode access
 switchport access vlan 50
interface fa0/11
 switchport mode access
 switchport access vlan 60
exit

! 3. Set port menuju Router sebagai Trunk
interface gigabitEthernet 0/1
 switchport mode trunk
exit

do write memory 
```

### Tahap 3: Konfigurasi `Router0` (Router-on-a-Stick)
```
enable
configure terminal

! 1. Hidupkan interface fisik utama (IP dikosongkan)
interface gigabitEthernet 0/0
 no shutdown
exit

! 2. Buat Sub-interface + IEEE 802.1Q + IP Gateway
interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.172.137.2 255.255.255.248

interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.172.137.10 255.255.255.248

interface gigabitEthernet 0/0.30
 encapsulation dot1Q 30
 ip address 192.172.137.18 255.255.255.248

interface gigabitEthernet 0/0.40
 encapsulation dot1Q 40
 ip address 192.172.137.26 255.255.255.248

interface gigabitEthernet 0/0.50
 encapsulation dot1Q 50
 ip address 192.172.137.34 255.255.255.248

interface gigabitEthernet 0/0.60
 encapsulation dot1Q 60
 ip address 192.172.137.42 255.255.255.248
exit

do write memory
```

### Tahap 4: Konfigurasi WiFi & Security (`WRT300N`)
1. **Matikan DHCP Server:**
    
    - Buka `WRT300N` → tab **GUI** → **Setup → Basic Setup**.
        
    - Ubah **DHCP Server** menjadi **Disable** → klik **Save Settings**.
        
2. **Setting SSID:**
    
    - Masuk menu **Wireless → Basic Wireless Settings**.
        
    - Isi **Network Name (SSID):** `WiFi_VLAN60` → klik **Save Settings**.
        
3. **Setting Security (WPA2):**
    
    - Masuk sub-menu **Wireless Security**.
        
    - Pilih **Security Mode:** `WPA2 Personal` → isi **Passphrase:** `password123` → klik **Save Settings**.
        
4. **Setting MAC Filtering (Whitelist):**
    
    - Buka tiap Smartphone → **Config → Wireless0**, catat **MAC Address** asli (format Cisco: `XXXX.XXXX.XXXX`).
        
    - Ubah format titik menjadi titik dua per 2 karakter (`XX:XX:XX:XX:XX:XX`, contoh: `0001.42A1.B2C3` → `00:01:42:A1:B2:C3`).
        
    - Di `WRT300N`, buka **Wireless → Wireless MAC Filter** → pilih **Enabled** → pilih **Permit PCs listed below to access the wireless network** → masukkan kedua MAC ke `MAC 01` dan `MAC 02` → klik **Save Settings**.
        

### Tahap 5: Konfigurasi End Devices

- **PC Kabel (`PC0`–`PC9`):** Tab **Desktop → IP Configuration → Static** → isi IP Address, Subnet Mask `255.255.255.248`, dan Default Gateway sesuai tabel VLAN.
    
- **Smartphone (`Smartphone0`–`1`):**
    
    1. Tab **Config → Wireless0** → isi **SSID** (`WiFi_VLAN60`), pilih **WPA2-PSK**, masukkan **PSK Pass Phrase** (`password123`).
        
    2. Tab **Desktop → IP Configuration → Static** → isi IP VLAN 60 (`.41` & `.46`), Mask `255.255.255.248`, Gateway `192.172.137.42`.
        

## 3. Catatan Konsep Penting

- **Kenapa bernama Sub-interface?** Karena 1 port fisik `GigabitEthernet0/0` (kecepatan 1 Gbps) dibelah secara virtual menjadi 6 loket (`0.10`–`0.60`) menggunakan 1 kabel fisik ke Switch (_Router-on-a-Stick_).
    
- **Banyak IP pada 1 Router:** Router menyimpan banyak IP address sekaligus karena setiap IP menempel pada masing-masing antarmuka/sub-interface yang melayani jaringan berbeda.
    
- **Peran `encapsulation dot1Q`:** Memberi tahu sub-interface Router untuk membungkus paket keluar dan mengupas label paket masuk berdasarkan standar **IEEE 802.1Q** saat melintasi jalur _Trunk_.
    
- **Wireless Router vs. Access Point:** `AccessPoint-PT` murni tidak memiliki menu MAC Filtering di Packet Tracer. `WRT300N` adalah perangkat gabungan (Router + Switch + AP) yang difungsikan sebagai AP dengan mematikan DHCP dan mengosongkan port WAN.
    
- **IP Privat (LAN) vs. IP Publik (WAN):** IP Privat (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) bebas digunakan kembar di berbagai LAN terpisah. Untuk mengakses internet (WAN), Router menggunakan **NAT** (_Network Address Translation_) untuk menerjemahkan IP Privat menjadi 1 IP Publik unik dari ISP.
    

## 4. Checklist Troubleshooting Ujian

- [ ] `do show vlan brief` di Switch: VLAN `10`–`60` berstatus `active` dan port `Fa0/1`–`Fa0/11` sesuai pembagian.
    
- [ ] `do show interfaces trunk` di Switch: Port `Gig0/1` berstatus `trunking` dengan protokol `802.1q`.
    
- [ ] `do show ip interface brief` di Router: `Gig0/0` dan semua sub-interface `0.10`–`0.60` berstatus `up / up`.
    
- [ ] `ping` dari `Smartphone0` (`192.172.137.41`) ke `PC0` (`192.172.137.1`) menghasilkan `Reply`.
    
- [ ] Sudah menjalankan `do write memory` di `Switch0` dan `Router0`, serta menekan `Ctrl + S` pada file `.pkt`.

# Konfigurasi Dasar Router & Interface
tags:
  - jarkom
  - cisco
  - router
  - ccna
topic: Basic Router & Interface Configuration
---



## 1. Pengamanan & Pengaturan Awal Router
Sebelum menghubungkan jaringan, router wajib diberi identitas serta perlindungan akses agar tidak sembarang orang bisa mengubah konfigurasi.

* **Penamaan Perangkat:** Mengganti nama bawaan (`Router`) untuk memudahkan identifikasi di topologi.
  ```ios
  Router(config)# hostname R1
  ```
* **Keamanan Mode Privileged EXEC:** Mengamankan akses masuk ke mode konfigurasi utama menggunakan enkripsi kuat.
  ```ios
  R1(config)# enable secret class
  ```
* **Keamanan Akses Fisik (Console):** Membatasi akses kabel konsol lokal.
  ```ios
  R1(config)# line console 0
  R1(config-line)# password cisco
  R1(config-line)# login
  ```
* **Keamanan Akses Jarak Jauh (VTY / Remote):** Mengatur jalur masuk via SSH atau Telnet untuk maksimal 5 sesi bersamaan (`0` hingga `4`).
  ```ios
  R1(config)# line vty 0 4
  R1(config-line)# password cisco
  R1(config-line)# login
  R1(config-line)# transport input ssh telnet
  ```
* **Enkripsi Seluruh Kata Sandi:** Menyembunyikan kata sandi *plaintext* (seperti pada line console dan VTY) di dalam berkas konfigurasi.
  ```ios
  R1(config)# service password-encryption
  ```
* **Pesan Peringatan Legal (MOTD):** Menampilkan peringatan hukum sebelum pengguna masuk ke sistem (menggunakan karakter pembatas seperti `#`).
  ```ios
  R1(config)# banner motd #Akses Terbatas! Hanya untuk administrator berwenang.#
  ```
* **Simpan Konfigurasi:** Menyalin konfigurasi aktif (RAM) ke penyimpanan permanen (NVRAM) agar tidak hilang saat daya mati.
  ```ios
  R1# copy running-config startup-config
  ```

---

## 2. Konfigurasi Interface Router
Secara bawaan, seluruh *port* pada router Cisco berada dalam keadaan mati (*administratively down*). Setiap jalur jaringan membutuhkan alamat IP dan aktivasi manual.

### Alur Perintah Utama
1. Masuk ke mode *interface* spesifik (misalnya `GigabitEthernet 0/0/0`).
2. Tambahkan deskripsi jalur untuk mempermudah *troubleshooting* (opsional, maksimal 240 karakter).
3. Pasang alamat IPv4 beserta *subnet mask*, dan/atau alamat IPv6 beserta *prefix*-nya.
4. Aktifkan *port* menggunakan perintah `no shutdown`.

### Contoh Penerapan (Dual-Stack IPv4 & IPv6)
* **Jalur menuju jaringan lokal (LAN):**
  ```ios
  R1(config)# interface gigabitEthernet 0/0/0
  R1(config-if)# description Jalur ke LAN Internal
  R1(config-if)# ip address 192.168.10.1 255.255.255.0
  R1(config-if)# ipv6 address 2001:db8:acad:10::1/64
  R1(config-if)# no shutdown
  R1(config-if)# exit
  ```

* **Jalur antar-router (WAN / Point-to-Point):**
  ```ios
  R1(config)# interface gigabitEthernet 0/0/1
  R1(config-if)# description Jalur ke Router R2
  R1(config-if)# ip address 209.165.200.225 255.255.255.252
  R1(config-if)# ipv6 address 2001:db8:feed:224::1/64
  R1(config-if)# no shutdown
  R1(config-if)# exit
  ```

> [!NOTE] Syarat Jalur Aktif
> Status interface hanya akan berubah menjadi **up/up** apabila kedua ujung kabel terhubung ke perangkat yang menyala dan sama-sama sudah diaktifkan (`no shutdown`).

---

## 3. Perintah Verifikasi & Troubleshooting
Gunakan perintah berikut pada mode *Privileged EXEC* (`R1#`) untuk memeriksa hasil konfigurasi:

| Perintah                            | Fungsi Utama                                                                                                   |
| :---------------------------------- | :------------------------------------------------------------------------------------------------------------- |
| `show ip interface brief`           | Menampilkan ringkasan status fisik, protokol, dan alamat IPv4 seluruh *port*. Pastikan bernilai `up` dan `up`. |
| `show ipv6 interface brief`         | Menampilkan ringkasan status *port* beserta alamat IPv6 (*link-local* & *global unicast*).                     |
| `show ip route` / `show ipv6 route` | Melihat isi tabel *routing* yang tersimpan di dalam RAM router.                                                |
| `show interfaces`                   | Menampilkan statistik lalu lintas paket secara mendalam (hanya memuat informasi alamat IPv4).                  |
| `show ip interface`                 | Menampilkan statistik khusus parameter IPv4 pada setiap *interface*.                                           |
| `show ipv6 interface`               | Menampilkan statistik khusus parameter IPv6 pada setiap *interface*.                                           |

# Memberikan port security: sticky port-security
enable 
conf t
interface fa0/3 !sesuaikan
switchport port security !nge enable port security
switchport port security mac-address sticky !belajar tentang mac address yang nempel saat ini

# Set Port speed & duplex configuration
enable 
conf t
interface fa0/7 !sesuaikan
speed 100
duplex full
# Membuat VLAN
enable
conf t
interface fe0/5
switchport access vlan 10
switchport mode access
# Setting Password
enable 
conf t 
enable secret class !untuk mode previledged
line console 0 
password netcore !untuk mode user EXEC
login
exit
exit
conf t
service password-encryption !not strong
# judul
# judul
# judul
# judul
# judul
# judul
