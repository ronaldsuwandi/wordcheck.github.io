# wordcheck.github.io

Marketing site for Word Check, an iPhone app that helps you find the right spelling of a word and see what it means.

- `index.html`: landing page with the App Store link
- `support/`, `privacy-policy/`: linked from the App Store listing
- `style.css`: shared by every page (no build step, no web fonts; system font)
- `img/`: icon (`logo.svg` is `Tools/icon.svg` from the app repo with rounded corners; `apple-touch-icon.png` is the app's `icon.png` at 180 px), screenshots, App Store badge

Copy follows `openspec/specs/` in the app repo; keep them in sync.
The privacy policy describes Cloudflare Web Analytics (auto-injected via the Cloudflare proxy, no script tag here); update it if that changes.

To preview, run `python3 -m http.server` here.

Served via GitHub Pages at wordcheck.ronaldsuwandi.com.
