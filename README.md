# Rithea Saret Portfolio

A responsive, accessible software-engineering portfolio built as a static website for GitHub Pages.

## Preview locally

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080`.

## Deploy to GitHub Pages

1. Create a repository, for example `portfolio` or `<username>.github.io`.
2. Push the contents of this folder to the repository's `main` branch.
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select `main` and `/ (root)`, then save.

If the repository is named `moncod.github.io`, the site URL will be `https://moncod.github.io/`. For a repository named `portfolio`, it will be `https://moncod.github.io/portfolio/`.

## Content and privacy

The public site intentionally omits phone numbers and professional-reference contact details. Update `index.html` if you want to publish additional contact information. The supplied CV is not copied into the public source because it includes third-party reference details.

## Files

- `index.html` — page content and structure
- `styles.css` — visual design and responsive layouts
- `script.js` — theme, mobile navigation, project filters, and reveal effects
- `assets/favicon.svg` — site icon
- `.nojekyll` — tells GitHub Pages to serve the static files directly

## License

Copyright © 2026 Rithea Saret. All rights reserved.
