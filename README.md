# CHESSMATE AI

A browser-based personal chess academy for Darshan. Built with React, TypeScript, Vite and chess.js.

## Run locally

```bash
npm install
npm run dev
```

## Production build

```bash
npm run build
```

## GitHub Pages

The project is configured for the repository name `CHESS` (`base: '/CHESS/'`). The workflow in `.github/workflows/deploy.yml` builds and deploys on every push to `main`. In GitHub, open **Settings → Pages** and set **Source** to **GitHub Actions**.

## Features

- Legal chess moves, castling, en passant, promotion, undo and restart through chess.js.
- Four computer difficulty settings (built-in material-aware move selection; not a grandmaster-strength engine).
- Optional Stockfish browser-worker connection for position evaluation (requires network access to the CDN).
- Chess.com PGN import and position review.
- Opening lessons, tactical training prompts, Elo milestones and local game history.

Progress is saved in this browser's LocalStorage. The built-in computer opponent and coach are offline-capable; Stockfish requires an internet connection.
