# Deploy Variety Store to Render

## Konfigurasi
- Framework: Flask (terdeteksi dari `app.py`)
- Start command: `gunicorn app:app --bind 0.0.0.0:$PORT --workers 1 --threads 4 --timeout 120`
- Build command: `pip install -r requirements.txt`
- `render.yaml` sudah disediakan untuk membuat Web Service gratis.

## Langkah
1. Ekstrak ZIP ini.
2. Buat repository GitHub baru dan unggah isi folder ini (bukan folder pembungkusnya). Jangan unggah `.env` atau rahasia.
3. Di Render pilih **New + → Blueprint** dan hubungkan repository, atau buat **New + → Web Service**.
4. Jika membuat Web Service manual, pilih Python, branch yang benar, Build Command di atas, dan Start Command di atas. Pilih paket Free.
5. Pastikan environment variable `SECRET_KEY` disetel sebagai nilai rahasia. `render.yaml` meminta Render membuat nilainya otomatis.
6. Setelah deploy berhasil, buka URL Render dan uji produk, login admin, serta pemesanan.

## Penting sebelum dipakai sungguhan
- README aplikasi menyebut password admin awal `admin123`. Ganti segera sebelum URL dibagikan ke publik.
- Paket ini menyertakan SQLite awal dengan 61 produk contoh dan tanpa pesanan. Filesystem layanan gratis Render bersifat sementara: perubahan database SQLite dan foto upload dapat hilang saat restart/deploy. Paket ini cocok untuk demo/uji awal, bukan untuk menyimpan pesanan pelanggan secara andal.
- Untuk toko aktif, pindahkan database ke layanan database persisten dan simpan foto upload di object storage persisten. Jangan memasukkan database pelanggan atau kredensial ke GitHub.
- Data dan alamat/nomor WhatsApp bawaan adalah data contoh; verifikasi di dashboard sebelum dipublikasikan.
