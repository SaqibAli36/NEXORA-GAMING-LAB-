# NEXORA Gaming Lab Website

A responsive, static HTML/CSS/JavaScript studio website designed for GitHub Pages.

## Included
- Home / studio landing page
- Game showcase (NEON WAR and upcoming projects)
- Downloads section prepared for Android APK, Windows PC and iOS release links
- About and founders section
- NEXORA Creator Network / influencer partnership call-to-action
- Contact details and email links
- Supplied NEXORA logo and a branded presentation image using the supplied Saqib Ali portrait
- Responsive mobile navigation

## Preview locally
Open `index.html` in a browser. No build tools are required.

## Publish with GitHub Pages
1. Create a GitHub repository, for example `nexora-gaming-lab`.
2. Upload all files and folders from this ZIP to the repository root (not the ZIP itself).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to provide the public website URL.

## Add game downloads
When you have a release file, create a `downloads/` folder in the repository and add the file, or attach the release to GitHub Releases. Then replace the relevant “NOT PUBLISHED” / “PLANNED” status in `index.html` with a real link. For large files, prefer GitHub Releases or an external hosting provider instead of committing APK/EXE/DMG files to the repository.

## Important launch notes
- The site currently does not claim that any game build is available. No download links were invented.
- The creator application currently opens an email draft. A real application database/form workflow needs a backend or a form service.
- Social media profile links, legal/privacy pages, game screenshots, store links and final release files still need to be supplied.
- The supplied portrait is low resolution (150×150), so it has been placed on a branded dark/red background rather than artificially presenting it as a high-resolution studio photograph.
- Decorative 3D-style artwork is built with CSS shapes and gradients. Generated custom 3D renders can be added later when image generation is available.
