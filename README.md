# Shadab & Sadaf | Wedding Reception Invitation

Static site (HTML, CSS and vanilla JS). No build step.
Live: https://datageniesk.github.io/shadab-sadaf-invite/

gcb
## Files
- `index.html`: the whole invitation (styles and scripts are inside)
- `assets/groom.webp`, `assets/bride.webp`: the couple
- `preview.jpg`: 1200x630 image used for WhatsApp and social link previews
- `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`: icons
- `404.html`: shown for broken links
- `.nojekyll`: tells GitHub Pages to serve the files exactly as they are

## Publish (first time)
1. Create a public repo named `shadab-sadaf-invite` on GitHub.
2. Upload everything in this folder to the root of the repo (include `.nojekyll`).
3. Settings > Pagges > Build and deployment > Deploy from a branch > `main` / `(root)` > Save.
4. Wait 1 to 2 minutes, then open the live link above.

## Update
Edit a file on GitHub (or upload a new version), commit, and wait about a minute. Hard refresh with Ctrl+F5 (or Cmd+Shift+R) to see it.

## Personal guest links
Add `?guest=NAME` to the link, for example:
`https://datageniesk.github.io/shadab-sadaf-invite/?guest=Rahim+Family`
Use `+` or `%20` for spaces and `%26` for `&`.

## Link preview (WhatsApp)
WhatsApp keeps a copy of each link's preview for a while. After changing the title, text or `preview.jpg`, test with a link that was never shared before, for example `...invite/?v=2`, or ask a friend to send it to you first.

## Things to change in one place
- Date and time: the countdown (`tg=new Date(...)`), the calendar file, the DATE card, and the preview image.
- Venue: the VENUE card, the Google Maps embed and link, and the calendar file.
