# Miriyala Dhanwinn — Portfolio

Personal portfolio, written as a build log. One static HTML file, no build step.

**Live:** https://miriyala-dhanwinn-portfolio.pages.dev (Cloudflare Pages)
**Backup:** https://miriyala-dhanwinn-portfolio.vercel.app (Vercel)

Light theme by default, dark toggle in the corner. Projects link to their real
repos, screenshots are from the actual tools, dates are when things happened.

## Admin mode

Open the site with `#admin` appended:
https://miriyala-dhanwinn-portfolio.pages.dev/#admin

Edits save to that browser's **localStorage only** — visitors see the published
version. Export/Import JSON backs up or restores edits; Reset returns to
defaults. To publish edited content for everyone, update the data in
`index.html` and redeploy.

## Deploy

Cloudflare Pages (primary): direct-upload this folder's files
(`index.html` + `assets/`) to the `miriyala-dhanwinn-portfolio` Pages project,
production branch `main`. No build command.

Vercel (backup): import this repo, framework preset **Other**, no build
command, output directory `.`. `vercel.json` sets clean URLs + asset caching.

## Files

- `index.html` — the whole site (HTML + CSS + JS)
- `assets/profile.jpg` — profile photo
- `assets/wheelwitness.jpg`, `assets/second-shift.jpg`, `assets/nodeshare.jpg` — project screenshots
- `assets/Miriyala_Dhanwinn_Resume.pdf` — resume download
- `vercel.json` — Vercel clean URLs + asset caching
