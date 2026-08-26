# Carita — exhibition reading site

One self-contained website. The home page opens with the Carita key visual drawing
itself, then lists the three tales; tapping one opens it. Everything except the
fonts is inside `index.html` — no build step, no dependencies.

```
index.html            the whole site
favicon.png           browser tab icon
apple-touch-icon.png  icon when saved to a phone home screen
```

## Putting it on GitHub Pages

1. Create a repository (e.g. `carita`) on GitHub.
2. Upload these three files to the root of the `main` branch — not inside a folder.
3. Repo → **Settings** → **Pages** → Source: **Deploy from a branch**, Branch: **main** / **/(root)** → Save.
4. Wait a minute. The site appears at `https://<your-username>.github.io/carita/`

## URLs for the QR codes

Each story has its own address, so a code can open a story directly:

| | |
|---|---|
| Home | `https://<user>.github.io/carita/` |
| Malin Kundang | `https://<user>.github.io/carita/#/malin-kundang` |
| Sangkuriang | `https://<user>.github.io/carita/#/sangkuriang` |
| Timun Mas | `https://<user>.github.io/carita/#/timun-mas` |

Add `/ja` to open a story straight into Japanese — useful if you want a second
code beside the first:

```
https://<user>.github.io/carita/#/timun-mas/ja
```

Any QR generator will take these as plain URLs. Test one with your phone before
printing — a code scanned at gallery distance wants to be at least 4 cm across.

## The opening animation

On the home page the logo is not an image — it is redrawn in the browser, piece
by piece, over about 2.6 seconds:

1. the three crayon circles wind outwards, green then gold then red
2. the inked square strokes on, edge by edge
3. the stitch marks appear around it
4. the emblem stamps down
5. `carita` writes itself in left to right

The whole sequence lives in the script under **THE KEY VISUAL**. `KV.circles`,
`KV.frame` and `KV.ticks` hold the positions and the timing — each has a `from`
and `to` between 0 and 1, which is its slice of the sequence. `KV.frame.side` is
the square's size as a fraction of the shorter axis, so it stays square at every
screen width. `DUR` inside `runKeyVisual` is the total length in milliseconds.
Anyone who has switched on "reduce motion" sees the finished logo immediately
instead.

## Editing the text

All the writing lives in one place: open `index.html`, search for `const STORIES`.
Each story has `title`, `region`, `line` (the one-line description under the title),
`about`, and three `parts`. Every field has an `en` and a `ja` version. Paragraphs
are the items in the arrays — add or remove list items to add or remove paragraphs.

A paragraph that both starts and ends with a quote mark (`「…」` or `"…"`) is
automatically pulled out and set large, in the story's colour.

## Notes on the design

- The skies and clouds are painted in the browser on `<canvas>` — nothing is
  downloaded, and every panel repaints at whatever size the screen is. Look for
  `sky(` in the script; `SKIES` sets the two colours each tale is painted from.
- Each tale carries its own colour: clay for Malin Kundang, forest for Sangkuriang,
  gold for Timun Mas.
- Typefaces: Shantell Sans (the hand lettering, closest to the Carita wordmark),
  EB Garamond (reading text), Zen Maru Gothic and Shippori Mincho (Japanese).
  They load from Google Fonts; with no connection the page falls back to system
  faces and still reads correctly.
- Reading language: the EN / 日本語 switch in the header. The choice is remembered
  on that device.
- Instagram links to https://www.instagram.com/caricarita_/
