# LAPORAN PRAKTIKUM ANALISIS DAN DESAIN BERORIENTASI OBJEK
**Pertemuan 4: Use Case Diagram Lanjutan (Generalization dan Collaboration)**

**Identitas Mahasiswa**
* **Nama Mahasiswa:** Neng Isan Lopiani 
* **NIM:** 2406179
* **Mata Kuliah:** Praktikum Analisis dan Desain Berorientasi Objek (IFRWP5149)
* **Program Studi:** S1 Teknik Informatika – Institut Teknologi Garut
* **Judul Kasus:** Sistem Informasi Peminjaman dan Pengembalian Peralatan Laboratorium (LAB) & Sistem Informasi Akademik (SIA)

---

## 1. Tujuan Praktikum
Praktikum ini bertujuan untuk merancang *use case diagram* tingkat lanjut secara kumulatif dengan mengimplementasikan konsep:
1. **Generalization Aktor:** Menyusun hierarki pewarisan aktor umum dan khusus untuk mengurangi redundansi relasi.
2. **Generalization Use Case:** Menyusun hierarki pewarisan fungsi antara *use case* umum dan khusus.
3. **Collaboration & Realization:** Memodelkan mekanisme kerja sama objek internal sistem untuk merealisasikan fungsionalitas suatu *use case*.
4. **Traceability (Keterlacakan):** Menjaga keterlacakan kebutuhan fungsional sistem menggunakan pengembangan model kumulatif dan pengujian skenario.

## 2. Dasar Teori
Pemodelan lanjutan berdasarkan standar OMG UML 2.5.1 menggunakan pendekatan **kumulatif**, yang berarti artefak pemodelan dari pertemuan sebelumnya dipertahankan dan diperluas. 
* Konsep **Generalization** pada aktor diterapkan untuk menyatakan hubungan spesialisasi (umum-khusus). Aktor khusus secara otomatis mewarisi seluruh asosiasi yang dimiliki oleh aktor umum. Pada *use case*, *generalization* menyatakan bahwa suatu perilaku khusus mewarisi tujuan dasar dari perilaku umumnya (*is-a-kind-of*). 
* Konsep **Collaboration** digambarkan sebagai elips bergaris putus-putus yang dihubungkan dengan panah *realization* menuju *use case* target. Elemen ini berfungsi untuk menjembatani batasan interaksi eksternal aktor dengan rancangan interaksi internal pada tahap analisis sistem.

## 3. Analisis Hasil Implementasi

### A. Studi Kasus Laboratorium (LAB)
Pada implementasi sistem peminjaman peralatan laboratorium berdasarkan artefak versi `v01`, efisiensi digambarkan melalui penerapan hierarki relasi yang komprehensif:
* **Generalization Aktor:** Aktor `Mahasiswa` dan `Dosen` dimodelkan sebagai aktor khusus yang mewarisi fungsionalitas dari aktor umum `Peminjam`. Melalui pewarisan ini, keduanya memiliki akses terhadap fungsi `Lihat Ketersediaan Peralatan` dan `Ajukan Peminjaman`. Aktor `Mahasiswa` mempertahankan satu asosiasi eksklusif pada fungsi `Cetak Bukti Pengajuan`.
* **Generalization Use Case:** Diterapkan pada fungsi `Kelola Data Peralatan` sebagai induk perilaku (*base use case*). Fungsi ini diturunkan menjadi tiga *use case* khusus: `Tambah Data Peralatan`, `Ubah Data Peralatan`, dan `Hapus Data Peralatan`.
* **Relasi Include & Extend:** Fungsi `Ajukan Peminjaman` mewajibkan validasi stok melalui pemanggilan `<<include>>` ke `Periksa Ketersediaan`. Di sisi lain, fungsi `Cetak Bukti Pengajuan` berlaku sebagai opsional `<<extend>>` terhadap pengajuan peminjaman. Selain itu, fungsi `Catat Pengembalian Peralatan` (LAB-UC11) memiliki langkah wajib `<<include>>` menuju `Periksa Kondisi Peralatan`.
* **Collaboration:** Diimplementasikan pada `Ajukan Peminjaman` dan `Catat Pengembalian Peralatan` untuk memvisualisasikan realisasi proses bisnis di dalam sistem.

### B. Studi Kasus Sistem Informasi Akademik (SIA)
Berdasarkan diagram SIA, pemodelan kumulatif ini memperluas fungsi penjadwalan dan pengajuan KRS dengan subsistem Layanan Hasil Studi:
* **Generalization Aktor:** `Civitas Akademik` diinisiasi sebagai aktor umum yang terhubung langsung dengan `SIA-UC07` (Lihat Kalender Akademik). Aktor khusus `Mahasiswa` dan `Dosen` mewarisi kapabilitas ini secara otomatis.
* **Generalization Use Case:** Diterapkan pada `SIA-UC10` (Kelola Data Mahasiswa) yang berasosiasi langsung dengan `Admin Akademik`. Perilaku pengelolaan ini dispesialisasikan menjadi fungsi yang lebih spesifik, yaitu `SIA-UC11` (Tambah), `SIA-UC12` (Ubah), dan `SIA-UC13` (Hapus Data Mahasiswa).
* **Collaboration:** Model memuat dua elemen *collaboration* internal yaitu `SIA-CO01` yang merealisasikan fungsionalitas `SIA-UC08` (Input Nilai Mata Kuliah) oleh Dosen, serta *collaboration* yang merealisasikan `SIA-UC09` (Lihat KHS) oleh Mahasiswa.

## 4. Verifikasi dan Pengujian Skenario
Untuk memastikan validitas semantik diagram, uji konsistensi dilakukan berdasarkan spesifikasi skenario tugas:
1. **Validasi Hak Akses Kalender Akademik:** Aktor `Mahasiswa` dan `Dosen` tidak memiliki garis relasi langsung ke `SIA-UC07`. Namun, secara logika sistem, hak akses terpenuhi karena fungsi tersebut diwarisi dengan benar dari entitas induk `Civitas Akademik`.
2. **Validasi Kewenangan Input Nilai:** Berdasarkan definisi skenario, Dosen hanya dapat menginput nilai untuk mata kuliah yang diampunya setelah masa perkuliahan berakhir. Kebutuhan operasional ini tervisualisasi pada realisasi `SIA-CO01` dan divalidasi pada tahap eksekusi prasyarat sistem.
3. **Validasi Layanan KHS:** `SIA-UC09` (Lihat KHS) diakses oleh mahasiswa secara spesifik untuk semester yang nilainya telah diverifikasi dan dipublikasikan secara resmi.
4. **Validasi Pengelolaan Data Administratif:** Skenario menetapkan bahwa `Admin Akademik` berwenang menambah, mengubah, serta menghapus data mahasiswa. Proses hapus (`SIA-UC13`) secara spesifik mewarisi batasan pengelolaan dari `SIA-UC10` dan menjaga anomali pada integritas basis data.

## 5. Kesimpulan
Integrasi notasi *generalization* pada aktor dan *use case* berhasil mengatasi redudansi garis asosiasi, menjadikan model sistem secara visual lebih ringkas namun tetap tangguh secara fungsional. Penggunaan *collaboration* bersama relasi *realization* (*<<realize>>*) memisahkan dengan tegas batasan antara perilaku eksternal sistem (*what*) dan representasi cara kerja internalnya (*how*). Penyelarasan diagram kumulatif dengan spesifikasi skenario dan deskripsi (*use case description*) membuktikan bahwa konsistensi serta keterlacakan (*traceability*) perangkat lunak pada domain kasus LAB dan SIA telah dipertahankan secara akurat.