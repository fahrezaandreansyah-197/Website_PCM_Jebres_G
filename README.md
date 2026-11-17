# Website_PCM_Jebres_G

Website resmi **Pimpinan Cabang Muhammadiyah (PCM) Jebres**, Kota Surakarta. Dibangun dengan Django sebagai proyek Kelompok G.

Website ini menampilkan profil organisasi, struktur pimpinan, ranting, amal usaha, berita, agenda kegiatan, dokumen unduhan, serta formulir kontak untuk pengunjung. Seluruh konten dikelola lewat Django Admin.

## Fitur

- **Beranda**: ringkasan organisasi, tagline, dan konten terbaru.
- **Profil**: tentang, sejarah, visi, dan misi organisasi.
- **Pimpinan**: pimpinan cabang serta pimpinan majelis dan lembaga.
- **Ranting**: daftar ranting beserta ketua dan kontaknya.
- **Amal Usaha**: bidang pendidikan, kesehatan, sosial, dan ekonomi.
- **Berita**: artikel dengan status draft/terbit, slug otomatis, dan gambar sampul.
- **Agenda**: kegiatan terjadwal maupun jadwal rutin.
- **Unduhan**: dokumen yang bisa diunduh pengunjung.
- **Kontak**: formulir pesan dari pengunjung, tersimpan sebagai pesan masuk di admin.
- **Tautan terkait** dan informasi organisasi tampil di semua halaman lewat context processor.

## Teknologi

| Komponen | Keterangan |
|---|---|
| Bahasa | Python 3.14 |
| Framework | Django 6.1.2 |
| Database | SQLite (lokal) / PostgreSQL (produksi dan Docker) |
| Static files | WhiteNoise |
| Server produksi | Gunicorn |
| Manajemen dependensi | [uv](https://docs.astral.sh/uv/) |
| Tampilan | Bootstrap 5.3 dan Bootstrap Icons |
| Container | Docker dan Docker Compose |

## Struktur Proyek

```
Website_PCM_Kelompok_G/
├── config/        # Pengaturan proyek (settings, urls, wsgi, asgi)
├── core/          # Profil, pimpinan, ranting, amal usaha, tautan, halaman beranda
│   └── management/commands/seed_pcm.py   # Data awal organisasi
├── organisasi/    # App organisasi
├── publikasi/     # Berita, agenda, dan dokumen unduhan
├── kontak/        # Formulir dan pesan masuk
├── Dockerfile
├── compose.yaml
├── pyproject.toml
├── uv.lock
├── requirements.txt
└── manage.py
```

## Halaman dan URL

| URL | Halaman |
|---|---|
| `/` | Beranda |
| `/profil/` | Profil organisasi |
| `/pimpinan/` | Pimpinan |
| `/ranting/` | Ranting |
| `/amal-usaha/` | Amal usaha |
| `/berita/` | Daftar berita |
| `/berita/<slug>/` | Detail berita |
| `/agenda/` | Agenda kegiatan |
| `/unduhan/` | Dokumen unduhan |
| `/kontak/` | Formulir kontak |
| `/admin/` | Django Admin |

## Menjalankan Secara Lokal

### 1. Clone repositori

```bash
git clone https://github.com/fahrezaandreansyah-197/Website_PCM_Jebres_G
```

### 2. Siapkan environment

Salin file contoh lalu isi nilainya:

```bash
cp .env.example .env
```

| Variabel | Keterangan | Contoh |
|---|---|---|
| `SECRET_KEY` | Kunci rahasia Django | *(string acak, jangan dibagikan)* |
| `DEBUG` | Mode debug | `True` untuk lokal |
| `ALLOWED_HOSTS` | Host yang diizinkan | `localhost,127.0.0.1` |
| `CSRF_TRUSTED_ORIGINS` | Origin tepercaya (opsional) | `http://localhost:8000` |
| `DATABASE_URL` | URL database (opsional) | Kosongkan untuk memakai SQLite |

Jika `DATABASE_URL` kosong, proyek memakai SQLite (`db.sqlite3`).

### 3. Instal dependensi

Dengan uv (disarankan):

```bash
uv sync
```

### 4. Migrasi database dan data awal

```bash
uv run python manage.py migrate
uv run python manage.py seed_pcm
```

Perintah `seed_pcm` mengisi data awal organisasi PCM Jebres.

### 5. Buat akun admin

```bash
uv run python manage.py createsuperuser
```

### 6. Jalankan server

```bash
uv run python manage.py runserver
```

Buka http://127.0.0.1:8000 di browser. Admin tersedia di http://127.0.0.1:8000/admin/.

## Menjalankan dengan Docker

Docker Compose menjalankan aplikasi bersama database PostgreSQL 17.

```bash
cp .env.example .env     # lalu isi SECRET_KEY
docker compose up --build
```

Aplikasi berjalan di http://localhost:8000. Migrasi dijalankan otomatis saat container `web` mulai. Untuk membuat akun admin di dalam container:

```bash
docker compose exec web .venv/bin/python manage.py createsuperuser
docker compose exec web .venv/bin/python manage.py seed_pcm
```

File media yang diunggah disimpan pada volume Docker `media_data`, dan data database pada volume `postgres_data`.

> Kredensial database di `compose.yaml` hanya untuk pengembangan lokal. Ganti sebelum dipakai di server produksi.

## Pengelolaan Konten

Masuk ke `/admin/` untuk mengelola:

- Profil organisasi, pimpinan, majelis dan lembaga, ranting, amal usaha, dan tautan terkait
- Berita (draft atau terbit), agenda, dan dokumen unduhan
- Pesan masuk dari formulir kontak

## Tim

Proyek ini dikerjakan oleh **Kelompok G**.

## Lisensi

Belum ditentukan. Tambahkan file `LICENSE` jika repositori ini akan dipublikasikan secara terbuka.
