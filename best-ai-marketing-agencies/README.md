# Best AI for Marketing Agencies

13th site in the Discus lead-gen network.

- Hero CTA: AgencyAnalytics (per-client agency reporting built for agencies)
- Ad creative hero: AdCreative.ai (conversion-scored ad creative)
- Audience: 5-15 person marketing agencies running 3-100+ client accounts
- Live: https://aldow3n-a11y.github.io/best-ai-marketing-agencies/
- 20 tools across 6 categories

## Build

Pure HTML/CSS/JS. No build step. Open `index.html` locally to preview.

## Deploy

GitHub Pages from `main` branch, root path.

```bash
git init && git add . && git commit -m "initial"
gh repo create aldow3n-a11y/best-ai-marketing-agencies --public --source=. --push
gh api -X POST repos/aldow3n-a11y/best-ai-marketing-agencies/pages --input - <<EOF
{"source":{"branch":"main","path":"/"}}
EOF
```
