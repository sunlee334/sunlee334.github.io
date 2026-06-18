# Stock Horoscope — Landing Site

Static SEO/GEO landing site. No build step required — pure HTML/CSS.

## Deploy

### GitHub Pages

1. Push the `landing/` directory contents to a GitHub repository (or use the repo root).
2. Go to **Settings → Pages → Source** and select the branch/folder.
3. Set a custom domain under **Settings → Pages → Custom domain**: `sunlee334.github.io`
4. Add a `CNAME` file at the root containing `sunlee334.github.io`.
5. Enable **Enforce HTTPS**.

### Cloudflare Pages

1. Connect your GitHub repo to Cloudflare Pages.
2. **Build command**: *(leave blank — static site)*
3. **Build output directory**: `landing` (or `/` if the repo root is the landing dir)
4. Add a custom domain: `sunlee334.github.io`
5. Cloudflare handles HTTPS automatically.

---

## SWAP CHECKLIST

Before going live, replace every placeholder below:

| Item | File(s) | What to replace |
|------|---------|-----------------|
| **Real domain** | All `index.html` files, `sitemap.xml`, `robots.txt` | Already set to `https://sunlee334.github.io` — confirm DNS points here |
| **Real App Store ID** | All `index.html` files (badge links) | Replace `id000000000` with the real numeric App Store ID (e.g. `id1234567890`) |
| **Release SHA-256 fingerprint** | `.well-known/assetlinks.json` | Replace `REPLACE_WITH_RELEASE_SHA256_FINGERPRINT` with the actual fingerprint from your release keystore. Run: `keytool -list -v -keystore release.jks` and copy the SHA-256 value (colon-separated hex). |
| **Apple Team ID** | `.well-known/apple-app-site-association` | Replace `TEAMID` with your 10-character Apple Developer Team ID (found at developer.apple.com → Membership) |
| **OG image** | All `index.html` files | Upload `og-image.png` (1200×630 px) to the root and verify the URL resolves |
| **AdMob publisher ID** | `app-ads.txt` | ✅ DONE — set to `pub-5570803188177744`. Remaining: host this file at the domain root and set each app's store listing "Developer website" to this domain so AdMob can crawl it |
| **Privacy policy "Last updated" date** | `landing/privacy/index.html`, `landing/privacy/ko/index.html` | Replace `June 18, 2026` with the actual publication date (e.g. `June 15, 2026`) |
| **Privacy contact email** | `landing/privacy/index.html`, `landing/privacy/ko/index.html` | Confirm `aicharhub0601@gmail.com` is a monitored address, or replace with the real contact email |
| **Privacy policy URL** | Play Console & App Store Connect | Submit `https://sunlee334.github.io/privacy/` as the privacy policy URL in both consoles before app review |
