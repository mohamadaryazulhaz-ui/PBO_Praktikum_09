PBO09 - CRUD MAHASISWA ARRAY DAN SESSION

ISI FOLDER
- Mahasiswa.php       : Model mahasiswa, inheritance, factory, polymorphism
- DataMahasiswa.php   : Pengelola array dan operasi CRUD
- index.php           : Form dan tampilan CRUD berbasis session
- uji_oop.php         : Eksperimen OOP tambahan

CARA MENJALANKAN
1. Ekstrak folder PBO09_CRUD_Array ke C:\xampp\htdocs\
2. Jalankan Apache melalui XAMPP Control Panel.
3. Buka browser: http://localhost/PBO09_CRUD_Array/
4. Tambahkan data melalui form. Contoh:
   NIM: 001 | Nama: Andi | Prodi: Informatika | Jenis: Reguler
   NIM: 002 | Nama: Siti | Prodi: Informatika | Jenis: Beasiswa
5. Untuk eksperimen OOP, buka:
   http://localhost/PBO09_CRUD_Array/uji_oop.php

CATATAN
- MySQL tidak diperlukan.
- Data disimpan di session PHP, bukan database permanen.
- Data session dapat hilang ketika sesi/browser berakhir.
- Memerlukan PHP 8 atau lebih baru.
