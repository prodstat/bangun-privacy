# Bangun — Privacy Policy site

Static one-page privacy policy for **Bangun**, ready for free hosting on
**GitHub Pages**. The whole site is a single self-contained `index.html`
(no build step, no dependencies). The empty `.nojekyll` file tells GitHub
Pages to serve the HTML as-is.

```
privacy-site/
├── index.html    ← the privacy policy page
├── .nojekyll     ← serve raw HTML (no Jekyll)
└── README.md     ← this file
```

## Publish it (free) — copy/paste

Run these **from inside this `privacy-site` folder**. Login first:
GitHub account: **prodstat** (https://github.com/prodstat). First, create an
empty **public** repo named `bangun-privacy` on github.com (don't add a README).

```bash
# 1. Make this folder a git repo + set who commits (git has no global identity)
git init
git config user.name "prodstat"
git config user.email "recovproject@gmail.com"
git add .
git commit -m "Bangun privacy policy"
git branch -M main

# 2. Connect to the GitHub repo and push (login prompt appears on first push)
git remote add origin https://github.com/prodstat/bangun-privacy.git
git push -u origin main

# 3. Enable GitHub Pages:
#    Repo -> Settings -> Pages -> Source: "Deploy from a branch"
#    -> Branch: main, Folder: / (root) -> Save.
```

Wait ~1 minute, then your public URL is (note: the domain is always lowercase):

```
https://prodstat.github.io/bangun-privacy/
```

## Use the URL

Paste that URL into **Google Play Console → Policy → App content →
Privacy policy**. The in-policy contact stays `recovproject@gmail.com`.

## Updating later

Edit `index.html`, bump the "Last updated" date, then:

```bash
git add index.html && git commit -m "Update privacy policy" && git push
```

GitHub Pages redeploys automatically within a minute.
