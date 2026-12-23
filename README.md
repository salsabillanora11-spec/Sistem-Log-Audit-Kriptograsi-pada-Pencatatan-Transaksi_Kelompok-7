# Sistem-Log-Audit-Kriptograsi-pada-Pencatatan-Transaksi_Kelompok-7

Proyek ini membangun dan mengevaluasi prototipe log audit transaksi keuangan (studi kasus koperasi mahasiswa) yang tahan terhadap manipulasi (*tamper-evident*). Sistem ini menggabungkan *Hash Chain* (SHA-256), *Merkle Tree*, `HMAC-SHA256`, dan tanda tangan digital asimetris `Ed25519` untuk menjaga integritas, urutan, keaslian data, serta efisiensi verifikasi oleh auditor eksternal.

## Fitur Utama
- **Integritas Berlapis:** Mengamankan setiap entri transaksi menggunakan *serialisasi kanonis* (UTF-8), rantai hash (`SHA-256`), autentikasi `HMAC-SHA256`, dan *checkpoint* *Merkle root* per *batch* yang ditandatangani dengan `Ed25519`.
- **Tiga Skema Verifikator:** Menyediakan dan membandingkan `V-hash`, `V-hmac`, dan `V-ttd` (ditambah `V-ttd+jangkar` dengan jangkar eksternal pada eksperimen pendalaman) beserta pelaporan lokasi entri yang dimanipulasi.
- **Bukti Keanggotaan Merkle (*Inclusion Proof*):** Memungkinkan auditor memverifikasi satu entri transaksi secara spesifik dengan kompleksitas $O(\log n)$ (10 hash untuk *batch* 1.000 entri) tanpa harus memindai seluruh isi log.
- **Simulasi Serangan & Analisis Lengkap:** Menguji 7 skenario serangan dasar (`A1`–`A7`), 2 skenario pendalaman (`P1` pemotongan ekor log/*rollback* dan `P2` kebocoran kunci), menghitung *storage overhead*, serta membandingkan waktu verifikasi penuh vs bukti 1 entri.
- **Output Otomatis:** Menghasilkan berkas konfigurasi (`konfig_kelompok.json`), tabel hasil pendalaman (`hasil_pendalaman_p1.csv`, `hasil_pendalaman_p2.csv`), dan 3 grafik evaluasi (`grafik1_deteksi.png`, `grafik2_waktu.png`, `grafik3_pendalaman.png`).

## Teknologi yang Digunakan
- **Bahasa Pemrograman:** Python (dijalankan melalui Google Colab / Jupyter Notebook)
- **Library Kriptografi:** `cryptography` (`Ed25519`, `SHA-256`, `HMAC`), `hashlib`, `hmac`
- **Pengolahan Data & Visualisasi:** `pandas`, `numpy`, `matplotlib`

## Konfigurasi Eksperimen
| Parameter | Nilai |
|---|---|
| `NOMOR_KELOMPOK` | `7` |
| `seed` | `7123` |
| `n_entri` | `10000` |
| `ukuran_batch` | `1000` |
| `algoritma_ttd` | `"ed25519"` |
| `n_ukur_verifikasi` | `[1000, 10000]` |
| `mode_uji_cepat` | `False` |

## Anggota Kelompok 7
1. Salsabilla Novita Rahma — 25031554081
2. Retno Marlangen — 25031554206
3. Lathifa Arinda Febriani — 25031554209
