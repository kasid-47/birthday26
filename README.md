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
| `archive` | `true` hides the whole page behind a placeholder (see "Hiding the page after the event") |
| `accessKeyHash` | The SHA-256 hash of the access key used to open the page while it is hidden |

The full name in the main heading is written directly in the HTML, and the page title is built from it. Search the file for the current name to change it. The placeholder text is also plain HTML, in the section marked `placeholder`.

## Photos

1. Put the JPEG files next to `index.html`.
2. List each one in `photos` with its `src`, a `caption`, and an optional `pos`.
3. `pos` picks which part of the photo stays visible in the square tile, for example `'50% 35%'`. Tapping a tile always shows the whole photo.

Before uploading new photos, resize them to about 1500 pixels on the longest side to keep the page fast, and remove their location data, since the site is public.

## The lock

While `lock` is `true` and the date has not arrived, the page shows only a countdown. The letter, wishes and photos are not placed on the page until it unlocks.

- It unlocks at midnight at the start of the `birthday` date, using the visitor's own device clock and time zone. After that it stays open permanently.
- Add `?preview` to the address to skip the countdown while testing. This does not open the page while `archive` is on.
- This is a gentle lock for a surprise, not a security feature. The content and photos are still in the public repository, so anyone who views the source or opens a photo address directly can see them.

## Hiding the page after the event

Set `archive: true` to hide the whole page behind a plain placeholder. Nothing is deleted, and the page title and link preview stay neutral.

- Visitors who open the plain address see only the placeholder.
- To open the page anyway, add `?key=` followed by your access key to the address.
- The key itself is not stored in the files, only its SHA-256 hash in `accessKeyHash`. To change the key, create a hash of the new one (for example `echo -n "newkey" | sha256sum`) and paste it in.
- Set `archive: false` to make the page public again.

This keeps casual visitors out, but it is not real security. The files in a public repository, including the photos, can still be opened by anyone who finds the repository or the file addresses. For stronger privacy, make the repository private (GitHub Pages from a private repository needs a paid GitHub plan) or remove the files.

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

Then open `http://localhost:8000/?key=YOURKEY` while `archive` is on, or `http://localhost:8000/` otherwise. An internet connection is needed to load the fonts.

## Notes

- Fonts are Fraunces and Instrument Sans from Google Fonts, with system fonts as a fallback.
- Animations are reduced or turned off for visitors whose device is set to reduce motion.
- Photos and buttons have text labels for screen readers, and the page works with a keyboard.
