<p align="center">
  <img src="docs/logo.svg" width="84" alt="Nimzora Chess logo">
</p>

<h1 align="center">Nimzora Chess</h1>

<p align="center"><b>A free chess workstation for Windows ecosystem.</b><br>
Stockfish, Lc0 and Maia analysis, game review, big databases, puzzles and a talking coach.<br>
Runs entirely on your PC. No account, no subscription.</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Download for Windows" src="https://img.shields.io/github/v/release/knightmare13246-ctrl/nimzora-chess-releases?label=Download%20for%20Windows&style=for-the-badge&color=2f86ff"></a>
  <a href="https://nimzora-chess.pages.dev"><img alt="Website" src="https://img.shields.io/badge/Website-nimzora-chess.pages.dev-0b1220?style=for-the-badge"></a>
  <a href="https://discord.gg/RWm7hHZk8m"><img alt="Discord" src="https://img.shields.io/badge/Discord-join-5865F2?style=for-the-badge&logo=discord&logoColor=white"></a>
</p>

<p align="center"><img src="docs/review-kasparov-47.webp" alt="Nimzora Chess Game Review: Kasparov's 24.Rxd4 against Topalov marked Brilliant"></p>

Nimzora Chess is a free alternative to ChessBase for analysing your games, building opening knowledge and training. It started as a research project: can a free desktop app explain chess as well as the paid ones? We trained our own models, built our own analysis features, and measured each on held-out tests. See the [website](https://nimzora-chess.pages.dev) for the details and the [feature comparison](https://nimzora-chess.pages.dev/compare/).

## What you get

| | |
|---|---|
| **Game Review** | Every move graded with the reason. Brilliant moves are awarded only after a deeper search proves the sacrifice holds. Opening theory is graded Book. |
| **Analysis Board** | Stockfish, Lc0 and Maia side by side. Agreeing engines merge into one arrow with a vote count. The Tactic button draws forks, pins, skewers and mating lines. |
| **Ask Coach** | Ask why a move is good or bad. Answers come from the engine's proven lines and are drawn on the board. |
| **Human moves** | What players at your rating would play here (Maia-3), next to Stockfish's choice. |
| **Position Atlas, Heatmap, Tal Lab** | Plans, weak squares, every legal move scored, and sacrifices sorted into sound, Tal-style and unsound. |
| **Databases** | Native engine for millions of games (tested on 8.9 million in 14.5 GB), position search, opening explorer, opponent prep. |
| **Studies** | Chapters, notes that sit on the board, move marks, saved as standard PGN. |
| **Training** | Puzzles from your own games, the full Lichess puzzle database (6.19M), a positional trainer (316 exercises), 77 endgame drills, opening library with spaced repetition. |
| **Play** | Stockfish at a typed Elo, Lc0 and Maia opponents, five coaches with their own offline voices, Hand and Brain. |
| **Engine Arena** | Matches and tournaments between any UCI engines on a real clock, several boards at once. |
| **Load any position** | From a screenshot or a book diagram (our own board-vision model), FEN or PGN. |

<p align="center">
  <img src="docs/analysis.webp" width="49%" alt="Analysis Board with Stockfish lines and coach arrows">
  <img src="docs/human.webp" width="49%" alt="Human moves lens showing what 1500-rated players play">
  <img src="docs/database.webp" width="49%" alt="Chess database with board inspector">
  <img src="docs/tal.webp" width="49%" alt="Tal Lab sorting a sacrifice">
  <img src="docs/study.webp" width="49%" alt="Study with notes on the board">
  <img src="docs/arena.webp" width="49%" alt="Engine Arena match">
</p>

## Download

Get the latest installer from the [Releases page](../../releases/latest): `NimzoraChess_<version>_x64-setup.exe`.

- Windows 10 or 11, 64-bit
- About 1.1 GB to download, more once installed (engines, neural nets and a private browser runtime are included, so nothing else needs installing)
- Installs for your user only; no administrator rights needed
- Works offline. Your games stay on your PC.

## Updates

After installing, Nimzora Chess checks for updates by itself. When a new version is out, an **Update** button appears in the sidebar. An update downloads only the parts that changed, usually a few MB, and you can switch automatic checks off in Settings → Updates.

## Checking the download

Each release lists the installer's SHA-256 checksum. In PowerShell:

```powershell
Get-FileHash .\NimzoraChess_<version>_x64-setup.exe
```

## Community

Questions, bugs and ideas are welcome: open an [issue](../../issues) or join the [Discord](https://discord.gg/RWm7hHZk8m). If Nimzora Chess helps you, a star on this repository helps other players find it.

## Third-party components

The installer bundles third-party engines, networks and voices (Stockfish, Maia-3, Lc0 and Maia-1 networks, Kokoro voices and others) under their own licences; see `bundle/NOTICE.txt` in the installed folder.
