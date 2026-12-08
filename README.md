<p align="center">
  <img src="https://raw.githubusercontent.com/MazenMohamed20/MazenMohamed20/main/assets/20-repo-aes-pwa.png" alt="aes-pwa" width="100%">
</p>

# AES Archive PWA wrapper

An installable web-app shell that gives the AES document archive its own name, icon and full-screen window on a phone.

The AES archive is an internal document-search app built with Streamlit. A Streamlit page opened in a browser tab has no app identity: no icon on the home screen and a browser address bar. This repository is a small static page that embeds the archive in a full-screen iframe and publishes a web app manifest, so Android Chrome can offer "Install app" and iOS can "Add to Home Screen".

The repository contains no company data and no archive code. It only wraps a URL.

## What is in it

- `index.html`: a full-screen iframe pointing at the archive with Streamlit's `embed=true` option, plus the manifest, icon and theme-colour tags. It registers the service worker over HTTPS.
- `manifest.webmanifest`: name "AES Archive | Company System", short name "AES", `standalone` display, theme colour `#123d70`, SVG and PNG icons.
- `sw.js`: a minimal service worker (it takes control of the page but does not cache anything yet). It exists so the browser treats the page as installable.
- `icons/`, `apple-touch-icon.png`, `favicon.png`: the AES mark.

## Stack

Plain HTML, JSON and JavaScript. No build step, no dependencies.

## Deploy

Publish the repository root on any static host. With GitHub Pages: Settings, Pages, deploy from branch `main`, folder `/ (root)`. GitHub Pages is not currently enabled for this repository, so there is no published URL yet.

The archive address is set once, in the `src` of the iframe in `index.html`.

## Install on a phone

Open the published URL in Chrome on Android and choose Install app, or in Safari on iOS choose Share, then Add to Home Screen. Remove any older shortcut first, because shortcuts do not pick up a new icon or name.

## Limitations

- It embeds another site in an iframe. Anything that does not work inside an iframe (sign-in, file upload or download, clipboard) must be tested before relying on it. If something breaks, a standalone front end or proxy is the alternative.
- The service worker does not cache, so the app does not work offline.
- It still depends on the wrapped app being available.

## Author

Mazen Mohamed Fayez, [@MazenMohamed20](https://github.com/MazenMohamed20)


