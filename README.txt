PAIR MAPPING AI V1 — ANDROID PWA PACKAGE

Files:
- index.html: your original dashboard with PWA support added
- manifest.webmanifest: app name and install settings
- sw.js: offline cache for the app shell
- icon.svg: home-screen icon

IMPORTANT:
A PWA must be served from HTTPS (or localhost) to install reliably.
Opening index.html directly from a file manager is not enough for the Install App option.
Upload the contents of this folder to an HTTPS static host, then open the hosted URL in Chrome on Android.
In Chrome, use the menu (three dots) > Install app or Add to Home screen.

The dashboard's historical data is stored in the browser page's local form state. This package does not add cloud sync or automatic backup. Keep a separate copy of your historical draw data.
