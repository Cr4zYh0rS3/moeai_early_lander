# moeAI — landing page

Single static page, no build step. Deployed via GitHub Pages with a custom domain (`moeai.net`, see `CNAME`).

## Local preview

```
python3 -m http.server 8000
```

then open http://localhost:8000

## Deploy (GitHub Pages)

1. Push this repo to GitHub.
2. Repo Settings → Pages → Source: deploy from branch `main`, folder `/ (root)`.
3. At your domain registrar, point `moeai.net` at GitHub Pages:
   - `A` records for the apex domain to GitHub's IPs: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - (optional) `CNAME` record for `www` → `<your-github-username>.github.io`
4. In repo Settings → Pages, set the custom domain to `moeai.net` and enable "Enforce HTTPS" once it's available.

## Structure

- `index.html` — content
- `styles.css` — all styling
- `favicon.svg` — tab icon
- `CNAME` — custom domain for GitHub Pages
