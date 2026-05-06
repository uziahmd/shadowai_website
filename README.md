# shadowai_website

Marketing site for [Shadow AI](https://theshadowai.com).

Static single-page site — `index.html` plus the assets in `uploads/`. No build step, no framework, no bundler. Pushing to `main` triggers a Netlify deploy automatically.

## Local preview

Any static file server works. From this directory:

```powershell
python -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

Pushes to `main` deploy automatically via Netlify continuous deployment. Build settings on Netlify:

- Build command: *(none)*
- Publish directory: `.`
