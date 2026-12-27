# Navkakri — नवकांकरी (Nine Men's Morris)

An offline-first **Marathi, Hindi, and English** strategy board game of **Navkakri** (*Nine Men's Morris*), inspired by the heritage forts of Maharashtra's Sahyadri mountains. Built as a fast, installable Progressive Web App (PWA) with zero external runtime dependencies.

---

## Features

- **Multilingual Support (`मराठी · हिंदी · English`)**
  Instant language switching from the Home Screen with persisted preference and localized numerals, fort names, board themes, rules, hints, and match results.
- **5-Fort Campaign (25 Puzzle Levels)**
  Progress across **Shivneri**, **Torna**, **Sinhagad**, **Pratapgad**, and **Raigad** — covering 1-move mills, tactical forks, double-mill setups, 3-piece flying endgames, and full battles with a 3-star rating system.
- **vs Computer (Easy / Medium / Hard)**
  Smart minimax-inspired AI with tactical mill blocking, fork detection, and intersection control.
- **2 Players (Local Pass & Play)**
  Play head-to-head on a single device.
- **4 Board & Piece Themes**
  - **Maratha Forts** (*Golden Brass vs Black Stone*)
  - **Royal Teakwood** (*Ivory White vs Crimson Red*)
  - **Night Darbar** (*Amber vs Silver*)
  - **Festive Rangoli** (*Haldi Yellow vs Peacock Blue*)
- **Smart Hint & Undo**
  Lookahead puzzle/tactical hint solver with animated directional arrows plus full move undo.
- **Synthesized Web Audio**
  Offline procedural wooden taps, brass bell chimes on forming a mill, capture thuds, and victory/defeat motifs (with mute toggle).
- **Offline-First PWA**
  Installable on Android, Desktop, and iOS (*Add to Home Screen*) with Workbox service-worker asset precaching.

---

## Game Rules (Navkakri)

1. **Phase 1 — Placing:** Each player starts with **9 pieces** and takes turns placing them on any empty node of the 24-point board.
2. **Phase 2 — Moving:** Once all 9 pieces are placed, slide a piece along a board line to an adjacent empty node.
3. **Phase 3 — Flying:** When a player is reduced to **3 pieces**, they may jump (*fly*) to any empty node on the board.
4. **Mills & Capturing:** Aligning 3 pieces in a straight line forms a **Mill (*कांकरी*)** and lets you remove one opponent piece. Pieces already inside a mill cannot be captured unless all opponent pieces are in mills.
5. **Winning:** Reduce your opponent to **2 pieces** or block all of their legal moves.

---

## Tech Stack

- **Game Engine & UI:** Self-contained HTML5 Canvas + SVG + CSS + Vanilla JS (`index.html`)
- **Build Tooling:** [Vite](https://vitejs.dev/) + `vite-plugin-pwa` (Workbox offline precaching)
- **Audio:** Web Audio API procedural synthesis
- **Persistence:** Browser `localStorage` (progress, stars, language, theme, difficulty, audio mute)

---

## Getting Started

### Prerequisites

- Node.js 18+

### Installation & Local Development

```bash
npm install
npm run dev
```

The app runs on `http://localhost:3000`.

### Production Build & Type Check

```bash
npm run lint
npm run build
npm run preview
```

---

## Project Structure

```text
.
├── index.html          # Complete game UI, Canvas board renderer, AI & localization engine
├── vite.config.ts      # Vite + VitePWA manifest and Workbox offline config
├── package.json        # Scripts & dependencies
├── public/
│   ├── apple-touch-icon.png
│   ├── pwa-192x192.png
│   ├── pwa-512x512.png
│   ├── pwa-maskable-512x512.png
│   └── assets/aistudio/
│       ├── image_4fadd26f_6afddfbd.jpg   # App emblem / icon source
│       ├── image_d55faa73_42eaa4ac.jpg   # Splash screen artwork
│       ├── image_e9aff712_7f885afc.jpg   # Home screen backdrop artwork
│       └── IMG-20261207-WA0006_ea7ab5c4.jpg  # Developer portrait
└── src/                # Minimal Vite entry / PWA registration bridge
```

---

## Developer

<table>
  <tr>
    <td align="center" width="120">
      <img src="public/assets/aistudio/IMG-20261207-WA0006_ea7ab5c4.jpg" width="96" height="96" alt="Awasthi Pradeep" style="border-radius: 50%; object-fit: cover;" />
    </td>
    <td>
      <strong>Awasthi Pradeep</strong><br />
      <sub>Creator &amp; Developer · Navkakri — नवकांकरी</sub><br /><br />
      <strong>Instagram:</strong> <a href="https://instagram.com/Awasthip1567">@Awasthip1567</a><br />
      <strong>WhatsApp:</strong> <a href="https://wa.me/919260609003">9260609003</a>
    </td>
  </tr>
</table>


