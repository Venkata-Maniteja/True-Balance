# True Balance — marketing site

The landing page and support page for the True Balance iOS app, served by
GitHub Pages from `main`.

- `index.html` — landing page (App Store *Marketing URL*)
- `support.html` — support page (App Store *Support URL*)
- `assets/` — app icon, App Store badge, and framed screenshots

The app is live: [True Balance on the App Store](https://apps.apple.com/app/true-balance/id6794672930).

Colours are taken from the app itself: `BalanceTheme` in
`BalanceKit/Sources/BalanceUI/Theme.swift` and the app icon.

`terms.html` and `privacy.html` are generated from the app's own Markdown in
`BalanceKit/Sources/BalanceDomain/Resources/` — the same files the app displays —
so the web copy and the in-app copy cannot disagree. Regenerate with
`scripts/mdpage.py` in the app repo after editing the Markdown.

## Known issue

Both legal pages still carry their **draft banner**: "has not been reviewed by a
lawyer. Do not ship." That text is live and visible. It should come out once the
documents have been reviewed, and before the URLs go on the App Store listing.
