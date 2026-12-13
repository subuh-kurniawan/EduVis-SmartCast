# Dokumentasi Teknis Aplikasi — EduVis SmartCast

Dokumen ini merangkum spesifikasi teknis **EduVis SmartCast** (`2.5.0-smartcast`) yang berjalan di lingkungan Linux (`/home/eduvis/smart/`).

---

## 1. Stack Teknologi & Dependensi

- **Runtime:** Python 3.13 dalam virtual environment (`/home/eduvis/smart/.venv/`).
- **Web Server:** `http.server` Python kustom (`ResponsiveThreadingHTTPServer` + `FullControlHTTPSServer`) di `server.py`, mendengarkan pada `0.0.0.0:8443` (HTTPS TLS lokal).
- **Database:** SQLite (`database.db`) melalui `db_manager.py`.
- **Frontend:** Vanilla HTML5/CSS3/ES6 (`templates/dashboard.html`, `templates/kiosk.html`, `templates/login.html`, `assets/css/kiosk.css`), Tailwind CSS (`tailwind.config.cjs`), HLS.js (`assets/hls.min.js`), DataTables, Select2, Boxicons.
- **Pustaka Python Utama (`requirements-linux.txt`):**
  - `PyChromecast==14.1.1` — kontrol speaker & layar Google Cast.
  - `edge-tts==7.4.2`, `piper-tts==1.8.0`, `transformers==5.26.0`, `soundfile==0.14.0` — sintesis suara TTS online & offline.
  - `google-assistant-grpc==0.3.0`, `google-auth-oauthlib==1.5.0` — integrasi Google Assistant.
  - `androidtvremote2==0.3.3` — kontrol Android TV.
  - `tinytuya==1.21.2`, `tuya-device-sharing-sdk==0.2.15` — kontrol smart plug Tuya/Bardi.
  - `imageio-ffmpeg==0.8.2`, `Pillow==13.0.0`, `mss==10.2.0` — pemrosesan media/gambar/CCTV.
  - `pywebpush<2.4`, `cryptography<45`, `psutil==7.2.2`, `requests==2.34.2`, `pyserial==3.5`.

---

## 2. Layanan `systemd` (User Services `eduvis`)

Layanan berjalan di bawah user `eduvis` (`systemctl --user -M eduvis@ ...`):

| Unit Service | Fungsi |
|--------------|--------|
| `smart-broad-server.service` | Menjalankan server HTTP/HTTPS utama (`server.py`), API, scheduler bel, antrean siaran, dan UI Dashboard/Kiosk. |
| `smart-broad-telegram.service` | Menjalankan proses bot Telegram (`telegram_bot.py`) secara persisten. |
| `pulseaudio.service` | Layanan audio host Linux untuk pemutaran lokal dan kontrol volume master. |

Perintah operasional standar:
```bash
systemctl --user -M eduvis@ status smart-broad-server.service
systemctl --user -M eduvis@ restart smart-broad-server.service
systemctl --user -M eduvis@ restart smart-broad-telegram.service
```

---

## 3. Arsitektur Keamanan, Autentikasi & RBAC

- **TLS Lokal:** Sertifikat tersimpan di `tls/` dan `linux_remote_root_ca.crt` (diatur melalui `setup_tls.py`).
- **Session & RBAC:** Diatur di `api_auth.py` dan `server.py`. Setiap endpoint mutasi/sensitif memerlukan sesi admin terautentikasi atau token izin spesifik (contoh: `playback.stop`, pengaturan host, backup).
- **Akses Kiosk Baca-Saja:**
  - `/kiosk` dan `/api/kiosk/status` serta `/api/events` diizinkan untuk *local kiosk peer* (`is_local_kiosk_peer`) atau klien LAN yang memiliki pasangan `zone` + `token` valid (`is_kiosk_zone_lan_authorized`).
  - Endpoint kontrol admin tetap terkunci walaupun diakses dari layar kiosk lokal.
- **Content Security Policy (CSP):** Diterapkan pada respons HTML Dashboard dan Kiosk; hanya mengizinkan origin lokal dan origin EduVis yang dikonfigurasi.

---

## 4. Pipeline Audio, TTS, Chime & Fade-Out

1. **TTS & Cache:**
   - Hasil sintesis suara disimpan sementara di `audio_cache/` agar pemutaran berulang lebih cepat dan hemat kuota.
   - Mendukung suara Neural Indonesia (*Gadis*, *Ardi*), Google ID, Gemini TTS (`gemini_tts.py`), serta mode offline (*eSpeak NG*, *Piper TTS*).
2. **Chime Intro & Outro (`chime_library.py`):**
   - Mendukung 10 preset bawaan (di-cache pada `chime_presets_cache/`) dan koleksi custom di `custom_chimes/` + `custom_chimes_index.json`.
   - Mendukung upload pasangan Intro + Outro sekaligus lewat `POST /api/chime/collection/upload-pair` (multipart `name`, `intro_file`, `outro_file`) yang otomatis menyimpan dan mengaktifkan profil chime.
3. **Penguncian Proses & Volume (`mac_player.py`):**
   - Menggunakan `_acquire_audio_process_lock` agar pemutaran lokal tidak tumpang tindih.
   - Mengatur volume sesuai target lalu memulihkan volume ke level awal saat pemutaran selesai.
4. **Fade-Out Saat Stop (`mac_player.py` & `cast_manager.py`):**
   - `stop_mac_audio(fade_out=True, fade_duration=0.6)` menurunkan volume master dalam 5 langkah sebelum mematikan proses pemutar, lalu memulihkan volume awal.
   - `stop_google_home_cast(fade_out=True, fade_duration=0.7)` menurunkan `volume_level` perangkat Cast dalam 5 langkah sebelum `quit_app()`, lalu mengembalikan `volume_level` semula.

---

## 5. Sinkronisasi Real-Time (SSE) & Tampilan Kiosk

- **Server-Sent Events (`/api/events`):**
  - Menggunakan `threading.Condition` (`_UI_EVENTS_COND`) dan penghitung `_UI_EVENTS_SEQ` di `server.py`.
  - Memanggil `publish_ui_event(event_type)` akan langsung mendorong event `update` ke seluruh layar Dashboard & Kiosk yang terhubung (termasuk saat menyimpan tampilan kiosk di `POST /api/settings/kiosk-display`).
- **Kiosk Popup *On Playing* (`#castNowPlaying`):**
  - Konfigurasi tersimpan di `kiosk_display.cast_popup_mode` (`auto`, `corner`, `center`, `off`) dalam `db_manager.py`.
  - Mode `auto` menampilkan spotlight di tengah selama 6 detik pertama (atau tetap di tengah saat darurat/`quick_call`), lalu otomatis bergeser ke pojok kanan bawah (`.mode-corner`) di atas `#tickerBar`.
  - Perangkat Cast yang memutar judul, status, dan artwork identik digabung dalam satu kartu dengan badge jumlah perangkat serta progress bar waktu putar real-time.

---

## 6. Endpoint API Penting

| Kategori | Endpoint Utama |
|----------|----------------|
| **Kiosk & Events** | `GET /kiosk`, `GET /api/kiosk/status`, `GET /api/events`, `GET/POST /api/settings/kiosk-display`, `POST /api/settings/kiosk-zones/save` |
| **Siaran & Playback** | `POST /api/playback/stop`, `POST /api/cast/volume`, `POST /api/remote/say`, `GET /api/audio/list` |
| **Quick Action & Antrean** | `GET /api/quick_actions/list`, `POST /api/quick_actions/add`, `POST /api/quick_actions/update`, `POST /api/quick_actions/play`, `POST /api/broadcast_queue/*` |
| **Chime / Bel** | `GET /api/chime/collection/list`, `POST /api/chime/collection/upload-pair`, `POST /api/chime/profile/*` |
| **Jadwal & KBM** | `GET/POST /api/school-timetable/*`, `POST /api/school-timetable/suggest-narration`, `GET /api/school-timetable/export.csv` |
| **CCTV & Sistem** | `GET /api/kiosk/cctv/stream.mp4`, `GET /api/settings/host/status`, `GET /api/bootstrap/status` |

---

## 7. Pengujian Otomatis (`tests/`)

Seluruh unit test dijalankan menggunakan `.venv/bin/python -m unittest`:
- `tests/test_local_kiosk.py` — Pengujian akses kiosk, CSP, auth, jadwal, dan API pengaturan kiosk.
- `tests/test_chime_collection.py` — Pengujian 10 preset chime, CRUD custom chime, dan endpoint `upload-pair`.
- `tests/test_mac_player_relay.py` — Pengujian lock pemutaran lokal, relay audio, watchdog, dan *fade-out* saat stop.
- `tests/test_telegram_features.py` & `tests/test_next_level_features.py` — Pengujian perintah Telegram, backup/restore, QR, watchdog, dan siaran darurat.
