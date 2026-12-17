# birthday26

A small birthday web page, hosted with GitHub Pages. There is no build step and no dependencies: just one HTML file and a few photos.

Live page: https://kasid-47.github.io/birthday26/

## What it does

- Shows a countdown until the birthday, then opens by itself at midnight.
- Lets the visitor light a candle and blow it out, which releases a sky full of floating lanterns.
- Shows a letter, a row of lanterns that each reveal a wish when tapped, and a photo gallery where tapping a photo enlarges it.
- Plays a song if you add one (optional).

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole page: layout, styles and script |
| `moment-1.jpg` to `moment-5.jpg` | The gallery photos |
| `README.md` | This file |

All files sit in the repo root. The photos must stay in the same place as `index.html`, because the page loads them by file name.

## Editing the content

Everything personal lives in one block near the top of the `<script>` section of `index.html`, marked `EDIT ME`:

| Setting | What it controls |
| --- | --- |
| `nickname` | The name used in the letter's greeting |
| `letter` | The paragraphs of the letter |
| `closing` and `from` | The sign-off at the end of the letter |
| `wishes` | The lanterns: a short `label` and the `text` shown when tapped |
| `photos` | The gallery (see below) |
| `birthday` | The date the page unlocks, as `year`, `month` and `day` |
| `lock` | `true` shows only a countdown until the birthday, `false` opens the page right away |
| `music` | Optional song file placed next to `index.html`, for example `'song.mp3'` |

The full name in the page title and the main heading is written directly in the HTML. Search the file for the current name to change it.

## Photos

1. Put the JPEG files next to `index.html`.
2. List each one in `photos` with its `src`, a `caption`, and an optional `pos`.
3. `pos` picks which part of the photo stays visible in the square tile, for example `'50% 35%'`. Tapping a tile always shows the whole photo.

Before uploading new photos, resize them to about 1500 pixels on the longest side to keep the page fast, and remove their location data, since the site is public.

## The lock

While `lock` is `true` and the date has not arrived, the page shows only a countdown. The letter, wishes and photos are not placed on the page until it unlocks.

- It unlocks at midnight at the start of the `birthday` date, using the visitor's own device clock and time zone. After that it stays open permanently.
- Add `?preview` to the address to skip the lock while testing, for example `https://kasid-47.github.io/birthday26/?preview`.
- This is a gentle lock for a surprise, not a security feature. The content and photos are still in the public repository, so anyone who views the source or opens a photo address directly can see them.

## Deploying with GitHub Pages

1. In the repository, open Settings, then Pages.
2. Under Build and deployment, choose Deploy from a branch.
3. Select the `main` branch and the `/ (root)` folder, then save.
4. After a minute or two the page is live at the link above.

To update the page, upload the changed files to the repo and commit. If an old version still appears, do a hard refresh, since browsers sometimes keep the previous copy for a while.

## Testing on your own computer

Open `index.html` in a browser, with the photos in the same folder. For a more faithful test, run a small local server from the folder:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000/?preview`. An internet connection is needed to load the fonts.

## Notes

- Fonts are Fraunces and Instrument Sans from Google Fonts, with system fonts as a fallback.
- Animations are reduced or turned off for visitors whose device is set to reduce motion.
- Photos and buttons have text labels for screen readers, and the page works with a keyboard.
