# Data Analyst Portfolio

A minimalist, responsive portfolio built with plain HTML, CSS, and JavaScript. It is ready for GitHub Pages and has no build step or dependencies.

## Files

All files are intentionally placed at the ZIP root:
- `index.html` — page content and sections
- `styles.css` — responsive layout, light/dark themes, and visual styling
- `script.js` — mobile navigation, project filters, theme toggle, and current year
- `favicon.svg` — browser tab icon

## Before publishing

Open `index.html` and replace every placeholder:
- the `MYM` initials if you want to customize the monogram
- `YOUR_EMAIL@example.com`
- `YOUR_GITHUB` and each sample project repository URL
- `YOUR_LINKEDIN`
- `YOUR_RESUME_ID` with your Google Docs document ID
- Sample project descriptions, tools, skills, and experience with your real information

For a Google Docs résumé link, set sharing to **Anyone with the link — Viewer** if you want visitors to access it, then use the document URL. Do not publish private contact details unless you want them public.

## Publish with GitHub Pages

1. Create a GitHub repository (for a user site, name it `YOUR_GITHUB.github.io`; otherwise any repository name works).
2. Upload the contents of this ZIP directly into the repository's root. Do not upload the ZIP itself.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. Wait for the Pages deployment to finish. Your site URL will appear in the Pages settings.

## Preview locally

Double-click `index.html` to open it in a browser. The site uses Google Fonts when an internet connection is available and falls back to system fonts otherwise.

## Notes

- Project filter buttons use the `data-category` values on each `.project-card`.
- The theme choice is stored in the visitor's browser.
- The contact link uses `mailto:` and does not require a backend service.
- The sample project cards are placeholders, not claims about completed work.
