# Struktur Direktori & Fungsi Modul — `/home/eduvis/smart/`

Berikut adalah peta direktori proyek **EduVis SmartCast** beserta fungsi tiap folder dan berkas utama.

---

## 1. Struktur Direktori Utama

```
/home/eduvis/smart/
├── routes/                  # Handler HTTP modular (routing API & halaman)
├── templates/               # Template HTML antarmuka web (Dashboard, Kiosk, Login)
├── assets/                  # Aset statis frontend (CSS, JS, ikon, audio bawaan, branding)
├── tests/                   # Suite pengujian otomatis (unittest)
├── systemd/                 # Definisi unit systemd (server & audio restore)
├── scripts/                 # Skrip utilitas & setup (download TTS offline, dll.)
├── docs/                    # Catatan migrasi, changelog, dan manual internal
├── bin/                     # Biner pendukung lokal
├── audio_library/           # File media audio/video yang diunggah ke Pustaka Media
├── audio_cache/             # Cache file TTS yang sudah disintesis
├── chime_presets_cache/     # Cache audio preset bel/chime bawaan
├── custom_chimes/           # Koleksi nada pembuka/penutup custom hasil unggahan
├── history_audio/           # Rekaman/riwayat audio siaran
├── guard_events/            # Log/aset event Motion Guard
├── backups/                 # Arsip cadangan database & konfigurasi
├── shared_files/            # Berkas bersama untuk transfer/relay
├── tls/                     # Sertifikat & kunci TLS HTTPS lokal
└── .venv/                   # Virtual environment Python
```

---

## 2. Direktori `routes/` (Endpoint API Modular)

| Berkas | Fungsi |
|--------|--------|
| `routes/__init__.py` | Inisialisasi paket router HTTP. |
| `routes/cast.py` | Endpoint siaran TTS/media, kontrol Google Cast, volume, `/api/playback/stop` (dengan *fade-out*), `/api/chime/*` (termasuk `upload-pair`), dan perintah suara. |
| `routes/kiosk.py` | Endpoint halaman & status kiosk (`/kiosk`, `/api/kiosk/status`), SSE `/api/events`, pengaturan tampilan (`/api/settings/kiosk-display`), zona kiosk, poster signage, dan identitas instansi. |
| `routes/schedule.py` | Endpoint jadwal bel, jadwal mingguan, `/api/quick_actions/*` (CRUD & play), antrean siaran (`/api/broadcast_queue/*`), serta saran narasi & ekspor/impor CSV jadwal sekolah. |
| `routes/cctv.py` | Endpoint deteksi, konfigurasi, snapshot, dan streaming CCTV. |
| `routes/settings.py` | Endpoint pengaturan aplikasi, jaringan/NTP, autentikasi admin, backup/restore, dan Tuya/Smart Home. |
| `routes/system.py` | Penyajian aset statis (`/assets/*`), status kesehatan server, telemetri, pembaruan OTA, dan diagnostik sistem. |

---

## 3. Direktori `templates/` & `assets/`

| Berkas / Folder | Fungsi |
|-----------------|--------|
| `templates/dashboard.html` | Antarmuka utama Admin Command Center (kendali siaran, jadwal, pustaka media, chime, Quick Action, pengaturan kiosk). |
| `templates/kiosk.html` | Layar monitor Kiosk baca-saja (jadwal KBM, CCTV wall, ticker, poster signage, popup *On Playing* adaptif). |
| `templates/login.html` | Halaman login pengelola. |
| `assets/css/kiosk.css` | Stylesheet khusus halaman Kiosk (termasuk tema gelap/terang/preset dan styling `.cast-now-playing`). |
| `assets/js/` | Skrip JavaScript pendukung dashboard & PWA. |
| `assets/emergency_audio/` | Aset audio sirene/darurat bawaan. |
| `assets/school_bell_audio/` | Aset audio bel sekolah bawaan. |
| `assets/kiosk_posters/` & `assets/institution_banners/` | Gambar poster informasi kiosk dan banner instansi. |

---

## 4. Modul Python Inti di Root `/home/eduvis/smart/`

### A. Server, Autentikasi & Database
- `server.py` — Entry point server HTTPS (`HOST = "0.0.0.0"`, `PORT = 8443`), `ResponsiveThreadingHTTPServer`, `FullControlHTTPSServer`, dan `publish_ui_event()`.
- `start.py` — Peluncur aplikasi terpadu.
- `db_manager.py` — Lapisan akses SQLite (`database.db`): tabel jadwal, quick actions, riwayat siaran, konfigurasi tampilan kiosk, zona, dan audit.
- `api_auth.py`, `setup_admin_auth.py`, `setup_tls.py` — Manajemen sesi login, token/RBAC API, dan sertifikat HTTPS lokal.
- `runtime_paths.py` — Resolusi path data/runtime aplikasi.

### B. Audio, TTS & Penyiaran
- `mac_player.py` — Pemutar audio lokal di host (Linux/macOS) dengan lock proses, *fade-out* saat stop, dan pemulihan volume.
- `audio_relay.py` — Pengelolaan relay audio lokal/USB.
- `cast_manager.py` — Penemuan dan kontrol perangkat Google Cast / Chromecast (`PyChromecast`), grup speaker, artwork, dan *fade-out* saat stop.
- `chime_library.py` — Pengelola koleksi nada pembuka/penutup (10 preset bawaan + koleksi custom + indeks `custom_chimes_index.json`).
- `school_bell_audio.py` — Generator & pengelola audio bel sekolah.
- `indonesian_tts.py`, `gemini_tts.py`, `gemini_tts_voices.py` — Mesin TTS Bahasa Indonesia (Edge TTS, eSpeak NG, Piper, Hugging Face MMS, dan Gemini TTS).
- `quick_action_runner.py` — Eksekutor Quick Action (TTS, perintah Google Assistant, dan pemutaran Pustaka Media) beserta aktivasi profil nada chime.
- `broadcast_queue.py` — Antrean siaran berprioritas agar pemutaran tidak tumpang tindih.
- `smart_reminders.py` — Penjadwal bel sekolah, pengingat harian/mingguan, dan tugas otomatis.
- `emergency_broadcast.py`, `emergency_tools.py` — Penanganan siaran darurat prioritas tinggi.

### C. Perangkat Pintar, Kamera & Integrasi
- `telegram_bot.py` — Bot Telegram kendali jarak jauh (siaran, stop semua, status, jadwal, kontrol perangkat).
- `cctv_manager.py`, `camera_detector.py` — Manajemen kamera CCTV dan streaming MP4/HLS.
- `tuya_manager.py` — Integrasi smart plug/saklar Tuya & Bardi.
- `android_tv_remote.py` — Kendali jarak jauh Android TV.
- `google_assistant_client.py`, `briefing_assistant.py` — Integrasi perintah Google Assistant & ringkasan briefing harian.
- `motion_guard.py`, `network_radar.py` — Pemantauan keamanan/gerakan dan pemindaian perangkat jaringan.

### D. Operasional, Telemetri & Pemeliharaan
- `platform_ops.py` — Abstraksi OS untuk volume sistem, output audio, dan perintah host.
- `host_settings.py`, `host_settings_helper.py`, `settings_manager.py` — Pengaturan host Linux (zona waktu, NTP, jaringan, layanan systemd).
- `system_telemetry.py`, `watchdog_service.py` — Telemetri CPU/RAM/Disk dan pemantauan layanan otomatis.
- `backup_manager.py`, `ota_updater.py`, `bootstrap_manager.py` — Backup/restore ZIP, pembaruan OTA dengan *rollback*, dan bootstrap sistem.
- `web_push.py`, `interactive_popup.py`, `qr_svg.py`, `school_ops.py` — Notifikasi Web Push, popup interaktif, generator QR SVG, dan utilitas operasional sekolah.
