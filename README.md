# Sistem Manajemen Co-Working Space & Rental PC Gaming

Aplikasi desktop berbasis **Java Swing (GUI)** yang dirancang menggunakan prinsip **Pemrograman Berorientasi Objek (PBO)** dan terintegrasi dengan basis data relasional **MySQL (JDBC)** untuk mengelola operasional penyewaan fasilitas kerja dan hiburan.

---

## Identitas Kelompok

* **Kelas:** 3C — Kelompok 10
* **Tema Proyek:** Sistem Manajemen Co-Working Space & Rental PC Gaming
* **Nama Repositori:** `UAS-PBO-Java-3C-Kelompok10`

| No | Nama Lengkap | NIM |
| :--- | :--- | :--- |
| 1 | Muhammad Fauzi Akbar | 2510631250009 |
| 2 | Muh. Syafiurrahman Mubarok | 2510631250036 |
| 3 | Reyhan Andreansyah Putra Helanda | 2510631250075 |

---

## Deskripsi Singkat Aplikasi

Aplikasi **Sistem Manajemen Co-Working Space & Rental PC Gaming** membantu pengelola dalam mencatat transaksi penyewaan, memantau ketersediaan dan sisa durasi sewa fasilitas secara *real-time*, mencetak bukti transaksi (struk), serta menyusun laporan rekapitulasi pendapatan bulanan secara terstruktur.

---

## Fitur Utama

* **Autentikasi Admin:** Validasi login sebelum memasuki sistem utama menggunakan akun yang tersimpan pada tabel `tb_admin`.
* **Penerapan 4 Pilar PBO:**
  * **Abstraction & Encapsulation:** Kelas abstrak `Fasilitas` dengan atribut `private`, method *getter/setter*, serta method abstrak `hitungTarif(int jam)`.
  * **Inheritance & Polymorphism:** Subclass `PCGaming`, `MejaDesk`, dan `MeetingRoom` mewarisi kelas `Fasilitas` (`extends`) serta meng-`@Override` method `hitungTarif(int jam)` untuk kalkulasi tarif dinamis.
* **Manajemen Transaksi (CRUD):**
  * **Create:** Pencatatan transaksi penyewaan baru dengan validasi input dan perubahan status fasilitas otomatis menjadi `Disewa`.
  * **Read:** Menampilkan daftar riwayat transaksi pada komponen `JTable` serta ringkasan dan filter pendapatan per periode pada fitur **Rekap Bulanan**.
  * **Update:** Pembaruan data transaksi terpilih beserta sinkronisasi otomatis status unit fasilitas.
  * **Delete:** Penghapusan data transaksi dengan dialog konfirmasi dan pemulihan status fasilitas menjadi `Tersedia` apabila sesi sewa masih aktif.
* **Timer Durasi Real-Time & Cetak Struk:** Penghitung mundur sisa waktu sewa otomatis setiap detik serta pratinjau dan pencetakan struk transaksi (`JTextArea.print()`).

---

## Kebutuhan Sistem

* **Java Development Kit (JDK):** JDK 17 atau versi lebih baru (JDK 17+)
* **DBMS:** MySQL 8.0 / MariaDB 10.4+ (melalui XAMPP, Laragon, atau MySQL Server)
* **Driver JDBC:** MySQL Connector/J (`mysql-connector-j`)
* **IDE (Opsional):** Visual Studio Code, NetBeans, atau IntelliJ IDEA

---

## Struktur Repositori

```text
UAS-PBO-Java-3C-Kelompok10/
├── README.md                    # Dokumentasi utama repositori
├── src/                         # Kode sumber Java (Fasilitas, PCGaming, MejaDesk, MeetingRoom, MainFrame, KoneksiJava, Rekapbulanan, TestKoneksi)
├── database/                    # Skrip SQL struktur tabel dan data awal (db_coworking.sql)
├── docs/                        # Laporan akhir (.pdf) dan gambar Class Diagram UML resolusi tinggi
└── release/                     # Berkas aplikasi siap jalan (SistemCoworking.jar)
```

---

## Langkah-Langkah Menjalankan Program

### 1. Persiapan Basis Data
1. Jalankan layanan **MySQL** (melalui XAMPP, Laragon, atau service lokal).
2. Buka **phpMyAdmin** atau MySQL CLI, lalu impor berkas `database/db_coworking.sql` untuk membuat basis data `db_coworking` beserta tabel (`tb_admin`, `tb_fasilitas`, `tb_transaksi`) dan data awalnya.
3. Pastikan konfigurasi koneksi pada `src/KoneksiJava.java` sesuai dengan kredensial MySQL lokal Anda:
   ```java
   String url = "jdbc:mysql://localhost:3306/db_coworking";
   String username = "root";
   String password = "";
   ```

### 2. Menjalankan Melalui File Executable (`.jar`)
1. Buka Terminal atau Command Prompt, lalu arahkan ke direktori `release/`:
   ```bash
   cd release
   ```
2. Jalankan aplikasi dengan perintah:
   ```bash
   java -jar SistemCoworking.jar
   ```
3. Masuk pada jendela **Login Admin** menggunakan akun default berikut:
   * **Username:** `admin`
   * **Password:** `admin123`

### 3. Menjalankan Melalui Source Code (IDE)
1. Buka folder proyek di IDE Java (VS Code / NetBeans / IntelliJ IDEA) dan pastikan library `mysql-connector-j` sudah terhubung pada *Referenced Libraries / Classpath*.
2. *(Opsional)* Jalankan `TestKoneksi.java` terlebih dahulu untuk memastikan pesan `Koneksi Database Berhasil!` muncul di konsol.
3. Jalankan kelas utama `MainFrame.java`, lalu login menggunakan akun default di atas.
