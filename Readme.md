# OrderTrack L1 Application Support — Incident Response & Operational Runbook (v2.4)

## 1. Penjelasan Singkat Repository
Repositori ini berisi dokumentasi penanganan insiden (*Incident Management*), triase antrean tiket, kepatuhan prosedur (*Digital Compliance*), eskalasi teknis ke *Engineering (L2/Dev)*, serta panduan pengguna (*User Guide*) untuk aplikasi distribusi **OrderTrack (v2.4)**.

Dokumentasi ini mencakup alur kerja *L1 Application & Customer Support (On-Site)* pada periode tutup buku mingguan distributor (Senin pagi) pasca-*deployment* rilis v2.4 Minggu malam pukul 22:00 WIB.

### Parameter Lingkungan Sistem (Release Baseline v2.4)
- **Waktu Deployment:** Minggu, 22:00 WIB.
- **Perubahan Utama v2.4:**
  1. Pembaruan mekanisme *session management* dan validasi *auth token*.
  2. Migrasi *outbound mail sender* untuk fitur *Reset Password* ke domain baru (`noreply@ordertrack-sys.id`).
- **Kebijakan Digital Compliance:** Pembuatan akun baru dengan hak akses tinggi (*Admin / Approval*) **wajib** melalui portal tiket resmi dan melampirkan persetujuan tertulis (*written approval*) dari *System Owner* sebelum eksekusi pada sistem *production*.

---

## 2. Prioritas, Alasan & Digital Compliance

Penanganan antrean tiket diurutkan berdasarkan **dampak bisnis (*Business Impact*)**, **urgensi operasional (*Urgency*)**, dan **korelasi teknis** untuk mencegah duplikasi eskalasi ke tim Developer.

### Tabel Triase & Rencana Eksekusi L1

| Urutan Eksekusi | ID Tiket | Pelapor & Cabang | Severity / SLA | Klasifikasi Teknis | Tindakan L1 & Alasan Penanganan |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **#102, #103, #106** *(Sub-isu 504)* | Admin Bandung, Surabaya, Medan | **P1 — Critical** *(Major Incident)* | `API / Gateway Timeout (504)` pada *Write Transaction* | **Tindakan:** Gabungkan menjadi 1 *Master Incident*, kirim *holding statement* agar user menghentikan percobaan *submit* berulang, lalu eskalasi segera ke L2/Dev.<br>**Alasan:** Menghentikan proses *order* dan *dispatch* pengiriman lintas wilayah di hari tutup buku. Antrean truk di gudang menimbulkan dampak logistik langsung. |
| **2** | **#106** *(Sub-isu Login)* | Admin Medan | **P2 — High** | `Auth Token / Session Mismatch` *(Dampak v2.4)* | **Tindakan:** Berikan instruksi pembersihan *session/cookies* browser secara langsung.<br>**Alasan:** Menghalangi akses masuk user, namun disebabkan langsung oleh perubahan *session login* v2.4 sehingga dapat diselesaikan di level L1 tanpa melibatkan L2. |
| **3** | **#104** | Admin Semarang | **P2 — High** | `Outbound Email Filtering / SPF-DKIM` *(Dampak v2.4)* | **Tindakan:** Arahkan cek folder *Spam/Junk* untuk domain `noreply@ordertrack-sys.id`. Jika terblokir di *mail gateway* cabang, eskalasi *whitelisting* ke IT Infra.<br>**Alasan:** Menghambat akses admin saat tutup buku, dengan akar masalah yang sudah teridentifikasi dari perubahan domain pengirim email v2.4. |
| **4** | **#105** | Staf Gudang Bekasi | **P3 — Medium** | `Client-Side Cache / Master Data Sync` | **Tindakan:** Pandu *Force Sync Master Data* & *Hard Refresh*. Jika harga `SKU-992` di database tetap berbeda, teruskan ke tim *Master Data/Pricing*.<br>**Alasan:** Hanya berdampak pada satu SKU spesifik (`SKU-992`) dan tidak mengganggu operasional transaksi utama. |
| **5** | **#101** | Area Sales Manager *(via WA Pribadi)* | **P4 — Compliance Hold** | `Unauthorized Privileged Access Request` | **Tindakan:** **Tahan eksekusi (On-Hold)**, tolak pemrosesan via WA pribadi, dan arahkan untuk membuat tiket resmi dengan lampiran *approval* tertulis dari *System Owner*.<br>**Alasan:** Melanggar aturan *Digital Compliance* (jalur tidak resmi dan tanpa persetujuan tertulis). Eksekusi tanpa dokumen resmi melanggar standar audit keamanan sistem. |

---
(Catatan: Tiket #106 dipecah menjadi dua tindakan karena memuat keluhan login dari pelapor utama yang selesai di L1, serta laporan error 504 dari rekan kerjanya yang digabungkan ke eskalasi P1).

### Penanganan Khusus Tiket #101 (Penegakan Digital Compliance)
Meskipun pelapor (*Area Sales Manager*) membutuhkan akun untuk rapat pukul 10:00 WIB, permintaan akun baru dengan hak akses *Admin Regional* dan *Approval Diskon* wajib ditahan (*On-Hold*) hingga persyaratan administratif terpenuhi.

**Langkah Penanganan L1:**
1. **Pencatatan Audit:** Catat permintaan ini ke log tiket internal sebagai bukti bahwa permintaan masuk melalui kanal di luar prosedur.
2. **Respons Komunikasi (WhatsApp):** Tolak pembuatan akun secara sopan dengan merujuk pada kebijakan *Digital Compliance*, sekaligus berikan panduan jalur resmi agar pemohon dapat segera melengkapi dokumen sebelum pukul 10:00 WIB.

**Balasan Resmi L1 ke Area Sales Manager:**
> *"Selamat pagi Pak Manager. Terima kasih informasinya. Untuk pembuatan akun Admin Regional beserta hak akses approval diskon untuk Ibu Rina, mohon maaf saat ini belum bisa langsung saya aktifkan karena sesuai aturan Digital Compliance perusahaan, setiap pembuatan akun dengan hak akses Admin/Approval wajib tercatat melalui Portal Tiket resmi dan melampirkan persetujuan tertulis dari System Owner sebelum akun dibuat di sistem.*
>
> *Supaya bisa langsung saya kerjakan dan siap sebelum meeting jam 10.00, mohon bantuannya untuk segera submit tiket di Portal OrderTrack dan lampirkan bukti persetujuan tertulis dari System Owner (bisa berupa forward/screenshot email approval dari System Owner). Begitu tiket dan lampirannya masuk ke antrean, akan langsung saya prioritaskan pembuatannya. Terima kasih atas kerja samanya, Pak."*

---

## 3. Laporan Eskalasi (L1 ke L2 / Engineering Team)

Tiket **#102, #103, dan #106** dikonsolidasikan menjadi satu laporan eskalasi insiden kritis (**P1**) karena memiliki gejala teknis dan akar indikasi yang sama pasca-*deployment* OrderTrack v2.4.

### Detail Tiket Eskalasi
- **Ticket / Incident ID:** `INC-2026-0042` *(Linked: #102, #103, #106)*
- **Timestamp:** Senin, 08:36 WIB
- **Environment:** Production (`OrderTrack v2.4` — Deployed Minggu, 22:00 WIB)
- **Reporter:** Dwi Hendra Ramadhan — L1 Application & Customer Support (On-Site)
- **Target Escalation:** L2 Application Support & Backend Engineering Team
- **Severity:** **P1 — Critical** *(Multi-Region Outage / Weekly Closing Day)*

### 1. Ringkasan Dampak Bisnis (Business Impact)
Terjadi kegagalan transaksi kritis (`HTTP 504 Gateway Timeout`) secara serentak di minimal 3 region berbeda (**Bandung, Surabaya, Medan**) sejak pukul 08:05 WIB, bertepatan dengan jadwal tutup buku mingguan distributor.
- **Fitur Terdampak:** Endpoint `Submit Order` dan `Konfirmasi Pengiriman`.
- **Dampak Lapangan:** Proses pengiriman barang tertahan (truk pengiriman antre di gudang Surabaya) dan penginputan order mingguan terhenti di cabang Bandung dan Medan.

### 2. Reproduksi & Pola Kejadian
- **Endpoint 1 — Submit Order (Bandung & Medan):**
  - *Langkah:* User mengisi form order lalu menekan tombol **Submit Order**.
  - *Hasil:* Aplikasi mengalami *loading* selama ±30–60 detik sebelum memunculkan pesan `ERR_504: Gateway Timeout`. Pengecekan pada sisi UI menunjukkan stok tidak berkurang (tidak terjadi *double deduction*), namun data *draft order* pada form pengguna terhapus.
- **Endpoint 2 — Konfirmasi Pengiriman (Surabaya):**
  - *Langkah:* Admin gudang menekan tombol **Konfirmasi Pengiriman** pada dokumen pengiriman yang siap jalan.
  - *Hasil:* Aplikasi mengalami *loading* terus-menerus hingga muncul `504 Gateway Timeout`. Status surat jalan gagal diperbarui menjadi terkonfirmasi.

### 3. Hasil Pengecekan Awal L1 (Triage Findings)
- **Konektivitas & Health Check Dasar:** Halaman *login*, *dashboard*, dan *katalog produk* dapat diakses secara normal dari ketiga cabang terdampak (mengeliminasi dugaan gangguan jaringan/ISP lokal cabang).
- **Korelasi Rilis:** Insiden muncul pada jam sibuk pertama (Senin pagi) setelah *deployment* OrderTrack v2.4 pada Minggu malam pukul 22:00 WIB (yang menyertakan perubahan mekanisme *session/token*).
- **Hipotesis Awal L1:** Indikasi kuat terjadinya *bottleneck* atau *connection pool exhaustion* pada database saat trafik puncak, *table lock* pada proses validasi stok/order, atau regresi pada *middleware* validasi token v2.4 saat memproses *request POST* transaksi.

### 4. Mitigasi Sementara yang Sudah Dilakukan L1
- Mengirimkan *holding statement* kepada Admin Distributor Bandung, Surabaya, dan Medan agar menghentikan percobaan klik ulang (*retry*) secara beruntun guna mencegah penumpukan antrean *request* (*request queue*) di server.
- Mengarahkan cabang untuk mencatat rekapitulasi *order* dan surat jalan secara *offline* sementara waktu hingga layanan transaksi kembali normal.

### 5. Action Required (L2 / Engineering)
1. Segera periksa *APM / Server Logs*, konfigurasi *API Gateway timeout*, serta status *Database Lock* dan penggunaan *CPU/Memory* pada klaster *Production*.
2. Evaluasi apakah diperlukan penerapan *hotfix* segera atau *rollback* parsial pada komponen v2.4 mengingat urgensi jadwal tutup buku mingguan distributor hari ini.

---

## 4. User Guide (Panduan Penanganan Mandiri & Operasional Cabang)

Panduan ini disusun bagi **Admin Distributor** dan **Staf Gudang** untuk mengatasi kendala teknis yang muncul setelah pembaruan sistem **OrderTrack v2.4**.

---

### Panduan 1: Mengatasi Error `"Invalid Session / Token Expired"` Saat Login (Tiket #106)

#### Penyebab
Pembaruan sistem OrderTrack v2.4 memperketat mekanisme keamanan sesi *login*. Sisa data *login* versi sebelumnya yang masih tersimpan otomatis di *browser* komputer Anda bentrok dengan sistem validasi keamanan yang baru.

#### Langkah Perbaikan (Estimasi: 2 Menit)
1. **Opsi A — Cara Tercepat (Langsung Bekerja):**
   - Buka jendela penyamaran (**Incognito / Private Window**) pada *browser* Anda dengan menekan tombol **`Ctrl + Shift + N`** (Google Chrome / Microsoft Edge).
   - Buka kembali alamat web **OrderTrack**, lalu silakan *login* menggunakan *username* dan *password* Anda seperti biasa.
2. **Opsi B — Perbaikan Permanen pada Browser Utama:**
   - Tutup seluruh tab aplikasi **OrderTrack** yang sedang terbuka.
   - Tekan tombol **`Ctrl + Shift + Delete`** secara bersamaan pada *keyboard*.
   - Pada bagian **Time range** (Rentang waktu), pilih **`All time`** (Semua waktu).
   - Pastikan hanya mencentang kotak **`Cookies and other site data`** dan **`Cached images and files`** *(jangan mencentang Saved passwords agar kata sandi tersimpan tidak terhapus)*.
   - Klik tombol **`Clear data`**, tutup aplikasi *browser* sepenuhnya, lalu buka kembali dan lakukan *login*.

---


### Panduan 2: Email Reset Password Tidak Masuk ke Inbox (Tiket #104)

#### Penyebab
Mulai versi v2.4, sistem OrderTrack mengirimkan email *reset password* menggunakan alamat pengirim baru: **`noreply@ordertrack-sys.id`**. Karena alamat ini baru digunakan, filter keamanan email perusahaan sering kali mengarahkannya ke folder promosi atau *spam*.

#### Langkah Perbaikan
1. Buka aplikasi email Anda, lalu periksa folder **`Spam`**, **`Junk`**, atau **`Promotions`**.
2. Ketik **`noreply@ordertrack-sys.id`** pada kolom pencarian di bagian atas email.
3. Jika email *reset password* ditemukan di dalam folder *Spam*:
   - Buka email tersebut dan klik tombol **`Not Spam`** / **`Bukan Spam`** (tautan *reset password* umumnya dinonaktifkan selama email masih berada di folder *Spam*).
   - Simpan alamat **`noreply@ordertrack-sys.id`** ke dalam daftar kontak email Anda agar email sistem berikutnya selalu masuk ke **Inbox** utama.
4. **Jika email tetap tidak ditemukan setelah 10 menit:** Balas tiket Anda di Portal OrderTrack dengan mencantumkan alamat email terdaftar Anda. Tim Support akan segera berkoordinasi dengan tim IT/Mail Server untuk membuka blokir (*whitelisting*) domain `ordertrack-sys.id`.

---

### Panduan 3: Harga Produk Tidak Sesuai Katalog Terbaru (Tiket #105)

#### Penyebab
Meskipun aplikasi sudah diperbarui ke versi v2.4, aplikasi masih menyimpan salinan daftar harga lama (*local cache*) di perangkat Anda untuk mempercepat pemuatan halaman, sehingga pembaruan harga bulan berjalan (seperti pada **`SKU-992`**) belum tampil.

#### Langkah Perbaikan
1. Pastikan koneksi internet di area gudang dalam kondisi stabil.
2. Pada halaman utama aplikasi **OrderTrack**, lakukan muat ulang paksa (**Hard Refresh**) dengan menekan tombol **`Ctrl + F5`** (Windows) atau **`Cmd + Shift + R`** (Mac).
3. Masuk ke menu **Pengaturan / Master Data**, lalu klik tombol **`Sinkronisasi Data (Sync Master)`** dan tunggu hingga notifikasi sinkronisasi selesai muncul.
4. Cek kembali harga produk **`SKU-992`**. Apabila harga masih menampilkan nominal bulan lalu setelah sinkronisasi selesai, balas tiket Anda dengan melampirkan tangkapan layar (*screenshot*) harga di aplikasi dan katalog agar tim Support dapat segera memverifikasi pembaruan harga pada *database* pusat.

---

### Catatan Tambahan: Protokol Sementara Jika Muncul `ERR_504: Gateway Timeout`

Selama tim Engineering sedang melakukan pemulihan stabilitas server pada fitur transaksi:
- **Jangan menekan tombol "Submit Order" atau "Konfirmasi Pengiriman" berkali-kali** saat layar sedang *loading*, karena tindakan tersebut akan memperberat beban server dan berisiko menggandakan antrean transaksi.
- Jika muncul pesan `504 Gateway Timeout`, tunggu minimal **3–5 menit**, lalu periksa menu **Riwayat Transaksi / Daftar Order** terlebih dahulu untuk memastikan transaksi tersebut belum masuk ke sistem sebelum mencoba mengirim ulang.