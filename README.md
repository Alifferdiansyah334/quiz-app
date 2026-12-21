<div align="center">
  <h1>Quizify</h1>
  <p><strong>Ubah file CSV menjadi kuis yang cepat, beranimasi, dan terasa seperti game.</strong></p>
  <p>
    <img src="https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white" alt="Next.js" />
    <img src="https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white" alt="React" />
    <img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
    <img src="https://img.shields.io/badge/Framer%20Motion-0055FF?logo=framer&logoColor=white" alt="Framer Motion" />
    <img src="https://img.shields.io/badge/Papa%20Parse-CSV-4CAF50" alt="Papa Parse" />
    <img src="https://img.shields.io/badge/Netlify-00C7B7?logo=netlify&logoColor=white" alt="Netlify" />
  </p>
</div>

## Deskripsi

Quizify adalah aplikasi web kuis berbasis CSV dengan antarmuka bergaya *arcade*. Alih-alih soal yang ditulis langsung di kode, pengguna cukup mengunggah file CSV, meninjau soal yang terimpor, memilih mode permainan, lalu langsung bermain di browser. Seluruh alur kuis berjalan di sisi klien tanpa backend.

Cocok untuk guru yang menyiapkan kuis kelas, siswa yang berlatih dari bank soal, atau siapa pun yang sudah punya soal dalam bentuk spreadsheet/CSV.

## Fitur Utama

| Fitur | Keterangan |
| --- | --- |
| Unggah CSV | Impor soal dari file `.csv` |
| Pemetaan kolom otomatis | Mengenali variasi header seperti `A`, `pilihan_a`, `kunci`, dan `jawaban` |
| Pratinjau soal | Tinjau soal yang terimpor sebelum mulai |
| Beberapa mode permainan | Dataset yang sama bisa dimainkan dengan aturan berbeda |
| Mode latihan | Jika kunci jawaban tidak ada, kuis tetap berjalan tanpa penilaian |
| Pintasan keyboard | `1`, `2`, `3`, `Enter`, `Esc` |
| Umpan balik animasi | Confetti, efek guncang, efek retak, dan visual khusus per mode |
| Hasil dapat dicetak | Cetak ringkasan hasil lewat fitur print browser |

## Mode Permainan

| Mode | Keterangan |
| --- | --- |
| `CLASSIC` | Mode standar, jawab semua soal |
| `SURVIVAL` | Mulai dengan 3 nyawa; jawaban salah mengurangi nyawa |
| `TIME_ATTACK` | 15 detik per soal; waktu habis dihitung gagal |
| `HIDDEN_BOMB` | Satu jawaban salah langsung mengakhiri permainan |

## Alur Kuis

```text
Unggah CSV → Parsing & validasi header → Pratinjau soal → Pilih mode → Main → Hasil / cetak ringkasan
```

## Format CSV

Kolom wajib:

- `id`
- `kategori`
- `pertanyaan`
- `A` atau `pilihan_a`
- `B` atau `pilihan_b`
- `C` atau `pilihan_c`

Kolom opsional:

- `kunci` atau `jawaban` (berisi `A`, `B`, atau `C`)

Contoh:

```csv
id,kategori,pertanyaan,pilihan_a,pilihan_b,pilihan_c,jawaban
1,Dasar,Apa itu variabel?,Tempat simpan data,Jenis monitor,Kabel power,A
2,Logika,Hasil dari 1 + 1?,1,2,3,B
3,HTML,Tag untuk judul?,<p>,<div>,<h1>,C
```

Contoh dataset lengkap: [`example-csv/soal_kelas6_pemrograman_60.csv`](example-csv/soal_kelas6_pemrograman_60.csv).

## Tech Stack

- **Framework**: Next.js 16 (App Router), React 19, TypeScript 5
- **Styling**: Tailwind CSS 4, `clsx`, `tailwind-merge`
- **Animasi & efek**: `framer-motion`, `canvas-confetti`
- **Parsing CSV**: `papaparse`
- **Ikon**: `lucide-react`
- **Penyorotan kode**: `prism-react-renderer`
- **Tooling**: ESLint 9, `babel-plugin-react-compiler`

## Struktur Proyek

```
src/
├── app/
│   ├── layout.tsx
│   ├── page.tsx            # state & alur utama kuis
│   └── globals.css
├── components/quiz/
│   ├── Header.tsx
│   ├── UploadView.tsx      # unggah CSV & panduan awal
│   ├── PreviewView.tsx     # pratinjau soal & pemilihan mode
│   ├── QuizView.tsx        # sesi kuis aktif
│   └── ResultView.tsx      # ringkasan hasil & cetak
├── lib/utils.ts
└── types/index.ts          # tipe bersama
example-csv/                # contoh file soal
netlify.toml                # konfigurasi deploy Netlify
```

## Prasyarat

- Node.js 18 atau lebih baru
- npm

## Instalasi & Menjalankan

```bash
git clone https://github.com/Alifferdiansyah334/quiz-app.git
cd quiz-app
npm install
npm run dev
```

Buka [http://localhost:3000](http://localhost:3000).

| Script | Fungsi |
| --- | --- |
| `npm run dev` | Server pengembangan |
| `npm run build` | Build produksi |
| `npm run start` | Menjalankan hasil build |
| `npm run lint` | Pemeriksaan ESLint |

## Tips Penggunaan

- Tekan `1`, `2`, atau `3` untuk menjawab cepat.
- Tekan `Enter` untuk lanjut ke soal berikutnya.
- Tekan `Esc` untuk mengulang sesi.
- CSV tanpa kunci jawaban otomatis mengaktifkan mode latihan.

## Deploy

Repositori sudah menyertakan `netlify.toml`:

- Build command: `npm run build`
- Publish directory: `.next`
- Plugin: `@netlify/plugin-nextjs`

Proyek juga dapat dideploy ke platform lain yang mendukung Next.js seperti Vercel.

## Penulis

Muhammad Alif Ferdyansyah ([@Alifferdiansyah334](https://github.com/Alifferdiansyah334))
