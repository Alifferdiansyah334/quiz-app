<div align="center">
  <h1>Quizify</h1>
  <p><strong>Turn CSV files into a fast, animated, game-like quiz experience.</strong></p>
  <p>Built with Next.js, React, TypeScript, Framer Motion, and Papa Parse.</p>

  <p>
    <img src="https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white" alt="Next.js" />
    <img src="https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white" alt="React" />
    <img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
    <img src="https://img.shields.io/badge/Framer%20Motion-Animated%20UI-EF4BF3" alt="Framer Motion" />
    <img src="https://img.shields.io/badge/Papa%20Parse-CSV%20Engine-4CAF50" alt="Papa Parse" />
  </p>
</div>

## Overview

Quizify is a CSV-driven quiz web app with a bold arcade-style interface. Instead of hardcoding quiz content, the app lets users upload a CSV file, preview the imported questions, choose a game mode, and play the quiz immediately in the browser.

This project is designed for:

- teachers preparing quick classroom quizzes
- students practicing from structured question banks
- teams that want a lightweight quiz tool without a backend
- anyone who already has quiz content in spreadsheet or CSV form

## Why This Project Stands Out

- Upload quiz data directly from a CSV file
- Supports practice mode when answer keys are missing
- Includes multiple game modes, not just a single static quiz flow
- Uses animated transitions, confetti feedback, timers, and high-energy UI states
- Works entirely on the client side for the core quiz flow

## Feature Set

| Feature | Description |
| --- | --- |
| CSV upload | Import quiz data from `.csv` files |
| Auto column mapping | Detects common header variants such as `A`, `pilihan_a`, `kunci`, and `jawaban` |
| Question preview | Review imported questions before starting |
| Multiple game modes | Play the same dataset in different rulesets |
| Practice support | If answer keys are missing, the app still works as a non-scored training mode |
| Keyboard shortcuts | Fast navigation with `1`, `2`, `3`, `Enter`, and `Esc` |
| Animated feedback | Confetti, shake states, crack effects, and mode-specific visual feedback |
| Printable result view | Export the final result screen with browser print |
| Stylish UI | Motion-heavy, cyber-arcade presentation using Framer Motion |

## Game Modes

| Mode | Description |
| --- | --- |
| `CLASSIC` | Standard mode. Answer all questions normally |
| `SURVIVAL` | Start with 3 lives. Wrong answers reduce remaining lives |
| `TIME_ATTACK` | 15 seconds per question. Timeout counts as failure |
| `HIDDEN_BOMB` | One wrong answer ends the run immediately |

## Quiz Flow

```text
Upload CSV
   ->
Parse and validate headers
   ->
Preview imported questions
   ->
Choose game mode
   ->
Play quiz
   ->
See results / print summary
```

## CSV Format

The app expects quiz data in CSV format.

Required columns:

- `id`
- `kategori`
- `pertanyaan`
- `A` or `pilihan_a`
- `B` or `pilihan_b`
- `C` or `pilihan_c`

Optional column:

- `kunci` or `jawaban`

Example:

```csv
id,kategori,pertanyaan,pilihan_a,pilihan_b,pilihan_c,jawaban
1,Dasar,Apa itu variabel?,Tempat simpan data,Jenis monitor,Kabel power,A
2,Logika,Hasil dari 1 + 1?,1,2,3,B
3,HTML,Tag untuk judul?,<p>,<div>,<h1>,C
```

Sample dataset available in:

- `example-csv/soal_kelas6_pemrograman_60.csv`

## Tech Stack

<p>
  <img src="https://img.shields.io/badge/Next.js-App%20Router-000000?logo=nextdotjs&logoColor=white" alt="Next.js App Router" />
  <img src="https://img.shields.io/badge/React-Client%20UI-149ECA?logo=react&logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-Static%20Typing-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/TailwindCSS-Utility%20Styling-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Framer%20Motion-Transitions%20%26%20Effects-EF4BF3" alt="Framer Motion" />
  <img src="https://img.shields.io/badge/Lucide-Iconography-111111" alt="Lucide" />
  <img src="https://img.shields.io/badge/Papa%20Parse-CSV%20Parsing-4CAF50" alt="Papa Parse" />
  <img src="https://img.shields.io/badge/Canvas%20Confetti-Feedback%20Effects-FF9800" alt="Canvas Confetti" />
</p>

Key packages:

- `next`
- `react`
- `typescript`
- `framer-motion`
- `papaparse`
- `canvas-confetti`
- `lucide-react`
- `prism-react-renderer`

## Project Structure

```text
src/
  app/
    layout.tsx
    page.tsx
    globals.css
  components/
    quiz/
      Header.tsx
      UploadView.tsx
      PreviewView.tsx
      QuizView.tsx
      ResultView.tsx
  lib/
    utils.ts
  types/
    index.ts
example-csv/
public/
```

Main parts:

- `src/app/page.tsx` manages the full quiz state and application flow
- `src/components/quiz/UploadView.tsx` handles CSV upload and starter guidance
- `src/components/quiz/PreviewView.tsx` previews parsed questions and mode selection
- `src/components/quiz/QuizView.tsx` runs the active quiz session
- `src/components/quiz/ResultView.tsx` renders the end-state summary and print action
- `src/types/index.ts` defines shared app and quiz types

## Getting Started

### Prerequisites

Make sure you have:

- Node.js 18 or newer
- npm

### Install

```bash
git clone <your-repo-url>
cd quiz-app
npm install
```

### Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Production Build

```bash
npm run build
npm run start
```

### Lint

```bash
npm run lint
```

## Interaction Tips

- Press `1`, `2`, or `3` to answer quickly
- Press `Enter` to move to the next question
- Press `Esc` to reset the session
- Uploading a CSV without answer keys will enable practice mode automatically

## Deployment

This project is suitable for static-style frontend deployment platforms with Next.js support, such as:

- Vercel
- Netlify

There is already a `netlify.toml` file in the repository, which suggests Netlify deployment was considered for this project.

## Possible Improvements

- Add drag-and-drop import history
- Support more than 3 answer options
- Add scoreboard persistence
- Add CSV export for results
- Add authentication and hosted quiz sessions
- Add multilingual UI copy
- Add screenshots or GIF previews to this README

## License

No license file is currently included in this repository. Add one if you want to define reuse and distribution terms explicitly.
