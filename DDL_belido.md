# Skrip Data Definition Language (DDL)
## Platform E-Commerce "Beli-Do"

---

## Penjelasan DDL

Data Definition Language (DDL) adalah subset dari SQL yang digunakan untuk mendefinisikan dan memodifikasi struktur objek database seperti tabel, indeks, dan constraint. DDL mencakup perintah seperti CREATE, ALTER, DROP, dan TRUNCATE.

---

## Skrip Lengkap DDL Platform Beli-Do

### 1. Membuat Database

```sql
-- Membuat Database
CREATE DATABASE IF NOT EXISTS belido;
USE belido;
```

---

### 2. Tabel Kategori

Tabel ini menyimpan daftar kategori produk yang tersedia di platform.

```sql
CREATE TABLE kategori (
    id_kategori CHAR(5) NOT NULL,
    nama_kategori VARCHAR(100) NOT NULL,
    PRIMARY KEY (id_kategori)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

**Penjelasan:**
- `id_kategori`: Primary key untuk identifikasi unik kategori
- `nama_kategori`: Nama kategori produk (mis: Elektronik, Fashion)
- `ENGINE=InnoDB`: Mendukung transaksi dan foreign key constraint
- `CHARSET=utf8mb4`: Mendukung karakter Unicode lengkap termasuk emoji

---

### 3. Tabel Pelanggan (Customer)

Tabel ini menyimpan informasi akun pelanggan yang terdaftar di platform.

```sql
CREATE TABLE pelanggan (
    id_customer CHAR(5) NOT NULL,
    nama_customer VARCHAR(100) DEFAULT NULL,
    email VARCHAR(100) NOT NULL,
    password VARCHAR(255) NOT NULL,
    no_telepon VARCHAR(20) DEFAULT NULL,
    alamat_kirim VARCHAR(255) NOT NULL,
    PRIMARY KEY (id_customer),
    UNIQUE KEY uq_email (email)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

**Penjelasan:**
- `id_customer`: Primary key untuk identifikasi unik pelanggan
- `email`: Harus unik (UNIQUE constraint) untuk setiap pelanggan
- `password`: Panjang 255 karakter untuk menampung hash password
- `alamat_kirim`: Alamat pengiriman produk

---

### 4. Tabel Produk

Tabel ini menyimpan informasi produk yang dijual di platform.

```sql
CREATE TABLE produk (
    id_produk CHAR(5) NOT NULL,
    nama_produk VARCHAR(100) NOT NULL,
    harga_jual DECIMAL(12,2) NOT NULL,
    stok INT NOT NULL,
    nama_penjual VARCHAR(100) NOT NULL,
    id_kategori CHAR(5) NOT NULL,
    deskripsi_produk VARCHAR(255) DEFAULT NULL,
    PRIMARY KEY (id_produk),
    KEY fk_produk_kategori (id_kategori),
    CONSTRAINT fk_produk_kategori FOREIGN KEY (id_kategori) 
        REFERENCES kategori(id_kategori)
        ON UPDATE CASCADE
        ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

**Penjelasan:**
- `id_produk`: Primary key untuk identifikasi unik produk
- `harga_jual`: Tipe DECIMAL(12,2) untuk menyimpan harga hingga milyaran dengan 2 desimal
- `stok`: Jumlah stok produk yang tersedia
- `id_kategori`: Foreign key yang mereferensikan tabel kategori
- `ON UPDATE CASCADE`: Perubahan id_kategori akan otomatis diupdate di tabel produk
- `ON DELETE RESTRICT`: Kategori tidak bisa dihapus jika masih ada produk yang menggunakannya

---

### 5. Tabel Pesanan

Tabel ini menyimpan informasi header pesanan/transaksi pelanggan.

```sql
CREATE TABLE pesanan (
    no_pesanan CHAR(8) NOT NULL,
    tgl_pesanan DATE NOT NULL,
    total_bayar DECIMAL(12,2) NOT NULL,
    status_pembayaran VARCHAR(50) NOT NULL DEFAULT 'Belum Lunas',
    id_customer CHAR(5) NOT NULL,
    PRIMARY KEY (no_pesanan),
    KEY fk_pesanan_customer (id_customer),
    CONSTRAINT fk_pesanan_customer FOREIGN KEY (id_customer) 
        REFERENCES pelanggan(id_customer)
        ON UPDATE CASCADE
        ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

**Penjelasan:**
- `no_pesanan`: Primary key untuk identifikasi unik pesanan
- `tgl_pesanan`: Tanggal pesanan dibuat
- `total_bayar`: Total pembayaran untuk seluruh pesanan
- `status_pembayaran`: Status pembayaran (default 'Belum Lunas')
- `id_customer`: Foreign key yang mereferensikan tabel pelanggan

---

### 6. Tabel Detail Pesanan

Tabel ini menyimpan detail item/produk dalam setiap pesanan.

```sql
CREATE TABLE detail_pesanan (
    id_detail_pesanan CHAR(5) NOT NULL,
    no_pesanan CHAR(8) NOT NULL,
    id_produk CHAR(5) NOT NULL,
    jumlah_barang INT NOT NULL,
    harga_beli DECIMAL(12,2) NOT NULL,
    PRIMARY KEY (id_detail_pesanan),
    KEY fk_detail_pesanan_pesanan (no_pesanan),
    KEY fk_detail_pesanan_produk (id_produk),
    CONSTRAINT fk_detail_pesanan_pesanan FOREIGN KEY (no_pesanan) 
        REFERENCES pesanan(no_pesanan)
        ON UPDATE CASCADE
        ON DELETE CASCADE,
    CONSTRAINT fk_detail_pesanan_produk FOREIGN KEY (id_produk) 
        REFERENCES produk(id_produk)
        ON UPDATE CASCADE
        ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

**Penjelasan:**
- `id_detail_pesanan`: Primary key untuk identifikasi unik detail pesanan
- `no_pesanan`: Foreign key yang mereferensikan tabel pesanan
- `id_produk`: Foreign key yang mereferensikan tabel produk
- `jumlah_barang`: Kuantitas produk yang dipesan
- `harga_beli`: Harga beli saat transaksi (untuk menjaga history harga)
- `ON DELETE CASCADE`: Jika pesanan dihapus, detail pesanan ikut terhapus
- `ON DELETE RESTRICT`: Produk tidak bisa dihapus jika masih ada di detail pesanan

---

## Diagram Relasi Antar Tabel

```
kategori (1) ----< (N) produk
pelanggan (1) ----< (N) pesanan
pesanan (1) ----< (N) detail_pesanan
produk (1) ----< (N) detail_pesanan
```

---

## Constraint Summary

| Constraint Type | Tabel | Kolom | Referensi | On Update | On Delete |
|----------------|-------|-------|-----------|-----------|-----------|
| PRIMARY KEY | kategori | id_kategori | - | - | - |
| PRIMARY KEY | pelanggan | id_customer | - | - | - |
| UNIQUE | pelanggan | email | - | - | - |
| PRIMARY KEY | produk | id_produk | - | - | - |
| FOREIGN KEY | produk | id_kategori | kategori(id_kategori) | CASCADE | RESTRICT |
| PRIMARY KEY | pesanan | no_pesanan | - | - | - |
| FOREIGN KEY | pesanan | id_customer | pelanggan(id_customer) | CASCADE | RESTRICT |
| PRIMARY KEY | detail_pesanan | id_detail_pesanan | - | - | - |
| FOREIGN KEY | detail_pesanan | no_pesanan | pesanan(no_pesanan) | CASCADE | CASCADE |
| FOREIGN KEY | detail_pesanan | id_produk | produk(id_produk) | CASCADE | RESTRICT |

---

## Cara Menjalankan Skrip DDL

### Menggunakan MySQL Command Line:
```bash
mysql -u root -p < DDL_belido.sql
```

### Menggunakan phpMyAdmin:
1. Login ke phpMyAdmin
2. Pilih tab "SQL"
3. Copy-paste skrip DDL di atas
4. Klik "Go" untuk menjalankan

### Menggunakan MySQL Workbench:
1. Buka MySQL Workbench
2. Connect ke server MySQL
3. File → Open SQL Script
4. Pilih file DDL
5. Execute (ikon petir)

---

## Catatan Penting

✅ Urutan pembuatan tabel sangat penting karena foreign key constraint  
✅ Tabel yang direferensikan harus dibuat terlebih dahulu  
✅ Pastikan storage engine menggunakan InnoDB untuk mendukung foreign key  
✅ Gunakan charset utf8mb4 untuk kompatibilitas karakter internasional  
✅ Constraint ON DELETE dan ON UPDATE harus disesuaikan dengan business rules  

---

**Dibuat untuk Tugas Project Konsep Basis Data**  
Platform E-Commerce "Beli-Do"  
Prodi Sistem Informasi - Universitas Bina Sarana Informatika  
Juni 2026
