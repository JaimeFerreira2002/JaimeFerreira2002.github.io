# Root of jaimeferreira2002.github.io (universal links)

Profile QR codes and share cards carry
`https://jaimeferreira2002.github.io/cardex-site/u/<user id>`.
For iOS to open those links in CarDex, Apple must find
`apple-app-site-association` at the **root** of the host:
`https://jaimeferreira2002.github.io/.well-known/apple-app-site-association`.

The `cardex-site` repo is a *project* site served under `/cardex-site/`, so it
cannot serve that path. Only a *user* site can: a public repo named exactly
`JaimeFerreira2002.github.io`, published from its `main` branch root.

## Setup (once)

1. Create the public repo `JaimeFerreira2002.github.io` and copy this folder's
   contents into it (`.well-known/`, `_config.yml`, `index.html`).
   `cardex-site` keeps working at `/cardex-site/`.
2. Settings › Pages: deploy from `main`, `/ (root)`.
3. Check: `curl -i https://jaimeferreira2002.github.io/.well-known/apple-app-site-association`
   returns 200 and the JSON. Apple's CDN may take a day to pick it up:
   `https://app-site-association.cdn-apple.com/a/v1/jaimeferreira2002.github.io`.
4. In the Apple Developer portal the App ID needs the Associated Domains
   capability (Xcode's automatic signing adds it on the next device build).

Without step 1 the links still work, just not as universal links: everyone
lands on `docs/404.html` (copied to `cardex-site` as `404.html`), which sends
people to the App Store and offers a `cardex://` button for people who have
the app.

The team id and bundle id in the association file are `3CYC8T4W78` and
`com.jaimeferreira.cardex`.
