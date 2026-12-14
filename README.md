# werkstacks.com

Static website for Werkstacks Solutions, hosted on GitHub Pages at **www.werkstacks.com**.

## Files

| File | What it is |
|---|---|
| `index.html` | Packaging review homepage, interactive sample report, FAQ and inquiry form |
| `news.html` | Brief archive |
| `privacy.html` / `terms.html` | Legal pages |
| `404.html` | Not-found page |
| `news.json` | **The only file you edit weekly** — see NEWS.md |
| `CNAME` | Custom domain. Do not delete. |
| `support.js`, `*.jsx` | Runtime for the archive and legal pages, plus archived animation assets. Do not edit by hand. |
| `assets/` | Founder photo, favicon, social share image |

## Updating content

- **Weekly brief:** edit `news.json` (format in [NEWS.md](NEWS.md)), commit, done.
- **Homepage:** The static index.html contains the current packaging services, styles and sample report. The older data analytics design export would overwrite this version. Use the repository as the source for edits.
- **Images:** Keep assets/founder.jpg for Dennis. Replace the two initial circles with approved team photos when available. External photos link to their respective Unsplash creators in the footer. Use only approved on-site photos when describing actual facilities.

## Contact form

Submissions go to [Formspree](https://formspree.io) endpoint `xzepwygb`, which forwards to dennis@werkstacks.com. Confirm the first submission in Formspree or delivery stays paused.

## Deployment

Pages serves the `main` branch root. Any push to `main` goes live in about a minute.
