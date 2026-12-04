# geraintwaters.com

Static site for GitHub Pages. No build step.

## Files
- `index.html` the whole site
- `CNAME` tells GitHub Pages the custom domain
- `.nojekyll` stops GitHub processing the files

## Deploy (one-time)
1. Create a GitHub repo (for example `geraintwaters.com`) and push these files to `main`.
2. Repo Settings > Pages > Deploy from branch > `main` / root.
3. In GoDaddy DNS for geraintwaters.com:
   - Remove the existing A record and `www` CNAME that point at the GoDaddy site builder.
   - Add four A records for `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - Add a CNAME for `www` pointing to `<your-github-username>.github.io`
4. Back in Pages settings, wait for the DNS check, then tick Enforce HTTPS.

## Updating
Edit `index.html`, commit, push. The site updates in about a minute.
