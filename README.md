# wordcheck.github.io

Marketing site for Word Check, an iPhone app that helps you find the right spelling of a word and see what it means.

- `index.html`: "Coming soon" page until launch
- `support/`, `privacy-policy/`: linked from the App Store listing
- `style.css`: shared by every page (no build step, no web fonts; system font)
- `img/`: App Store badge

Copy follows `openspec/specs/` in the app repo; keep them in sync.
The privacy policy describes Cloudflare Web Analytics (auto-injected via the Cloudflare proxy, no script tag here); update it if that changes.

## Going live

The live landing page is `_launch/index.html`, which git ignores. To preview it, run `python3 -m http.server` here and open `/_launch/`.

1. Add `img/screenshot.png` and `img/og.png` (1200 × 630).
2. Add the icon as `img/logo.svg` and `img/apple-touch-icon.png`, and link them from every page.
3. Put the App Store link in `_launch/index.html`, then move that file over `index.html`.
4. Remove everything but `.DS_Store` from `.gitignore`.

Served via GitHub Pages at wordcheck.ronaldsuwandi.com.
