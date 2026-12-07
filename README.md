# Sourish K — Portfolio

A fast, responsive static portfolio site. It uses plain HTML, CSS, and JavaScript, so no package installation is needed.

## Run locally

From this folder, run:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000). You can also open `index.html` directly, though a local server is recommended for testing.

## Edit content

- Main copy, profile links, project details, and the email placeholder are all in `index.html`.
- Replace `your.email@example.com` in the Contact section with your real email.
- Visual styling and responsive behavior live in `styles.css`.
- Navigation/menu and reveal animation behavior live in `script.js`.

There are no image files to replace: the portfolio uses original CSS artwork rather than project screenshots. If you add screenshots later, place them in an `assets/` directory and update the related project card markup in `index.html`.

## Deploy

### Vercel

Install the Vercel CLI, then run `vercel` from this folder and follow the prompts. For a static site, no build command is required.

### GitHub Pages

Push these files to a repository, then enable **Settings → Pages** and deploy from the main branch/root folder.
