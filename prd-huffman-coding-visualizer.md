# ================================================================================ PRODUCT REQUIREMENTS DOCUMENT (PRD) Proyek: Huffman Coding Visualizer & Compression Analyzer Institusi: Politeknik Negeri Semarang (POLINES) - Tugas Tantangan Plus Tech Stack: Pure HTML (HTML5, CSS3, Vanilla JavaScript - Single/Multi-file Web App) Format Dokumen: Plain Text (.txt)

1. RINGKASAN EKSEKUTIF (EXECUTIVE SUMMARY)

---

1.1 Latar Belakang Aplikasi ini dikembangkan untuk memenuhi spesifikasi "Tantangan Plus" pada mata kuliah terkait Struktur Data/Algoritma (konsep Tree). Fokus utama proyek ini adalah mengimplementasikan algoritma Huffman Coding menjadi sebuah aplikasi web interaktif yang tidak hanya mampu melakukan kompresi (encode) dan dekompresi (decode) data, tetapi juga memvisualisasikan pembentukan Huffman Tree serta menyediakan modul analisis performa kompresi pada berbagai ukuran dataset.

1.2 Tujuan Produk

* Membangun aplikasi berbasis web yang ringan menggunakan Pure HTML (HTML5, CSS3, dan Vanilla JavaScript) tanpa ketergantungan pada backend server.
* Memvisualisasikan struktur pohon biner (Huffman Tree) dan proses pembentukannya dari tabel frekuensi karakter.
* Menyediakan fitur pengujian dan benchmarking otomatis/semi-otomatis untuk dataset berukuran besar (1 KB, 5 KB, 10 KB, hingga 50 KB).
* Menyajikan hasil analisis berupa metrik ukuran bit, rasio kompresi, tabel perbandingan, grafik visual, serta ruang untuk kesimpulan (insight).

2. TARGET PENGGUNA (TARGET AUDIENCE)

---

* Mahasiswa: Sebagai alat bantu belajar interaktif untuk memahami cara kerja algoritma Greedy pada pembentukan Huffman Tree dan mekanisme kompresi lossless.
* Dosen / Penguji: Sebagai media evaluasi pemenuhan kriteria Tantangan Plus (Aplikasi, Dataset Besar, Analisis Performa, Grafik, dan Insight).

3. ARSITEKTUR & TECH STACK

---

* Frontend Markup: HTML5 Semantik.
* Styling: CSS3 murni (Flexbox/Grid untuk layout responsif, CSS Variables untuk konsistensi tema).
* Logic & Algoritma: Vanilla JavaScript (ES6+).
  * Implementasi Priority Queue (Min-Heap) untuk konstruksi Huffman Tree.
  * Traversal Tree (DFS) untuk menghasilkan kode biner tiap karakter.
* Visualisasi Tree: HTML5 `<canvas>` atau `<svg>` dinamis berbasis JavaScript untuk menggambar node, bobot/frekuensi, cabang (0 dan 1), serta karakter daun.
* Visualisasi Grafik Analisis: HTML5 `<canvas>` murni (menggambar sumbu X/Y dan kurva garis secara matematis) atau `<svg>` untuk grafik "Ukuran Data vs Rasio Kompresi".
* Penyimpanan Sementara: Browser Memory (Variabel JS / LocalStorage untuk menyimpan riwayat pengujian dataset).

4. SPESIFIKASI FITUR UTAMA (FUNCTIONAL REQUIREMENTS)

---

4.1 Modul Input Data (Text & File Upload)

* FR-01 (Input Teks Manual): Pengguna dapat mengetik atau menempelkan (paste) teks secara langsung ke dalam area input untuk pengujian cepat.
* FR-02 (Upload File .txt): Pengguna dapat mengunggah file eksternal berformat `.txt` menggunakan FileReader API pada JavaScript (mendukung ukuran 1 KB, 5 KB, 10 KB, 50 KB, dst.).
* FR-03 (Generator Dataset Uji): Menyediakan tombol cepat (preset) untuk menghasilkan atau memuat dataset sampel (misal: 1 KB, 5 KB, 10 KB) agar pengujian berjalan praktis.

4.2 Modul Proses & Visualisasi Huffman Coding

* FR-04 (Tabel Frekuensi & Kode Huffman): Menampilkan daftar karakter unik, jumlah kemunculan (frekuensi), dan representasi kode biner Huffman yang dihasilkan (Contoh: A -> 0, C -> 10, B -> 110, D -> 111).
* FR-05 (Visualisasi Huffman Tree):
  * Menampilkan struktur pohon biner secara visual lengkap dengan nilai frekuensi pada setiap internal node dan label karakter + frekuensi pada leaf node.
  * Menampilkan label bobot cabang (kiri = 0, kanan = 1).
  * Fitur interaksi: Zoom/Pan atau pembatasan tampilan visualisasi jika dataset terlalu besar (misal > 1 KB) agar browser tetap responsif, disertai indikator langkah demi langkah (step-by-step) penggabungan node terkecil.
* FR-06 (Encode & Decode):
  * Menampilkan hasil bit stream (deretan 0 dan 1) hasil proses Encode.
  * Menyediakan tombol/fitur Decode untuk mengembalikan deretan bit menjadi teks asli guna memvalidasi bahwa kompresi bersifat lossless (100% akurat).

4.3 Modul Analisis & Benchmarking Dataset Besar

* FR-07 (Kalkulasi Metrik Kompresi): Sistem secara otomatis menghitung:
  * Ukuran Awal (bit) = Jumlah karakter \* 8 bit (standar ASCII/UTF-8 dasar).
  * Ukuran Sesudah Kompresi (bit) = Total panjang string biner hasil encode.
  * Rasio Kompresi / Persentase Penghematan (%) = ((Ukuran Awal - Ukuran Sesudah) / Ukuran Awal) \* 100%.
* FR-08 (Tabel Hasil Pengujian Multi-Dataset): Menyimpan hasil setiap pengujian (misal pengujian 1 KB, 5 KB, 10 KB, 50 KB) ke dalam tabel perbandingan yang mencakup kolom: Nama/Ukuran Dataset, Ukuran Sebelum (bit), Ukuran Sesudah (bit), dan Rasio Kompresi (%).
* FR-09 (Grafik Perbandingan): Merender grafik garis (Line Chart) secara otomatis dari data tabel pengujian dengan sumbu X = Ukuran Data (KB) dan sumbu Y = Rasio Kompresi (%).

4.4 Modul Dokumentasi Insight & Ekspor Laporan

* FR-10 (Panel Insight / Kesimpulan): Menyediakan bagian khusus di UI (bisa berupa kartu teks statis maupun editable) yang merangkum minimal 2 insight utama berdasarkan hasil analisis data (misalnya: pengaruh ukuran data dan distribusi frekuensi karakter terhadap efisiensi rasio kompresi).
* FR-11 (Ekspor Hasil): Pengguna dapat mengunduh file hasil kompresi atau mencetak/menyimpan laporan analisis (via `window.print()` ke PDF atau unduh file `.txt`).

5. KEBUTUHAN NON-FUNGSIONAL (NON-FUNCTIONAL REQUIREMENTS)

---

* NFR-01 (Performa): Proses encoding dan perhitungan metrik untuk file berukuran 50 KB harus selesai dalam waktu kurang dari 500 milidetik pada browser modern.
* NFR-02 (Kompatibilitas): Dapat berjalan langsung dengan membuka file `index.html` di browser modern (Chrome, Firefox, Edge, Safari) tanpa perlu instalasi server lokal (XAMPP/Node.js).
* NFR-03 (Antarmuka Pengguna / UI): Tata letak bersih, terstruktur dalam tab atau bagian yang jelas: (1) Input & Visualizer, (2) Tabel & Grafik Analisis, (3) Kesimpulan & Insight.

6. RANCANGAN STRUKTUR ANTARMUKA (WIREFRAME FLOW)

---

\[Header\]

* Judul Aplikasi: "Huffman Coding Visualizer & Compression Analyzer"
* Subjudul: "Implementasi Struktur Data Tree - Tantangan Plus"

\[Bagian 1: Panel Kontrol & Input\]

* Textarea Input Teks | Tombol Upload File (.txt) | Preset Dataset (1KB, 5KB, 10KB)
* Tombol Aksi: "Proses & Visualisasikan" | "Simpan ke Tabel Analisis" | "Reset"

\[Bagian 2: Visualisasi & Output Utama (2 Kolom)\]

* Kolom Kiri: Kanvas Visualisasi Huffman Tree (dengan kontrol Step-by-Step)
* Kolom Kanan: Tabel Kode Huffman (Karakter, Frekuensi, Kode Biner) + Box Hasil Encode (Bit) & Uji Decode (Teks Kembali)

\[Bagian 3: Dashboard Analisis Dataset Besar\]

* Kartu Ringkasan Metrik Saat Ini (Bit Awal, Bit Akhir, Rasio Penghematan %)
* Tabel Perbandingan Multi-Pengujian (1 KB, 5 KB, 10 KB, 50 KB)
* Kanvas Grafik: "Ukuran Data vs Rasio Kompresi"

\[Bagian 4: Insight & Kesimpulan\]

* Daftar poin insight analisis (minimal 2 insight terstruktur yang menjelaskan korelasi distribusi karakter dan ukuran file terhadap rasio kompresi).

7. KRITERIA KEBERHASILAN (ACCEPTANCE CRITERIA)

---

1. Aplikasi berjalan murni menggunakan file HTML/CSS/JS tanpa error di console.
2. Visualisasi tree akurat menggambarkan pembentukan pohon Huffman dari bawah ke atas (bottom-up) berdasarkan frekuensi terkecil.
3. Hasil decode 100% identik dengan teks asli sebelum di-encode.
4. Mampu memproses file teks minimal hingga ukuran 10 KB - 50 KB dan menampilkan perubahan angka pada tabel serta grafik rasio kompresi.
5. Tersedia minimal 2 insight analisis yang jelas di dalam aplikasi maupun dokumentasi pengumpulan tugas. ================================================================================