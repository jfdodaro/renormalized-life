# Renormalized Game Of Life: demo

A single self-contained file (`index.html`): no build step, no dependencies, no network requests.
It runs entirely in the browser.

## Quickest ways to share
1. **Send the file.** Anyone can open `index.html` by double-clicking it.
2. **Drag-and-drop hosting.** Upload this folder to https://app.netlify.com/drop (or Cloudflare Pages / Vercel) and you get a public link.
3. **GitHub Pages (free).** Run `./deploy_github_pages.sh <username>/<repo>` (needs `git` and the GitHub CLI, signed in with `gh auth login`).
   Or by hand: create a repo, upload `index.html` and `.nojekyll`, then Settings, Pages, Deploy from branch `main` (root).
4. **Run locally.** `./serve.sh`, then open http://localhost:8000.

## Embed in another page
```html
<iframe src="https://YOUR-HOST/index.html" width="100%" height="1100"
        style="border:0" loading="lazy" title="Renormalized Game Of Life"></iframe>
```

## Before you publish
- The text under the demo refers to "the accompanying study". Add a link or citation once the paper is available (edit the last paragraph of the "Preliminary findings" section).
- Choose and add a license file if you want others to reuse the code.
- The demo runs up to 1024x1024 fine cells; the largest size may be slow on phones.
