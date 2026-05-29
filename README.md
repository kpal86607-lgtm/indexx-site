# VYAS Coaching Classes PWA

This project is already converted into a Progressive Web App (PWA) with:

- `manifest.json`
- `sw.js` service worker
- install prompt support in `index.html`
- app icon assets: `icon-192.png`, `icon-512.png`

## Native wrapper setup

This workspace includes a Capacitor scaffold for packaging the app as a native Android/iOS app.

### Requirements

- Node.js and npm installed
- Android Studio / Xcode if you want native builds

### Install and sync

```bash
npm install
npx cap sync
```

### Add Android

```bash
npx cap add android
npx cap open android
```

### Add iOS

```bash
npx cap add ios
npx cap open ios
```

### Notes

- `webDir` points to the current project root, so the web app files are used directly.
- After you update `index.html` or other web assets, run `npx cap sync` again.
