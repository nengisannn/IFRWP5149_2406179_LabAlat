# Logbook P07 — Sequence Diagram SIA

**Nama:** Neng Isan Lopiani  
**NIM:** 2406179  
**Mata kuliah:** Praktikum Analisis dan Desain Berorientasi Objek  
**Artefak:** `P07_2406179_SIA_sequence_v01`

## Acuan yang digunakan
1. Jobsheet Praktikum ADBO Pertemuan 7, bagian C.3 (halaman 127–128) untuk alur Input Nilai sampai Lihat KHS dan peserta wajib.
2. `01_skenario/P05_SIA_skenario_v01.md` serta `04_model_analisis/P05/SIA/P05_2406179_SIA_skenario_v01.drawio` untuk skenario SIA-UC08 dan SIA-UC09.
3. `04_model_analisis/P06/SIA/P06_2406179__SIA_activity_v01.drawio` untuk activity diagram SIA yang tersedia dalam ZIP.

## Ringkasan hasil
Sequence diagram dibuat dengan lima peserta: Dosen, `:Sistem Hasil Studi`, `:Nilai Mata Kuliah`, Admin Akademik, dan Mahasiswa. Alur mencakup input nilai oleh dosen, validasi rentang nilai, penyimpanan dengan status **Belum Terpublikasi**, pemeriksaan dan pengesahan oleh Admin Akademik, publikasi nilai, pemberitahuan hasil studi, serta proses Mahasiswa melihat KHS.

Dua fragmen `alt` digunakan untuk:
- nilai valid dibandingkan nilai di luar rentang yang sah;
- semester yang nilainya sudah dipublikasikan dibandingkan semester yang belum dipublikasikan.

Method domain yang ditulis eksplisit mengikuti Jobsheet: `inputNilai()` dan `publikasikan()` pada `:Nilai Mata Kuliah`. KHS ditampilkan sebagai hasil kepada Mahasiswa, bukan sebagai lifeline.

## Catatan kesesuaian dan batas acuan
- Jobsheet menyebut bahwa kandidat class SIA dari perangkat pendamping Pertemuan 7 menjadi acuan objek. Di dalam ZIP yang diberikan, file kandidat class SIA P07 tidak ditemukan. Karena itu, nama objek dan method domain dibatasi pada yang disebut secara eksplisit di Jobsheet; tidak dibuat class domain tambahan.
- Activity diagram SIA utama di ZIP menampilkan Dosen, Sistem, dan Mahasiswa serta alur input nilai dan lihat KHS, tetapi tidak menampilkan Admin Akademik/pengesahan/publikasi. Bagian Admin Akademik dan publikasi ditambahkan karena diwajibkan secara eksplisit oleh Jobsheet Pertemuan 7.
- Skenario P05 menyebut validasi nilai dan penyimpanan, sedangkan Jobsheet P07 memperjelas status awal nilai sebagai belum terpublikasi dan proses publikasi setelah pengesahan.

## Pemeriksaan
- [x] Judul mencantumkan SIA-UC08 dan SIA-UC09.
- [x] Lima peserta wajib ditampilkan.
- [x] Urutan input nilai, pengesahan/publikasi, dan lihat KHS ditampilkan dari atas ke bawah.
- [x] Fragmen `alt` memiliki dua kondisi yang saling membedakan.
- [x] Method `inputNilai()` dan `publikasikan()` ditempatkan pada `:Nilai Mata Kuliah`.
- [x] KHS tidak dijadikan lifeline.
- [x] File Draw.io dan PNG disediakan.
