- **Data Link Layer (Layer 2)**
    
    - **1. Sublayer LLC (_Logical Link Control_ — Standar IEEE 802.2)**
        
        - **Posisi:** Lapisan atas Layer 2 (berbatasan langsung dengan Network Layer / Layer 3) dan diimplementasikan di **perangkat lunak (_software_ / driver OS)**.
            
        - **Tugas Utama:** Menjembatani berbagai protokol Layer 3 agar bisa melewati satu media fisik yang sama.
            
        - **Identitas di Frame:** Menyisipkan kode penanda protokol Layer 3 (_EtherType_ / SAP), misalnya informasi bahwa paket di dalamnya adalah **IPv4**, **IPv6**, atau **ARP**.
            
    - **2. Sublayer MAC (_Media Access Control_ — Standar IEEE 802.3 / 802.11)**
        
        - **Posisi:** Lapisan bawah Layer 2 (berbatasan langsung dengan Physical Layer / Layer 1) dan ditanamkan langsung pada **perangkat keras (_hardware_ NIC / kartu jaringan)**.
            
        - **Tiga Tugas Utama:**
            
            - **1. Data Encapsulation (_Framing_):** Membungkus paket Layer 3 dengan _MAC Header_ (Source & Destination MAC Address) di depan dan _Trailer_ di belakang.
                
            - **2. Error Detection (FCS):** Menghitung nilai _Frame Check Sequence_ (CRC) di bagian _trailer_ untuk mengecek keutuhan bit secara _hop-by-hop_ (langsung _silent drop_ jika frame rusak).
                
            - **3. Media Access Control (Aturan Akses Jalan):**
                
                - **Jalur Pribadi (_Dedicated_ / _Full-Duplex_):** Koneksi langsung ke port _switch_ modern (jalur kirim & terima terpisah $\rightarrow$ bebas tabrakan tanpa aturan khusus).
                    
                - **Jalur Bersama (_Shared Media_ / _Half-Duplex_):** 
                    
                    - **Contention-Based (Perebutan):** CSMA/CD (Ethernet Hub lama) & CSMA/CA (Wi-Fi / 802.11).
                        
                    - **Controlled Access (Giliran):** Token Passing (Token Ring) & Polling.
                        

**Alur Singkat saat Data Turun dari Layer 3 ke Layer 1:** Paket IP masuk ke **LLC** (ditempel label _"Ini IPv4"_) $\rightarrow$ turun ke **MAC** (ditempel alamat MAC tujuan/asal + kode cek error FCS + dicek aturan akses jalannya) $\rightarrow$ turun ke **Physical Layer** (diubah jadi sinyal listrik, cahaya, atau gelombang radio).


