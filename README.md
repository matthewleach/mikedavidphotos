# Mike David Photography — mikedavidphotos.com

Mobile-first rebuild of the original WordPress site: same logo, text, colors and layout, now usable on phones. Plain HTML, no build step.

## Files
- `index.html` — every page (Home, About, Gallery, the six regions, Classes, Media Room, Purchase, Show, Book). Pages are addressed as `#about`, `#europe`, etc.
- `data.js` — gallery photos, titles, locations, print numbers and sizes.
- `img/` — photos (1800px), `img/t/` — gallery thumbnails (400px).
- `images/mediaroom/` — press PDF and photo pack (download links on Media Room).
- `404.html` — sends old WordPress addresses (`/gallery/europe`, `/purchase`, …) to the matching new page.

## Publish on GitHub Pages
1. Create a repository (e.g. `mikedavidphotos`) and add all these files at its top level, including `.nojekyll`.
   The repo has ~500 files and one 31 MB file, more than github.com's browser upload takes in one go — use GitHub Desktop or `git push`.
2. Repository **Settings → Pages**: Source = *Deploy from a branch*, Branch = `main`, folder `/ (root)`. Save.
3. Test at `https://<your-username>.github.io/mikedavidphotos/`.
4. When Mike approves: **Settings → Pages → Custom domain** = `mikedavidphotos.com`, then at the domain registrar point DNS to GitHub:
   - `A` records for `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - `CNAME` for `www`: `<your-username>.github.io`
   Then tick **Enforce HTTPS** once it's offered.

## Order form
GitHub Pages can't receive form posts, so the Purchase form sends through a free service.
- **Web3Forms (recommended):** go to web3forms.com, enter `mdavidone@comcast.net`, and paste the access key it emails into `WEB3FORMS_KEY` near the bottom of `index.html`. Messages then arrive in Mike's inbox.
- **Formspree:** create a form at formspree.io and paste its address into `FORMSPREE_URL` instead.
- With neither set, **Submit** opens the visitor's email app with the message addressed to Mike.
