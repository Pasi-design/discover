# Uxerblend Discover v1.0
Static, dependency-free HTML/CSS/JavaScript prototype. No API keys or build required.

## Deploy via GitHub and Cloudflare Pages
1. Extract the ZIP. Create a GitHub repository named `uxerblend-discover`.
2. Upload index.html, style.css, app.js and README.md to the repository root. Commit.
3. In Cloudflare dashboard, open Workers & Pages, create a Pages project and choose Git integration / Connect to Git. Authorize GitHub and select the repository.
4. Production branch: main. Framework preset: None. Build command: leave blank (or `exit 0` if required). Build output directory: `.`. Root directory: leave blank.
5. Save and deploy. Open the generated pages.dev URL. Future commits trigger deployments.

## Local preview
Open index.html in a browser, or run `python -m http.server 8000` in the extracted folder and visit http://localhost:8000.

## Scope and limitations
28 manually listed resource destinations, 15 industry templates. Cards are original illustrative graphics, not actual source screenshots. Search ranks the local directory and builds outbound search links; no live indexing, scraping or AI. Source access and licensing vary, and external links have not been live-verified. Saved items and theme are local to the browser. Checklist state is included in Markdown export, not persisted. No accounts, analytics, backend or custom domain. Hosting free-tier limits apply. Test on target browsers before public launch.

Edit the rows and patterns arrays in app.js to expand the directory. The UI uses system fonts and no external assets.
