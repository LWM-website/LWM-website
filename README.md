# Lucid Wealth Management: placeholder site

This repository contains a one-page placeholder site for lucidwealthmanagement.com.
GitHub Pages serves the site. The site has no build step.

## Files

| File | Purpose |
|---|---|
| `index.html` | The page. All CSS is in this file. |
| `assets/logo.svg` | The logo on the page (gold). |
| `assets/logo-navy.svg`, `assets/logo-white.svg` | The same logo in other colors. |
| `assets/fonts/` | Cormorant Garamond and Inter, Latin subset. SIL Open Font License 1.1. |
| `favicon.ico`, `favicon.svg`, `apple-touch-icon.png` | Browser and phone icons. |
| `og-image.jpg` | The image that shows when you share the link (1200 x 630). |
| `CNAME` | The custom domain for GitHub Pages. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |

## Change the logo

1. Replace `assets/logo.svg` with the new SVG file.
2. If the new logo has a different shape, change the `width` and `height` attributes of the `<img>` in `index.html`.
3. Replace `favicon.svg`, `favicon.ico`, `apple-touch-icon.png` and `og-image.jpg`.

## Search engines

The page has `<meta name="robots" content="noindex, nofollow">`. The site has no `robots.txt`, so search engines can read this tag and keep the site out of results.
When you are ready for search engines, remove the tag.
