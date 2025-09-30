Tiny Tetris (text)

A tiny Tetris implemented as a single HTML file that renders the board using text characters and inline JavaScript.

Files

- `index.html` — the game. Open in a browser to play.

How to run

Open `index.html` directly in your browser, or serve it from a simple HTTP server (recommended) from the project folder:

```bash
# from /home/andy/Documents/tiny\ tetris
python3 -m http.server 8000
# then open http://localhost:8000 in your browser
```

Controls

- Left/Right arrows: move
- Down arrow: soft drop
- Up arrow: rotate
- Space: hard drop
- P: pause/unpause
- R: restart

Notes

This is intentionally minimal and uses simple characters: `.` empty, `#` locked pieces, `@` falling piece. It's a small, hackable single-file demo — feel free to ask for features (colors, different glyphs, scoring tweaks, next-piece queue, hold, etc.).
