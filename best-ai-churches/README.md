# Best AI for Churches

11th site in the Discus lead-gen network.

- Hero CTA: Subsplash (all-in-one church platform used by 20,000+ churches)
- Audience: pastors, church admins, executive pastors at small-to-mid churches
- Live: https://aldow3n-a11y.github.io/best-ai-churches/
- 18 tools across 6 categories

## Build

Pure HTML/CSS/JS. No build step. Open `index.html` locally to preview.

## Deploy

GitHub Pages from `main` branch, root path.

```bash
git init && git add . && git commit -m "initial"
gh repo create aldow3n-a11y/best-ai-churches --public --source=. --push
gh api -X POST repos/aldow3n-a11y/best-ai-churches/pages --input - <<EOF
{"source":{"branch":"main","path":"/"}}
EOF
```
