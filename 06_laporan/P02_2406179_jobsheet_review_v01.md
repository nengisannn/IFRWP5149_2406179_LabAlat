# Laporan Tinjauan dan Evaluasi Struktur Proyek (Pertemuan 2)

**Konteks Evaluasi:** Penilaian kesiapan artefak latihan notasi *Use Case Diagram* dan dokumentasi pendukung (Mata Kuliah: Analisis dan Desain Berorientasi Objek - `IFRWP5149`) berdasarkan prosedur pada Modul Praktikum Pertemuan 2.
**Objek Tinjauan:** *Repository* proyek milik mahasiswa dengan NIM `2406179` (`IFRWP5149_2406179_LabAlat`).

## Ringkasan Evaluasi

Secara umum, pengerjaan proyek pada Pertemuan 2 ini menunjukkan tingkat kepatuhan yang **Sangat Baik (Outstanding)** terhadap alur kerja yang ditetapkan modul. Pemilik proyek berhasil memisahkan studi kasus terbimbing (`LAB`) dan tugas praktik mandiri (`SIA`) ke dalam direktori terpisah serta mendokumentasikan proses iterasi revisinya (`v01` ke `v02`).

## Analisis Kesesuaian terhadap SOP Modul 2

### 1. Pemisahan Kasus (`LAB` vs. `SIA`) dan Struktur Direktori

* **Temuan:** Di dalam direktori `03_latihan_tools/P02/`, terdapat dua subfolder terpisah yaitu `LAB/` dan `SIA/`. Demikian pula pada folder `01_skenario/`, tersedia dua berkas skenario terpisah (`P02_LAB_skenario_v01.md` dan `P02_SIA_skenario_v01.md`).
* **Evaluasi:** Sangat tepat. Hal ini memenuhi prinsip konsistensi butir C.2 ("Pisahkan artefak laboratorium dan artefak akademik") sehingga kedua studi kasus tidak saling tertukar, serta sesuai dengan struktur direktori standar yang dicontohkan pada bagian D modul.

### 2. Kelengkapan Administrasi dan Dokumentasi Review

* **Temuan:** Tersedia berkas `00_administrasi/P02_2406179_logbook_v01.md`, `02_template/P02_metadata_artefak_v02.md`, dan `06_laporan/P02_2406179_jobsheet_review_v01.md`.
* **Evaluasi:** Memenuhi seluruh deliverable yang diminta pada bagian D.3. Keberadaan berkas `jobsheet_review` dan pembaruan versi metadata menjadi `v02` membuktikan bahwa pemilik proyek melaksanakan tahapan *review* dan pencatatan koreksi (Langkah 11 pada kasus LAB dan Langkah 7 pada kasus SIA).

### 3. Artefak Diagram Latihan Notasi (`03_latihan_tools/P02/`)

* **Kasus Laboratorium (`LAB`):** Berisi pasangan berkas `P02_2406179_LAB_notasi_usecase_v01.drawio` dan `P02_2406179_LAB_notasi_usecase_v01.png`. Penamaan, lokasi, dan nomor versi antara berkas sumber dan ekspor sudah konsisten.
* **Kasus Akademik (`SIA`):** Berisi berkas versi awal (`P02_2406179_SIA_notasi_v01.drawio` dan ekspornya) serta versi perbaikan (`P02_2406179_SIA_notasi_v02.drawio` dan `P02_2406179_SIA_notasi_v02.png`). Hal ini menunjukkan adanya proses koreksi dari diagram awal yang sengaja disalahkan menuju diagram yang diperbaiki.

## Catatan Temuan & Saran Perbaikan Teknis (Red Flags)

Meskipun alur pengerjaan dan kelengkapan berkasnya sangat rapi, terdapat beberapa detail penamaan dan kebersihan direktori yang perlu dikoreksi agar sepenuhnya mematuhi standar kualitas modul:

1. **Kesalahan Tanda Titik Ganda (*Double Dot*) pada Ekspor Gambar SIA**
   * **Bukti Teks:** `03_latihan_tools/P02/SIA/P02_2406179_SIA_notasi_v01..png`
   * **Analisis Masalah:** Terdapat dua tanda titik sebelum ekstensi (`..png`), sedangkan pada versi revisinya (`v02.png`) penulisannya sudah benar. Ketidakkonsistenan ini melanggar checklist nomor 8 ("Nama berkas dan nomor versi konsisten").
   * **Saran Perbaikan:** Ubah nama berkas tersebut menjadi `P02_2406179_SIA_notasi_v01.png`.

2. **Perbedaan Nama Berkas Tugas Praktik SIA dengan Instruksi Modul**
   * **Bukti Teks:** `P02_2406179_SIA_notasi_v01.drawio` dan `P02_2406179_SIA_notasi_v02.drawio`.
   * **Analisis Masalah:** Pada Langkah 3 dan Langkah 6 Tugas Praktik (halaman 25–26), modul menginstruksikan agar diagram awal yang salah disimpan dengan nama `P02_<NIM>_SIA_perbaikan_notasi_v01.drawio`, sedangkan hasil perbaikannya disimpan sebagai `P02_<NIM>_SIA_notasi_v01.drawio`. Pemilik proyek menggunakan nama dasar yang sama (`SIA_notasi`) dan membedakannya melalui nomor versi (`v01` dan `v02`).
   * **Saran Perbaikan:** Meskipun pendekatan *versioning* (`v01` ke `v02`) tetap logis dan dapat diterima secara umum, sebaiknya ikuti persis konvensi penamaan yang diminta jobsheet jika dosen melakukan pengecekan berbasis nama berkas spesifik.

3. **Keberadaan Berkas Backup Sementara (`.bkp`) dan NIM pada Template Metadata**
   * **Bukti Teks:** `03_latihan_tools/P02/LAB/.$P02_2406179_LAB_notasi_usecase_v01.drawio.bkp` dan `02_template/P02_metadata_artefak_v02.md`.
   * **Analisis Masalah:**
     * Berkas berawalan `.$` dan berekstensi `.bkp` adalah *file lock/backup* otomatis yang dibuat oleh aplikasi *draw.io* saat berkas sedang terbuka, yang ikut terunggah ke *repository*.
     * Pada `P02_metadata_artefak_v02.md`, pola penamaannya sedikit melewatkan `<NIM>` dibandingkan standar penamaan umum `P<NN>_<NIM>_<jenis_artefak>_v<NN>.md`.
   * **Saran Perbaikan:** Tutup aplikasi *draw.io* terlebih dahulu sebelum melakukan *commit* atau mengarsipkan folder agar berkas sementara (`.bkp`) hilang secara otomatis.

## Kesimpulan

Sebagai bahan rujukan untuk pengerjaan Pertemuan 2, *repository* ini memberikan gambaran yang **sangat jelas mengenai cara mengorganisasi dua studi kasus (`LAB` dan `SIA`) beserta dokumentasi *review*-nya**. Apabila Anda mengadaptasi struktur ini, pastikan untuk membersihkan berkas *backup* sementara (`.bkp`), menghindari tanda titik ganda pada ekstensi, serta memastikan penamaan berkas tugas `SIA` sesuai dengan instruksi pada jobsheet.