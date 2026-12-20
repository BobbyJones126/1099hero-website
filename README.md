# 1099 Hero website

The marketing site for the 1099 Hero iPhone app: https://1099hero.app

Plain static HTML and CSS. No build step, no JavaScript, no cookies, no analytics.
Hosted on GitHub Pages from the `main` branch (root folder).

## Layout

```
index.html            Home page (/)
support/index.html    Support + FAQ (/support/)  <- App Store "Support URL"
privacy/index.html    Privacy Policy (/privacy/) <- App Store + Google Play "Privacy Policy URL"
terms/index.html      Terms of Use (/terms/)     <- linked from the Android subscription screen
get/index.html        Smart link (/get) for cards and QR codes: iPhone -> App Store,
                      Android -> waitlist (or Google Play once GOOGLE_PLAY_URL is set),
                      desktop -> both. MailerLite form address goes in the form's action="".
404.html              Not-found page
assets/css/site.css   One shared stylesheet
assets/img/           Logo, icon, favicon, share image (og-image.png)
assets/img/screenshots/  App screenshots go here
```

Each page is its own folder so new sections (for example a future `/account/`)
can be added without changing existing URLs. All links are relative, so the site
works both at the GitHub Pages address and at the custom domain.

## Common edits

- **App Store badge:** Apple's official "Download on the App Store" badge
  (`assets/img/app-store-badge.svg`, unmodified) links to
  https://apps.apple.com/app/id6809612363.
- **Screenshots:** web-sized JPGs (600 x 1300) live in `assets/img/screenshots/`.
  Replace a file to swap one; see the `SCREENSHOTS` comment in `index.html`.
- **Privacy policy:** one policy for iPhone and Android. This is the only full
  copy: https://bobbyjones126.github.io/contractorhero-legal/privacy-policy.html
  now just redirects here (Dec 20, 2026), so edit only this file.
- **Logo and icon files** are copied unchanged from the app's `/brand` folder.
  Don't edit them here.

## Wording rules

Never say "audit", "audit-proof", "guaranteed", "compliant", "correct", or
"IRS-approved", and never promise a tax result or savings amount.
