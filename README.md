# Wedding Invitation Website

Single-file site: `index.html` (no build step, no dependencies).

## Edit your details
Open `index.html`, find `var CFG={...}` near the bottom and change:
- `groom`, `bride` – names (also edit the text in the HTML for full names / parents)
- `date` – wedding date and time
- `venue` – venue name (used for the map and calendar buttons)
- `phone` – your WhatsApp number, country code + digits only (e.g. `919876543210`)

## Add photos
Gallery slots currently use "tap to add" (visible only in the viewer's own browser).
To show permanent photos: put images in an `images/` folder and, in the CSS, add for example
`.gal label:nth-child(1){background-image:url(images/1.jpg)}`

## Publish free on GitHub Pages
1. Create a GitHub repo and upload `index.html` (and `images/` if any)
2. Repo **Settings → Pages → Deploy from branch → main / root → Save**
3. Your site goes live at `https://<username>.github.io/<repo>/`
