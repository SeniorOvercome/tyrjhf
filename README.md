> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# Telegram AI Database Bot (Gemini + MySQL + Docker)

A Telegram bot built with **Python**, **Google Gemini** (`google-genai`), and **MySQL**. The Telegram chatbot’s capabilities are limited to CARI and HSSP searches. The admin web dashboard provides customer management and a Gemini chatbot with tools restricted according to admin access.

## Key features

- **Telegram chatbot:** CARI customers by name, phone number, or ND; HSSP by ND or phone number with a before/after PPN tariff comparison and notes on 2P/3P assumptions. Users can ask for help in everyday language, ask about specific fields, and follow up on search results without a special command format; the bot will ask for clarification when needed. The bot only reads data and rejects requests to add, edit, delete, import, export, or attach files.
- **Admin chatbot:** understands natural-language requests to search customers, Limiter, Tarif, HSSP, history, and reports. The chatbot can prepare add, edit, or delete customer actions, but the API is only executed after the Admin confirms the action in chat. Application settings, credentials, and changes to the Limiter/Tarif tables are not available as tools. The chatbot can also explain application features and the meaning of Limiter data, and handle multiple read-only searches in one message. Admins can chat in everyday language, convey several needs at once, and refer to previous conversations; the chatbot asks for clarification if the target or intent is ambiguous. The assistant can also view the list of Telegram bot access and prepare proposals to allow, block, or revoke Telegram ID access with Admin confirmation.
- **Admin dashboard:** validated customer CRUD, search across all workbook columns, customer details, `limiter`/`tarif` references, searchable activity history by Telegram ID, name, username, activity, or snippet, search and report feature pages, and latest workbook import.
- **Workbook migration:** The `database` sheet is migrated to `pelanggan` with all 158 columns and matched by `NCLI`. The `limiter` and `tarif` sheets become reference tables. The `user biasa` and `user admin` sheets serve only as feature guides and are not stored in MySQL. On startup, the old `user_biasa` and `user_admin` tables are dropped.
- **Access control:** The Telegram bot checks ID permission from MySQL on every message, so adding, blocking, and revoking access through the Admin Assistant takes effect without a restart. `ALLOWED_USER_IDS` is the initial list inserted into the database; the database status then becomes the active source of permissions. The dashboard and admin API are protected by HTTP-only sessions. Admin login is limited to five attempts per account and 20 per IP address within 15 minutes using MySQL storage. The CSP headers `frame-ancestors 'none'` and `X-Frame-Options: DENY` prevent the dashboard from being displayed in a frame.
- **Docker Compose:** Runs the bot, Next.js frontend, and MySQL with persistent storage.

## Workbook import by admin

After logging in to the dashboard, select **Unggah workbook** and confirm the `.xlsx` file (maximum 50 MB and 50,000 rows per sheet). The `database`, `limiter`, and `tarif` sheets are updated together. Customers are matched by `NCLI`; empty values and rows missing from the workbook do not delete old data. This feature is available through an internal Docker service, not a public upload port.
## Batas kemampuan chatbot

Fungsi Gemini yang tersedia di Telegram hanya pencarian CARI dan HSSP.
Permintaan perubahan data atau pengiriman file ditolak, dan dokumen yang
dikirim ke bot tidak diproses.

Chatbot admin dashboard memakai Gemini function calling dengan allowlist tool.
API memvalidasi sesi admin, mengeksekusi pembacaan data secara lokal, dan tidak
mengirim hasil database kembali ke Gemini. Operasi tambah, ubah, dan hapus
pelanggan selalu menampilkan ringkasan serta tombol konfirmasi sebelum memakai
API CRUD tervalidasi. Chatbot dapat diajak berdiskusi dengan bahasa alami,
memahami tindak lanjut yang merujuk ke percakapan sebelumnya, dan menjalankan
beberapa permintaan baca-saja yang jelas dalam satu pesan. Jika target atau
perubahan belum jelas, chatbot akan bertanya sebelum menyiapkan usulan. Untuk
menindaklanjuti rincian hasil pencarian sebelumnya, Admin mungkin perlu
mengirim ulang identitas atau kriteria karena hasil database tidak dikirim
kembali ke Gemini.

Chatbot admin juga dapat mencari aktivitas yang tercatat untuk satu ID
Telegram, termasuk waktu, aksi, hasil, dan pratinjau pesan yang disamarkan.
Informasi ini menunjukkan riwayat audit, bukan status online atau aktivitas
langsung. Chatbot dapat menjawab pertanyaan tentang penggunaan dashboard. Data
Limiter bersifat read-only, ditautkan ke pelanggan melalui NCLI, dan memuat
kelompok pemakaian, koneksi perangkat, jumlah perangkat, penggunaan RADIUS
dalam TB, serta kelompok ekosistem. Saat mencari data, chatbot memprioritaskan
kata kunci pada pesan terbaru dan tidak memakai nama/ID dari pencarian lama,
kecuali Admin secara jelas merujuk ke percakapan sebelumnya.
Untuk mengelola izin bot, minta Asisten Admin melihat daftar akses atau
mengizinkan, memblokir, maupun mencabut akses suatu ID Telegram. Perubahan
berlaku setelah Admin menekan **Konfirmasi** dan dipakai bot pada pesan
berikutnya tanpa restart. Pencabutan disimpan sebagai penanda agar ID yang
dahulu berasal dari `ALLOWED_USER_IDS` tidak diizinkan kembali saat bot dimulai
ulang.
Admin juga dapat meminta penghapusan riwayat aktivitas berdasarkan tanggal WIB.
AI menampilkan jumlah yang akan dihapus; backup Excel harus diunduh dan
penghapusan dikonfirmasi secara eksplisit. Catatan aksi penghapusan tetap
disimpan untuk audit. Fitur ini hanya berlaku untuk Riwayat Aktivitas, bukan
data pelanggan, Limiter, atau Tarif.

Contoh permintaan bahasa alami:

```text
Tolong cari pelanggan bernama Budi
Bandingkan HSSP untuk nomor 295470000
Tampilkan pemakaian limiter pelanggan dengan NCLI 12345
Cari paket tarif 2P
Tampilkan riwayat aktivitas terbaru
Apa saja aktivitas yang tercatat untuk ID Telegram 123456789?
Tampilkan daftar akses bot Telegram
Blokir akses bot untuk ID Telegram 123456789
Hapus riwayat aktivitas tanggal 2026-12-01
Unduh laporan tunggakan
Ubah status layanan pelanggan Budi menjadi Suspended
```

Chatbot Telegram tetap dibatasi terpisah pada CARI dan HSSP; perubahan database
melalui chatbot admin dashboard tidak mengubah kemampuan bot Telegram.

## Pengembangan lokal

Jalankan layanan dari root repository:

```bash
docker compose up -d --build
```

Frontend dapat dibuka di `http://127.0.0.1:3000`. Konfigurasi kredensial,
database, Telegram, dan Gemini disimpan dalam `.env`; jangan commit nilai
rahasia. Panduan instalasi lengkap tersedia di [INSTALIZATION.md](./INSTALIZATION.md).

## Dashboard Vercel dengan backend Docker melalui ngrok

Untuk memakai dashboard yang sudah dideploy di Vercel dengan database Docker
lokal, aktifkan profile tunnel:

```bash
docker compose --profile tunnel up -d --build admin telegram ngrok
docker compose logs -f ngrok
```

Log ngrok diarahkan ke stdout agar URL HTTPS dan status koneksi tunnel
ditampilkan oleh Docker Compose.

Sebelum mengaktifkan tunnel, buat akun ngrok dan salin **authtoken** dari
[dashboard ngrok](https://dashboard.ngrok.com/get-started/your-authtoken) ke
`NGROK_AUTHTOKEN` di `.env` lokal. Authtoken wajib untuk membuka sesi ngrok;
Basic Auth bukan penggantinya. Isi juga `NGROK_BASIC_AUTH` dengan kredensial
acak berformat `username:password` (password 8–128 karakter, gunakan karakter
alfanumerik). Tunnel menerapkan Basic Auth melalui Traffic Policy, bukan flag
CLI yang sudah deprecated. Salin nilai `NGROK_BASIC_AUTH` ke Environment
Variables Vercel; proxy menerima nama `NGROK_BASIC_AUTH` maupun
`BACKEND_API_BASIC_AUTH`. Salin alamat HTTPS yang
ditampilkan ngrok, lalu atur `BACKEND_API_URL` di **Vercel Project Settings →
Environment Variables** ke alamat tersebut
(contoh: `https://nama-domain.ngrok-free.app`, tanpa path). Simpan dan redeploy.
API data Vercel akan meneruskan permintaan ke Docker; login tetap ditangani
Vercel dan cookie sesi divalidasi ulang oleh backend Docker.

Atur `ADMIN_SESSION_SECRET` yang sama di `.env` Docker dan Environment Variables
Vercel. Kredensial `ADMIN_USERNAME`/`ADMIN_PASSWORD` untuk login serta kunci
Gemini chatbot admin perlu dikonfigurasi di Vercel. Tunnel meneruskan ke service
admin Next.js; MySQL tetap hanya berada di jaringan internal Compose dan tidak
membuka port publik. Konfigurasi `configs.content` memerlukan Docker Compose
v2.23.1 atau lebih baru. Jika authtoken tidak valid, ngrok berhenti tanpa restart
loop. URL ngrok gratis dapat berubah saat tunnel dibuat ulang, sehingga
`BACKEND_API_URL` perlu diperbarui dan project dideploy ulang. Hentikan tunnel
bila tidak digunakan:

```bash
docker compose --profile tunnel stop ngrok
```

Unggahan workbook besar sebaiknya dilakukan dari dashboard lokal karena batas
ukuran request deployment Vercel lebih kecil daripada batas impor aplikasi.

## Catatan privasi dan jaringan

MySQL tidak memublikasikan port ke host dan dashboard Docker hanya terikat ke
`127.0.0.1`. Pesan yang dikirim ke chatbot admin diproses Google Gemini dan
dapat berisi nama atau identifier yang diketik Admin. Hasil database dibaca
melalui API lokal yang memvalidasi sesi admin dan tidak diteruskan kembali ke
Gemini. Jangan masukkan kredensial atau data yang tidak boleh diproses oleh
layanan eksternal. Folder proyek pada jalur OneDrive juga dapat tersinkron jika
fitur sinkronisasi aktif. Untuk data riil, gunakan folder lokal yang tidak
disinkronkan dan jangan membagikan file `.env` atau kredensial.

## Struktur

- `backend/`: bot Telegram, modul MySQL, workbook, dan tes migrasi.
- `frontend/`: dashboard Next.js dan API TypeScript.
- `docker-compose.yml`: layanan bot, frontend, dan MySQL.


---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
