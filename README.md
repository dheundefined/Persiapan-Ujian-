# Persiapan Ujian — website AI

Node/Express app dengan frontend responsif, generator soal dan chat melalui endpoint Bansos AI OpenAI-compatible. API key tidak disertakan dalam source atau ZIP; pengguna dapat memasukkan key sendiri dari menu **API Key** di website.

## Setup/deploy

1. Unggah folder proyek ke GitHub/private repository atau hosting Node.js yang mendukung Web Service.
2. Konfigurasi provider di hosting bila perlu:
   - `BANSOS_BASE_URL` = `https://bansos.gratis/v1` (default)
   - `BANSOS_MODEL` = `gpt-6.2-astra` (default)
   - `BANSOS_API_KEY` opsional sebagai key server bersama; bila tidak diatur, setiap pengguna dapat menyimpan key sendiri dari menu **API Key** pada website.
   - `PORT` biasanya disediakan hosting.
3. Build/install command: `npm install`. Start command: `npm start`.
4. Buka URL HTTPS deployment. Masuk dengan profil lokal, pilih menu **API Key**, tempel API key baru, lalu pilih **Simpan API Key**. Cek `/api/health` untuk melihat `configured: true`.

Key yang dimasukkan melalui web dikirim ke backend lewat HTTPS, disimpan di memori server untuk sesi browser tersebut, dan tidak ditulis ke `localStorage`, file, atau dikembalikan ke frontend. Sesi diikat ke cookie `HttpOnly` dan berlaku maksimal 30 hari. Key dapat hilang saat server restart/deploy; penyimpanan web ini dirancang untuk satu proses/server instance. Untuk beberapa instance, gunakan store sesi terenkripsi dan bersama (belum disediakan). `BANSOS_API_KEY` environment tetap dapat dipakai sebagai fallback bersama.

Kunci web hanya boleh dimasukkan lewat HTTPS; HTTP hanya diizinkan di `localhost`. Jangan membagikan key di chat, repository, atau browser bersama.


## Penting

- API key yang sebelumnya ditempel ke percakapan harus dianggap terekspos: cabut/rotate di provider terlebih dahulu. Jangan gunakan key tersebut lagi. Masukkan key baru di menu API Key melalui HTTPS atau simpan sebagai secret server; jangan masukkan ke chat, frontend source, atau repository.
- Saya belum dapat memastikan endpoint, model, CORS, layanan hosting, status akun, atau kebijakan retensi dari `bansos.gratis`. Backend memakai pola OpenAI-compatible `POST {BASE_URL}/chat/completions` dan Bearer auth. Pada 6 Des 2026, `/models` pada endpoint merespons dan model `gpt-6.2-astra` menerima uji teks dan input gambar HTTP 200; antrean provider bisa berubah/sibuk. Ketersediaan model dapat berubah. Jika provider mengubah format, integrasi perlu disesuaikan.
- UI mendukung demo login localStorage. Ini bukan authentication sungguhan, database tidak cloud dan antarperangkat tidak sinkron.
- Unggah satu file per kuis (maksimal 12 MB): PDF, DOCX, TXT, JPG, PNG, WEBP, atau GIF. PDF yang berisi teks diekstrak di server; untuk membaca scan, foto, tabel, atau diagram, frontend merender hingga empat halaman pertama PDF sebagai gambar secara lokal lalu mengirimnya ke AI melalui backend. Centangannya dapat dimatikan untuk mengurangi pemakaian vision/API. Foto juga dikirim sebagai gambar. Dokumen `.doc` lama belum didukung. File diproses di memori backend, tidak disimpan sebagai file permanen oleh aplikasi. Unggah hanya dokumen yang berhak kamu gunakan; isi/file dikirim ke provider AI.\n- Endpoint dibatasi 12 permintaan / 15 menit per alamat IP (rate limiter in-memory). Ini batas demo, bukan keamanan produksi.
- API AI bisa berbiaya dan jawabannya dapat keliru; cek soal dan kunci.
- Jangan publikasikan project tanpa autentikasi sungguhan dan kontrol biaya/penggunaan. API key dan pemakaian API milik pemilik deployment.
