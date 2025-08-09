# Sports Card Catalog (PWA)
A static, offline-first app to catalog your sports cards. Includes photos, fast filters, **barcode scanning**, and a **grading tracker** (PSA/SGC/BGS/CSG).

## Deploy on GitHub Pages (no build step)
1. Create a new repo (e.g., `sportscard-catalog`).
2. Upload *all files* from this folder to the repo root.
3. In repo **Settings → Pages**: Source = **Deploy from a branch**, Branch = **main**, Folder = **/**.
4. Open the Pages URL once the build finishes (green check).

> Tip: add a custom domain later in Pages and commit the `CNAME` file.

## Local use
- Double-click `index.html` to open in a browser.
- **Camera scanning works only on HTTPS** (Pages/Netlify) or `http://localhost` due to browser rules.

## Data & Backup
- Data lives in your browser (localStorage). Use **Export JSON/CSV** to back up, and **Import** to restore.
