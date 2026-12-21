# Hebron Naturopathic Health Centre — Website

A one-page website for Hebron, made to host free on GitHub Pages. All the code is in `index.html`, so there is nothing to build or install.

## Put it online with GitHub Pages (about 5 minutes)

1. Go to https://github.com/new
   - Repository name: `hebron-website`
   - Set it to **Public**, then click **Create repository**
2. On the new repo page, click **uploading an existing file**
3. Drag in `index.html`, `README.md`, `.nojekyll` **and the `images` folder** (drag the whole folder so the photos keep their `images/` path), then click **Commit changes**
4. Go to **Settings → Pages**
   - Source: **Deploy from a branch**
   - Branch: **main**, folder **/ (root)**, then click **Save**
5. Wait 1–2 minutes and refresh. The site will be live at:
   **https://lordsonfafa.github.io/hebron-website/**

*(Using git instead?)*
```bash
cd hebron-site
git init && git add . && git commit -m "Hebron website"
git branch -M main
git remote add origin https://github.com/lordsonfafa/hebron-website.git
git push -u origin main
```

## What to replace (everything is dummy data for now)

Open `index.html` and search (Ctrl+F) for these:

| What | Search for |
|---|---|
| WhatsApp number, email, name | `const CONFIG` (near the bottom) |
| Products, prices, categories | `const PRODUCTS` |
| Phone shown on the page | `+233 24 000 0000` and `tel:+233240000000` |
| Address | `12 Wellness Avenue` |
| Map location | `maps.google.com/maps?q=` |
| Opening hours | `Monday – Friday` |
| Email shown on the page | `hello@hebronwellness.com` |
| Service prices | `FROM GH₵` |
| Stats (years, clients) | `hero-stats` |
| Testimonials | `[Sample testimonial]` (use real client quotes only, with their permission) |
| Social links | `aria-label="Facebook"` etc. (replace `href="#"`) |

After editing, upload the new `index.html` to the repo again. The live site updates in about a minute.

## How the enquiry form works
GitHub Pages can't run a server, so the form puts the customer's details into a ready-made **WhatsApp message** (or email) to your number. The customer just taps send. Product **Enquire** buttons and the floating green button work the same way.

## Design
- Colours: deep forest green `#1F3A2E`, muted gold `#C9A961`, warm ivory `#F7F3EA`, sage `#8FA98F`
- Fonts: Cormorant Garamond (headings) and Inter (body), from Google Fonts
- Works on phones, with a mobile menu

## Before launch
Naturopathic sites should avoid promising to cure or treat diseases. The text here talks about wellness support and includes a health notice in the footer. Keep that tone when you add your own product descriptions.

## Photos
All photos and the logo are in the `images/` folder. To swap one, upload a new file with the **same name** (e.g. `images/honey.jpg`).
To add a photo for Valemix Tea, upload `images/valemix.jpg`, then in `index.html` find `Hebron Valemix Tea` in `const PRODUCTS` and add `img:"images/valemix.jpg",` to that line.
