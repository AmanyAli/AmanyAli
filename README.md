# Amany Way: GitHub Pages landing site

Three small pages (English, Arabic, Italian) that link with normal `<a href>` links to the pages on https://amany-way.vercel.app so Google can discover them.

## Publish
1. Copy everything in this folder (including `.nojekyll`) into the root of your GitHub Pages repo.
2. Commit and push. In the repo, open Settings > Pages and confirm the branch is set.
3. Open the live site and click every link once.

## Before you submit to Search Console
- In `sitemap.xml`, replace `YOUR-USERNAME.github.io` with your real address. If your site lives at `username.github.io/repo-name/`, include `/repo-name/` in each URL.
- In `robots.txt`, uncomment the `Sitemap:` line and fix the address.
- Add your `github.io` address as a property in Search Console, submit `sitemap.xml`, and use URL Inspection > Request indexing on the three pages.

## Edit the content
Page text is in the three `index.html` files. Colors and fonts are the variables at the top of `style.css`.
