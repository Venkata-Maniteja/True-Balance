# True Balance — marketing site

The landing page and support page for the True Balance iOS app, served by
GitHub Pages from `main`.

- `index.html` — landing page (App Store *Marketing URL*)
- `support.html` — support page (App Store *Support URL*)
- `assets/` — app icon and screenshots

Colours are taken from the app itself: `BalanceTheme` in
`BalanceKit/Sources/BalanceUI/Theme.swift` and the app icon.

## Before this goes on the App Store listing

Two placeholders are live on the published pages and must be filled in:

- `[SUPPORT EMAIL]` in `support.html` — the address users will actually write to.
- `[LEGAL ENTITY NAME]` in both footers — must match the App Store copyright
  field and the entity named in the app's Terms of Use.

A privacy policy page is **not** here yet, because the app's `Privacy.md` still
has unfilled placeholders of its own. Apple requires a privacy policy URL before
submission.
