# SAHATE — Sadar Hipertensi dan Hidup Sehat

Aplikasi pendamping pengelolaan hipertensi di komunitas untuk **pasien**, **kader kesehatan**, dan **perawat**.

- **Akses Aplikasi (GitHub Pages)**: https://zizanyunita1-ship-it.github.io/REVISIAPKSAHATE/

## Peran Pengguna

- **Pasien**: memantau tekanan darah, pengingat dan kepatuhan obat, skrining pengetahuan/kepatuhan/self-management, serta akses edukasi kesehatan.
- **Kader Kesehatan**: mendampingi pemantauan pasien, pencatatan hasil pengukuran, dan tindak lanjut lapangan.
- **Perawat**: mengelola pengkajian, rencana keperawatan, evaluasi, dan laporan pemantauan pasien.

## Struktur Berkas

```text
.
├── index.html      # Aplikasi mandiri (single-file build: CSS, JS, dan aset base64 tertanam)
├── js/             # Berkas sumber JavaScript (config, data, ui, auth, patient, clinical, dll.)
└── README.md       # Dokumentasi proyek
```

> **Catatan**: Saat dibuka melalui GitHub Pages, aplikasi menjalankan kode yang sudah tertanam di dalam `index.html`. Pastikan setiap perubahan pada berkas di folder `js/` juga disinkronkan ke `index.html`.

## Status Data & Reset

- Mode aplikasi berjalan pada konfigurasi **produksi (`live`)** yang tersinkron dengan backend Google Apps Script / Google Sheets.
- Data contoh (pasien, kader, dan perawat) di dalam `function seed()` pada `index.html` dan `js/data.js` telah **dikosongkan** (`return emptyDb();`), serta kredensial demo pada `index.html` dan `js/auth.js` telah dikosongkan sehingga aplikasi dimulai dari data kosong hingga data baru didaftarkan atau dimuat dari server.

### Jika Data Lama Masih Muncul di Perangkat

Bersihkan data situs (`localStorage`) pada browser yang digunakan, lalu muat ulang halaman secara paksa (`Ctrl+Shift+R`):

- `sahate_db_production_v2`
- `sahate_session_production_v2`
- `sahate_active_patient_production_v2`
