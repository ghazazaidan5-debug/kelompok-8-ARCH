# Proyek Perancangan Basis Data — Sistem Pembukuan Gudang (BUKUKU)
**Mata Kuliah:** Praktik Basis Data (`RPL24108`) — Pertemuan 15  
**Program Studi:** Teknologi Rekayasa Perangkat Lunak (Kelas 1-C) — Politeknik Negeri Madiun  

---

## 1. Identitas Kelompok
* **Anggota Kelompok:**
  1. **Azzam Fauzy** (264311062)
  2. **Ghaza Zaidan Al-Ghifari** (264311069)
  3. **Muhammad Zakiy Fuadiy** (264311077)
* **Objek & Proses Bisnis:** **BUKUKU** — Sistem pembukuan gudang distributor bumbu dapur untuk mencatat pembelian barang dari pabrik, pengiriman ke toko cabang, retur barang, pemantauan stok menipis, serta laporan untung-rugi.
* **DBMS Sumber:** MySQL / MariaDB (`db_bukuku`)
* **DBMS Tujuan Migrasi:** NewSQL TiDB (`db_bukuku_tidb` — Docker Cluster `1 PD + 3 TiKV + 1 TiDB`)

---

## 2. Ringkasan Proses Bisnis & Arsitektur Database
1. **Penerimaan Barang dari Pabrik (`barang_masuk` & `detail_barang_masuk`):** Mencatat nota pembelian, kuantitas, dan histori `harga_beli` terbaru untuk menambah stok gudang.
2. **Pengiriman Barang ke Toko (`barang_keluar` & `detail_barang_keluar`):** Mencatat surat jalan pengiriman, status konfirmasi, histori `harga_jual`, dan kalkulasi laporan laba.
3. **Retur & Jejak Audit (`retur` & `log_aktivitas`):** Tetap dikelola di **MySQL** (*Polyglot Persistence*) karena merupakan tabel pendukung bervolume rendah yang tidak direferensikan *Foreign Key* tabel transaksi utama.

---

## 3. Panduan Menjalankan Database & Pengujian CRUD

### A. Menjalankan DBMS Tujuan (TiDB Cluster)
1. Jalankan klaster Docker TiDB (`docker compose up -d`) hingga kontainer `pd`, `tikv1`, `tikv2`, `tikv3`, dan `tidb` berstatus *Running*.
2. Hubungkan klien SQL (**DBeaver**) ke host `127.0.0.1` port `4002` (user: `root`, password kosong).
3. Eksekusi file `target-db/ddl_dan_migrasi_tidb.sql` untuk membangun 8 tabel inti beserta data awal.

### B. Menjalankan Unjuk Kerja CRUD (`target-db/crud_final_bukuku.sql`)
* **`SELECT`:** Menampilkan data `barang` dengan filter indeks *Generated Column* `kemasan_teks = 'karung'`.
* **`INSERT`:** Menambahkan nota uji coba `'INV-FINAL-15'` pada `barang_masuk` (menghasilkan ID acak 64-bit `AUTO_RANDOM`).
* **`UPDATE`:** Memperbarui `tanggal` pada nota `'INV-FINAL-15'` menjadi `'2026-12-13'`.
* **`DELETE`:** Menghapus data uji coba `'INV-FINAL-15'` secara terkontrol agar data operasional tetap bersih.

---

## 4. Dokumentasi Lengkap
* **Lembar Kerja Praktikum & Post-Test:** Lihat [`docs/lembar_kerja_modul_15.md`](docs/lembar_kerja_modul_15.md)
* **Bukti Tangkapan Layar CRUD:** Lihat folder [`evidence/`](evidence/)
