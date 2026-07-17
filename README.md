# AnujKumar.ai

Static personal website for Anuj Kumar, built for GitHub Pages.

## Files

- `index.html` - site content
- `styles.css` - responsive styling
- `script.js` - small dynamic footer year
- `assets/` - profile photo, resume, publications, and patent PDF

## Local Preview

Open `index.html` in a browser.

## GitHub Pages Hosting

1. Push this folder to a GitHub repository.
2. In GitHub, go to Settings > Pages.
3. Choose `Deploy from a branch`, branch `main`, folder `/root`.
4. The site will be available at the repository's GitHub Pages URL.
5. If using the custom domain later, buy `anujkumar.ai` first, then configure DNS:
   - `A` records for apex domain to GitHub Pages IPs.
   - `CNAME` record for `www` to `<github-username>.github.io`.
6. Enable HTTPS after DNS has propagated.

## Domain Note

RDAP checks on 2026-07-17 showed no RDAP record for `anujkumar.ai`, but this does not reserve the domain. Availability can change until purchased from a registrar. Add a `CNAME` file containing `anujkumar.ai` only after the domain is purchased and DNS is configured.
