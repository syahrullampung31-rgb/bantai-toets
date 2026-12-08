# Panduan: Bantai Toets ke GitHub, lalu ke Google AI Studio

Panduan ini langkah-demi-langkah, cukup klik-klik saja — **tidak perlu terminal**.
Yang dibutuhkan: file `bantai-toets.zip`, akun GitHub (gratis), dan akun Google.

> **Penting sebelum mulai:**
> - Jangan upload folder `node_modules` — folder itu isinya ribuan file hasil install, tidak perlu ikut ke GitHub (sudah otomatis dikecualikan).
> - Jangan upload/commit file `.env` (file berisi API key rahasia). Yang di-upload cukup file `.env.example` sebagai contoh.
> - Yang di-upload adalah **isi folder** `bantai-toets`, bukan file zip-nya.

---

## Langkah 1 — Buka file zip-nya

1. Cari file `bantai-toets.zip` yang sudah diunduh di HP/laptop.
2. Klik kanan file itu → pilih **Extract All** (Windows) atau klik dua kali (Mac).
3. Akan muncul folder bernama `bantai-toets`. Buka folder itu — di dalamnya ada file `README.md`, `PANDUAN-GITHUB-ID.md`, folder `client`, dan folder `server`. Biarkan jendela ini terbuka.

## Langkah 2 — Buat akun GitHub (kalau belum punya)

1. Buka **github.com** di browser.
2. Klik **Sign up**, isi email, password, dan username, lalu ikuti langkahnya sampai selesai.
3. Kalau sudah punya akun, klik **Sign in** dan masuk.

## Langkah 3 — Buat repository baru

1. Setelah masuk GitHub, klik tombol **+** di pojok kanan atas layar.
2. Pilih **New repository**.
3. Di kolom **Repository name**, ketik: `bantai-toets`
4. Di bagian bawah, biarkan pilihannya seperti apa adanya (Public), lalu klik tombol hijau **Create repository**.
5. Akan muncul halaman repo baru yang masih kosong.

## Langkah 4 — Upload semua file ke GitHub

1. Di halaman repo kosong itu, cari tulisan **"uploading an existing file"** (ada di tengah halaman) lalu klik.
2. Akan muncul halaman upload. Sekarang kembali ke jendela folder `bantai-toets` dari Langkah 1.
3. Pilih **SEMUA isi** di dalam folder `bantai-toets` (klik satu file, lalu tekan Ctrl+A di Windows atau Cmd+A di Mac).
4. **Drag-and-drop** (seret) semua file yang terpilih itu ke halaman upload GitHub di browser.
   - Pastikan yang diseret adalah isi foldernya (file `README.md`, `package.json`, folder `client`, folder `server`, dan lain-lain) — bukan file zip-nya.
5. Tunggu sampai semua file selesai di-upload (ada daftar nama file di halaman).
6. Di bawah halaman, di kolom **Commit changes**, tulis pesan: `Bantai Toets - pertama kali upload`
7. Klik tombol hijau **Commit changes**.
8. Selesai — repo `bantai-toets` sudah berisi semua file project. Jangan khawatir soal folder `node_modules`: folder itu tidak ada di file zip, jadi tidak akan ikut ter-upload.

## Langkah 5 — Import ke Google AI Studio

1. Buka **aistudio.google.com** di browser dan masuk dengan akun Google.
2. Klik menu **Build** (di samping kiri).
3. Di kotak prompt (tempat mengetik), klik tombol **+** (Add files).
4. Pilih **Import from GitHub**.
5. Kalau diminta, izinkan AI Studio mengakses akun GitHub (klik **Authorize**).
6. Pilih repository **`bantai-toets`**, lalu klik **Import**.
7. Tunggu AI Studio membaca project-nya. Project ini sudah satu pintu masuk (file `package.json` di folder utama), jadi AI Studio tahu cara menjalankannya: `npm run dev` untuk mode dev, `npm run build` + `npm start` untuk production.

## Langkah 6 — Isi API key

Fitur generate kuis (Claude) dan transkrip audio (Whisper) butuh API key.
Tanpa key, catatan, materi, dan kuis manual tetap bisa dipakai.

1. Di AI Studio, buka **Settings** (pengaturan) aplikasi ini.
2. Cari bagian **Environment variables** atau **Secrets**.
3. Tambahkan dua ini:
   - `ANTHROPIC_API_KEY` → isi API key Claude (dari console.anthropic.com)
   - `OPENAI_API_KEY` → isi API key OpenAI (dari platform.openai.com)
4. Simpan. Lihat file `.env.example` di repo sebagai contoh nama variabelnya.

## Langkah 7 — Deploy

1. Di AI Studio, klik tombol **Deploy** (biasanya di kanan atas).
2. Ikuti langkahnya sampai aplikasi mendapat alamat web (Cloud Run).
3. Buka alamat itu — aplikasi Bantai Toets sudah bisa dipakai.

---

## Kalau ada masalah

| Masalah | Yang dilakukan |
|---|---|
| Upload GitHub gagal / file tidak muncul | Pastikan yang di-upload isi folder, bukan file zip. Coba lagi dari Langkah 4. |
| AI Studio tidak menemukan repo | Pastikan repo di GitHub namanya `bantai-toets` dan sudah berisi file (bukan kosong). |
| Aplikasi jalan tapi generate kuis error | Berarti API key belum diisi — kembali ke Langkah 6. |
| Mau menjalankan di laptop sendiri (tanpa AI Studio) | Lihat **README.md** bagian "Cara menjalankan": cukup `npm run setup`, lalu `npm run dev`. |

Selamat memakai Bantai Toets!
