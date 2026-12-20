# Money Scan — Official Website & Privacy Policy

Static website for **Money Scan** (`com.mot.moneyscan`), styled in **Dark Fintech** theme and ready for **GitHub Pages**.

## Included Files
- `index.html` — Landing page (`https://moneyscan.mot-universe.com/`)
- `privacypolicy/index.html` — Google Play-compliant Bilingual Privacy Policy (`https://moneyscan.mot-universe.com/privacypolicy`)
- `assets/styles.css` — Responsive Dark Fintech stylesheet
- `assets/logo.png` — Official Money Scan emerald green logo
- `CNAME` — Pre-configured for `moneyscan.mot-universe.com`
- `.nojekyll` — Ensures clean static serving on GitHub Pages

## Quick Deploy to GitHub Pages (5 Minutes)
1. Create a new public repository on GitHub (e.g. `moneyscan-web`).
2. Extract this `.zip` and upload all files (including `CNAME`, `.nojekyll`, `index.html`, `assets/`, and `privacypolicy/`) to the root of the `main` branch.
3. Open **Repository Settings → Pages**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` / `/ (root)` → click **Save**.
   - **Custom domain:** `moneyscan.mot-universe.com` (automatically read from `CNAME`) → enable **Enforce HTTPS**.
4. In your DNS provider (`mot-universe.com`), add a **CNAME** record:
   - **Host/Name:** `moneyscan`
   - **Target/Value:** `<your-github-username>.github.io`
5. *(Optional)* Update `support@mot-universe.com` in `privacypolicy/index.html` to your active developer support email.
6. Verify both URLs load with HTTPS:
   - `https://moneyscan.mot-universe.com/`
   - `https://moneyscan.mot-universe.com/privacypolicy`
