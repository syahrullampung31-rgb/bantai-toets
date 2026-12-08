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

## Langkah 6 — API key Gemini (gratis)

Fitur generate kuis dan transkrip audio memakai **Google Gemini API (free
tier)**. Kabar baik: kalau aplikasi jalan di AI Studio, key-nya **sudah
disediakan otomatis** sebagai secret bernama `GEMINI_API_KEY` — kamu tidak
perlu mengisi apa pun di sini.

Kalau suatu saat key itu tidak tersedia (misalnya aplikasi dipindah ke server
lain), ada dua cara lain mengisi key:

**Cara A — dari dalam aplikasi (paling gampang):**
1. Buka aplikasi Bantai Toets, klik menu **Pengaturan API** (di atas).
2. Tempel API key Gemini di kolom `GEMINI_API_KEY`, klik **Simpan**.
3. Key tersimpan di browser kamu sendiri. Buat key gratis di
   **aistudio.google.com/apikey** (masuk dengan akun Google → Create API key).

**Cara B — lewat file .env di server:**
1. Isi baris `GEMINI_API_KEY=...` di file `server/.env` (lihat `.env.example`).

Urutan pemakaian key di backend: environment server dulu (secret otomatis AI
Studio / file `.env`), baru key dari menu Pengaturan API kalau environment
kosong. Jadi kalau aplikasi jalan di AI Studio, cara A dan B tidak diperlukan.

## Langkah 7 — Deploy

1. Di AI Studio, klik tombol **Deploy** (biasanya di kanan atas).
2. Ikuti langkahnya sampai aplikasi mendapat alamat web (Cloud Run).
3. Buka alamat itu — aplikasi Bantai Toets sudah bisa dipakai.

---

## Update kode yang sudah di-import (kalau ada zip versi baru)

Kalau kamu menerima file `bantai-toets.zip` versi baru setelah project ini
sudah di-import ke AI Studio, begini cara memperbaruinya — tetap tanpa
terminal:

1. Buka (unzip) file zip baru itu di laptop.
2. Buka repo `bantai-toets` di GitHub (github.com → repo kamu).
3. **Untuk tiap file yang berubah** (biasanya disebutkan saat zip dikirim,
   misalnya `server/src/lib/gemini.ts` atau `README.md`): buka foldernya di
   GitHub, klik nama file itu, lalu klik ikon **pensil** (Edit) atau tombol
   **Upload files** untuk menimpa — cara paling gampang: klik **Add file →
   Upload files**, lalu drag-and-drop file baru itu ke halaman upload.
   GitHub akan menimpa file lama dengan versi baru.
   - Kalau file barunya banyak, ulangi langkah ini per file/folder. Jangan
     upload ulang seluruh project dari nol — cukup file yang berubah.
4. Setelah semua file baru ter-commit, kembali ke AI Studio: buka aplikasi
   `bantai-toets` di Build, perubahan dari GitHub akan ditarik lewat sync
   otomatis. Kalau aplikasi tidak berubah juga, tutup lalu buka lagi
   aplikasinya, atau lakukan **Import from GitHub** ulang (Langkah 5) ke
   repo yang sama.
5. Deploy ulang dari AI Studio kalau diminta.

Catatan: jangan pernah upload file `.env` (berisi API key) ke GitHub.
API key cukup diisi lewat menu **Pengaturan API** di aplikasi.

---

## Kalau ada masalah

| Masalah | Yang dilakukan |
|---|---|
| Upload GitHub gagal / file tidak muncul | Pastikan yang di-upload isi folder, bukan file zip. Coba lagi dari Langkah 4. |
| AI Studio tidak menemukan repo | Pastikan repo di GitHub namanya `bantai-toets` dan sudah berisi file (bukan kosong). |
| Aplikasi jalan tapi generate kuis / transkrip error | Berarti API key Gemini belum tersedia — isi lewat menu **Pengaturan API** di aplikasi (lihat Langkah 6). Kalau muncul pesan limit/429, kuota harian free tier habis — tunggu reset tengah malam waktu Pasifik. |
| Kode baru tidak muncul di AI Studio setelah update GitHub | Tunggu sync selesai, lalu refresh aplikasi di AI Studio. Kalau tetap tidak berubah, lakukan **Import from GitHub** ulang (Langkah 5). |
| Mau menjalankan di laptop sendiri (tanpa AI Studio) | Lihat **README.md** bagian "Cara menjalankan": cukup `npm run setup`, lalu `npm run dev`. Isi `GEMINI_API_KEY` di `server/.env` atau lewat menu **Pengaturan API**. |

Selamat memakai Bantai Toets!
