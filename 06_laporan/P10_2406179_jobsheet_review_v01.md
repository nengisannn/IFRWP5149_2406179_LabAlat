# JOBSHEET REVIEW PRAKTIKUM PERTEMUAN 10
**Deployment Diagram: Dari Komponen ke Lingkungan Implementasi**

## 1. Identitas & Metadata Praktikum
* **Nama Mahasiswa:** Neng Isan Lopiani
* **NIM:** 2406179
* **Mata Kuliah:** Praktikum Analisis dan Desain Berorientasi Objek (IFRWP5149)
* **Institusi:** Institut Teknologi Garut – S1 Teknik Informatika
* **Pertemuan:** 10 (Deployment Diagram)
* **Repositori GitHub:** `IFRWP5149_2406179_LabAlat`
* **Lokasi Penyimpanan Berkas:** `06_laporan/P10_2406179_jobsheet_review_v01.md`

---

## 2. Tujuan Pembelajaran
Setelah mengikuti praktikum pertemuan ke-10 ini, mahasiswa mampu:
1. Menentukan *node* dan *execution environment* dari peran pemakai dan penyedia interface pada component diagram Pertemuan 9, tanpa mengarang infrastruktur yang tidak ditetapkan dokumen (**Indikator 10.1**).
2. Menentukan *artifact* yang memanifestasikan setiap komponen Pertemuan 9 dengan manifestation satu berbanding satu, dengan nama artifact tanpa ekstensi berkas karangan (**Indikator 10.1**).
3. Menempatkan setiap artifact pada node dengan *deployment relation* beralasan tertulis, serta membedakan penempatan yang tertelusur ke dokumen dari contoh keputusan desain (**Indikator 10.1**).
4. Menggambar *communication path* antar node mengikuti arah dependensi komponen Pertemuan 9, dengan label generik tanpa nama protokol karangan (**Indikator 10.2**).
5. Menjelaskan mengapa node dan artifact basis data pada contoh ini adalah contoh keputusan desain yang tidak wajib digambar (**Indikator 10.2**).
6. Memverifikasi kelengkapan berkas `.drawio` dan ekspor `.png` dengan *checklist* penilaian Bagian C.4.

---

## 3. Dasar Teori & Prinsip Praktikum

### A. Unsur Utama Deployment Diagram (OMG UML 2.5.1)
1. **Node:** Kubus tiga dimensi, sumber daya komputasi tempat artifact ditempatkan dan dijalankan. Nama node adalah keputusan desain.
2. **Device:** Node perangkat keras berstereotype `<<device>>`, misalnya perangkat yang dipakai pemakai.
3. **Execution Environment:** Kotak berstereotype `<<executionEnvironment>>` di dalam node; lingkungan perangkat lunak yang menjalankan artifact, tanpa nama produk karangan.
4. **Artifact:** Kotak berlipat berstereotype `<<artifact>>`; berkas hasil implementasi yang ditempatkan pada node. Nama artifact tanpa ekstensi berkas karangan.
5. **Manifestation:** Panah putus-putus berlabel `<<manifest>>` dari artifact ke komponen yang diwujudkannya.
6. **Deployment Relation:** Panah putus-putus berlabel `<<deploy>>` dari artifact ke node yang menampung dan menjalankannya.
7. **Communication Path:** Garis penghubung antar node berlabel generik (jalur komunikasi) karena dokumen tidak menetapkan protokol.

### B. Pemetaan Component Diagram (P09) ke Deployment Diagram (P10)

| Unsur Sumber (P09) | Representasi pada Deployment Diagram (P10) |
| :--- | :--- |
| Komponen antarmuka pemakai | Artifact pada node perangkat pemakai (`<<device>>`). |
| Komponen pengelola (penyedia interface) | Artifact pada node penyedia layanan, di dalam execution environment. |
| Dependency antarkomponen | Arah communication path antar node (jika komponen berbeda node). |
| Satu komponen | Tepat satu artifact (manifestation satu berbanding satu). |
| Dokumen keluaran (Bukti Pengajuan, Laporan Peminjaman, KHS) | Tidak digambar sebagai artifact. |
| Kalender Akademik (SIA) | Keputusan terbuka; tidak digambar sebagai artifact atau node. |

---

## 4. Hasil Praktikum

### A. Deployment Diagram Studi Kasus Laboratorium (`LAB`)
* **Berkas:** `04_model_analisis/P10/LAB/P10_2406179_LAB_deployment_v01.drawio` dan `P10_2406179_LAB_deployment_v01.png`.
* **Node:**
  * **Perangkat Pengguna (`<<device>>`):** Menampung artifact Antarmuka Peminjaman karena komponen antarmuka adalah titik masuk pemakai pada sequence Pertemuan 7.
  * **Server Aplikasi:** Memuat execution environment `<<executionEnvironment>>` Lingkungan Eksekusi Aplikasi, yang menjalankan artifact Layanan Peminjaman dan Layanan Peralatan.
  * **Server Basis Data (contoh keputusan desain):** Menampung artifact Basis Data LabAlat. Dokumen tidak menetapkan penyimpanan persisten, sehingga node dan artifact ini ditandai contoh keputusan desain dan tidak memanifestasikan komponen Pertemuan 9.
* **Artifact dan Manifestation (satu berbanding satu):**
  * Antarmuka Peminjaman → komponen Antarmuka Peminjaman.
  * Layanan Peminjaman → komponen Pengelola Peminjaman.
  * Layanan Peralatan → komponen Pengelola Peralatan.
* **Communication Path:** Perangkat Pengguna ke Server Aplikasi (karena Antarmuka Peminjaman bergantung pada Pengelola Peminjaman), dan Server Aplikasi ke Server Basis Data (hanya ada karena node basis data digambar sebagai contoh). Label generik "jalur komunikasi", tanpa nama protokol.

### B. Deployment Diagram Tugas Sistem Informasi Akademik (`SIA`)
* **Berkas:** `04_model_analisis/P10/SIA/P10_2406179_SIA_deployment_v01.drawio` dan `.png`.
* **Sumber:** Component diagram SIA Pertemuan 9 (`P09_2406179_SIA_component_v01.drawio`), tidak diubah.
* **Node:**
  * **Perangkat Pengguna (`<<device>>`):** Menampung artifact Antarmuka Hasil Studi, karena komponen antarmuka bersumber dari objek `:Sistem Hasil Studi` sebagai titik masuk pemakai.
  * **Server Aplikasi** dengan **Lingkungan Eksekusi Aplikasi (`<<executionEnvironment>>`):** Menjalankan artifact Layanan Nilai dan Layanan Mahasiswa, karena Pengelola Nilai dan Pengelola Mahasiswa adalah penyedia interface.
  * Node basis data tidak digambar karena dokumen tidak menetapkan penyimpanan persisten dan node ini tidak wajib.
* **Artifact dan Manifestation (satu berbanding satu):**

| Artifact | Komponen Pertemuan 9 | Node penampung (`<<deploy>>`) |
| :--- | :--- | :--- |
| Antarmuka Hasil Studi | Antarmuka Hasil Studi | Perangkat Pengguna |
| Layanan Nilai | Pengelola Nilai | Server Aplikasi (Lingkungan Eksekusi Aplikasi) |
| Layanan Mahasiswa | Pengelola Mahasiswa | Server Aplikasi (Lingkungan Eksekusi Aplikasi) |

* **Communication Path:** Perangkat Pengguna ke Server Aplikasi, berlabel generik "jalur komunikasi". Arahnya mengikuti dependency P09 Antarmuka Hasil Studi → Pengelola Nilai. Dependency Pengelola Nilai → Pengelola Mahasiswa tidak memerlukan jalur antar node karena keduanya berada pada server yang sama.
* **Alasan penempatan:** Layanan Nilai dan Layanan Mahasiswa ditempatkan pada server aplikasi yang sama karena Pengelola Nilai membutuhkan Layanan Mahasiswa (`<<dependency>>` P09); pemisahan ke node lain dapat diterima bila alasan tertulisnya konsisten.

### C. Keputusan Desain
* Nama node, nama artifact, dan topologi adalah keputusan desain; dokumen tidak menetapkan infrastruktur, nama server, protokol, maupun produk basis data.
* `KHS` tidak digambar sebagai artifact karena merupakan dokumen keluaran hasil baca atas data Mahasiswa dan Nilai Mata Kuliah. `Bukti Pengajuan` dan `Laporan Peminjaman` juga tidak digambar sebagai artifact.
* `Kalender Akademik` tetap menjadi keputusan terbuka dan tidak digambar sebagai artifact atau node pada tugas SIA.
* Komponen dan interface tidak didefinisikan ulang; yang ditambahkan pada pertemuan ini hanya node, artifact, dan penempatannya.
* Topologi LAB tidak disalin ke SIA: SIA tidak menggambar node basis data karena dokumen tidak menetapkannya.

### D. Pemetaan Struktur Direktori Repositori (`IFRWP5149_2406179_LabAlat`)
```text
IFRWP5149_2406179_LabAlat/
├── 00_administrasi/
│   ├── P10_2406179_logbook_v01.md                (checklist LAB)
│   └── P10_2406179_SIA_logbook_v01.md            (logbook SIA)
├── 01_skenario/                                  (Tetap, tidak diubah)
├── 03_latihan_tools/                             (Tetap)
├── 04_model_analisis/
│   ├── P03/ s.d. P09/                            (Tetap, tidak diubah)
│   └── P10/
│       ├── LAB/
│       │   ├── P10_2406179_LAB_deployment_v01.drawio
│       │   └── P10_2406179_LAB_deployment_v01.png
│       └── SIA/
│           ├── P10_2406179_SIA_deployment_v01.drawio
│           └── P10_2406179_SIA_deployment_v01.png
├── 05_model_desain/
└── 06_laporan/
    └── P10_2406179_jobsheet_review_v01.md        <-- (Berkas ini)
```

---

## 5. Analisis & Verifikasi Checklist Penilaian
1. **Manifestation:** Setiap artifact SIA tertelusur ke komponen Pertemuan 9 dengan `<<manifest>>` (3 dari 3). Pada LAB, tiga artifact aplikasi tertelusur ke komponen P09; artifact Basis Data LabAlat adalah contoh keputusan desain dan tidak memanifestasikan komponen.
2. **Deployment relation:** Setiap artifact SIA ditempatkan dengan `<<deploy>>` dan alasan tertulis (Bagian 4.B). Pada diagram LAB, panah `<<deploy>>` baru ada untuk Layanan Peminjaman dan Layanan Peralatan; panah untuk Antarmuka Peminjaman dan Basis Data LabAlat perlu ditambahkan pada revisi berikutnya.
3. **Notasi dan nama:** Node, device, dan execution environment memakai notasi yang benar. Nama artifact tanpa ekstensi berkas dan tanpa nama produk karangan.
4. **Communication path:** Menghubungkan node pemakai ke node penyedia mengikuti arah dependency komponen P09, dengan label generik tanpa nama protokol.
5. **Konsistensi dengan P09 sendiri:** Lingkungan SIA diturunkan dari tiga komponen P09 SIA milik sendiri dan tidak menyalin topologi LAB.
6. **Dokumen keluaran:** Bukti Pengajuan, Laporan Peminjaman, dan KHS tidak digambar sebagai artifact; Kalender Akademik tidak digambar sebagai artifact atau node.
7. **Catatan perbaikan diagram LAB:** Tulisan "Sever Aplikasi" perlu menjadi "Server Aplikasi", stereotype `<<componeny>>` pada Pengelola Peralatan menjadi `<<component>>`, `<<artifact>>>` pada artifact basis data kelebihan satu tanda `>`, dan nama "LAbAlat" menjadi "LabAlat".
8. **Catatan penamaan berkas:** Berkas SIA dan LAB pada folder P10 sudah sesuai pola `P10_2406179_<LAB|SIA>_deployment_v01`, masing-masing disertai ekspor PNG. Berkas P09/LAB masih memakai awalan `P08_` (catatan dari review P09) dan tidak diubah.
9. **Berkas sumber:** Seluruh berkas `.drawio` dapat dibuka kembali dan diekspor ke PNG.

---

## 6. Kesimpulan
Deployment diagram Pertemuan 10 menempatkan komponen Pertemuan 9 pada lingkungan implementasi: komponen diwujudkan sebagai artifact, artifact ditempatkan pada node, dan node dihubungkan oleh communication path yang mengikuti arah dependensi komponen. Nama node, nama artifact, dan topologi dicatat sebagai keputusan desain beralasan tertulis, termasuk keputusan tidak menggambar node basis data pada SIA, tidak menjadikan KHS sebagai artifact, dan membiarkan Kalender Akademik sebagai keputusan terbuka.
