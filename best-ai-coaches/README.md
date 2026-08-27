# Best AI for Coaches

10th site in the Discus lead-gen network.

- Hero CTA: BetterUp (enterprise coaching platform, $3K-$9K/seat/year)
- Audience: life coaches, business coaches, executive coaches
- Live: https://aldow3n-a11y.github.io/best-ai-coaches/
- 18 tools across 6 categories

## Build

Pure HTML/CSS/JS. No build step. Open `index.html` locally to preview.

## Deploy

GitHub Pages from `main` branch, root path.

```bash
git init && git add . && git commit -m "initial"
gh repo create aldow3n-a11y/best-ai-coaches --public --source=. --push
gh api -X POST repos/aldow3n-a11y/best-ai-coaches/pages --input - <<EOF
{"source":{"branch":"main","path":"/"}}
EOF
```
