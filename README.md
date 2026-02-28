# Cinematic Trip Map (Chongqing Beibei -> Shenzhen)

This is a static website and can be published directly with GitHub Pages.

## Local preview

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

## Publish to a shareable public link (GitHub Pages)

1. Create a GitHub repo and push this folder to branch `main`.
2. In GitHub repo settings, open `Pages`, and set source to `GitHub Actions`.
3. Push any commit to `main`. The workflow `.github/workflows/deploy-pages.yml` will deploy automatically.
4. Your public URL will be:
   - `https://<github-username>.github.io/<repo-name>/`

## Entry file

- `index.html`
