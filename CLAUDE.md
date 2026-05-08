# ask8000.github.io

Personal developer portfolio site hosted on GitHub Pages.

## Structure

Single-page `index.html` — pure HTML/CSS/JS, no build step, no dependencies.
Google Fonts loaded via CDN (Inter + JetBrains Mono).

## Updating content

- **Add a project**: copy a `.project-card` or `.mini-card` block in `index.html`
- **Update stats**: edit the `.stat-num` values in the stats bar section
- **Language bars**: percentages are computed from byte counts across all repos via `gh api`

## Deployment

Push to `main` — GitHub Pages auto-deploys from the root of this repo.
Live at: https://ask8000.github.io
