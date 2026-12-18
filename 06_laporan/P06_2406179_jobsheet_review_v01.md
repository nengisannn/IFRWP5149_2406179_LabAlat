# LAPORAN PRAKTIKUM ANALISIS DAN DESAIN BERORIENTASI OBJEK
**Pertemuan 6: Activity Diagram (Dari Skenario ke Alur Aktivitas)**

**Identitas Mahasiswa**
* **Nama Mahasiswa:** NENG ISAN LOPIANI 
* **NIM:** 2406179
* **Mata Kuliah:** Praktikum Analisis dan Desain Berorientasi Objek (IFRWP5149)
* **Program Studi:** S1 Teknik Informatika – Institut Teknologi Garut
* **Judul Kasus:** Sistem Informasi Akademik (SIA)

---

## 1. Tujuan Praktikum
Setelah melaksanakan praktikum pada Pertemuan 6 ini, mahasiswa diharapkan mampu:
1. Menyusun alur utama (*main flow*) dari skenario *use case* menjadi *Activity Diagram* dengan menempatkan tepat satu *initial node*, urutan *action* yang logis, dan *activity final node* yang terhubung tanpa alur terputus.
2. Memodelkan alur alternatif (*alternative/exception flow*) menggunakan percabangan bersyarat (*decision*) yang dilengkapi label *guard* secara saling lepas dan tuntas, lalu menyatukannya kembali melalui *merge*.
3. Mendistribusikan setiap *action* (tindakan) secara akurat ke dalam *swimlane* (partisi aktivitas) berdasarkan aktor yang bertanggung jawab maupun entitas Sistem.
4. Menjaga keterlacakan (*traceability*) antara artefak spesifikasi tekstual (tabel skenario) dengan representasi alur dinamis pada diagram.

## 2. Dasar Teori
Berdasarkan spesifikasi OMG UML 2.5.1, *Activity Diagram* digunakan untuk memodelkan logika sekuensial dan kontrol alur dari sebuah proses bisnis atau *use case*. Transformasi dari tabel skenario ke *Activity Diagram* melibatkan pemetaan kolom pelaku ke dalam **Swimlane**. 

Aktivitas digambarkan dalam bentuk **Action** bersudut tumpul dengan menggunakan format "Kata Kerja + Objek". Percabangan logika direpresentasikan oleh simbol belah ketupat (**Decision**) yang mengevaluasi kondisi spesifik (*guard* dalam kurung siku `[...]`), dan setiap jalur percabangan yang tidak mengarah langsung ke akhir aktivitas harus disatukan kembali menggunakan instrumen **Merge** agar integritas alur tetap terjaga hingga mencapai **Activity Final Node**.

## 3. Analisis Hasil Pemodelan (Domain SIA)
Berdasarkan skenario yang telah disusun pada pertemuan sebelumnya, telah dimodelkan lima *Activity Diagram* utama untuk sistem SIA. Pemodelan ini menunjukkan pemisahan tanggung jawab yang jelas antara aktor dan sistem melalui *swimlane* dua partisi.

### A. Alur Aktivitas Keputusan Multi-Tahap
* **Proses Keputusan KRS (Dosen Wali):** 
  Diagram ini (`P06_2406179__SIA_activity_proses_keputusan_krs_v01`) mendemonstrasikan logika kontrol yang cukup kompleks dengan menempatkan dua percabangan (*decision*) secara berurutan. 
  1. *Decision* pertama mengevaluasi status kelayakan data dengan *guard* `[dapat diproses]` dan `[tidak dapat diproses]`. Apabila tidak dapat diproses, alur langsung dialihkan menuju *activity final node*.
  2. *Decision* kedua mengevaluasi keputusan akhir aktor dengan *guard* `[disetujui]` (mengubah status KRS menjadi Disetujui) dan `[ditolak]` (mengubah status menjadi Ditolak). Kedua jalur ini kemudian bertemu pada simpul *merge* sebelum proses dinyatakan selesai.

### B. Alur Aktivitas Transaksional dan Validasi
* **Kelola Jadwal Kuliah (Admin Akademik):** 
  Pada diagram ini (`P06_2406179__SIA_activity_kelola_jadwal_kuliah_v01`), proses interaksi data dimodelkan melalui *action* "Mengisi atau mengubah data jadwal kuliah" yang memicu validasi oleh Sistem. Node *decision* `Data jadwal valid?` secara presisi memecah alur menjadi dua kondisi operasional: `[valid]` yang berujung pada konfirmasi penyimpanan, dan `[tidak valid]` yang memaksa sistem menampilkan pesan kesalahan.

### C. Alur Aktivitas Penelusuran Informasi (Read-Only)
Ketiga diagram berikut memodelkan pola akses informasi dengan logika pencegahan kegagalan (*fail-safe*) yang konsisten, yakni memvalidasi ketersediaan data sebelum menampilkannya:
* **Lihat Jadwal Kuliah (Mahasiswa):** Sistem mengevaluasi *guard* `[tersedia]` untuk menampilkan jadwal, atau `[belum tersedia]` untuk memberikan umpan balik informatif kepada pengguna.
* **Lihat Kalender Akademik (Civitas Akademika):** Menunjukkan generalisasi aktor yang diwakili oleh entitas "Civitas Akademika" di dalam *swimlane*, membuktikan bahwa diagram mewarisi kapabilitas yang telah didefinisikan pada diagram *use case* (Pertemuan 4).
* **Lihat KHS (Mahasiswa):** Sistem menggunakan percabangan `KHS tersedia?` untuk mengatur alur prapublikasi nilai, secara ketat menyembunyikan data jika *guard* terpenuhi sebagai `[belum tersedia]`.

## 4. Evaluasi Keterlacakan (Traceability)
1. **Integritas Simpul (Node):** Seluruh lima diagram yang dievaluasi telah memenuhi standar validitas graf berarah, di mana masing-masing hanya memiliki satu *initial node* (titik awal berwarna hitam penuh) dan satu *activity final node* (titik hitam berpita). Tidak ada tindakan (*action*) yang menggantung (*dangling state*).
2. **Kesesuaian Guard:** Penggunaan teks bersyarat di dalam kurung siku (`[valid]`, `[belum tersedia]`, `[disetujui]`) telah menutupi semua kemungkinan kondisi Boolean yang saling lepas (mutually exclusive) sehingga menghindari kebingungan eksekusi alur sistem.
3. **Kesesuaian Aktor:** Penamaan *swimlane* ("Mahasiswa", "Admin Akademik", "Civitas Akademika", "Dosen Wali", dan "Sistem") selaras secara sempurna dengan metadata pelaku utama dan respon sistem dari tabel *Use Case Scenario* versi terdahulu.

## 5. Kesimpulan
Perancangan *Activity Diagram* pada domain Sistem Informasi Akademik telah berhasil mentransformasikan spesifikasi tekstual skenario menjadi representasi visual perilaku dinamis yang terstruktur. Penggunaan *decision* dan *merge* terbukti sangat esensial dalam mengakomodasi alur alternatif tanpa merusak *main flow*. Pemodelan ini tidak hanya memverifikasi alur logika prasyarat sistem—seperti pengecekan ketersediaan data maupun validitas input—tetapi juga menghasilkan fondasi yang kuat bagi tahapan perancangan sistem tingkat lanjut (*sequence diagram* dan spesifikasi antarmuka pengguna).