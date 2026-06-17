# SIPUSTAKA — Sistem Perpustakaan Django

Aplikasi CRUD Sistem Perpustakaan menggunakan Django + PostgreSQL + Tailwind CSS.

---

## 🗂️ Struktur Folder

```
sipustaka/
├── manage.py
├── requirements.txt
├── create_tables.sql          ← script SQL untuk buat tabel
├── sipustaka/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
└── perpustakaan/
    ├── __init__.py
    ├── apps.py
    ├── models.py              ← kosong (pakai Raw SQL)
    ├── views.py               ← CRUD lengkap dengan Raw SQL
    ├── urls.py
    └── templates/
        └── perpustakaan/
            ├── base.html
            ├── dashboard.html
            ├── buku_list.html
            ├── buku_form.html
            ├── buku_detail.html
            ├── buku_hapus.html
            ├── siswa_list.html
            ├── siswa_form.html
            ├── siswa_detail.html
            ├── siswa_hapus.html
            ├── peminjaman_list.html
            └── peminjaman_form.html
```

---

## ⚙️ Cara Menjalankan

### 1. Install dependensi

```bash
pip install -r requirements.txt
```

### 2. Setup PostgreSQL

```bash
# Masuk ke psql sebagai superuser
psql -U postgres

# Buat database
CREATE DATABASE sipustaka_db;
\c sipustaka_db

# Jalankan script SQL
\i create_tables.sql
```

### 3. Sesuaikan settings.py

Edit `sipustaka/settings.py` bagian DATABASES:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'sipustaka_db',
        'USER': 'postgres',        # ← sesuaikan
        'PASSWORD': 'password',    # ← sesuaikan
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

### 4. Jalankan migrations Django (hanya untuk session)

```bash
python manage.py migrate sessions
python manage.py migrate contenttypes
```

### 5. Jalankan server

```bash
python manage.py runserver
```

### 6. Buka browser

```
http://127.0.0.1:8000/
```

---

## 📋 Fitur

| Modul | Fitur |
|-------|-------|
| Dashboard | Counter total buku, judul, dipinjam, dikembalikan + chart stok & transaksi |
| Buku | List, Tambah, Detail, Edit, Hapus |
| User (Siswa) | List, Tambah, Detail, Edit, Hapus |
| Peminjaman | List, Tambah, Kembalikan (ubah status) |

---

## 🛠️ Teknologi

- **Django 4.2** — framework web
- **PostgreSQL** — database
- **Raw SQL** — `connection.cursor()` (100% tanpa ORM)
- **Tailwind CSS CDN** — styling
- **Template Django** — rendering HTML
