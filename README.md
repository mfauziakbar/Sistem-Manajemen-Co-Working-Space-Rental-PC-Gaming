    SISTEM MANAJEMEN CO-WORKING SPACE & RENTAL PC GAMING

Aplikasi desktop berbasis Java Swing (GUI) yang dirancang menggunakan prinsip Pemrograman Berorientasi Objek (PBO)
dan terintegrasi dengan basis data relasional MySQL (JDBC).



Dibuat oleh Kelompok 10 kelas 3C

    Muhammad Fauzi Akbar (2510631250009) 

    Muh. Syafiurrahman Mubarok (2510631250036) 

    Reyhan Andreansyah Putra Helanda (2510631250075)



Tema Proyek: Sistem Manajemen Co-Working Space & Rental PC Gaming
Repositori: UAS-PBO-Java-3C-Kelompok 10

Deskripsi Singkat AplikasiAplikasi Sistem Manajemen Co-Working Space & Rental PC Gaming membantu pengelola dalam 
mencatat, memantau, dan melaporkan transaksi penyewaan berbagai fasilitas kerja dan hiburan (seperti PC Gaming, Meja Desk, dan Ruang Meeting)



Fitur Utama

Autentikasi Admin: 

Halaman login sebelum masuk ke sistem utama menggunakan data akun pada tabel tb_admin.



Penerapan 4 Pilar PBO:
  
    Abstraction & Encapsulation: Kelas abstrak Fasilitas dengan atribut private, getter/setter, serta method abstrak hitungTarif(int jam)
  
    Inheritance & Polymorphism: Subclass PCGaming, MejaDesk, dan MeetingRoom mewarisi Fasilitas serta meng-override method hitungTarif(int jam) untuk kalkulasi tarif dinamis.



Manajemen Transaksi (CRUD):

    Create: Pemesanan fasilitas baru dengan validasi input dan perubahan status fasilitas otomatis menjadi Disewa.
  
    Read: Menampilkan daftar riwayat transaksi pada JTable dan ringkasan pendapatan pada fitur Rekap Bulanan.
  
    Update: Pembaruan data transaksi yang dipilih beserta sinkronisasi status fasilitas.
  
    Delete: Penghapusan data transaksi dengan dialog konfirmasi dan pemulihan status fasilitas apabila sesi masih aktif.



Timer Durasi Real-Time & Cetak Struk:

  Hitung mundur sisa durasi sewa otomatis setiap detik serta fitur pratinjau/cetak bukti transaksi (JTextArea.print()).



Kebutuhan Sistem
  
    Java Development Kit (JDK): JDK 17 atau versi lebih baru (JDK 17+)
  
    DBMS: MySQL 8.0 / MariaDB 10.4+ (dapat menggunakan XAMPP / Laragon / MySQL Server)
  
    Driver JDBC: mysql-connector-j (MySQL Connector/J)
  
    IDE (Opsional): Visual Studio Code atau IDE yang lain


  
Struktur RepositoriUAS-PBO-Java-3C-Kelompok10/

├── README.md                # Dokumentasi utama repositori

├── src/                     # Kode sumber Java (MainFrame, Fasilitas, PCGaming, MejaDesk, MeetingRoom, KoneksiJava, Rekapbulanan, TestKoneksi)

├── database/                # Skrip SQL struktur tabel dan data awal (db_coworking.sql)

├── docs/                    # Laporan akhir (.pdf) dan gambar Class Diagram UML resolusi tinggi

└── release/                 # File executable (.jar) beserta library pendukung


Langkah-Langkah Menjalankan Program
1. Persiapan Basis Data

   Jalankan layanan MySQL (melalui XAMPP, Laragon, atau service lokal).

   Buka phpMyAdmin atau MySQL CLI, lalu buat basis data baru bernama db_coworking.

   Impor file skrip SQL yang berada di dalam folder /database untuk membuat tabel tb_admin, tb_fasilitas, dan tb_transaksi beserta data awalnya.

   Pastikan konfigurasi koneksi pada src/KoneksiJava.java sudah sesuai dengan kredensial MySQL lokal Anda:

       String url = "jdbc:mysql://localhost:3306/db_coworking";
       String username = "root";
       String password = "";
   
3. Menjalankan Melalui File Executable (.jar)

   Pastikan seluruh library pendukung (seperti mysql-connector-j.jar) berada pada folder yang sesuai di dalam /release

   (atau sudah terpaket di dalam Runnable JAR).

   Buka Terminal / Command Prompt, arahkan ke direktori /release, lalu jalankan perintah:

       java -jar NamaAplikasi.jar
   
5. Menjalankan Melalui Source Code (Kompilasi Manual / IDE)

   Buka proyek di IDE Java (NetBeans / IntelliJ IDEA / VS Code) dan tambahkan library MySQL Connector/J ke dalam Classpath / Dependencies.

   (Opsional) Jalankan TestKoneksi.java terlebih dahulu untuk memastikan pesan "Koneksi Database Berhasil!" muncul di konsol.

   Jalankan kelas utama MainFrame.java, lalu masuk menggunakan akun admin yang terdaftar di tabel tb_admin.
