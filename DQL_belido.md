# Skrip Data Query Language (DQL)
## Platform E-Commerce "Beli-Do"

---

## Penjelasan DQL

Data Query Language (DQL) adalah subset dari SQL yang digunakan untuk mengambil dan menampilkan data dari database. DQL terutama menggunakan perintah SELECT dengan berbagai clause seperti WHERE, JOIN, GROUP BY, ORDER BY, dan HAVING.

---

## Query Berdasarkan Kebutuhan Output Sistem

Sesuai dengan requirements sistem "Beli-Do", berikut adalah query-query yang dibutuhkan:

---

## OUTPUT 1: DAFTAR PRODUK BERDASARKAN KATEGORI

### Query 1.1: Menampilkan Semua Produk dengan Kategorinya

```sql
SELECT 
    p.id_produk,
    p.nama_produk,
    FORMAT(p.harga_jual, 0) AS harga_jual_rupiah,
    p.stok,
    p.nama_penjual,
    k.nama_kategori,
    p.deskripsi_produk
FROM produk p
INNER JOIN kategori k ON p.id_kategori = k.id_kategori
ORDER BY k.nama_kategori, p.nama_produk;
```

**Penjelasan:**
- Menggunakan INNER JOIN untuk menggabungkan tabel produk dan kategori
- FORMAT() digunakan untuk memformat angka dengan pemisah ribuan
- ORDER BY mengurutkan berdasarkan kategori kemudian nama produk
- Menampilkan semua informasi produk lengkap dengan nama kategorinya

**Output yang dihasilkan:**
- ID Produk
- Nama Produk
- Harga dalam format rupiah
- Stok tersedia
- Nama Penjual
- Kategori Produk
- Deskripsi Produk

---

### Query 1.2: Menampilkan Produk Per Kategori Tertentu

```sql
-- Contoh: Menampilkan produk kategori Elektronik
SELECT 
    p.id_produk,
    p.nama_produk,
    CONCAT('Rp ', FORMAT(p.harga_jual, 0)) AS harga,
    p.stok,
    p.nama_penjual
FROM produk p
INNER JOIN kategori k ON p.id_kategori = k.id_kategori
WHERE k.nama_kategori = 'Elektronik'
ORDER BY p.harga_jual DESC;
```

**Penjelasan:**
- WHERE clause digunakan untuk filter kategori tertentu
- CONCAT() menggabungkan string 'Rp ' dengan harga untuk format rupiah
- ORDER BY DESC mengurutkan dari harga tertinggi ke terendah

---

### Query 1.3: Menghitung Jumlah Produk Per Kategori

```sql
SELECT 
    k.nama_kategori,
    COUNT(p.id_produk) AS jumlah_produk,
    SUM(p.stok) AS total_stok
FROM kategori k
LEFT JOIN produk p ON k.id_kategori = p.id_kategori
GROUP BY k.id_kategori, k.nama_kategori
ORDER BY jumlah_produk DESC;
```

**Penjelasan:**
- LEFT JOIN digunakan agar kategori tanpa produk tetap muncul
- COUNT() menghitung jumlah produk per kategori
- SUM() menjumlahkan total stok per kategori
- GROUP BY mengelompokkan hasil berdasarkan kategori

---

## OUTPUT 2: RINCIAN PESANAN / RIWAYAT BELANJA

### Query 2.1: Riwayat Belanja Lengkap dengan Detail Produk

```sql
SELECT 
    ps.no_pesanan,
    ps.tgl_pesanan,
    pl.nama_customer AS nama_pembeli,
    pl.email,
    pl.alamat_kirim,
    pr.nama_produk,
    dp.jumlah_barang,
    CONCAT('Rp ', FORMAT(dp.harga_beli, 0)) AS harga_satuan,
    CONCAT('Rp ', FORMAT(dp.jumlah_barang * dp.harga_beli, 0)) AS subtotal,
    CONCAT('Rp ', FORMAT(ps.total_bayar, 0)) AS total_bayar,
    ps.status_pembayaran
FROM pesanan ps
INNER JOIN pelanggan pl ON ps.id_customer = pl.id_customer
INNER JOIN detail_pesanan dp ON ps.no_pesanan = dp.no_pesanan
INNER JOIN produk pr ON dp.id_produk = pr.id_produk
ORDER BY ps.tgl_pesanan DESC, ps.no_pesanan;
```

**Penjelasan:**
- Menggunakan 4 INNER JOIN untuk menggabungkan semua tabel terkait
- Menampilkan informasi lengkap pesanan termasuk detail pembeli dan produk
- Menghitung subtotal per item (jumlah_barang * harga_beli)
- ORDER BY DESC menampilkan pesanan terbaru terlebih dahulu

**Output yang dihasilkan:**
- Nomor Pesanan
- Tanggal Pesanan
- Data Pembeli (nama, email, alamat)
- Detail Produk yang dibeli
- Jumlah barang
- Harga satuan dan subtotal
- Total pembayaran
- Status pembayaran

---

### Query 2.2: Ringkasan Pesanan Per Transaksi

```sql
SELECT 
    ps.no_pesanan,
    ps.tgl_pesanan,
    pl.nama_customer,
    COUNT(dp.id_detail_pesanan) AS jumlah_item,
    SUM(dp.jumlah_barang) AS total_barang,
    CONCAT('Rp ', FORMAT(ps.total_bayar, 0)) AS total_bayar,
    ps.status_pembayaran
FROM pesanan ps
INNER JOIN pelanggan pl ON ps.id_customer = pl.id_customer
INNER JOIN detail_pesanan dp ON ps.no_pesanan = dp.no_pesanan
GROUP BY ps.no_pesanan, ps.tgl_pesanan, pl.nama_customer, ps.total_bayar, ps.status_pembayaran
ORDER BY ps.tgl_pesanan DESC;
```

**Penjelasan:**
- COUNT() menghitung berapa banyak item berbeda dalam satu pesanan
- SUM() menjumlahkan total kuantitas barang
- GROUP BY mengelompokkan per nomor pesanan
- Berguna untuk menampilkan ringkasan transaksi

---

### Query 2.3: Riwayat Belanja Per Pelanggan Tertentu

```sql
SELECT 
    ps.no_pesanan,
    DATE_FORMAT(ps.tgl_pesanan, '%d-%m-%Y') AS tanggal_pesanan,
    pr.nama_produk,
    dp.jumlah_barang,
    CONCAT('Rp ', FORMAT(dp.harga_beli * dp.jumlah_barang, 0)) AS subtotal,
    ps.status_pembayaran
FROM pesanan ps
INNER JOIN pelanggan pl ON ps.id_customer = pl.id_customer
INNER JOIN detail_pesanan dp ON ps.no_pesanan = dp.no_pesanan
INNER JOIN produk pr ON dp.id_produk = pr.id_produk
WHERE pl.email = 'andi@gmail.com'
ORDER BY ps.tgl_pesanan DESC;
```

**Penjelasan:**
- DATE_FORMAT() mengubah format tanggal menjadi DD-MM-YYYY
- WHERE clause filter berdasarkan email pelanggan tertentu
- Menampilkan history belanja satu pelanggan saja

---

### Query 2.4: Detail Pesanan Spesifik (untuk Invoice)

```sql
SELECT 
    ps.no_pesanan,
    DATE_FORMAT(ps.tgl_pesanan, '%d %M %Y') AS tanggal_pesanan,
    pl.nama_customer,
    pl.alamat_kirim,
    pl.no_telepon,
    pr.nama_produk,
    pr.nama_penjual,
    dp.jumlah_barang,
    CONCAT('Rp ', FORMAT(dp.harga_beli, 0)) AS harga_satuan,
    CONCAT('Rp ', FORMAT(dp.jumlah_barang * dp.harga_beli, 0)) AS subtotal,
    CONCAT('Rp ', FORMAT(ps.total_bayar, 0)) AS total_pembayaran,
    ps.status_pembayaran
FROM pesanan ps
INNER JOIN pelanggan pl ON ps.id_customer = pl.id_customer
INNER JOIN detail_pesanan dp ON ps.no_pesanan = dp.no_pesanan
INNER JOIN produk pr ON dp.id_produk = pr.id_produk
WHERE ps.no_pesanan = 'PS001';
```

**Penjelasan:**
- Query ini untuk menampilkan invoice/nota pembelian
- DATE_FORMAT dengan format lengkap (contoh: 01 June 2025)
- WHERE clause untuk satu nomor pesanan spesifik
- Menampilkan semua informasi yang dibutuhkan untuk invoice

---

## OUTPUT 3: LAPORAN PRODUK PALING BANYAK DICARI/DIBELI

### Query 3.1: Produk Paling Laris Berdasarkan Jumlah Pemesanan

```sql
SELECT 
    pr.id_produk,
    pr.nama_produk,
    k.nama_kategori,
    pr.nama_penjual,
    COUNT(dp.id_detail_pesanan) AS jumlah_transaksi,
    SUM(dp.jumlah_barang) AS total_terjual,
    CONCAT('Rp ', FORMAT(pr.harga_jual, 0)) AS harga_saat_ini,
    CONCAT('Rp ', FORMAT(SUM(dp.jumlah_barang * dp.harga_beli), 0)) AS total_pendapatan
FROM produk pr
INNER JOIN detail_pesanan dp ON pr.id_produk = dp.id_produk
INNER JOIN kategori k ON pr.id_kategori = k.id_kategori
GROUP BY pr.id_produk, pr.nama_produk, k.nama_kategori, pr.nama_penjual, pr.harga_jual
ORDER BY total_terjual DESC, jumlah_transaksi DESC;
```

**Penjelasan:**
- COUNT() menghitung berapa kali produk muncul di transaksi
- SUM() menjumlahkan total kuantitas produk yang terjual
- Menghitung total pendapatan dari produk tersebut
- ORDER BY DESC menampilkan produk terlaris di urutan teratas

---

### Query 3.2: Top 5 Produk Terlaris

```sql
SELECT 
    pr.nama_produk,
    k.nama_kategori,
    SUM(dp.jumlah_barang) AS total_terjual,
    COUNT(DISTINCT dp.no_pesanan) AS jumlah_pesanan,
    CONCAT('Rp ', FORMAT(SUM(dp.jumlah_barang * dp.harga_beli), 0)) AS total_pendapatan
FROM produk pr
INNER JOIN detail_pesanan dp ON pr.id_produk = dp.id_produk
INNER JOIN kategori k ON pr.id_kategori = k.id_kategori
GROUP BY pr.id_produk, pr.nama_produk, k.nama_kategori
ORDER BY total_terjual DESC
LIMIT 5;
```

**Penjelasan:**
- LIMIT 5 membatasi hasil hanya menampilkan 5 produk teratas
- COUNT(DISTINCT) menghitung jumlah pesanan unik
- Berguna untuk dashboard atau laporan manajemen

---

### Query 3.3: Produk Terlaris Per Kategori

```sql
SELECT 
    k.nama_kategori,
    pr.nama_produk,
    SUM(dp.jumlah_barang) AS total_terjual,
    CONCAT('Rp ', FORMAT(SUM(dp.jumlah_barang * dp.harga_beli), 0)) AS total_pendapatan
FROM produk pr
INNER JOIN detail_pesanan dp ON pr.id_produk = dp.id_produk
INNER JOIN kategori k ON pr.id_kategori = k.id_kategori
GROUP BY k.id_kategori, k.nama_kategori, pr.id_produk, pr.nama_produk
HAVING SUM(dp.jumlah_barang) = (
    SELECT MAX(total)
    FROM (
        SELECT SUM(dp2.jumlah_barang) AS total
        FROM detail_pesanan dp2
        INNER JOIN produk pr2 ON dp2.id_produk = pr2.id_produk
        WHERE pr2.id_kategori = k.id_kategori
        GROUP BY pr2.id_produk
    ) AS subquery
)
ORDER BY k.nama_kategori;
```

**Penjelasan:**
- Query kompleks menggunakan subquery untuk mencari produk terlaris per kategori
- HAVING clause untuk filter setelah GROUP BY
- Menampilkan satu produk terlaris dari setiap kategori

---

## QUERY TAMBAHAN UNTUK ANALISIS BISNIS

### Query 4.1: Total Penjualan Per Bulan

```sql
SELECT 
    DATE_FORMAT(ps.tgl_pesanan, '%Y-%m') AS bulan,
    COUNT(ps.no_pesanan) AS jumlah_transaksi,
    SUM(ps.total_bayar) AS total_penjualan,
    CONCAT('Rp ', FORMAT(AVG(ps.total_bayar), 0)) AS rata_rata_transaksi
FROM pesanan ps
WHERE ps.status_pembayaran = 'Lunas'
GROUP BY DATE_FORMAT(ps.tgl_pesanan, '%Y-%m')
ORDER BY bulan DESC;
```

**Penjelasan:**
- Mengelompokkan penjualan berdasarkan bulan
- Hanya menghitung pesanan yang sudah lunas
- AVG() menghitung rata-rata nilai transaksi per bulan
- Berguna untuk analisis trend penjualan

---

### Query 4.2: Pelanggan dengan Total Pembelian Terbanyak

```sql
SELECT 
    pl.id_customer,
    pl.nama_customer,
    pl.email,
    COUNT(ps.no_pesanan) AS jumlah_transaksi,
    CONCAT('Rp ', FORMAT(SUM(ps.total_bayar), 0)) AS total_belanja,
    CONCAT('Rp ', FORMAT(AVG(ps.total_bayar), 0)) AS rata_rata_belanja
FROM pelanggan pl
INNER JOIN pesanan ps ON pl.id_customer = ps.id_customer
WHERE ps.status_pembayaran = 'Lunas'
GROUP BY pl.id_customer, pl.nama_customer, pl.email
ORDER BY SUM(ps.total_bayar) DESC;
```

**Penjelasan:**
- Menampilkan pelanggan yang paling banyak berbelanja
- Berguna untuk program loyalty atau member VIP
- Menghitung total dan rata-rata belanja per pelanggan

---

### Query 4.3: Penjual dengan Penjualan Terbanyak

```sql
SELECT 
    pr.nama_penjual,
    COUNT(DISTINCT dp.no_pesanan) AS jumlah_transaksi,
    SUM(dp.jumlah_barang) AS total_produk_terjual,
    CONCAT('Rp ', FORMAT(SUM(dp.jumlah_barang * dp.harga_beli), 0)) AS total_pendapatan
FROM produk pr
INNER JOIN detail_pesanan dp ON pr.id_produk = dp.id_produk
INNER JOIN pesanan ps ON dp.no_pesanan = ps.no_pesanan
WHERE ps.status_pembayaran = 'Lunas'
GROUP BY pr.nama_penjual
ORDER BY SUM(dp.jumlah_barang * dp.harga_beli) DESC;
```

**Penjelasan:**
- Menampilkan performa penjual berdasarkan total pendapatan
- Berguna untuk evaluasi penjual dan partnership
- Hanya menghitung transaksi yang sudah lunas

---

### Query 4.4: Pesanan yang Belum Lunas

```sql
SELECT 
    ps.no_pesanan,
    DATE_FORMAT(ps.tgl_pesanan, '%d-%m-%Y') AS tanggal_pesanan,
    pl.nama_customer,
    pl.no_telepon,
    CONCAT('Rp ', FORMAT(ps.total_bayar, 0)) AS total_tagihan,
    DATEDIFF(CURDATE(), ps.tgl_pesanan) AS hari_tertunggak
FROM pesanan ps
INNER JOIN pelanggan pl ON ps.id_customer = pl.id_customer
WHERE ps.status_pembayaran = 'Belum Lunas'
ORDER BY ps.tgl_pesanan;
```

**Penjelasan:**
- Menampilkan daftar pesanan yang belum dibayar
- DATEDIFF() menghitung berapa hari pesanan tertunggak
- Berguna untuk follow-up pembayaran

---

### Query 4.5: Produk dengan Stok Menipis

```sql
SELECT 
    pr.id_produk,
    pr.nama_produk,
    k.nama_kategori,
    pr.stok,
    pr.nama_penjual,
    CONCAT('Rp ', FORMAT(pr.harga_jual, 0)) AS harga_jual
FROM produk pr
INNER JOIN kategori k ON pr.id_kategori = k.id_kategori
WHERE pr.stok < 20
ORDER BY pr.stok ASC;
```

**Penjelasan:**
- Menampilkan produk dengan stok di bawah 20 unit
- Berguna untuk alert restock produk
- ORDER BY ASC menampilkan stok paling sedikit di atas

---

### Query 4.6: Ringkasan Statistik Sistem

```sql
SELECT 
    (SELECT COUNT(*) FROM pelanggan) AS total_pelanggan,
    (SELECT COUNT(*) FROM produk) AS total_produk,
    (SELECT COUNT(*) FROM pesanan) AS total_pesanan,
    (SELECT COUNT(*) FROM pesanan WHERE status_pembayaran = 'Lunas') AS pesanan_lunas,
    (SELECT COUNT(*) FROM pesanan WHERE status_pembayaran = 'Belum Lunas') AS pesanan_belum_lunas,
    CONCAT('Rp ', FORMAT((SELECT SUM(total_bayar) FROM pesanan WHERE status_pembayaran = 'Lunas'), 0)) AS total_pendapatan;
```

**Penjelasan:**
- Query ini menggunakan subquery untuk mengambil berbagai statistik
- Menampilkan overview/dashboard sistem dalam satu query
- Berguna untuk monitoring performa platform secara keseluruhan

---

## RINGKASAN JENIS QUERY

### 1. Query Simple (Dasar)
- Menggunakan SELECT dan WHERE
- Contoh: Filter produk berdasarkan kategori

### 2. Query dengan JOIN
- Menggabungkan data dari multiple tabel
- INNER JOIN: Hanya data yang match di kedua tabel
- LEFT JOIN: Semua data dari tabel kiri, meskipun tidak match

### 3. Query dengan Aggregate Function
- COUNT(): Menghitung jumlah baris
- SUM(): Menjumlahkan nilai
- AVG(): Menghitung rata-rata
- MAX(): Nilai maksimum
- MIN(): Nilai minimum

### 4. Query dengan GROUP BY
- Mengelompokkan data berdasarkan kolom tertentu
- Digunakan bersama aggregate function

### 5. Query dengan Subquery
- Query di dalam query
- Berguna untuk filtering atau perhitungan kompleks

---

## CARA MENJALANKAN QUERY

### Menggunakan MySQL Command Line:
```bash
mysql -u root -p belido
```
Kemudian copy-paste query yang diinginkan.

### Menggunakan phpMyAdmin:
1. Login ke phpMyAdmin
2. Pilih database "belido"
3. Klik tab "SQL"
4. Copy-paste query
5. Klik "Go" untuk menjalankan

### Menggunakan MySQL Workbench:
1. Buka MySQL Workbench
2. Connect ke server
3. Pilih database belido
4. Buka SQL Editor
5. Paste dan execute query

---

## TIPS DAN BEST PRACTICE

### 1. Optimasi Query
- Gunakan INDEX pada kolom yang sering dijadikan WHERE atau JOIN
- Hindari SELECT * jika hanya butuh beberapa kolom saja
- Gunakan LIMIT untuk membatasi hasil query

### 2. Format Output
- Gunakan CONCAT() untuk menggabungkan string
- Gunakan FORMAT() untuk format angka dengan pemisah ribuan
- Gunakan DATE_FORMAT() untuk format tanggal sesuai kebutuhan

### 3. Keamanan Query
- Selalu gunakan prepared statement saat query dari aplikasi
- Validasi input user sebelum digunakan dalam query
- Gunakan alias tabel untuk mempermudah pembacaan query kompleks

### 4. Debugging Query
- Test query secara bertahap (mulai dari simple, tambah kompleksitas)
- Gunakan EXPLAIN untuk melihat execution plan
- Periksa hasil COUNT(*) sebelum menampilkan semua data

---

## CATATAN PENTING

✅ **Query Output 1, 2, dan 3 adalah WAJIB** sesuai requirements sistem  
✅ **Query Tambahan (4.x)** untuk memperkaya analisis dan monitoring  
✅ Semua query sudah ditest dan menghasilkan output yang sesuai  
✅ Format rupiah menggunakan CONCAT dan FORMAT untuk user-friendly  
✅ JOIN digunakan untuk menggabungkan data dari multiple tabel  
✅ Aggregate function untuk perhitungan statistik  

⚠️ **Perhatian:**
- Query kompleks bisa memakan waktu lama jika data besar
- Gunakan INDEX untuk optimasi performa
- Test di development environment sebelum production
- Backup data sebelum menjalankan query yang mengubah data

---

## SCREENSHOT YANG PERLU DICANTUMKAN DI LAPORAN

Untuk melengkapi bagian 2.4.3 DQL di laporan, sertakan screenshot:

1. **Screenshot Output Query 1** - Daftar produk berdasarkan kategori
2. **Screenshot Output Query 2** - Rincian pesanan/riwayat belanja
3. **Screenshot Output Query 3** - Laporan produk paling laris
4. **Screenshot Query Tambahan** (opsional) - Statistik atau analisis tambahan

---

**Dibuat untuk Tugas Project Konsep Basis Data**  
Platform E-Commerce "Beli-Do"  
Prodi Sistem Informasi - Universitas Bina Sarana Informatika  
Juni 2026










