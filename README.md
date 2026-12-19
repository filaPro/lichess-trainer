# Lichess Study Trainer

Minimal single-file chess opening trainer using the official Lichess frontend board (`@lichess-org/chessground` + `chessops`).

**Live:** https://filapro.github.io/lichess-trainer/

## Features
- Exact Lichess brown board, cburnett pieces, coordinates, arrows, promotion picker, and standard sounds
- Public Lichess study link input with IndexedDB caching (`Last-Modified` / `If-Modified-Since` conditional updates)
- Automatic side selection from each chapter's `[Orientation]` header + **Max depth** filter
- Always deduplicates positions across chapters/variations and randomizes order
- Reveals previous moves with comments after 5 seconds stuck or on an incorrect move
- **Show correct move** button with arrows & comments, plus multi-move prompts when a position has multiple valid moves

## Local preview (optional)
No build step required — serve the folder with any static HTTP server:
```bash
python3 -m http.server 8000
```
