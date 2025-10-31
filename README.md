📘 Dokumentasi Program Kalkulator Sederhana Java

🧠 Latar Belakang dan Tujuan Program

Program ini dibuat sebagai latihan dasar dalam memahami konsep Pemrograman Lanjutan pada Java serta penerapan refactoring, JavaDoc, dan penerapan error handling.

Tujuan utama program:

Mempraktikkan input–output dalam Java menggunakan Scanner

Memisahkan logika program agar lebih terstruktur (OOP: class & methods)

Membuat program yang mudah dipelihara dan dibaca (refactoring)

Menambah dokumentasi program menggunakan JavaDoc

Menerapkan exception handling pada situasi error, khususnya pembagian dengan nol

Program ini membantu pengguna untuk menghitung operasi matematika dasar secara cepat melalui console.

⚙ Konsep & Alasan Desain Program

Dalam pembangunan program ini, beberapa konsep OOP Java digunakan, antara lain:

Konsep	Implementasi	Alasan
Class	CalculatorLogic	Memisahkan logika hitung dari input/ output agar lebih bersih
Encapsulation	Properti private + getter/setter	Melindungi data dan menjaga integritas nilai
Exception Handling	try-catch dan IllegalArgumentException	Mencegah program crash & memberi pesan error yang jelas
Refactoring	Pemisahan operasi ke method tambah(), kurang(), kali(), bagi()	Kode lebih rapi, reusable, dan mudah dikembangkan
JavaDoc	Dokumentasi method & class	Mempermudah pembacaan & pengembangan jangka panjang

Pendekatan ini dipilih karena sesuai standar praktik pemrograman industri, di mana logika bisnis dipisahkan dari bagian antarmuka pengguna (input-output).

🧾 Deskripsi Fitur Program

Program dapat melakukan operasi:

✅ Penjumlahan
✅ Pengurangan
✅ Perkalian
✅ Pembagian
⚠ Penanganan pembagian dengan nol (error handling)

Program meminta tiga input dari user:

Angka pertama (tipe double)

Operator (+, -, *, /)

Angka kedua (tipe double)

Kemudian hasil akan ditampilkan pada layar.

🧪 Contoh Output
=== Kalkulator Sederhana ===
Masukkan angka pertama: 7
Masukkan operator (+, -, *, /): *
Masukkan angka kedua: 6
Hasil: 42.0

Contoh error
Masukkan angka pertama: 5
Masukkan operator (+, -, *, /): /
Masukkan angka kedua: 0
Error: Tidak bisa membagi dengan nol!


📂 Struktur Program
src/
│
├── Main.java              // Class utama untuk input & output
└── CalculatorLogic.java   // Class logika perhitungan

👤 Identitas Pembuat

Informasi Detail

Nama: Muh. Rifqi Palettei

NIM	: 202410370110194

Mata Kuliah	: Pemrograman Lanjutan

Tugas : Dokumentasi Program + JavaDoc

✅ Kesimpulan

Program kalkulator sederhana ini merupakan implementasi pemahaman dasar OOP dalam Java yang menekankan:

Pemisahan logic dan input-output (clean architecture)

Penulisan kode yang mudah dipelihara dan dikembangkan (refactoring)

Dokumentasi profesional menggunakan JavaDoc

Penanganan error supaya program lebih aman dan user-friendly

Dengan struktur kode yang sudah modular, program ini siap dikembangkan menjadi aplikasi kalkulator yang lebih kompleks di masa depan.