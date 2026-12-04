# Laporan Tinjauan dan Evaluasi Struktur Proyek (Pertemuan 1)

**Konteks Evaluasi:** Penilaian kesiapan *workspace* dan kelengkapan artefak praktikum (Mata Kuliah: Analisis dan Desain Berorientasi Objek - `IFRWP5149`) berdasarkan standar operasional prosedur (SOP) pada Modul Praktikum Pertemuan 1.
**Objek Tinjauan:** *Repository* proyek milik mahasiswa dengan NIM `2406179` (`IFRWP5149_2406179_LabAlat`).

---

## Ringkasan Evaluasi

Secara keseluruhan, penataan *workspace* pada proyek ini sudah **Sangat Baik (Outstanding)** dalam hal kedisiplinan struktur direktori dan pemisahan fase pengerjaan. Pemilik proyek berhasil mengimplementasikan kerangka dasar yang diminta pada modul dengan sangat rapi, bahkan telah melanjutkannya untuk kebutuhan pertemuan-pertemuan berikutnya.

---

## Analisis Kesesuaian terhadap SOP Modul 1

### 1. Penamaan dan Struktur Direktori Induk
* **Temuan:** Folder utama dinamai `IFRWP5149_2406179_LabAlat` dan berisi subfolder utama mulai dari `00_administrasi`, `01_skenario`, `02_template`, `03_latihan_tools`, `04_model_analisis`, hingga `06_laporan`, serta dilengkapi berkas `README.md`.
* **Evaluasi:** Sangat sesuai dengan pola penamaan `IFRWP5149_<NIM>_LabAlat` yang diwajibkan pada SOP butir 2a dan 2b. Pemilik proyek konsisten mempertahankan satu folder induk tanpa membuat folder duplikat (seperti *final* atau *revisi*). *(Catatan minor: Subfolder `05_model_desain` belum terlihat dalam daftar direktori, kemungkinan karena tahap pengerjaan belum mencapai fase desain).*

### 2. Kelengkapan Artefak Pertemuan 1 (P01)
* **Administrasi & Laporan:** Berkas `P01_2406179_logbook_v01.md` dan `P01_2406179_laporan_singkat_v01.md` telah tersedia pada direktori masing-masing sesuai aturan penamaan berkas (`P<dua digit>_<NIM>_<jenis_artefak>_v<dua digit>.md`).
* **Skenario & Template:** Berkas `S-ORI-01_orientasi_kasus_v01.md` dan `template_metadata_artefak_v01.md` sudah tersimpan di folder yang tepat (`01_skenario` dan `02_template`).
* **Artefak Latihan Kakas:** Di dalam `03_latihan_tools/P01/`, terdapat pasangan berkas sumber (`.drawio`) dan hasil ekspor gambar (`.png`). Hal ini memenuhi syarat kesetaraan bukti capaian yang mewajibkan penyerahan berkas yang dapat disunting kembali beserta pratinjau gambarnya.

---

## Catatan Temuan & Saran Perbaikan Teknis (Red Flags)

Meskipun secara struktural proyek ini sangat rapi, terdapat beberapa detail teknis pada penamaan berkas di direktori latihan (`03_latihan_tools`) yang perlu diperhatikan agar terhindar dari kendala saat pemeriksaan otomatis maupun manual:

1. **Kesalahan Tanda Titik Ganda (*Double Dot*) pada Ekstensi Berkas**
   * **Bukti Teks:** `P01_2406179_latihan_activity_v01..png` dan `P01_2406179_latihan_activity_v01.drawio..drawio` (juga ditemukan pada artefak P03 seperti `P03_2406179_usecase_v01..png`).
   * **Analisis Masalah:** Penulisan tanda titik ganda (`..png`) atau ekstensi berulang (`.drawio..drawio`) tidak sesuai dengan konvensi penamaan standar dan berpotensi menyebabkan kegagalan sistem saat mengenali tipe berkas atau saat dibuka oleh perangkat lunak tertentu.
   * **Saran Perbaikan:** Pastikan saat menyimpan atau mengekspor dari *draw.io*, ekstensi tidak diketik ulang secara manual jika aplikasi sudah menambahkannya secara otomatis. Nama berkas seharusnya `P01_2406179_latihan_activity_v01.png` dan `P01_2406179_latihan_activity_v01.drawio`.

2. **Kesalahan Tanda Baca pada Berkas Logbook Pertemuan 6**
   * **Bukti Teks:** `00_administrasi/P06_2406179_logbook_v01,md`
   * **Analisis Masalah:** Penggunaan tanda koma (`,md`) alih-alih tanda titik (`.md`) membuat berkas tersebut tidak terbaca sebagai dokumen *Markdown* standar.
   * **Saran Perbaikan:** Ubah nama berkas tersebut menjadi `P06_2406179_logbook_v01.md`.

3. **Pemisahan Artefak Latihan vs. Model Analisis Tervalidasi**
   * **Bukti Teks:** Adanya subfolder `P01`, `P02`, `P03`, `P04` di dalam `03_latihan_tools`, sementara `04_model_analisis` mulai terisi sejak `P03` hingga `P06`.
   * **Analisis Masalah:** Untuk konteks Pertemuan 1, penyimpanan di `03_latihan_tools/P01` sudah tepat guna mencegah diagram uji dianggap sebagai model analisis final. Pemilik proyek juga sudah disiplin menjaga agar folder `04_model_analisis` tidak tercampur dengan file latihan P01.

---

## Kesimpulan

Jika Anda menggunakan *repository* ini sebagai referensi untuk menyusun proyek Anda sendiri, **struktur direktori dan alur pengarsipan versi (`v01`) pada proyek ini sangat layak untuk dijadikan acuan**. Namun, pastikan Anda **tidak meniru** kesalahan pengetikan ekstensi berkas (seperti tanda titik ganda atau tanda koma pada ekstensi) agar berkas Anda memenuhi seluruh *checklist* validasi kualitas pada Jobsheet Pertemuan 1.