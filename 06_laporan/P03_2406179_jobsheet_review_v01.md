# Laporan Tinjauan dan Evaluasi Struktur Proyek (Pertemuan 3)

**Konteks Evaluasi:** Penilaian penyusunan *Use Case Diagram*, *Use Case Description*, serta dokumentasi kebutuhan dan relasi (`<<include>>` dan `<<extend>>`) untuk Mata Kuliah Analisis dan Desain Berorientasi Objek (`IFRWP5149`) berdasarkan Modul Praktikum Pertemuan 3.
**Objek Tinjauan:** *Repository* proyek milik mahasiswa dengan NIM `2406179` (`IFRWP5149_2406179_LabAlat`).

## Ringkasan Evaluasi

Secara keseluruhan, pengerjaan proyek pada Pertemuan 3 ini berada pada kategori **Baik (Good)** dengan kelengkapan dokumentasi administrasi, skenario, dan deskripsi *use case* yang terjaga. Pemilik proyek mulai memanfaatkan direktori `04_model_analisis/P03/` untuk memisahkan model analisis dari sekadar latihan kakas (`03_latihan_tools`), meskipun terdapat beberapa ketidakkonsistenan penempatan serta penamaan berkas antara instruksi umum dengan rincian langkah di dalam modul.

## Analisis Kesesuaian terhadap SOP Modul 3

### 1. Kelengkapan Dokumen Skenario, Administrasi, dan Review

* **Administrasi & Review:** Berkas `00_administrasi/P03_2406179_logbook_v01.md`, `02_template/P03_metadata_artefak_v01.md`, dan `06_laporan/P03_2406179_jobsheet_review_v01.md` tersedia lengkap sesuai aturan penamaan standar.

* **Skenario:** Berkas `01_skenario/P03_LAB_skenario_v01.md` dan `01_skenario/P03_SIA_skenario_v01.md` telah dipisahkan dengan baik di folder `01_skenario/`.

* **Evaluasi:** Sangat tertib dalam pelacakan administrasi, skenario, serta hasil *review* sejawat/asisten.

### 2. Penyusunan Artefak Model Analisis (`04_model_analisis/P03/`)

* **Temuan:** Pemilik proyek membuat direktori `04_model_analisis/P03/` yang terbagi menjadi `LAB/` (`P03_2406179_LAB_model_analisis_v01.md`) dan `SIA/` (`P03_2406179_SIA_model_analisis_v01.md` beserta gambar `P03_2406179_usecase_v01..png`).

* **Evaluasi:** Pada Tugas Praktik `SIA` (Langkah 6, halaman 42), modul secara eksplisit menginstruksikan mahasiswa untuk menyimpan diagram baru di `04_model_analisis/P03/SIA/`. Pemilik proyek berhasil menangkap instruksi tersebut dengan tepat sehingga folder `04_model_analisis` mulai terisi pada pertemuan ini.

### 3. Penyusunan Deskripsi Use Case (`03_latihan_tools/P03/`)

* **Temuan:** Di dalam `03_latihan_tools/P03/LAB/`, terdapat berkas diagram (`P03_2406179_LAB_notasi_usecase_v01.drawio` dan `.png`) serta deskripsi (`P03_2406179_deskripsi_usecase_v01.md` dan `P03_2406179_LAB_deskripsi_v01.md`).

* **Evaluasi:** Seluruh elemen utama untuk studi kasus terbimbing (`LAB`) sudah terpenuhi, mencakup berkas sumber diagram, hasil ekspor gambar, dan dokumentasi deskripsi alur utama/alternatif.

## Catatan Temuan & Saran Perbaikan Teknis (Red Flags)

Terdapat beberapa ketidakkonsistenan penamaan, duplikasi berkas, dan kekurangan pasangan sumber diagram yang perlu Anda perhatikan agar tidak terulang pada proyek Anda:

1. **Hilangnya Berkas Sumber `.drawio` pada Tugas Praktik SIA**

   * **Bukti Teks:** Di dalam `03_latihan_tools/P03/SIA/` dan `04_model_analisis/P03/SIA/`, hanya ditemukan berkas gambar `P03_2406179_usecase_v01..png` tanpa disertai berkas sumber `.drawio`-nya.

   * **Analisis Masalah:** Hal ini melanggar *checklist* deliverable nomor 11 ("Sumber dapat dibuka kembali") serta prinsip utama praktikum bahwa gambar ekspor tidak dapat menggantikan berkas kerja asli (`.drawio`). Selain itu, penamaan berkasnya juga kehilangan kode kasus `SIA` (seharusnya `P03_2406179_SIA_usecase_v01.drawio` dan `.png`) serta masih mengandung kesalahan tanda titik ganda (`..png`).

   * **Saran Perbaikan:** Pastikan setiap folder yang memuat hasil ekspor gambar (`.png`) selalu dilengkapi berkas sumber `.drawio` dengan nama dasar dan nomor versi yang sama persis.

2. **Duplikasi dan Ketidakkonsistenan Nama Berkas Deskripsi LAB**

   * **Bukti Teks:** Ditemukan dua berkas deskripsi di folder yang berdekatan, yakni `03_latihan_tools/P03/P03_2406179_LAB_deskripsi_v01.md` (berada di luar folder `LAB`) dan `03_latihan_tools/P03/LAB/P03_2406179_deskripsi_usecase_v01.md` (berada di dalam folder `LAB`, tetapi tanpa kode `LAB` pada nama berkasnya).

   * **Analisis Masalah:** Pemecahan lokasi dan penamaan ini membingungkan pemeriksa untuk menentukan berkas mana yang merupakan dokumen acuan resmi. Sesuai Gambar 3.1 (halaman 35), berkas seharusnya berada di dalam subfolder `LAB/` dengan nama `P03_<NIM>_LAB_deskripsi_v01.md`.

   * **Saran Perbaikan:** Simpan satu berkas deskripsi saja di dalam subfolder kasus (`LAB/` atau `SIA/`) dan pastikan kode kasus (`LAB` atau `SIA`) selalu tercantum pada nama berkas.

3. **Sisa Berkas Backup Sementara (`.bkp`) dari Pertemuan Sebelumnya**

   * **Bukti Teks:** `03_latihan_tools/P03/LAB/.$P02_2406179_LAB_notasi_usecase_v01.drawio.bkp`

   * **Analisis Masalah:** Terdapat berkas sementara berlabel `P02` yang ikut tersalin ke dalam direktori `P03/LAB/`. Ini menandakan pemilik proyek kemungkinan menyalin isi folder `P02` untuk memulai `P03` tanpa membersihkan berkas tersembunyi (*hidden backup file*).

   * **Saran Perbaikan:** Selalu buat diagram baru dari kanvas kosong atau hapus berkas `.bkp` sebelum melakukan *commit* ke *repository*.

4. **Berkas Kebutuhan Pertemuan 3 Belum Terlihat Terpisah**

   * **Bukti Teks:** Pada folder `01_skenario/`, hanya terlihat `P03_LAB_skenario_v01.md` dan `P03_SIA_skenario_v01.md`, sedangkan `P03_LAB_kebutuhan_v01.md` dan `P03_SIA_kebutuhan_v01.md` baru muncul pada folder `P04` (Pertemuan 4).

   * **Analisis Masalah:** Pada Langkah 1 studi kasus (halaman 37) dan Langkah 1 tugas praktik (halaman 42), modul meminta pembuatan berkas `P03_LAB_kebutuhan_v01.md` dan `P03_SIA_kebutuhan_v01.md`. Kemungkinan pemilik proyek menggabungkan tabel kebutuhan langsung ke dalam berkas skenario pada P03 sebelum akhirnya memisahkannya di P04.

   * **Saran Perbaikan:** Pisahkan dokumen kebutuhan (`P03_<KASUS>_kebutuhan_v01.md`) sejak Pertemuan 3 sesuai instruksi langkah kerja pada modul.

## Kesimpulan

Untuk keperluan rujukan Pertemuan 3, *repository* ini sudah memperlihatkan cara **mengintegrasikan direktori `04_model_analisis` untuk tugas praktik `SIA` serta menjaga kelengkapan *logbook* dan *jobsheet review***. Namun, jika Anda menggunakannya sebagai contoh, pastikan Anda **tidak melewatkan penyertaan berkas sumber `.drawio` pada kasus `SIA`**, merapikan lokasi berkas deskripsi agar tidak ganda, serta memisahkan dokumen kebutuhan sejak awal.