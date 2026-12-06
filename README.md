# geraintwaters.com

Static site for GitHub Pages. No build step.

## Files
- `index.html` home page (work, projects, background, writing, contact)
- `style.css` shared styles
- `writing/index.html` list of posts
- `writing/<slug>/index.html` one folder per post
- `templates/post.html` copy this to start a post (it is marked noindex; the copy must drop that line)
- `feed.xml`, `sitemap.xml`, `robots.txt` feed and crawler files (update when you add a post)
- `og-default.png` default social card for the home and writing pages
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

## Adding a post
Copy `templates/post.html` to `writing/<slug>/index.html`, fill it in, remove the `noindex` and TEMPLATE comment, then add an entry at the top of the list in `writing/index.html` (with its disclosure label), a card on the home page if it is a featured piece, an `<item>` at the top of `feed.xml`, and a `<url>` in `sitemap.xml`. Keep or delete the disclosure line depending on whether you have a stake in the subject. Share `https://geraintwaters.com/writing/<slug>/` on LinkedIn.

## Updating
Edit the files, commit, push. The site updates in about a minute.
