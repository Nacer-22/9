# HAX_NON_ROOT — GitHub Pages

This repository is prepared to publish the supplied static site package.

## One-time upload required

The original archive is not yet in this repository. Upload the file **`موقع جديد.zip`** to the repository root:

1. Open the repository: https://github.com/Nacer-22/9
2. Choose **Add file → Upload files**.
3. Select the original `موقع جديد.zip` and place it at the repository root (do not put it inside another folder).
4. Commit the upload to the `main` branch.

GitHub Actions will then automatically extract the `hax-nonroot-site/` folder, fix asset paths for the repository subpath, and publish the site with GitHub Pages.

## Links

- Repository: https://github.com/Nacer-22/9
- Pages configuration: https://github.com/Nacer-22/9/settings/pages
- Expected website after successful deployment: https://nacer-22.github.io/9/
- Expected admin route: https://nacer-22.github.io/9/#/admin

## Admin and storage limitation

The supplied application is browser-only. Admin settings and issued keys are stored in that browser's local storage; they are not synchronized with visitors and are not enforced by a server. The archive's README also documents a default client-side admin password. Do not use this panel as secure production authentication or for shared/server-enforced key management without adding a backend.
