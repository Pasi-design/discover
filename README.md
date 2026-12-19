# Uxerblend Discover 2.0 — Creative Design Lab

Static HTML/CSS/JS. No dependencies, API keys, build or backend. Open index.html locally, or run `python -m http.server 8000` in this folder and visit http://localhost:8000.

## Deploy via GitHub and Vercel
1. Extract the ZIP and upload all six files directly to the root of a GitHub repository. Commit to main.
2. In https://vercel.com/new import the repository using your GitHub account.
3. Select Other as the framework preset. Root directory: repository root. No build or install command is needed. Output directory: `.`. No environment variables. The included vercel.json specifies the static output.
4. Deploy and open the assigned vercel.app address. Future commits to the production branch redeploy automatically.

## Custom subdomain
1. In the Vercel project, open Settings > Domains and add `discover.uxerblend.com` (replace with your own domain).
2. At your authoritative DNS provider, create the CNAME record for host `discover` using the exact target shown by Vercel. Remove conflicting records for that host only. If using Cloudflare, start with DNS only (proxy disabled).
3. Wait for Vercel to verify DNS and provision HTTPS. Do not change the root domain records or nameservers merely to add this subdomain.
4. Vercel may request an additional TXT verification record; follow the project-specific instructions.

Vercel Hobby is intended for personal, non-commercial use; check current plan terms before a commercial launch. Domain registration is separate. Browser storage does not migrate automatically between hostnames.

## Features
Original discovery, 28 curated resource destinations, category search, blueprint export, saved resources and theme. New DNA mixer (6 styles × 6 personalities × 101 intensity values × 15 industries), shareable URL, CSS export, UI Lab with 3 interactive sample layouts, crossover pattern suggestions, persistent screen checklist and UX problem solver. Style combinations are rule-based; not AI-generated or unique designs guaranteed. Crossover and problem suggestions are hypotheses, not user research. Resource previews are original illustrative placeholders; external links and licensing must be checked individually. UI Lab uses sample data, no real login or payment. Local storage is device/browser-specific. Share links restore DNA settings, not saved collections. The original storage keys are retained. No analytics or tracking added.
