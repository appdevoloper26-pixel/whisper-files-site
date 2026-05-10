# Whisper Files — Website

Privacy policy + support page for the Whisper Files iOS app, ready to deploy on GitHub Pages.

All your details are pre-filled (Can Gökçel, cangokcel@hotmail.com, dated 10 May 2026). If anything's wrong, edit the `.md` files before uploading.

## Quick deploy steps

1. **Create a public repo on GitHub** named `whisper-files-site` (or any name — it'll appear in the URL)
2. **Upload all 5 files** in this folder via "uploading an existing file" link on the new repo page
3. **Settings → Pages → Source: "Deploy from a branch" → main → / (root) → Save**
4. Wait ~2 minutes. Refresh. Note the green "Your site is live at..." URL.

## Your three URLs (after deploy)

Replace `YOUR_GITHUB_USERNAME` with your actual GitHub username:

- **Marketing URL** (App Store Connect): `https://YOUR_GITHUB_USERNAME.github.io/whisper-files-site/`
- **Privacy Policy URL** (App Store Connect, App Privacy section, App Review): `https://YOUR_GITHUB_USERNAME.github.io/whisper-files-site/privacy`
- **Support URL** (App Store Connect, public-facing on App Store listing): `https://YOUR_GITHUB_USERNAME.github.io/whisper-files-site/support`

**Test all three in an incognito browser** before saving them in App Store Connect. Apple's reviewer will not be signed into your GitHub.

## Custom domain (optional, do later)

If you own a domain, you can point a subdomain like `whisperfiles.yourdomain.com` to GitHub Pages:

1. Repo → Settings → Pages → Custom domain → enter your subdomain → Save
2. At your DNS provider, add a CNAME record from `whisperfiles` → `YOUR_GITHUB_USERNAME.github.io`
3. Wait for DNS to propagate, then enable "Enforce HTTPS" on GitHub

You can do this later — you don't need a custom domain for App Store submission. The default `.github.io` URL is fine.

## Files

- `index.md` — landing page that links to the other two
- `privacy.md` — privacy policy (no data collected, IAP via Apple, KVKK + GDPR rights)
- `support.md` — contact + FAQ (puzzles, IAP issues, refunds, bug reports)
- `_config.yml` — Jekyll config (theme + markdown engine)
- `README.md` — this file (excluded from the published site by `_config.yml`)
