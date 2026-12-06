# Still Water

A home-screen web app to replace the reflex of opening Instagram, LinkedIn, YouTube or news.

Files: `index.html` (the whole app), `manifest.webmanifest`, `sw.js` (offline cache), `icon-*.png`.
Data (your log, intentions) stays in the phone's browser storage only.

## Put it on your iPhone

It needs to be served over HTTPS. Any free static host works, for example:

- **Netlify Drop**: open app.netlify.com/drop, drag this folder in, get a URL.
- **GitHub Pages**: push this folder to a repo, Settings → Pages → deploy from branch.
- **Cloudflare Pages**: upload this folder as a direct upload project.

Then on the iPhone: open the URL in Safari → Share → Add to Home Screen.

## Make it intercept the feeds

Shortcuts → Automation → New → App → pick Instagram, LinkedIn, YouTube, News →
"Is Opened", Run Immediately → action "Open URLs" with `https://<your-url>/#urge`.

Direct links: `#urge`, `#morning`, `#travel`, `#stress`, `#breathe`, `#still`, `#log`.
