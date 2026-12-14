Website diagnosa penyakit mentimun - HTML + CSS murni (tanpa JavaScript, tanpa PHP, tanpa database)
Sumber data: Baswardono & Nurfadillah, Jurnal Algoritma Vol. 22 No. 1 (2025), Tabel 2, 3, dan 5.

CARA MENJALANKAN
1. Ekstrak zip, lalu klik dua kali index.html (terbuka di browser).
2. Atau di VS Code: File > Open Folder > pilih folder ini, klik kanan index.html > Open with Live Server.

FILE
index.html            Beranda
diagnosa.html         Pilih gejala, hasil muncul otomatis
daftar-penyakit.html  Daftar 6 penyakit dan gejala syaratnya
style.css             Tampilan + logika forward chaining (bagian paling bawah)

CARA KERJA (tanpa JavaScript)
Tiap rule dari Tabel 5 ditulis sebagai selektor CSS, misalnya:
  .diag:has(#G001:checked):has(#G004:checked):has(#G005:checked) #hasil-P001 { display: block; }
Artinya: jika G001, G004, dan G005 semuanya dicentang, tampilkan kartu hasil P001.
Untuk menambah aturan, salin satu blok "Rule" di style.css lalu sesuaikan kode gejala dan kartu hasilnya.

BATASAN
- Butuh browser modern yang mendukung :has() (Chrome/Edge 105+, Safari 15.4+, Firefox 121+).
- Tidak ada login admin, database, atau riwayat diagnosa (itu butuh PHP/MySQL, lihat versi PHP).
- Deskripsi dan pengendalian penyakit kosong karena jurnal tidak mencantumkannya.
- G009 dan G017 bernama sama di artikel asli; keduanya dipertahankan.
