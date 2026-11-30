# Credits and licences

Chess for All is free software: you can redistribute it and/or modify it under the terms of the
**GNU General Public License, version 3** (see [LICENSE](LICENSE)). The whole project uses this
licence because two of the libraries it includes, Stockfish and Chessground, are GPL-3.0.

The complete source code is the website itself: every file the browser loads is the readable
source, and the same files are in this folder.

The libraries and data below are copied into the project unchanged, apart from removing
`//# sourceMappingURL` comments from the JavaScript files of Chessground and chess.js.
Their licences were checked in their packages (`node_modules`) and at their sources.

## Libraries

| What | Version | Files in this project | Authors | Licence |
|---|---|---|---|---|
| [Stockfish.js](https://github.com/nmrugg/stockfish.js) (WASM build of [Stockfish](https://github.com/official-stockfish/Stockfish)), lite single-threaded engine | 19.0.1 | `vendor/stockfish/` | Stockfish.js © 2026 Chess.com, LLC (Nathan Rugg); Stockfish © T. Romstad, M. Costalba, J. Kiiski, G. Linscott and other contributors; neural network by Chris Bao (sscg13) | GPL-3.0 (`"license": "GPL-3.0"` in its package.json; full text in `vendor/stockfish/Copying.txt`) |
| [Chessground](https://github.com/lichess-org/chessground) (the board) | 9.2.1 | `vendor/chessground/*.js`, `chessground.base.css`, `chessground.brown.css` | the lichess.org authors | GPL-3.0-or-later (`"license": "GPL-3.0-or-later"` in its package.json; full text in `vendor/chessground/LICENSE`) |
| cburnett chess pieces, inside `chessground.cburnett.css` | – | `vendor/chessground/chessground.cburnett.css`, `pieces/classic/`; recoloured in the theme sets in `pieces/` (see below) | [Colin M.L. Burnett](https://en.wikipedia.org/wiki/User:Cburnett) | GPL-2.0-or-later (as listed for `public/piece/cburnett` in [lichess COPYING.md](https://github.com/lichess-org/lila/blob/master/COPYING.md)); used here under GPL-3.0 |
| [chess.js](https://github.com/jhlywa/chess.js) (chess rules) | 1.4.0 | `vendor/chess.js/chess.js` | © 2025 Jeff Hlywa | BSD-2-Clause (`"license": "BSD-2-Clause"` in its package.json; full text in `vendor/chess.js/LICENSE`) |

## Data

| What | Files in this project | Source | Licence |
|---|---|---|---|
| Chess puzzles: 8,000 puzzles chosen from the Lichess puzzle database (2,000 for each level, ratings 400–799, 900–1299, 1400–1799 and 1900–2499; popular and well-tested puzzles, an equal share from the opening, middlegame and endgame), made with `scripts/build-puzzles.mjs` | `data/puzzles.json` | [database.lichess.org](https://database.lichess.org/#puzzles), file `lichess_db_puzzle.csv.zst` | **CC0** (public domain): “Database exports are released under the Creative Commons CC0 license” on database.lichess.org. Only the broadcast games there have a different licence (CC BY-SA 4.0); they are not used. |
| Opening names (3,865 openings with their moves and positions) | `data/openings.json` | [lichess-org/chess-openings](https://github.com/lichess-org/chess-openings), files `a.tsv` … `e.tsv` | **CC0-1.0** (the repository's `COPYING.txt`, reported by GitHub as “Creative Commons Zero v1.0 Universal”) |

Puzzle and opening data were converted to JSON (puzzle IDs, positions, moves, ratings and theme
tags; opening names, moves and positions). Lichess is not affiliated with this project.

## This project's own files

The game code, the coach sentences, the coach pictures (`avatars/`), the icons, and the themes
with their decorations (`themes.css`) were made for this project and are released under GPL-3.0
with the rest of it.

The piece sets of the themes (`pieces/` apart from `pieces/classic/`: Wizard Academy, Dragons &
Dungeons, Christmas, Halloween, Space, Pirates & Ocean, Dinosaur Jungle, Ice Kingdom, Neon Arcade
and Medieval Kingdom) are **based on the cburnett pieces** by Colin M.L. Burnett (listed above).
Each one is a copy of the cburnett SVG with the same shapes and outlines; only the colours were
changed (fill, a gentle top-to-bottom gradient, outline, the light lines inside the dark pieces),
and one small accent was added inside the piece (a band, a star, a glow, a snow cap, a light, a
patch of moss or a snowflake; Neon Arcade has none). Adapted for this project in 2026.

Licence of the cburnett pieces: Colin M.L. Burnett published them on Wikimedia Commons (for
example [File:Chess_nlt45.svg](https://commons.wikimedia.org/wiki/File:Chess_nlt45.svg)) under a
choice of licences: GFDL 1.2 or later, CC BY-SA 3.0, BSD (3-clause) and GPL 2 or later; all of them
allow changed versions. lichess lists them as GPL-2.0-or-later. This project uses them, and
distributes the changed theme sets, under **GPL-3.0** (allowed by "GPL 2 or later"), keeping this
notice of the author and of the changes.

`pieces/gpt/` holds pictures generated earlier with an AI image generator (ChatGPT) that the themes
used before; the website no longer uses them, and they are left out of `source.zip` and of the
upload (`.vercelignore`).

`pieces/classic/` holds the cburnett pieces from `chessground.cburnett.css` (listed above), saved as
separate files so the Classic theme can use them; the pictures are unchanged.
