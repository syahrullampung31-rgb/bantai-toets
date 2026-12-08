# Bantai Toets

Aplikasi mencatat dan berlatih bahasa Belanda — catatan, materi, generator kuis
(AI), latihan mendengar, dan halaman mengerjakan kuis bergaya **Moodle Quiz**.
UI berbahasa Indonesia. Data tersimpan lokal di browser (IndexedDB, tanpa login).

## Struktur

```
bantai-toets/
├── package.json            # SATU pintu masuk: npm run dev / build / start
├── client/                 # React + Vite + TypeScript + Tailwind CSS v4
│   ├── src/
│   │   ├── pages/          # NotesPage, MaterialsPage, GeneratorPage,
│   │   │                   # ListeningPage, HistoryPage
│   │   ├── components/     # NoteEditor (TipTap), QuizRunner,
│   │   │                   # QuizNavigation, AudioPlayer, QuizReview
│   │   └── lib/            # types.ts, db.ts (Dexie), api.ts, extract.ts
│   └── package.json
├── server/                 # Node.js + Express + TypeScript
│   └── src/
│       ├── index.ts        # Express app, mount routes; mode production
│       │                   # juga menyajikan hasil build client (client/dist)
│       ├── routes/         # quiz.ts, transcribe.ts, youtube.ts
│       └── lib/            # claude.ts, whisper.ts, youtube.ts,
│                           # prompts.ts, validate.ts (zod)
├── .env.example            # Contoh variabel environment
├── PANDUAN-GITHUB-ID.md    # Cara upload ke GitHub + import ke AI Studio
└── README.md
```

Satu pintu masuk: `package.json` di root mengatur semuanya. Mode dev
menjalankan client + server bersamaan (concurrently); mode production hanya
satu proses — server Express menyajikan hasil build client sekaligus
menangani `/api/*`.

## Prasyarat

- Node.js 20+ dan npm
- (Opsional, untuk fitur AI) API key Anthropic (Claude) dan OpenAI (Whisper).
  Tanpa key, catatan/materi/kuis manual tetap jalan; generate kuis, transkrip,
  dan YouTube akan menampilkan pesan error yang jelas.

## Cara menjalankan

Semua perintah di bawah dijalankan dari folder root `bantai-toets/`
(cukup satu terminal).

```bash
# 1. Install dependencies (sekali saja, menginstal root + client + server)
npm run setup
#    (sama dengan: npm install, lalu npm install di client/ dan server/)

# 2. Isi environment (lihat .env.example)
cp .env.example server/.env        # lalu isi ANTHROPIC_API_KEY, OPENAI_API_KEY
# (opsional) buat client/.env berisi: VITE_API_URL=http://localhost:3001
# (kosongkan/tidak usah diisi kalau frontend dan backend jalan di server yang sama)

# 3. Mode dev — client + server jalan bersamaan
npm run dev
#    Frontend: http://localhost:5173
#    Backend:  http://localhost:3001
```

Mode production (satu proses saja):

```bash
npm run build                      # build client (→ client/dist) lalu server (→ server/dist)
npm start                          # node server/dist/index.js
#    Buka http://localhost:3001 — aplikasi lengkap tersaji dari server ini,
#    termasuk semua rute /api/*.
```

Perintah lama per folder (`cd client && npm run dev`, `cd server && npm run dev`)
masih bisa dipakai, tetapi tidak perlu lagi.

## Variabel .env

| Variabel | Tempat | Keterangan |
|---|---|---|
| `PORT` | `server/.env` | Port backend (default `3001`) |
| `ANTHROPIC_API_KEY` | `server/.env` | API key Claude (untuk generate kuis) |
| `ANTHROPIC_MODEL` | `server/.env` | Model Claude (default `claude-sonnet-4-5`) |
| `OPENAI_API_KEY` | `server/.env` | API key OpenAI (untuk transkrip Whisper) |
| `VITE_API_URL` | `client/.env` | URL backend (default `http://localhost:3001`) |

API key **hanya** dibaca backend dari `.env` — tidak pernah dikirim ke frontend.

## Fitur

- **Catatan**: editor rich-text (TipTap: heading, bold, italic, highlight, list,
  tabel), kategori Kosa Kata / Tata Bahasa / Membaca / Mendengar, pencarian,
  pin, auto-save, tombol "Buat kuis dari catatan ini".
- **Materi**: upload PDF (pdf.js), DOCX (mammoth), TXT, gambar (OCR tesseract.js),
  atau paste teks. Teks diekstrak, preview, lalu disimpan sebagai Materi.
  Satu materi bisa dipakai untuk banyak kuis.
- **Generator Kuis**: pilih materi/catatan/listening, bagian (boleh lebih dari
  satu), jumlah soal per bagian, kesulitan A1/A2/B1, batas waktu, tipe soal
  (pilihan ganda, True/False, isian singkat, mencocokkan). Claude membuat soal
  **hanya dari isi materi** (output JSON divalidasi dengan zod, retry 1x kalau
  tidak valid). Setiap soal punya penjelasan dan bobot (default 1.00).
- **Mendengar**: upload audio (mp3/wav/m4a) → transkrip Whisper dengan timestamp;
  link YouTube → ambil caption, kalau tidak ada caption unduh audio lalu
  transkrip Whisper (pesan error jelas kalau video tidak bisa diproses).
  Audio player: play/pause, mundur 10 detik, kecepatan 0.75x/1x/1.25x,
  tombol "Putar bagian ini" per segmen. Transkrip disembunyikan saat
  mengerjakan, tampil di halaman review.
- **Mengerjakan Kuis (gaya Moodle)**: tombol Back, panel "Quiz navigation"
  (kotak bernomor: putih = belum dijawab, abu gelap = sudah dijawab, border
  tebal = aktif, segitiga = flagged), link oranye "Finish attempt ...",
  kotak "Time left" merah muda dengan countdown real-time + tombol Hide
  (di bawah 1 menit jadi merah tebal berkedip, 0:00 auto-submit), flag per
  soal, tombol Previous/Next, halaman review (skor, benar/salah, penjelasan,
  transkrip).
- **Riwayat**: daftar attempt dengan skor dan tanggal, klik untuk melihat review.

## Import ke Google AI Studio

Project ini sudah dibuat satu pintu masuk supaya gampang di-import ke
Google AI Studio lewat GitHub:

1. Upload project ini ke GitHub (langkah klik-demi-klik, tanpa terminal:
   lihat **PANDUAN-GITHUB-ID.md**).
2. Buka **aistudio.google.com/build** → tombol **+** (Add files) →
   **Import from GitHub** → pilih repo `bantai-toets`.
3. AI Studio membaca project dari `package.json` di root:
   `npm run dev` untuk mode dev, `npm run build` + `npm start` untuk
   production (satu proses di port `3001`, menyajikan frontend + `/api/*`).
4. Isi `ANTHROPIC_API_KEY` dan `OPENAI_API_KEY` di environment/secrets
   aplikasi di AI Studio (lihat `.env.example` sebagai acuan).
5. Deploy dari AI Studio (Cloud Run).

Catatan: jangan upload folder `node_modules/` dan jangan commit file `.env`
(keduanya sudah ada di `.gitignore`).

## Catatan / keterbatasan

- Generate kuis, transkrip Whisper, dan fallback audio YouTube belum dites
  end-to-end karena belum ada API key saat build — endpoint-nya sudah
  terverifikasi (health 200, error 400/503 yang benar) dan siap dipakai
  begitu key diisi.
- Audio Mendengar disimpan sebagai data URL (base64) di IndexedDB agar bisa
  diputar setelah refresh; file audio besar (>10–15 MB) akan membengkak.
- Bundle frontend ~1,45 MB (tesseract.js + pdfjs-dist); hanya warning ukuran
  chunk, build tetap lolos.
