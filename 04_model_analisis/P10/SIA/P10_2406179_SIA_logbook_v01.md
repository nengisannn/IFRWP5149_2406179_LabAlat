# Logbook P10 – Deployment Diagram SIA (2406179)

Berkas: `04_model_analisis/P10/SIA/P10_2406179_SIA_deployment_v01.drawio` + `.png`
Sumber: `04_model_analisis/P09/SIA/P09_2406179_SIA_component_v01.drawio` (tidak diubah).

## Langkah 1 – Node (nama = keputusan desain)
Komponen P09 SIA: Antarmuka Hasil Studi (sumber objek :Sistem Hasil Studi, membutuhkan Layanan Nilai), Pengelola Nilai (class Nilai Mata Kuliah, menyediakan Layanan Nilai, membutuhkan Layanan Mahasiswa), Pengelola Mahasiswa (class Mahasiswa, menyediakan Layanan Mahasiswa).
- **Perangkat Pengguna (<<device>>)**: Antarmuka Hasil Studi adalah pemakai interface (titik masuk pemakai, sequence P7), jadi ditempatkan pada perangkat pemakai. Nama perangkat tidak ditetapkan dokumen.
- **Server Aplikasi** + **Lingkungan Eksekusi Aplikasi (<<executionEnvironment>>)**: Pengelola Nilai dan Pengelola Mahasiswa adalah penyedia interface (Layanan Nilai, Layanan Mahasiswa), jadi dijalankan pada node penyedia layanan. Nama generik, tanpa nama produk.
- Node basis data tidak digambar: dokumen tidak menetapkan penyimpanan persisten dan node ini tidak wajib.

## Langkah 3 – Artifact dan <<manifest>> (satu berbanding satu)
| Artifact | Memanifestasikan komponen P09 | Alasan nama |
|---|---|---|
| Antarmuka Hasil Studi | Antarmuka Hasil Studi | Mengikuti nama komponen antarmuka; tanpa ekstensi berkas. |
| Layanan Nilai | Pengelola Nilai | Mengikuti nama interface yang disediakan komponen (pola sama dengan artifact Layanan Peminjaman pada LAB). |
| Layanan Mahasiswa | Pengelola Mahasiswa | Mengikuti nama interface yang disediakan komponen. |

## Langkah 4 – <<deploy>> dan communication path
- Antarmuka Hasil Studi -> Perangkat Pengguna: titik masuk pemakai ada di perangkat pemakai.
- Layanan Nilai -> Server Aplikasi (Lingkungan Eksekusi Aplikasi): penyedia Layanan Nilai dijalankan pada node penyedia layanan.
- Layanan Mahasiswa -> Server Aplikasi (Lingkungan Eksekusi Aplikasi): penyedia Layanan Mahasiswa dijalankan pada node penyedia layanan; ditempatkan di server yang sama dengan Layanan Nilai karena Pengelola Nilai bergantung pada Pengelola Mahasiswa (<<dependency>> P09), sehingga keduanya tidak perlu jalur antar node.
- Communication path: **Perangkat Pengguna – Server Aplikasi**, label generik "jalur komunikasi". Alasan: Antarmuka Hasil Studi bergantung pada Pengelola Nilai (<<dependency>> P09), jadi perangkat pemakai harus dapat bertukar pesan dengan server aplikasi. Protokol tidak ditetapkan dokumen, tidak ditulis.

## Langkah 5 – Pemeriksaan checklist C.4
✓ Setiap artifact tertelusur ke komponen Pertemuan 9 dengan manifestation <<manifest>> (3 dari 3; tidak ada artifact basis data).
✓ Setiap artifact ditempatkan pada node dengan <<deploy>> dan alasan tertulis (di atas).
✓ Node, device, execution environment memakai notasi benar; nama ditandai keputusan desain.
✓ Nama artifact tanpa ekstensi berkas dan tanpa nama produk.
✓ Communication path mengikuti arah dependensi komponen P09 (Antarmuka -> Pengelola Nilai), label generik.
✓ Lingkungan implementasi konsisten dengan komponen P09 SIA sendiri (tiga komponen, dua node), bukan salinan topologi LAB (tanpa node basis data).
✓ Node/artifact basis data tidak digambar; alasan tertulis konsisten.
✓ **KHS bukan artifact**: KHS adalah dokumen keluaran hasil baca atas data Mahasiswa dan Nilai Mata Kuliah. **Kalender Akademik tetap keputusan terbuka**, tidak digambar sebagai artifact atau node. Bukti Pengajuan dan Laporan Peminjaman juga tidak digambar.
✓ Nama berkas/folder sesuai pola P10 (`04_model_analisis/P10/SIA/P10_2406179_SIA_deployment_v01.drawio`), PNG menyertai .drawio.
