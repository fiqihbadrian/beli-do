# Skrip Data Manipulation Language (DML)
## Platform E-Commerce "Beli-Do"

---

## Penjelasan DML

Data Manipulation Language (DML) adalah subset dari SQL yang digunakan untuk memanipulasi data dalam database. DML mencakup perintah INSERT (menambah data), UPDATE (mengubah data), dan DELETE (menghapus data).

---

## 1. INSERT - Menambahkan Data

### 1.1. Insert Data ke Tabel Kategori

```sql
INSERT INTO kategori (id_kategori, nama_kategori) VALUES
('K001', 'Elektronik'),
('K002', 'Fashion'),
('K003', 'Makanan'),
('K004', 'Olahraga'),
('K005', 'Buku & Alat Tulis');
```

**Penjelasan:**
- Menambahkan 5 kategori produk sebagai master data
- Kategori ini akan digunakan untuk mengelompokkan produk

---

### 1.2. Insert Data ke Tabel Pelanggan

```sql
INSERT INTO pelanggan (id_customer, nama_customer, email, password, no_telepon, alamat_kirim) VALUES
('C001', 'Andi Wijaya', 'andi@gmail.com', 'password123', '08123456789', 'Jl. Sudirman No. 10, Jakarta Pusat'),
('C002', 'Budi Santoso', 'budi@gmail.com', 'password123', '08123456788', 'Jl. Asia Afrika No. 25, Bandung'),
('C003', 'Caca Marica', 'caca@gmail.com', 'password123', '08123456787', 'Jl. Raya Darmo No. 5, Surabaya'),
('C004', 'Doni Prasetyo', 'doni@gmail.com', 'password123', '08123456786', 'Jl. Gatot Subroto No. 15, Medan'),
('C005', 'Eka Putri', 'eka@gmail.com', 'password123', '08123456785', 'Jl. Malioboro No. 20, Yogyakarta');
```

**Penjelasan:**
- Menambahkan 5 pelanggan dengan data lengkap
- Email harus unik untuk setiap pelanggan
- Password dalam praktik nyata harus di-hash (MD5, SHA, bcrypt, dll)

---

### 1.3. Insert Data ke Tabel Produk

```sql
INSERT INTO produk (id_produk, nama_produk, harga_jual, stok, nama_penjual, id_kategori, deskripsi_produk) VALUES
('P001', 'Laptop Asus ROG', '8500000.00', 10, 'Toko Maju Jaya', 'K001', 'Laptop gaming dengan spesifikasi tinggi'),
('P002', 'Mouse Logitech G502', '250000.00', 50, 'Toko Maju Jaya', 'K001', 'Mouse gaming dengan 11 tombol programmable'),
('P003', 'Kaos Polos Premium', '75000.00', 100, 'Fashion Store', 'K002', 'Kaos cotton combed 30s'),
('P004', 'Sepatu Futsal Nike', '350000.00', 30, 'Sport Center', 'K004', 'Sepatu futsal untuk lapangan indoor'),
('P005', 'Keyboard Mechanical', '450000.00', 25, 'Toko Maju Jaya', 'K001', 'Keyboard gaming dengan switch blue'),
('P006', 'Celana Jeans Denim', '200000.00', 75, 'Fashion Store', 'K002', 'Celana jeans stretch fit'),
('P007', 'Bola Sepak Adidas', '180000.00', 40, 'Sport Center', 'K004', 'Bola sepak size 5 original'),
('P008', 'Snack Chitato', '15000.00', 200, 'Toko Cemilan', 'K003', 'Keripik kentang rasa sapi panggang'),
('P009', 'Novel Laskar Pelangi', '85000.00', 60, 'Toko Buku Cerdas', 'K005', 'Novel karya Andrea Hirata'),
('P010', 'Headset Gaming', '320000.00', 35, 'Toko Maju Jaya', 'K001', 'Headset dengan surround sound 7.1');
```

**Penjelasan:**
- Menambahkan 10 produk dari berbagai kategori
- Setiap produk memiliki harga, stok, dan informasi penjual
- id_kategori harus sesuai dengan data yang ada di tabel kategori (foreign key)

---

### 1.4. Insert Data ke Tabel Pesanan

```sql
INSERT INTO pesanan (no_pesanan, tgl_pesanan, total_bayar, status_pembayaran, id_customer) VALUES
('PS001', '2025-06-01', '8500000.00', 'Lunas', 'C001'),
('PS002', '2025-06-02', '250000.00', 'Lunas', 'C002'),
('PS003', '2025-06-03', '350000.00', 'Belum Lunas', 'C003'),
('PS004', '2025-06-04', '650000.00', 'Lunas', 'C001'),
('PS005', '2025-06-05', '275000.00', 'Lunas', 'C004'),
('PS006', '2025-06-06', '200000.00', 'Belum Lunas', 'C005'),
('PS007', '2025-06-07', '500000.00', 'Lunas', 'C002'),
('PS008', '2025-06-08', '765000.00', 'Lunas', 'C003');
```

**Penjelasan:**
- Menambahkan 8 transaksi pesanan
- Status pembayaran bisa 'Lunas' atau 'Belum Lunas'
- Satu pelanggan bisa melakukan banyak pesanan (C001 punya 2 pesanan)

---

### 1.5. Insert Data ke Tabel Detail Pesanan

```sql
INSERT INTO detail_pesanan (id_detail_pesanan, no_pesanan, id_produk, jumlah_barang, harga_beli) VALUES
-- Pesanan PS001 (1 item)
('DP001', 'PS001', 'P001', 1, '8500000.00'),

-- Pesanan PS002 (1 item)
('DP002', 'PS002', 'P002', 1, '250000.00'),

-- Pesanan PS003 (1 item)
('DP003', 'PS003', 'P004', 1, '350000.00'),

-- Pesanan PS004 (2 item berbeda)
('DP004', 'PS004', 'P005', 1, '450000.00'),
('DP005', 'PS004', 'P003', 2, '75000.00'),

-- Pesanan PS005 (2 item)
('DP006', 'PS005', 'P006', 1, '200000.00'),
('DP007', 'PS005', 'P003', 1, '75000.00'),

-- Pesanan PS006 (1 item)
('DP008', 'PS006', 'P006', 1, '200000.00'),

-- Pesanan PS007 (2 item sama)
('DP009', 'PS007', 'P002', 1, '250000.00'),
('DP010', 'PS007', 'P002', 1, '250000.00'),

-- Pesanan PS008 (3 item berbeda)
('DP011', 'PS008', 'P010', 2, '320000.00'),
('DP012', 'PS008', 'P009', 1, '85000.00'),
('DP013', 'PS008', 'P008', 4, '15000.00');
```

**Penjelasan:**
- Detail pesanan berisi item-item yang dibeli dalam setiap transaksi
- Satu pesanan bisa berisi banyak produk
- harga_beli dicatat untuk menjaga history harga saat transaksi
- Total detail pesanan harus sama dengan total_bayar di tabel pesanan

---

## 2. UPDATE - Mengubah Data

### 2.1. Update Status Pembayaran

```sql
-- Mengubah status pembayaran dari Belum Lunas menjadi Lunas
UPDATE pesanan 
SET status_pembayaran = 'Lunas' 
WHERE no_pesanan = 'PS003';
```

**Penjelasan:**
- Digunakan ketika pelanggan sudah melakukan pembayaran
- WHERE clause penting untuk menentukan data yang akan diubah

---

### 2.2. Update Stok Produk

```sql
-- Mengurangi stok produk setelah terjual
UPDATE produk 
SET stok = stok - 1 
WHERE id_produk = 'P001';

-- Menambah stok produk saat restock
UPDATE produk 
SET stok = stok + 10 
WHERE id_produk = 'P002';
```

**Penjelasan:**
- Stok dikurangi setiap ada penjualan
- Stok ditambah saat ada restock dari supplier

---

### 2.3. Update Harga Produk

```sql
-- Mengubah harga jual produk
UPDATE produk 
SET harga_jual = '275000.00' 
WHERE id_produk = 'P002';

-- Update harga dengan persentase diskon
UPDATE produk 
SET harga_jual = harga_jual * 0.9 
WHERE id_kategori = 'K002';  -- Diskon 10% untuk semua produk Fashion
```

**Penjelasan:**
- Harga bisa diubah karena promo atau perubahan harga pasar
- Bisa update satu produk atau banyak produk sekaligus

---

### 2.4. Update Data Pelanggan

```sql
-- Mengubah data profil pelanggan
UPDATE pelanggan 
SET no_telepon = '08129876543', 
    alamat_kirim = 'Jl. Thamrin No. 100, Jakarta Pusat' 
WHERE id_customer = 'C001';

-- Mengubah password pelanggan
UPDATE pelanggan 
SET password = 'newpassword456' 
WHERE email = 'andi@gmail.com';
```

**Penjelasan:**
- Pelanggan bisa update profil mereka
- Bisa menggunakan id_customer atau email sebagai identifier

---

## 3. DELETE - Menghapus Data

### 3.1. Delete Detail Pesanan

```sql
-- Menghapus satu item dari detail pesanan
DELETE FROM detail_pesanan 
WHERE id_detail_pesanan = 'DP013';
```

**Penjelasan:**
- Menghapus item tertentu dari pesanan
- Biasanya dilakukan sebelum checkout atau untuk koreksi

---

### 3.2. Delete Pesanan

```sql
-- Menghapus pesanan (akan otomatis menghapus detail_pesanan karena CASCADE)
DELETE FROM pesanan 
WHERE no_pesanan = 'PS008';
```

**Penjelasan:**
- Saat pesanan dihapus, semua detail pesanan juga ikut terhapus (ON DELETE CASCADE)
- Hati-hati menggunakan perintah ini

---

### 3.3. Delete Produk dengan Kondisi

```sql
-- Menghapus produk yang tidak pernah dipesan dan stoknya 0
DELETE FROM produk 
WHERE stok = 0 
AND id_produk NOT IN (SELECT id_produk FROM detail_pesanan);
```

**Penjelasan:**
- Produk hanya bisa dihapus jika tidak ada di detail_pesanan (ON DELETE RESTRICT)
- Menggunakan subquery untuk memastikan produk belum pernah dipesan

---

### 3.4. Delete Kategori

```sql
-- Menghapus kategori yang tidak digunakan
DELETE FROM kategori 
WHERE id_kategori = 'K005' 
AND id_kategori NOT IN (SELECT id_kategori FROM produk);
```

**Penjelasan:**
- Kategori hanya bisa dihapus jika tidak ada produk yang menggunakannya
- Menggunakan subquery untuk validasi

---

### 3.5. Delete Pelanggan

```sql
-- Menghapus akun pelanggan yang tidak memiliki riwayat pesanan
DELETE FROM pelanggan 
WHERE id_customer = 'C005' 
AND id_customer NOT IN (SELECT id_customer FROM pesanan);
```

**Penjelasan:**
- Pelanggan hanya bisa dihapus jika tidak punya riwayat pesanan
- Untuk menjaga integritas data transaksi

---

## 4. Contoh DML Gabungan (Use Case)

### Use Case 1: Proses Checkout Pesanan Baru

```sql
-- Step 1: Insert pesanan baru
INSERT INTO pesanan (no_pesanan, tgl_pesanan, total_bayar, status_pembayaran, id_customer) 
VALUES ('PS009', '2025-06-09', '525000.00', 'Belum Lunas', 'C004');

-- Step 2: Insert detail pesanan
INSERT INTO detail_pesanan (id_detail_pesanan, no_pesanan, id_produk, jumlah_barang, harga_beli) VALUES
('DP014', 'PS009', 'P005', 1, '450000.00'),
('DP015', 'PS009', 'P003', 1, '75000.00');

-- Step 3: Kurangi stok produk
UPDATE produk SET stok = stok - 1 WHERE id_produk = 'P005';
UPDATE produk SET stok = stok - 1 WHERE id_produk = 'P003';
```

---

### Use Case 2: Konfirmasi Pembayaran

```sql
-- Update status pembayaran menjadi Lunas
UPDATE pesanan 
SET status_pembayaran = 'Lunas' 
WHERE no_pesanan = 'PS009';
```

---

### Use Case 3: Pembatalan Pesanan

```sql
-- Step 1: Ambil data produk yang dipesan (untuk mengembalikan stok)
SELECT id_produk, jumlah_barang 
FROM detail_pesanan 
WHERE no_pesanan = 'PS009';

-- Step 2: Kembalikan stok produk
UPDATE produk SET stok = stok + 1 WHERE id_produk = 'P005';
UPDATE produk SET stok = stok + 1 WHERE id_produk = 'P003';

-- Step 3: Hapus pesanan (detail akan terhapus otomatis karena CASCADE)
DELETE FROM pesanan WHERE no_pesanan = 'PS009';
```

---

## Cara Menjalankan Skrip DML

### Menggunakan MySQL Command Line:
```bash
mysql -u root -p belido < DML_belido.sql
```

### Menggunakan phpMyAdmin:
1. Login ke phpMyAdmin
2. Pilih database "belido"
3. Pilih tab "SQL"
4. Copy-paste skrip DML
5. Klik "Go"

---

## Catatan Penting

⚠️ **Peringatan:**
- Selalu gunakan WHERE clause pada UPDATE dan DELETE untuk menghindari perubahan/penghapusan semua data
- Lakukan backup database sebelum menjalankan perintah DELETE atau UPDATE massal
- Perhatikan foreign key constraint saat melakukan DELETE
- Gunakan transaksi (BEGIN, COMMIT, ROLLBACK) untuk operasi yang kompleks

✅ **Best Practice:**
- Validasi data sebelum INSERT
- Gunakan prepared statement untuk menghindari SQL injection
- Hash password sebelum disimpan ke database
- Buat audit trail untuk tracking perubahan data penting
- Test query di development environment sebelum production

---

**Dibuat untuk Tugas Project Konsep Basis Data**  
Platform E-Commerce "Beli-Do"  
Prodi Sistem Informasi - Universitas Bina Sarana Informatika  
Juni 2026
