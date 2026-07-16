# Noor Travel Corporation — Malaysia Study Abroad Website

A fast, SEO-friendly, single-page website built with plain HTML, CSS, and JavaScript.
No build step, no framework, no paid backend — deploys straight to **GitHub Pages** for free.

## Files

```
index.html      All page content + SEO meta, Open Graph tags, schema.org JSON-LD
styles.css      All styling (design tokens at the top)
script.js       Mobile nav, scroll reveals, animated counters, form handling
favicon.svg     Browser tab icon
sitemap.xml     For Google Search Console
robots.txt      Tells crawlers what to index
.nojekyll       Tells GitHub Pages to serve files as-is
assets/         Put your real photos and university logos here
```

## Deploy to GitHub Pages (5 minutes)

1. Create a new repository on GitHub (e.g. `noortcbd-site`).
2. Upload **all** these files to the repository root (drag-and-drop works, or use `git push`).
3. Go to **Settings → Pages**.
4. Under **Source**, choose the `main` branch and the `/ (root)` folder, then **Save**.
5. Wait ~1 minute. Your site goes live at `https://YOUR-USERNAME.github.io/noortcbd-site/`.

### Using your own domain (recommended for SEO)
- In **Settings → Pages → Custom domain**, enter your domain (e.g. `noortcbd.com`) and save.
- Add the DNS records GitHub shows you at your domain registrar.
- Tick **Enforce HTTPS** once it becomes available.

## Connect the application form (required)

The form currently isn't wired to send email. Pick ONE free option:

### Option A — Formspree (easiest)
1. Sign up at https://formspree.io (free tier).
2. Create a form; it gives you an endpoint like `https://formspree.io/f/abcd1234`.
3. Open `script.js`, find `FORMSPREE_ENDPOINT`, and paste your endpoint.
4. Set the form's notification email to **noortc.dhakabd@gmail.com** in the Formspree dashboard.

### Option B — EmailJS
1. Sign up at https://www.emailjs.com and connect Gmail.
2. Add the EmailJS SDK in `index.html` before `script.js`, and replace the `fetch(...)`
   block in `script.js` with an `emailjs.send(...)` call using your service/template IDs.

## Things to customize (search for these)

| What | Where |
|------|-------|
| Phone / WhatsApp number `880XXXXXXXXXX` | `index.html` (contact section + floating buttons) |
| Office address | `index.html` contact section |
| Google Map location | `index.html` — replace the `iframe` `src` with your own embed link |
| University logos | `index.html` `.logos` section + drop images in `assets/` |
| Real hero photo | Optional — replace the SVG skyline in the `.hero-sky` block |
| Social preview image | Add `assets/og-image.jpg` (1200×630px) — meta tags already point to it |
| Your live domain | `index.html` (canonical + og:url), `sitemap.xml`, `robots.txt` |

## After launch: SEO checklist

- Add the site to **Google Search Console** and submit `sitemap.xml`.
- Confirm each important keyword appears naturally in your copy.
- Add real student photos and testimonials (with permission) — fresh, unique content ranks best.
- Build a few quality backlinks (your Facebook page, local directories).

## Colors (design tokens)

Defined at the top of `styles.css` under `:root` — change them in one place:
Soft Blue `#2563EB`, Sky Blue `#38BDF8`, Soft Green `#10B981`, Warm Yellow `#FACC15`.
