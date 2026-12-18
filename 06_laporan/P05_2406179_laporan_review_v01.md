# LAPORAN PRAKTIKUM ANALISIS DAN DESAIN BERORIENTASI OBJEK
**Pertemuan 5: Skenario Use Case (Dari Diagram ke Langkah Kegiatan)**

**Identitas Mahasiswa**
* **Nama Mahasiswa:** Neng Isan Lopiani 
* **NIM:** 2406179
* **Mata Kuliah:** Praktikum Analisis dan Desain Berorientasi Objek (IFRWP5149)
* **Program Studi:** S1 Teknik Informatika – Institut Teknologi Garut
* **Judul Kasus:** Sistem Informasi Akademik (SIA) - Layanan Hasil Studi

---

## 1. Tujuan Praktikum
Praktikum pada Pertemuan 5 ini bertujuan agar mahasiswa mampu:
1. Menerjemahkan model visual *Use Case Diagram* (dari Pertemuan 4) menjadi spesifikasi kebutuhan tekstual dalam bentuk tabel Skenario *Use Case* (*Use Case Scenario*).
2. Menyusun urutan interaksi logis antara aktor dan sistem melalui definisi Alur Utama (*Basic Flow*) dan Alur Alternatif/Pengecualian (*Alternative/Exception Flow*).
3. Memetakan berbagai jenis relasi diagram (khususnya *Generalization* dan *Collaboration*) ke dalam struktur tabel skenario secara tepat dan konsisten.

## 2. Dasar Teori
Spesifikasi *use case* (skenario) berfungsi sebagai penjabaran detail dari diagram *use case*. Setiap skenario memuat komponen standar yang meliputi Identitas, Aktor, Tujuan, Prasyarat (*Pre-condition*), Alur Normal, Alur Alternatif, dan Pascakondisi (*Post-condition*). 

Kaidah penulisan langkah interaksi di dalam skenario harus menggunakan kalimat aktif berstruktur **Subjek + Predikat + Objek**. Langkah aksi yang dilakukan oleh aktor harus dipisahkan secara urut dengan respons yang diproses oleh sistem. Dalam tahap analisis kebutuhan ini, istilah teknis implementasi tingkat rendah (seperti nama tabel basis data) wajib dihindari.

## 3. Analisis Hasil Implementasi Skenario (Domain SIA)
Berdasarkan dokumen spesifikasi dan tabel pemodelan sistem `SIA` untuk Layanan Hasil Studi (SIA-R07 hingga SIA-R12), telah disusun 7 (tujuh) skenario *use case* yang mendeskripsikan perilaku sistem:

### A. Implementasi *Generalization* Aktor pada Skenario
* **`SIA-UC07` Lihat Kalender Akademik:** 
  Skenario ini dikaitkan dengan aktor umum `Civitas Akademik`. Berdasarkan pemetaan *generalization*, aktor `Mahasiswa` dan `Dosen` mewarisi hak akses ke menu ini. Pada *Basic Flow*, aktor dapat melihat rincian kegiatan akademik berdasarkan periode yang dipilih. Skenario alternatif menangani kondisi di mana informasi periode yang dipilih belum tersedia di dalam sistem.

### B. Implementasi Relasi *Collaboration* dan Logika Validasi
* **`SIA-UC08` Input Nilai Mata Kuliah:** 
  Diakses oleh aktor `Dosen`. Skenario ini memiliki prasyarat ketat, yaitu dosen harus berstatus sebagai pengampu mata kuliah terkait. *Basic Flow* mencakup pemilihan mata kuliah, input nilai, dan validasi simpan. *Alternative Flow* menangani *exception* apabila dosen memasukkan nilai di luar rentang valid. Relasi *realization* direpresentasikan melalui kolaborasi `SIA-CO01`.
* **`SIA-UC09` Lihat KHS:** 
  Diakses oleh `Mahasiswa` untuk melihat rekapitulasi hasil studi. Skenario alternatif pada proses ini dengan tegas menangani aturan bisnis: sistem memblokir atau menyembunyikan nilai mata kuliah yang belum berstatus "dipublikasikan" secara resmi.

### C. Implementasi *Generalization Use Case* pada Operasi Administratif
Pengelolaan data diakomodasi melalui konsep spesialisasi *use case*, di mana `SIA-UC10` (Kelola Data Mahasiswa) bertindak sebagai induk proses penentuan arah skenario (Tambah/Ubah/Hapus). 
* **`SIA-UC11` Tambah Data Mahasiswa:** Memuat langkah pengisian formulir data baru oleh `Admin Akademik`. Alur alternatif memvalidasi kelengkapan data sebelum sistem merespons penolakan atau persetujuan.
* **`SIA-UC12` Ubah Data Mahasiswa:** Mengakomodasi pembaruan data. Alur alternatifnya menangani kondisi kegagalan pencarian data (data mahasiswa tidak ditemukan).
* **`SIA-UC13` Hapus Data Mahasiswa:** Menampilkan implementasi *business rule* yang sangat spesifik. Pada langkah ke-4 di *Basic Flow*, sistem wajib memverifikasi status akademik. Apabila mahasiswa masih memiliki "data akademik aktif", alur akan berpindah ke skenario alternatif (langkah 12-14) di mana sistem secara otomatis menolak dan membatalkan proses penghapusan demi menjaga integritas data relasional.

## 4. Evaluasi Keterlacakan (Traceability)
Proses penjabaran ke tabel skenario ini berhasil mengonfirmasi konsistensi model visual (P04). Sinkronisasi antara diagram dan tabel skenario mencapai tingkat keterlacakan 100%:
1. Relasi pewarisan (Mahasiswa & Dosen $\rightarrow$ Civitas Akademik) berhasil menghilangkan redundansi penulisan skenario pada fungsi kalender akademik.
2. Spesifikasi prasyarat pada `SIA-UC13` berhasil mengejawantahkan kebutuhan abstrak terkait aturan penghapusan data aktif menjadi instruksi sistem yang nyata dan dapat diuji.
3. Kebutuhan kolaborasi (SIA-R12) terpetakan dengan baik sebagai catatan prasyarat realisasi pada skenario `SIA-UC08` dan `SIA-UC09`.

## 5. Kesimpulan
Penyusunan tabel skenario *use case* secara efektif menjembatani representasi visual sistem dengan spesifikasi perilaku yang terukur dan logis. Pemetaan skenario normal dan alternatif—khususnya pada validasi rentang nilai (`SIA-UC08`), filter publikasi nilai (`SIA-UC09`), dan pencegahan penghapusan data aktif (`SIA-UC13`)—memastikan seluruh kemungkinan *exception* telah tertangani. Artefak tekstual ini terbukti konsisten terhadap diagram kumulatif dan siap dijadikan fondasi untuk tahap perancangan *Activity Diagram* pada pertemuan selanjutnya.