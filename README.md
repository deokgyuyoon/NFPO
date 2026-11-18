# NFPO project page

Static project page for *Multi-Step Likelihood-Ratio Correction for Reinforcement Learning with Verifiable Rewards* (NeurIPS 2026).

- `index.html`: the page (plain HTML/CSS, MathJax from CDN, no build step)
- `static/images/`: figures rendered from the paper PDFs at 2400 px width

## Before publishing

1. In `index.html`, set the **Paper** and **arXiv** button links (search for `TODO`) and remove the `disabled` class.
2. Check the BibTeX key/fields once the official proceedings entry exists.

## Publish with GitHub Pages

Option A: in the code repo (`oh-lab/NFPO`)
1. Copy `index.html` and `static/` into a `docs/` folder on the default branch.
2. Repo **Settings → Pages → Build and deployment → Deploy from a branch**, branch `main`, folder `/docs`.
3. The page appears at `https://oh-lab.github.io/NFPO/`.

Option B: a separate repo
1. Push this folder's contents to the root of a new repo.
2. **Settings → Pages**, branch `main`, folder `/ (root)`.

Preview locally:

```bash
python3 -m http.server 8000
```
