# True Balance — marketing site

The landing page and support page for the True Balance iOS app, served by
GitHub Pages from `main`.

- `index.html` — landing page (App Store *Marketing URL*)
- `support.html` — support page (App Store *Support URL*)
- `assets/` — app icon, App Store badge, and framed screenshots

The app is live: [True Balance on the App Store](https://apps.apple.com/app/true-balance/id6794672930).

Colours are taken from the app itself: `BalanceTheme` in
`BalanceKit/Sources/BalanceUI/Theme.swift` and the app icon.

`terms.html` and `privacy.html` began as the app's own Markdown in
`BalanceKit/Sources/BalanceDomain/Resources/`. The website can be updated before
the app, so the two can be at different versions. Each page shows its version
number and date.
