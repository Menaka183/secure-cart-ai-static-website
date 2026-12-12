# Secure Cart AI — Static Website

**Live website:** `https://YOUR-USERNAME.github.io/secure-cart-ai-static-website/`

Replace the example URL above with your actual GitHub Pages URL after publishing.

A responsive three-page static website introducing the Secure Cart AI student project.

## Pages
- `index.html` — Home
- `features.html` — Project features
- `about.html` — About the project
- `404.html` — Custom not-found page

## Technologies
HTML5, CSS3, JavaScript and GitHub Pages.

## How static hosting and a CDN work
A static website is made of files such as HTML, CSS, JavaScript and images. GitHub Pages publishes these files from the repository. A visitor's browser requests the files and renders the pages. This site does not need a server-side application or database.

A Content Delivery Network (CDN) caches copies of files at distributed edge locations and serves them from a location closer to the visitor. This can reduce loading time. GitHub manages the hosting and delivery infrastructure for GitHub Pages, so no separate CDN configuration is required for this project.

## What happens after pushing a change?
1. Edit a file.
2. Commit and push the change to the repository's publishing branch.
3. GitHub Pages detects the update and runs its publishing process.
4. The new files become available at the live URL after deployment completes.
5. Refresh the browser. Cached files may require a hard refresh or a short wait.

Deployment time varies. Record the actual time you observe during your test; do not assume a fixed duration.

## Publish using GitHub Pages
1. Create a **public** GitHub repository named `secure-cart-ai-static-website`.
2. Upload all project files and folders to the repository root. Keep `index.html` at the root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then click **Save**.
6. Wait for publishing to finish. Copy the URL displayed in Pages settings.
7. Replace the example URL at the top of this README with the real live URL.

## Testing checklist
- [ ] Home, Features and About pages open.
- [ ] Live website uses `https://`.
- [ ] Test on a phone; check the navigation menu.
- [ ] Visit `/this-page-does-not-exist` and confirm the custom 404 page appears.
- [ ] Make a visible change, commit and push it; record how long it takes to appear live.
- [ ] Keep the live website URL at the top of this README.

## Project note
This is a static project showcase. It does not process payments, store customer data or run live AI fraud detection.
