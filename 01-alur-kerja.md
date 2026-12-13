# Alur Kerja Sistem — EduVis SmartCast

Dokumen ini menjelaskan alur kerja utama di **EduVis SmartCast** (`2.5.0-smartcast`), mulai dari kendali admin, penyiaran audio, penjadwalan otomatis, hingga tampilan Kiosk dan bot Telegram.

---

## 1. Gambaran Umum Arsitektur Alur

```
┌───────────────────────────┐       HTTPS (:8443)        ┌──────────────────────────────┐
│  Admin Dashboard (/)      │ ─────────────────────────► │                              │
│  Telegram Bot             │ ─────────────────────────► │  server.py                   │
│  Kiosk Display (/kiosk)   │ ◄── SSE (/api/events) ──── │  (FullControlHTTPSServer)    │
└───────────────────────────┘     & /api/kiosk/status    └──────────────┬───────────────┘
                                                                        │
                 ┌────────────────────────┬─────────────────────────────┼──────────────────────┐
                 ▼                        ▼                             ▼                      ▼
       ┌──────────────────┐    ┌──────────────────┐         ┌────────────────────┐   ┌─────────────────┐
       │  Audio Pipeline  │    │  Scheduler &     │         │  Smart Devices     │   │  Database       │
       │  - mac_player.py │    │  Broadcast Queue │         │  - Google Cast     │   │  database.db    │
       │  - audio_relay   │    │  - smart_        │         │  - Android TV      │   │  (db_manager.py)│
       │  - chime_library │    │    reminders.py  │         │  - Tuya / Bardi    │   │                 │
       └──────────────────┘    └──────────────────┘         │  - CCTV / Kamera   │   └─────────────────┘
                                                            └────────────────────┘
```

---

## 2. Alur Siaran Audio & Pengumuman (TTS / Pustaka Audio)

1. **Pemicu Siaran:**
   - **Dashboard Admin (`/`):** Melalui panel TTS, Pustaka Media, atau modal **Quick Action** (mendukung *Broadcast Instan* teks TTS maupun pilih langsung dari **Pustaka Audio**).
   - **Jadwal Otomatis (`smart_reminders.py`):** Bel pergantian jam pelajaran, jadwal harian/mingguan, atau pengumuman terjadwal.
   - **Telegram Bot (`telegram_bot.py`):** Perintah teks/tombol dari admin terdaftar (dengan *rate-limit* & audit log `telegram_audit.jsonl`).
2. **Antrean & Prioritas (`broadcast_queue.py`):**
   - Permintaan siaran masuk ke antrean terstruktur agar tidak saling bertabrakan (*overlap*), dengan dukungan pembatalan, pembaruan, dan *retry*.
   - **Emergency Broadcast (`emergency_broadcast.py`):** Memiliki prioritas tertinggi; menghentikan audio lain yang sedang berjalan dan memutar sirene/pesan darurat.
3. **Sintesis & Pengolahan Audio:**
   - **TTS Engine:** Mendukung suara Neural online (`edge-tts` / `indonesian_tts.py`), Gemini TTS (`gemini_tts.py`), serta mode *offline* (`espeak-ng`, `piper-tts`, dan opsional Hugging Face MMS).
   - **Nada Pembuka & Penutup (`chime_library.py` & `school_bell_audio.py`):** Menggabungkan bel/chime preset bawaan atau *custom template* (termasuk upload pasangan Intro + Outro sekaligus melalui `/api/chime/collection/upload-pair`).
4. **Output Pemutaran:**
   - **Speaker Lokal / Host (`mac_player.py` & `audio_relay.py`):** Memutar audio di perangkat host melalui PulseAudio/ALSA/relay USB dengan penguncian proses (`_acquire_audio_process_lock`) dan penyesuaian volume otomatis lalu pemulihan volume setelah selesai.
   - **Google Cast / Speaker Pintar (`cast_manager.py`):** Mengirim aliran audio via koneksi Cast persisten ke satu perangkat atau seluruh grup perangkat Cast/TV.
5. **Penghentian Halus (*Fade-Out on Stop*):**
   - Saat dihentikan lewat `/api/playback/stop` atau Telegram `stop_all`, `mac_player.stop_mac_audio()` dan `cast_manager.stop_google_home_cast()` menurunkan volume secara bertahap sebelum menghentikan proses/aplikasi Cast, lalu mengembalikan volume ke level awal.

---

## 3. Alur Sinkronisasi Admin → Kiosk Dashboard

1. **Konfigurasi di Admin (`/`):**
   - Pengelola dapat memilih zona kiosk (`default` atau zona tambahan), mengatur preset/template tampilan (*Pintar Otomatis*, *Bento Grid Modern*, *Akademik & Jadwal*, *Keamanan & CCTV*, *Siaran & Informasi*, *Command Center*, *Info Lobi / TV*), tema, ticker teks, poster signage, dan mode popup *On Playing*.
   - Mengklik salah satu tombol preset (`applyKioskDisplayPreset()`) langsung menerapkan konfigurasi ke form dan otomatis menyimpannya via `POST /api/settings/kiosk-display`.
2. **Notifikasi Real-Time (`publish_ui_event`):**
   - `routes/kiosk.py` memanggil `srv.publish_ui_event('kiosk_display_updated')` setiap kali pengaturan tampilan kiosk disimpan.
3. **Pembaruan Layar Kiosk (`/kiosk`):**
   - Layar kiosk mendengarkan *Server-Sent Events* (`/api/events`) dan juga melakukan polling berkala setiap 15 detik ke `/api/kiosk/status` (dengan meneruskan parameter `zone` dan `token`).
   - Status *On Playing* ditampilkan melalui `#castNowPlaying` dengan mode **`auto`** (tengah layar 6 detik lalu mengecil ke pojok kanan bawah), **`corner`**, **`center`**, atau **`off`**, lengkap dengan pengelompokan multi-speaker, *blurred artwork backdrop*, *equalizer* mini, dan *progress bar* waktu putar.

---

## 4. Alur Bel Sekolah & Jadwal KBM

1. Jadwal pelajaran dan kegiatan tersimpan di SQLite (`db_manager.py`) dan mendukung impor/ekspor CSV serta saran narasi berbasis AI (`gemini_tts.py`).
2. `smart_reminders.py` memantau waktu sistem (sinkron NTP) setiap detik/menit untuk memicu bel masuk, pergantian jam, istirahat, pulang, dan jadwal khusus (mis. *Mode Ujian*).
3. Status jadwal yang sedang berjalan (*Ongoing*) dan berikutnya (*Next*) tampil langsung di **Kiosk Dashboard** beserta laporan KBM harian bila terintegrasi dengan EduVis.

---

## 5. Alur Monitoring CCTV, Perangkat Pintar & Keamanan

1. **CCTV (`cctv_manager.py`, `camera_detector.py`):** Mendeteksi kamera lokal/RTSP dan menampilkannya di *CCTV Wall* kiosk lokal (hanya diizinkan untuk *local kiosk peer* atau zona LAN terotorisasi).
2. **Smart Plug & TV (`tuya_manager.py`, `android_tv_remote.py`):** Mengendalikan perangkat pintar Bardi/Tuya dan Android TV dari dashboard maupun Telegram.
3. **Watchdog & Pemulihan (`watchdog_service.py`, `backup_manager.py`):** Memantau kesehatan layanan, penggunaan CPU/RAM/Disk (`system_telemetry.py`), serta menyediakan pencadangan dan pembaruan OTA (`ota_updater.py`) dengan *rollback*.
