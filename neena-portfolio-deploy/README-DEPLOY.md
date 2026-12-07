# Neena Portfolio — Deploy Package

This is a static, single-page portfolio prepared from Revision 62.

## What's included

- `index.html` — complete portfolio. CSS, JavaScript and the image assets used by the site are embedded in this file.
- `favicon.svg` — browser tab icon.
- `netlify.toml` — static publishing configuration for Netlify.
- `vercel.json` — static-site configuration and basic response headers for Vercel.
- `robots.txt` — allows search engine crawlers.
- `.nojekyll` — prevents GitHub Pages from applying Jekyll processing.

There is no build step, npm install, or backend required.

## Deploy quickly with Netlify

1. Open https://app.netlify.com/drop and sign in.
2. Extract this ZIP file on your computer.
3. Drag the extracted `neena-portfolio-deploy` folder (the folder containing `index.html`) into the Netlify Drop area.
4. Netlify will publish the site and give you a temporary `*.netlify.app` URL.
5. To use a custom domain, open **Domain management** in the Netlify site dashboard and follow its domain setup flow.

## Deploy with Vercel

1. Extract this ZIP file.
2. Create a GitHub repository and upload the contents of this folder to the repository root.
3. Import that repository in https://vercel.com/new.
4. Choose **Other** as the framework preset.
5. Leave Build Command empty and set Output Directory to `.` (or leave it as the project root if Vercel detects the static files).
6. Deploy.

## Deploy with GitHub Pages

1. Create a GitHub repository.
2. Upload the contents of this folder to the repository root (make sure `index.html` is at the root).
3. In the repository, open **Settings → Pages**.
4. Select **Deploy from a branch**, choose `main` and `/ (root)`, then save.

## Before making it public

- Test the published URL on both desktop and mobile.
- Check the email, LinkedIn, phone and resume links.
- Google Fonts are loaded from Google Fonts when the visitor has an internet connection; the page has fallback fonts if that service is unavailable.
- The case-study content opens inside the site as an interactive overlay; it does not require a server-side router.
