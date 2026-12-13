# Panduan Pengguna EduVis Smart Broadcast

**Edisi panduan:** 1.1  
**Validasi terakhir:** 13 Desember 2026  
**Bahasa:** Indonesia  
**Pengguna:** Operator sekolah, administrator aplikasi, dan petugas TI  
**Cakupan:** Dashboard web, siaran, pustaka media, jadwal, bel sekolah, kiosk, CCTV, perangkat, serta pengaturan

> Panduan ini disusun dari alur aplikasi, tampilan yang sedang berjalan, dan seluruh referensi di `/home/eduvis/md`. Nama tombol mengikuti antarmuka yang diperiksa; jumlah menu, pilihan suara, perangkat, dan integrasi yang terlihat dapat berbeda karena konfigurasi atau hak akses. Contoh data adalah contoh, bukan konfigurasi yang harus dipakai sekolah.

## Daftar isi

1. [Mengenal aplikasi dan alur kerja](#1-mengenal-aplikasi-dan-alur-kerja)
2. [Masuk, mengenali dashboard, dan pemeriksaan awal](#2-masuk-mengenali-dashboard-dan-pemeriksaan-awal)
3. [Mengirim pengumuman langsung dan Quick Action](#3-mengirim-pengumuman-langsung-dan-quick-action)
4. [Mengelola pustaka audio dan video](#4-mengelola-pustaka-audio-dan-video)
5. [Membuat dan mengelola Jadwal & Otomasi](#5-membuat-dan-mengelola-jadwal--otomasi)
6. [Mengelola Jam Pelajaran & Bel](#6-mengelola-jam-pelajaran--bel)
7. [Memantau Siaran Hari Ini dan Antrean Siaran](#7-memantau-siaran-hari-ini-dan-antrean-siaran)
8. [Mengatur layar Kiosk](#8-mengatur-layar-kiosk)
9. [Mengelola CCTV, layar host, dan perangkat](#9-mengelola-cctv-layar-host-dan-perangkat)
10. [Pengaturan aplikasi](#10-pengaturan-aplikasi)
11. [Keadaan darurat, pemecahan masalah, dan praktik aman](#11-keadaan-darurat-pemecahan-masalah-dan-praktik-aman)
12. [Peta menu dan istilah](#12-peta-menu-dan-istilah)

## 1. Mengenal aplikasi dan alur kerja

EduVis Smart Broadcast adalah dashboard web untuk mengelola pengumuman suara, jadwal, bel sekolah, dan layar informasi. Browser operator mengirim tindakan ke host EduVis. Host menjalankan penjadwalan, memproses antrean, lalu mengirim audio ke speaker lokal atau perangkat Cast yang telah disiapkan. Kiosk adalah tampilan monitoring terpisah dan pada umumnya hanya-baca.

![Alur dari dashboard menuju antrean, speaker, Cast, dan kiosk](images/alur-siaran.svg)

### Tiga alur waktu yang jangan tertukar

| Fitur | Untuk apa | Lokasi pengelolaan | Dampak perubahan |
|---|---|---|---|
| **Jadwal & Otomasi** | Pengumuman satu kali atau berulang, TTS, media pustaka, dan URL/stream | **Jadwal & Otomasi** → Manajemen Jadwal Suara Fleksibel | Mengubah jadwal pengumuman umum |
| **Jam Pelajaran & Bel** | Slot waktu bel dan narasi/audio per hari sekolah, profil, kalender libur | **Jam Pelajaran & Bel** → Jadwal Mingguan / Kalender & Libur | Mengubah bel sekolah mingguan |
| **Siaran Hari Ini** | Melihat jadwal tanggal berjalan dan melewati satu kejadian hari ini | **Siaran Hari Ini** | Lewati hari ini saja; tidak menghapus jadwal berulang |

![Perbedaan jadwal pengumuman umum, bel sekolah, dan daftar siaran hari ini](images/alur-jadwal.svg)

Siaran langsung dan jadwal sama-sama masuk ke sistem playback. Antrean mencegah sebagian permintaan bertabrakan; tombol **Stop** menghentikan audio yang berjalan. Siaran **Darurat** memiliki prioritas khusus dan dapat memutus audio yang sedang berlangsung serta menaikkan volume speaker. Gunakan hanya sesuai kewenangan dan prosedur keselamatan sekolah.

## 2. Masuk, mengenali dashboard, dan pemeriksaan awal

### Masuk ke dashboard

1. Buka alamat EduVis yang diberikan administrator sekolah melalui jaringan yang diizinkan.
2. Jika browser menampilkan peringatan sertifikat, **jangan lanjutkan dengan melewati peringatan**. Hubungi administrator untuk memeriksa sertifikat.
3. Masuk memakai akun yang diberikan sekolah. Jangan membagikan atau menuliskan kata sandi dalam panduan, contoh, atau grup chat.
4. Pada perangkat bersama, keluar melalui tombol **Keluar** setelah selesai.

### Bagian dashboard

- **Bilah atas:** pencarian fitur (`⌘K` atau `Ctrl+K`), **Bicara**, pengalih tema, tombol mode tampilan mobile, **Kiosk** (membuka pengaturan tampilan Kiosk), roda gigi Pengaturan, tautan VNC, dan Keluar.
- **Bilah status siaran:** jam/zona waktu, jadwal bel berikutnya, status siaran, kontrol **Stop**, volume speaker lokal, jumlah perangkat Cast, ruang disk, dan **Darurat**. Angka volume speaker lokal berbeda dari **Batas maksimum** pada Pembatas output audio host; periksa keduanya sebelum siaran.
- **Sidebar desktop:** kelompok Workspace, Monitor & Kamera, Smart Home & Audio, Pendidikan, serta Sistem & Hardware. Gunakan `Ctrl+Cmd+S` untuk menyembunyikan atau membuka sidebar.
- **Ringkasan:** status host/jaringan/audio, agenda berikutnya, aktivitas siaran, batas volume host, dan aksi cepat.
- **Footer:** status koneksi, ruang disk, status kamera, pencarian, sidebar, dan notifikasi.

![Peta antarmuka dashboard desktop; diagram navigasi, bukan screenshot data aktif](images/peta-dashboard-desktop.svg)

> **Pengaturan**, CCTV, VNC, dan kontrol layar dapat mengubah atau menampilkan perangkat nyata. Gunakan hanya sesuai izin akun dan kebijakan sekolah.

### Pemeriksaan sebelum operasional

1. Buka **Ringkasan**, tekan **Perbarui status**, dan pastikan host tampil online.
2. Periksa keluaran audio aktif, volume, disk, dan jumlah perangkat Cast.
3. Pastikan speaker tujuan dinyalakan dan volumenya aman. Batas volume host berbeda dari volume perangkat Cast.
4. Tinjau **Agenda berikutnya** dan targetnya. Koreksi jadwal sebelum meninggalkan sistem.
5. Bila diperlukan, gunakan **Pre-Flight Check** di panel aksi cepat.
6. Lakukan uji suara singkat ke target yang tepat. Ingat, **Preview di browser** tidak sama dengan siaran ke speaker.

### Aksi cepat pada Ringkasan

Kartu **Cast & Suara**, **Aplikasi host**, **Live Screen**, dan **Jadwal & Otomasi** adalah pintasan ke bagiannya. **Stop Audio** menghentikan audio yang sedang berjalan; **Kunci Layar** meminta konfirmasi sebelum menidurkan layar host.

- **Bicara Langsung (PTT):** klik untuk mulai merekam dari mikrofon browser, lalu klik lagi untuk berhenti dan mengirim rekaman. Browser harus mengizinkan mikrofon dan dibuka lewat HTTPS. Ini mengirim siaran langsung ke target yang dikonfigurasi (default antarmuka: host dan Cast); pastikan isi dan kondisi sekitar aman sebelum mulai.
- **Panggil Cepat:** isi nama dan lokasi tujuan pada prompt. Aplikasi langsung mengirim panggilan TTS satu kali, dan menampilkan banner sementara di Kiosk. Periksa ejaan, tujuan, dan izin penggunaan nama sebelum mengirim.
- **Mode Ujian/Rapat:** aktifkan, pilih **ujian** atau **rapat**, lalu cek indikator **(ON)**. Mode ini meredam bel sekolah rutin yang bukan ditandai untuk ujian; bukan tombol untuk membisukan seluruh siaran atau jadwal umum. Nonaktifkan setelah kegiatan selesai agar bel kembali berjalan normal.
- **Pre-Flight Check:** jalankan pemeriksaan sebelum operasional. Hasilnya merangkum disk, audio host, perangkat Cast, CCTV, relay audio, paket audio bel, serta layanan/SSL. Pemeriksaan menampilkan status dan peringatan, bukan memperbaiki konfigurasi secara otomatis; minta petugas TI menangani temuan.

### Kamera dan screenshot dari Ringkasan

- **Live Kamera** membuka dialog deteksi kamera host dan kamera jaringan yang terlihat oleh sistem. Jika kamera host tersedia, dialog dapat menampilkan foto dan kontrol live streaming. Gunakan hanya kamera yang sekolah berwenang pantau.
- **Ambil Screenshot** mengambil gambar layar host dan menampilkannya dalam dialog di dashboard. Ini bukan screenshot layar browser operator dan tidak otomatis berarti file tersimpan. Periksa isi layar sebelum membagikan gambar; layar host dapat memuat informasi pribadi.

## 3. Mengirim pengumuman langsung dan Quick Action

### Pengumuman teks ke speaker lokal

1. Buka **Cast & Suara** dari sidebar (atau tombol **Bicara** untuk pintasan suara).
2. Pada **Pesan Suara Bahasa Indonesia**, ketik pengumuman singkat, misalnya:

   > Perhatian, kegiatan belajar akan dimulai pukul 07.00. Silakan masuk ke kelas masing-masing.

3. Pilih suara yang tersedia, lalu pilih tindakan:
   - **Putar di Speaker [host]** mengirim audio ke output host.
   - **Preview di Host (tanpa relay)** memeriksa output host tanpa siaran relay.
   - **Dengarkan di Browser Ini** memutar pada browser yang digunakan operator.
4. Pastikan tujuan dan isi sudah benar sebelum memilih tombol putar.
5. Pantau status di bilah atas. Tekan **Stop** jika perlu menghentikan audio.

TTS online/Gemini dapat membutuhkan internet dan konfigurasi API. Pilihan **Lokal/Offline** tersedia pada mesin/konfigurasi yang mendukungnya. Keluaran suara, log, dan status bergantung pada target serta layanan yang sedang aktif.

Pada bagian **Gemini 3.8 TTS Studio**, bila tersedia, pilih **Narasi Tunggal** atau **Dialog 2 Pembicara**, model dan karakter suara, gaya, lalu hasilkan file WAV. Hasil yang berhasil disimpan dapat dipakai dari Pustaka Audio. Periksa teks dan suara sebelum membuat file.

### Siaran ke Google Home atau TV

1. Di **Cast & Suara**, buka **Cast Center** jika panel itu tersedia.
2. Tekan **Pindai Perangkat Cast** dan pilih perangkat tujuan yang sudah disimpan.
3. Pilih suara broadcast dan masukkan teks; atau masukkan URL yang didukung oleh perangkat penerima.
4. Gunakan **Siarkan ke Google Home** untuk TTS atau **Push URL** untuk media/stream.
5. **Antre YT** menambahkan video ke antrean YouTube TV; **Kosongkan** membersihkan antrean tersebut, bukan menghapus pustaka media.

TV/speaker harus berada pada jaringan yang dapat dijangkau dan mendukung konten yang dikirim. Jangan mengirim tautan privat atau materi yang tidak berhak diputar sekolah.

### Merekam suara langsung / interkom

Di **Jadwal & Otomasi** (kategori kontrol **Jadwal & Otomasi**), panel interkom menyediakan **Kirim Pop-Up & Tunggu Balasan**, **Kirim Banner Saja**, dan rekaman mikrofon. Beri tahu penerima sebelum menampilkan pop-up atau merekam suara. Pastikan browser mengizinkan mikrofon; rekaman langsung dapat segera diputar ke host.

### Membuat Quick Action

Quick Action menyimpan tindakan berulang agar dapat dijalankan kembali tanpa mengisi ulang. Buka tombol mengambang **⚡ Quick Action Broadcast**, lalu gunakan formulir tambah/edit.

**Contoh entri Quick Action:**

| Kolom | Contoh |
|---|---|
| Nama/judul | `Pengingat mulai KBM` |
| Tipe Quick Action | `Broadcast Suara TTS` |
| Isi pesan | `Bapak dan Ibu Guru, kegiatan belajar mengajar akan segera dimulai.` |
| Pilihan suara | Suara yang sudah tersedia, misalnya Wanita 1 |
| Target perangkat Cast | Default Speaker host atau semua perangkat yang tersedia |
| Volume / pemulihan | `50%` / kembali ke volume sebelumnya |
| Pengulangan / nada bel | `1x` / nonaktifkan jika tidak diperlukan |

Tipe lain yang tersedia adalah **Perintah Google Assistant** dan **Putar Audio / Video dari Pustaka Media**. Untuk tipe audio, pilih media dari pustaka; untuk tipe Assistant, isi perintah yang akan dikirim ke Assistant.

1. Isi judul, jenis, teks atau media, target, serta opsi suara/volume yang diminta formulir.
2. Tinjau isi dan perangkat tujuan; simpan entri Quick Action.
3. Uji dari daftar Quick Action menggunakan tombol jalankan.
4. Untuk memperbaiki, pilih **Edit** (ikon pensil), ubah kolom, lalu simpan.
5. Untuk menghapus, pilih **Hapus** (ikon tempat sampah) dan pastikan konfirmasi menyebut Quick Action yang benar.

Quick Action yang dijalankan mengeluarkan siaran nyata, bukan sekadar pratinjau. Periksa daftar sebelum menjalankannya.

## 4. Mengelola pustaka audio dan video

Pustaka berada di bagian **Pustaka Audio & Video Server** pada **Cast & Suara**. File disimpan di server dan dapat diputar, dijadwalkan, atau dikirim ke perangkat kompatibel.

### Menambah media

1. Isi **Nama / Label Media**, misalnya `Bel masuk - Senin`.
2. Pilih file yang penggunaannya diizinkan sekolah:
   - Audio: MP3, WAV, M4A, AAC, OGG, FLAC.
   - Video: MP4, M4V, MOV, WebM, MKV.
3. Tekan **Unggah & Simpan ke Pustaka** dan tunggu status unggah selesai.
4. Tekan **Refresh Pustaka**, cari nama file, lalu gunakan pemutar untuk menguji file.

Contoh entri pustaka:

| Nama | File | Penggunaan |
|---|---|---|
| `Bel masuk - Senin` | `bel-masuk.mp3` | Dapat dipilih sebagai konten jadwal audio |
| `Profil sekolah` | `profil-sekolah.mp4` | Putar atau kirim ke TV yang mendukung video |

### Mengelola dan menghapus media

- Cari judul/nama file, filter **Semua**, **Audio**, atau **Video**, kemudian gunakan tampilan tabel/kartu dan halaman untuk menemukan item.
- Tombol **Jadwalkan** membuat jadwal suara menggunakan media yang dipilih.
- Tombol tempat sampah menghapus file media dari pustaka server. Konfirmasi sebelum meneruskan; periksa jadwal dan Quick Action yang menggunakan media itu.
- **Bersihkan Duplikat & Cache** adalah operasi pembersihan, bukan penghapusan biasa. Baca konfirmasi; aplikasi menyatakan media yang dipakai jadwal/Quick Action serta API key tidak dihapus oleh pembersihan tersebut.

Jangan mengunggah materi berhak cipta tanpa izin. Hapus hanya file yang memang tidak lagi diperlukan.

## 5. Membuat dan mengelola Jadwal & Otomasi

Bagian **Manajemen Jadwal Suara Fleksibel (Cast & Say - SQLite)** menerima jadwal sekali jalan, harian, atau mingguan. Ini bukan grid bel sekolah.

### Membuat jadwal pengumuman umum

1. Buka **Jadwal & Otomasi** di sidebar.
2. Pilih salah satu jenis konten: **AI TTS**, **Audio / Video**, atau **YouTube / URL**.
3. Isi nama/label, konten yang sesuai, perangkat tujuan, suara (untuk TTS), dan volume.
4. Pilih volume pemulihan setelah siaran (misalnya kembali ke nilai sebelumnya atau angka tertentu).
5. Tentukan waktu sekali jalan atau masukkan pola waktu yang ditampilkan formulir. Atur **Ulangi setiap hari** atau **Ulangi mingguan** bila dibutuhkan; untuk mingguan, pilih hari dan jam.
6. Periksa target, tanggal, waktu, pengulangan, dan konten sekali lagi. Tekan **Simpan Jadwal ke Database**.
7. Pastikan entri muncul di daftar jadwal aktif. Gunakan **Tes** untuk uji terarah; **Preview** hanya memutar pada browser/perangkat ini.

**Contoh jadwal pengumuman TTS (isian contoh):**

| Kolom | Nilai contoh |
|---|---|
| Jenis | AI TTS |
| Nama | `Pengumuman persiapan apel` |
| Isi | `Seluruh peserta didik dimohon berkumpul di lapangan untuk persiapan apel.` |
| Target | Speaker host |
| Waktu | `06:45` |
| Pengulangan | Harian, atau pilih hari sekolah yang sesuai |
| Volume | `50%` untuk mulai menguji |
| Setelah selesai | Kembali ke volume sebelumnya |

**Contoh jadwal dari pustaka:** pilih **Audio / Video**, beri label `Lagu pembukaan`, pilih file yang sudah ada, tetapkan target dan waktu, lalu simpan.

**Contoh URL:** pilih **YouTube / URL**, masukkan URL yang dapat diakses perangkat tujuan, lalu jadwalkan. Opsi ini umumnya ditujukan untuk TV/perangkat Cast; jangan mengasumsikan speaker lokal dapat membuka semua URL.

### Mengubah, menguji, atau menghapus jadwal

- **Edit:** pilih **Edit** pada baris/kartu jadwal, ubah label, jenis konten, target, waktu, volume atau pengulangan, lalu tekan **Simpan Perubahan Jadwal**.
- **Preview:** dengarkan di browser yang sedang dibuka; ini tidak mengirim siaran ke Cast. Jika browser berjalan pada host, audio preview bisa terdengar melalui output host.
- **Tes:** menjalankan uji jadwal ke target yang ditetapkan. Beri tahu pengguna di lokasi bila tes dapat terdengar.
- **Hapus:** pilih **Hapus**, baca konfirmasi, lalu pastikan jadwal yang benar. Penghapusan jadwal tidak sama dengan menghapus file sumber dari pustaka.
- Setelah perubahan, tekan **Refresh Jadwal** dan periksa daftar hasilnya.

### Skenario otomatis satu klik

Panel **Smart Automation Presets** berisi contoh skenario seperti **Mode Malam / Istirahat**, **Mode Fokus Kerja**, dan **Mode Tinggalkan Meja**. Skenario dapat mengubah volume, pemutaran, aplikasi, atau layar host. Periksa deskripsi dan efeknya sebelum menekan kartu; efek bergantung pada perangkat serta integrasi yang dikonfigurasi.

## 6. Mengelola Jam Pelajaran & Bel

Pilih **Jam Pelajaran & Bel** di bagian Pendidikan. Bagian ini mengelola jadwal slot bel per profil/hari, narasi/audio bel, serta kalender pengecualian libur.

### Mengubah jadwal mingguan

1. Buka subtab **Jadwal Mingguan**, pilih **Profil Jadwal** yang akan diubah.
2. Periksa **Target perangkat**, **Volume siaran**, dan **Volume setelah siaran**.
3. Pilih hari dan mode yang tersedia. Setiap slot dapat diaktifkan/dinonaktifkan, diubah jam mulai/selesai, label/kategori, serta TTS atau audio.
4. Gunakan **+ Tambah Slot Jam** untuk membuat slot. **Salin Jadwal Hari** menyalin pengaturan satu hari ke hari lain; tinjau hasil salinan sebelum menyimpan.
5. Untuk mengubah narasi, pilih **Edit TTS** pada slot. Pilih preset narasi atau isi teks sendiri, suara, lalu simpan.
6. Untuk membuang slot, gunakan tombol **×** pada slot yang dimaksud. Periksa hari dan nomor baris agar tidak menghapus slot lain.
7. Tekan **Simpan Semua Perubahan**. Status “Perubahan belum disimpan” berarti draf belum diterapkan.
8. Gunakan **Ekspor CSV** untuk menyimpan salinan, atau **Impor CSV** untuk memuat jadwal setelah meninjau berkas dan profil sasaran.

**Contoh entri slot bel:**

| Kolom | Contoh |
|---|---|
| Hari / profil | Senin / Jadwal Reguler |
| Kategori | Pelajaran |
| Waktu | `07:00` – `07:45` |
| Label | `Jam Pertama` |
| Konten | Narasi TTS atau audio bel yang tersedia |
| Aktif | Ya |

Waktu dan label di atas hanya ilustrasi. Sesuaikan dengan jadwal sekolah. Pastikan tidak ada waktu yang salah sebelum menekan **Simpan Semua Perubahan**.

### Suara bel permanen

Panel **Suara Bel Permanen Jadwal Pelajaran** membuat sample audio untuk slot bel. Pilih template bahasa dan suara, lalu gunakan **Generate Suara Bel (Massal)** hanya setelah memeriksa cakupan dan naskah. **Generate Ulang Semua** menimpa/generasi ulang secara massal; gunakan dengan hati-hati. **Validasi Konsistensi** memeriksa kecocokan bahasa/model dan ketersediaan sample.

Suara permanen jadwal pelajaran terpisah dari **Pustaka Audio**. Mengubah jam slot tidak otomatis membuat ulang sample suara. Gunakan editor sample atau audio khusus per item bila perlu.

### Mengatur hari libur

1. Pilih **Kalender & Libur**.
2. Isi nama hari libur, tanggal mulai, dan tanggal selesai. Contoh: `Libur semester`, `2026-12-21`, `2027-01-03`.
3. Tekan **Tambahkan Hari Libur** dan pastikan masuk ke daftar.
4. Untuk menghapus pengecualian, gunakan **Hapus** pada baris yang benar dan konfirmasi.

Hari libur melewati bel sekolah untuk rentang tanggal tersebut; jadwal mingguan tetap tersimpan. Menghapus hari libur membuat bel mingguan aktif kembali pada tanggal yang termasuk rentang itu.

## 7. Memantau Siaran Hari Ini dan Antrean Siaran

### Siaran Hari Ini

Halaman **Siaran Hari Ini** merangkum jadwal yang berlaku pada tanggal saat ini: jam, nama, pengulangan, status, konten, dan target.

- Gunakan **Refresh** bila data belum diperbarui.
- Centang **Lewati hari ini** hanya untuk melewati kejadian pada tanggal berjalan. Jadwal berulang tetap aktif hari berikutnya.
- Untuk perubahan permanen, edit jadwal di **Jadwal & Otomasi** atau ubah slot pada **Jam Pelajaran & Bel**.
- Jangan menghapus jadwal berulang hanya untuk menghindari satu pemutaran hari ini; gunakan opsi lewati bila tersedia.

### Antrean Siaran

Halaman **Antrean Siaran** menampilkan urutan timeline dan status item (misalnya aktif, menunggu, dikirim, retry, atau jadwal berikutnya). Gunakan **Muat Ulang** serta pencarian/paginasi untuk menemukan item.

- Membatalkan job dari antrean menghentikan/menghapus item antrean yang dipilih; itu tidak selalu menghapus aturan jadwal sumber.
- **Edit** atau **Hapus** tersedia untuk job antrean yang mendukung tindakan itu. Konfirmasi nama item dan waktunya.
- Jika ingin menghapus jadwal berulang, hapus/edit jadwal sumber di **Jadwal & Otomasi** atau **Jam Pelajaran & Bel**, bukan hanya job pada antrean.

## 8. Mengatur layar Kiosk

Tombol **Kiosk** di bilah atas membuka pengaturan **Layar Kiosk**, bukan langsung berpindah ke layar monitor. Untuk melihat hasil, gunakan **Pratinjau Layar Kiosk** atau tautan pratinjau/layar penuh yang tersedia di pengaturan. Tampilan monitor menampilkan status, jadwal, aktivitas, dan modul yang dipilih.

### Membuat zona dan memilih tampilan

1. Buka **Pengaturan** → **Layar Kiosk**.
2. Gunakan **+ Tambah Zona** untuk lokasi terpisah, misalnya `Lobi`, `Ruang Guru`, atau `Pos Satpam`. Pilih zona sebelum mengubah setelan.
3. Pilih preset: **Pintar Otomatis**, **Bento Grid Modern**, **Akademik & Jadwal**, **Keamanan & CCTV**, **Siaran & Informasi**, **Jadwal & Info**, **Command Center**, atau **Info Lobi / TV**.
4. Sesuaikan tema, rotasi fokus, cuaca, informasi guru piket, agenda, pengumuman, ticker, dan modul yang ditampilkan.
5. Tekan **Simpan Tampilan Kiosk**, kemudian lihat **Pratinjau Layar Kiosk**. Perubahan disimpan per zona dan diterima kiosk melalui pembaruan langsung/polling.

![Alur pengaturan zona dan tampilan Kiosk](images/alur-kiosk.svg)

### Contoh konten Kiosk

| Isian | Contoh |
|---|---|
| Kota/cuaca | `Pringsewu` (atau kosongkan untuk otomatis) |
| Guru piket hari Senin | `Ibu Sari, Bapak Budi` |
| Agenda/countdown | `Ujian Akhir Semester` + tanggal yang benar |
| Judul pengumuman | `Informasi Sekolah` |
| Isi pengumuman | `Rapat wali kelas di ruang guru pukul 13.00.` |
| Running text | `Selamat datang. Mohon menjaga kebersihan lingkungan sekolah.` |
| Poster | Gambar JPEG/PNG/WebP, judul dan keterangan opsional |
| Video signage | MP4 H.264, maksimal 20 MB; satu video, diputar tanpa suara dan berulang |

Periksa ejaan dan tanggal sebelum menyimpan. Poster dapat dihapus per item. Video signage memiliki **Unggah / Ganti Video** dan **Hapus**; penghapusan video dapat memengaruhi semua tampilan kiosk.

### Zona dan tautan LAN

Opsi akses LAN membuat tautan ber-token untuk zona yang dipilih. Bagikan hanya kepada TV/browser sekolah yang berwenang. **Salin Link** menyalin tautan; **Reset Token** membatalkan token sebelumnya dan dapat memutus layar yang masih menggunakan tautan lama. Jangan memasukkan token pada screenshot, dokumen publik, atau chat umum.

### Komponen dan pratinjau

Operator dapat menampilkan/menyembunyikan sorotan jadwal, CCTV, timeline pelajaran, status siaran, telemetri, smart plug, aktivitas terbaru, profil sekolah, QR akses pengelola, sidebar, serta popup **On Playing**. Jika widget iframe tidak muncul, periksa URL eduvisApp dan pastikan halaman tujuan memperbolehkan embed.

## 9. Mengelola CCTV, layar host, dan perangkat

### Kamera Live (HLS) dari host

Menu **Kamera Live (HLS)** (juga tombol **Live Kamera** di Ringkasan) membuka dialog deteksi dan pemantauan kamera host/jaringan. Ketersediaan perangkat bergantung pada kamera yang terpasang, izin sistem, dan jaringan.

1. Buka **Kamera Live (HLS)** atau **Live Kamera**. Tunggu hasil pemindaian; gunakan **Scan Ulang** jika perangkat baru saja tersambung.
2. Bila tersedia kamera fisik host, tinjau pratinjau snapshot. Gunakan **Ambil Foto** untuk memperbarui gambar diam.
3. Untuk video, pilih protokol yang tersedia (**HLS** atau **MJPEG**) dan mode kualitas (**Fast**, **Balance**, atau **Quality**), lalu tekan **Mulai Live Streaming**.
4. Aktifkan suara hanya jika memang diperlukan dan diizinkan. Hentikan streaming dan tutup dialog setelah pemantauan selesai.
5. Hasil pemindaian kamera jaringan bukan pengganti pengelolaan CCTV. Jangan membuka, menyimpan, atau membagikan alamat stream yang memuat kredensial.

### CCTV Wall (On-Demand)

1. Buka **CCTV Wall (On-Demand)**.
2. Gunakan **Tambah DVR / Kamera** untuk satu RTSP atau wizard DVR multi-channel. Isi nama/lokasi, merek/jenis, alamat, port, channel, dan kredensial perangkat sesuai formulir.
3. Alternatifnya gunakan **Scan DVR LAN** untuk menemukan perangkat di jaringan lokal. Pastikan Anda berwenang mengakses kamera.
4. Pilih susunan 1×1, 2×2, 3×3, atau 4×4. Navigasi halaman/Auto-Putar tersedia bila jumlah kamera lebih banyak.
5. Gunakan **Tidurkan Engine** saat selesai memantau untuk menghentikan engine CCTV yang berjalan on-demand.
6. Gunakan **Tegur / Pengumuman Cepat dari CCTV** hanya untuk pesan operasional yang sesuai, lalu pilih Speaker Lokal, Google Home/Cast, atau Keduanya.

**Contoh entri kamera:** nama `Gerbang Utama`, grup `Pintu masuk`, jenis `RTSP`, alamat/port dan URL stream yang diberikan teknisi kamera. Jangan menyalin URL berisi kredensial ke dokumen atau chat.

Gunakan tombol tempat sampah pada kamera untuk menghapusnya dari daftar, lalu konfirmasi nama kamera. Menghapus entri kamera tidak menghapus perangkat fisik atau rekaman di DVR.

### Live Screen dan VNC

1. Buka **Live Screen**. Gunakan **Refresh Frame** untuk meminta gambar layar host terbaru.
2. **Live Stream (Hemat)** cocok untuk melihat pembaruan layar; **Mode VNC Real-Time** menyediakan kontrol interaktif dan lebih banyak menggunakan sumber daya.
3. Jika hanya perlu memantau, aktifkan **View-Only** bila tersedia. Klik gambar, kirim tombol keyboard, atau ketik teks hanya bila memang perlu mengoperasikan host; tindakan itu memengaruhi komputer sekolah.
4. Setelah selesai, hentikan stream/VNC dan tutup sesi. Tautan **VNC** di bilah atas membuka aplikasi VNC eksternal; koneksikan hanya melalui jaringan sekolah/VPN dan akun yang berwenang.

### Aplikasi host dan website

- Di **Aplikasi eduvis**, gunakan pencarian serta filter **Semua**, **Aplikasi Saya**, atau aplikasi bawaan host. **Scan Ulang** memperbarui daftar aplikasi yang terpasang.
- Pilih aplikasi yang dikenal lalu jalankan. Bagian **Buka Aplikasi Lain** menerima nama aplikasi; bagian **Buka URL Website** membuka alamat di browser host. Periksa nama dan alamat sebelum mengirim agar tidak membuka aplikasi atau situs yang keliru.

### Instalasi & Bootstrap

Halaman **Instalasi & Bootstrap** untuk administrator/TI, bukan alur operasional harian.

1. Tekan **Periksa ulang** untuk membaca status platform dan pemeriksaan bootstrap.
2. Tinjau paket sistem Debian yang ditawarkan dan langkah aplikasi. Tombol dapat memasang paket/dependensi, menyiapkan database, memasang layanan, mengubah pemulihan audio, atau mengaktifkan autostart/Kiosk.
3. Jalankan hanya langkah yang disetujui untuk setup/perbaikan host ini. Sebagian tindakan mengubah sistem atau layanan dan dapat mengganggu siaran yang sedang berjalan.
4. Jika pemasangan memerlukan autentikasi Polkit, masukkan kata sandi hanya pada dialog autentikasi sistem yang tampil; jangan memasukkannya ke kolom chat atau halaman web. Periksa log/status pekerjaan sebelum menutup halaman.

### Web Terminal dan Task Manager

- **Web Terminal** menyediakan pintasan status (uptime, ruang disk, proses CPU, jaringan, daya) dan kolom untuk menjalankan perintah pada host. Operator harian sebaiknya memakai pintasan status; perintah bebas hanya untuk petugas TI yang memahami dampaknya.
- **Bersihkan Layar** membersihkan tampilan terminal, bukan perintah pemeliharaan host.
- **Task Manager** menampilkan PID, nama proses, CPU, dan RAM. Gunakan **Refresh**, pencarian, serta paginasi untuk menemukan proses. **Hentikan** mengakhiri proses setelah konfirmasi; jangan hentikan proses yang tidak dikenal atau layanan sistem. Minta TI menilai proses terlebih dahulu.

### Layar & Clipboard

1. Buka **Layar & Clipboard** untuk membaca atau mengirim teks clipboard host. Gunakan **Baca dari host** untuk mengambil teks atau isi kolom lalu pilih **Kirim ke host**.
2. Bagian layar menyediakan **Ambil Screenshot**, deteksi kamera, dan **Kunci / Matikan Layar**. Aksi menidurkan layar meminta konfirmasi.
3. Clipboard dapat berisi teks yang sedang disalin di komputer host. Jangan membacanya, mengirimnya, atau menyalinnya ke perangkat operator bila berisi password, token, data siswa, atau informasi pribadi.

### Media Player

**Media Player** mengendalikan pemutar yang berjalan di host, bukan pustaka audio/video EduVis. Periksa judul **Sedang Diputar**, lalu gunakan **Prev**, **Play / Pause**, **Next**, atau **Perbarui Info Lagu**. Perintah mengubah pemutaran host secara langsung.

### Cast Online

Jika layanan CASTFINAL tersedia, **Cast Online** menyediakan **Panel CASTFINAL** dan tab **Jadwal Siaran**. Pengaturan sambungan memerlukan token admin acak (minimal 32 karakter); halaman dapat menyimpan token secara privat dan mengunduh file PHP berisi hash untuk dipasang administrator pada layanan CASTFINAL. Jangan menyalin token ke panduan, screenshot, atau chat.

Setelah layanan terhubung, gunakan **Periksa layanan** untuk melihat status. Pada **Jadwal Siaran**, pengelola berwenang dapat memasukkan judul, URL YouTube, waktu mulai, serta durasi, kemudian menyimpan jadwal. Entri yang tersedia dapat diedit atau dihapus dari daftar. Jadwal CASTFINAL terpisah dari jadwal audio EduVis; jika layanan belum dipasang/dikonfigurasi, tab dapat tidak aktif.

## 10. Pengaturan aplikasi

Buka ikon roda gigi atau **Pengaturan**. Modal berisi kategori di bawah ini; tidak semua layanan harus dikonfigurasi oleh operator harian.

| Bagian | Yang dapat diatur | Catatan operasional |
|---|---|---|
| **Lembaga** | Nama, tagline, alamat, telepon, email, website, koordinat, URL addon EduVis, banner login | Simpan melalui **Simpan Pengaturan Lembaga**; banner JPEG/PNG/WebP maksimal 5 MB |
| **Layar Kiosk** | Zona, akses LAN ber-token, preset, tema, guru piket, agenda, ticker, poster, video, widget, modul | Simpan melalui **Simpan Tampilan Kiosk** dan uji pratinjau |
| **Telegram Bot** | Status integrasi, daftar akses, preferensi broadcast/volume/suara, dan konfigurasi terkait | Token/secret dikelola administrator; jangan membagikan kredensial |
| **Cast & TV** | Perangkat Cast/TV yang disimpan, pemindaian dan opsi perangkat | Perangkat harus dapat dijangkau jaringan |
| **Audio & Jam Tenang** | Preferensi audio, chime, suara, output, batas volume host, dan jam tenang | Pembatas volume host terpisah dari volume Cast |
| **Assistant** | Integrasi Google Assistant dan uji layanan | Memerlukan akun/layanan yang telah disiapkan |
| **Jaringan & Waktu** | Jaringan dan zona waktu/NTP host | Perubahan jaringan dapat memutus sesi; hanya administrator/TI |
| **SSL, Backup & Layanan** | Sertifikat, backup/restore, layanan, dan pemeliharaan | Restore/OTA/restart berdampak pada sistem; minta bantuan TI |

### Mengubah identitas lembaga

1. Buka **Pengaturan → Lembaga**.
2. Isi nama wajib dan kolom kontak yang ingin ditampilkan.
3. Isi koordinat lokasi agar fitur cuaca kiosk dapat memakai lokasi yang benar. Tautan Maps pendek tidak didukung; gunakan pasangan koordinat atau tautan Maps lengkap.
4. URL eduvisApp opsional; isi hanya jika addon dan endpoint monitoring telah dikonfigurasi.
5. Untuk banner login, pilih gambar JPEG/PNG/WebP maksimal 5 MB, tekan **Unggah Banner**, lalu **Simpan Pengaturan Lembaga**.

### Pengaturan audio, chime, dan perangkat Cast

- Setel volume host/output dan uji melalui **Periksa** sebelum siaran.
- Preset atau pasangan nada intro/outro dipilih dari panel chime. Preview terlebih dahulu. Pasangan custom dapat diunggah/diaktifkan melalui form yang tersedia.
- Memindai perangkat Cast memperbarui daftar perangkat; daftar kosong tidak selalu berarti aplikasi bermasalah—perangkat dapat belum dipasangkan atau berada di jaringan lain.
- Jam tenang dapat membatasi/menunda siaran sesuai kebijakan sekolah. Jangan mengubah tanpa persetujuan.

### Backup dan pemulihan

Di **SSL, Backup & Layanan**, backup dapat dibuat/diunduh dan file ZIP yang sesuai dapat dipulihkan. Restore dapat menimpa database/jadwal/media dan memuat ulang aplikasi. Pastikan file benar, backup terkini tersedia, dan administrator menyetujui sebelum memulihkan.

## 11. Keadaan darurat, pemecahan masalah, dan praktik aman

### Menghentikan suara

Tekan **Stop** pada bilah status, **Stop Audio**, atau kontrol stop yang tersedia di **Cast & Suara**. Bila perlu, periksa **Antrean Siaran** dan batalkan job yang belum diproses. Menghentikan audio saat ini tidak otomatis menghapus jadwal berulang.

### Siaran darurat

1. Pastikan kondisi memang memenuhi prosedur darurat sekolah dan Anda berwenang mengaktifkannya.
2. Pilih **Darurat**. Tinjau/konfirmasi preset atau pesan khusus pada dialog.
3. Aplikasi memperingatkan bahwa audio berjalan dapat diputus dan volume speaker dinaikkan. Ikuti instruksi keselamatan sekolah; jangan memakai tombol sebagai uji coba.
4. Setelah aman, akhiri mode darurat menggunakan kontrol yang tersedia dan periksa kembali status audio.

### Pemecahan masalah cepat

| Gejala | Pemeriksaan |
|---|---|
| Dashboard tidak terbuka | Pastikan jaringan sekolah dan alamat dari administrator; jangan melewati peringatan sertifikat |
| Tidak ada suara | Periksa mute/volume, output host, target, Cast tersambung, serta isi antrean |
| TTS gagal | Coba suara lokal/offline yang tersedia; suara online/Gemini dapat membutuhkan internet/API |
| Jadwal tidak berjalan | Periksa waktu host, tanggal, hari pilihan, status slot, profil, target, kalender libur, dan apakah perubahan sudah disimpan |
| Jadwal terdengar dua kali | Periksa apakah ada entri rangkap di jadwal umum dan slot bel; preview juga dapat berbunyi pada host |
| Kamera tidak tampil | Periksa koneksi, URL/akun kamera melalui teknisi, engine dan kompatibilitas stream; tidur/buka ulang engine |
| Kiosk tidak berubah | Pastikan zona yang diedit benar, klik simpan, lalu refresh/pratinjau kiosk |
| Tidak dapat mengakses menu | Minta administrator memeriksa akun, izin, dan integrasi yang disiapkan |

### Kebiasaan aman

- Periksa **isi, target, waktu, volume, dan pengulangan** sebelum menyimpan atau menyiarkan.
- Gunakan **Lewati hari ini** bila hanya perlu melewatkan satu hari; jangan menghapus aturan permanen tanpa alasan.
- Konfirmasi nama item sebelum menghapus. Penghapusan jadwal, file media, job antrean, kamera, zona, poster, atau hari libur adalah tindakan berbeda.
- Jangan membagikan password, token zona kiosk, Telegram token, API key, URL stream berkredensial, screenshot, atau data siswa.
- Batasi akses kamera, mikrofon, layar host, dan pop-up sesuai kebijakan privasi sekolah.
- Hentikan aktivitas dan hubungi TI jika sertifikat, backup, jaringan, atau pengaturan sistem tidak dipahami.

## 12. Peta menu dan istilah

| Menu desktop | Kegunaan |
|---|---|
| **Ringkasan** | Status, agenda berikutnya, riwayat, jaringan, output, dan aksi cepat |
| **Siaran Hari Ini** | Status jadwal pada tanggal berjalan dan opsi lewati hari ini |
| **Instalasi & Bootstrap** | Pemeriksaan/setup sistem; petugas TI |
| **Aplikasi eduvis** | Cari dan buka aplikasi/URL pada host |
| **Web Terminal** | Terminal host; petugas TI |
| **Live Screen** | Pantau/kendalikan tampilan host |
| **CCTV Wall (On-Demand)** | Tambah dan pantau kamera jaringan |
| **Kamera Live (HLS)** | Deteksi, snapshot, dan live streaming kamera host/jaringan yang tersedia |
| **Antrean Siaran** | Pantau, cari, dan kelola job antrean |
| **Task Manager** | Pantau proses host; petugas TI |
| **Cast & Suara** | TTS, output host, Cast, TTS Studio, pustaka, dan kontrol playback |
| **Jadwal & Otomasi** | Quick Action, skenario, interkom, dan jadwal pengumuman umum |
| **Media Player** | Kontrol pemutaran media pada host |
| **Cast Online** | Panel CASTFINAL dan jadwal siaran publik; hanya bila terpasang/dikonfigurasi |
| **Jam Pelajaran & Bel** | Slot bel mingguan, narasi, profil, serta kalender libur |
| **Layar & Clipboard** | Kontrol layar host dan clipboard; jangan salin rahasia |
| **Pengaturan** | Identitas lembaga, kiosk, integrasi, audio, jaringan, backup, dan layanan |

**Istilah:**

- **Host:** komputer yang menjalankan server dan output audio lokal.
- **Cast:** Google Home/Chromecast/TV yang terdaftar untuk menerima siaran.
- **Preview:** pemeriksaan di browser/perangkat saat ini; bukan siaran ke semua target.
- **Quick Action:** tindakan tersimpan yang dapat dijalankan kembali dengan satu klik.
- **Jadwal umum:** siaran TTS/media/URL yang dijadwalkan dari Jadwal & Otomasi.
- **Bel mingguan:** slot sekolah per hari yang dikelola dari Jam Pelajaran & Bel.
- **Kiosk:** layar informasi dan monitoring yang terpisah dari dashboard admin.
- **Zona kiosk:** profil tampilan untuk lokasi/TV tertentu; token zona adalah rahasia akses.

## Referensi yang dipadukan

Panduan ini menyatukan alur kerja, struktur aplikasi, spesifikasi dan batasan teknis yang relevan bagi operator, materi produk, SOP Ringkasan, panduan Siaran Hari Ini, panduan Lembaga/Kiosk, serta PDF rujukan untuk Ringkasan, Cast & Suara, Jadwal & Otomasi, Jam Pelajaran & Bel, Antrean Siaran, CCTV Wall, dan Siaran Hari Ini di `/home/eduvis/md`. Informasi yang hanya bersifat promosi atau implementasi internal tidak diperlakukan sebagai langkah penggunaan.
