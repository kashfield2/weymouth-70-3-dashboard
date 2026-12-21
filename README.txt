WEYMOUTH 70.3 ACCOUNTABILITY DASHBOARD

This is a mobile-first installable web app built from the revised shift-aligned PDF (30 Dec 2026 to race day 12 Sep 2027). It includes the full daily schedule, shift labels, session check-offs, countdown, weekly completion and review notes. Progress is saved in the browser on the device.

IMPORTANT iPHONE INSTALL NOTE
A true Home Screen web app must be served from an HTTPS website. Opening index.html directly from Files is not sufficient for Add to Home Screen / offline app behaviour.

Simple hosting route (GitHub Pages):
1. Create or sign in to GitHub.
2. Create a new public repository, e.g. weymouth-703-dashboard.
3. Upload the contents of this folder (index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png) to the repository root.
4. In repository Settings > Pages, deploy from the main branch and root folder.
5. Open the published https://...github.io/... address in Safari on your iPhone.
6. Tap Share > Add to Home Screen. Enable “Open as Web App” if offered, then Add.

The dashboard works offline after its first successful load on the hosted HTTPS site. Completion data is local to that browser/device and is not synced to other devices. Avoid clearing Safari website data unless you have recorded your progress.
