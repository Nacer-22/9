# HAX_NON_ROOT — Private Access

Static site package prepared for GitHub Pages.

- Site entry point: `index.html`
- Application bundle: `assets/app.js.gz.b64` (gzip-compressed JavaScript, decoded by the browser)
- Styles: `assets/site.css`
- App data: `revoked.json`

## Deployment

The GitHub Actions workflow in `.github/workflows/pages.yml` deploys the site whenever `main` is updated. GitHub Pages should use **GitHub Actions** as its build/deployment source.

## Important limitations in the supplied app

The supplied application is a browser-only front end. Its admin settings and issued keys are stored in the current browser's local storage and are not shared with visitors or enforced by a server. The original package also contains a default admin password in its client-side JavaScript, so this panel must not be treated as secure production authentication. A backend is required for shared, server-enforced keys and secure admin access.
