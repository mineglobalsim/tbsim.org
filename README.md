# tbsim.org

Landing-page site for TBsim, modeled on [covasim.org](https://covasim.org).
Built with [Quarto](https://quarto.org).

## Structure

- `_quarto.yml` — Quarto website config (navbar, footer, theme).
- `index.qmd` — Single-page landing content: overview, key features, publications, contact.
- `styles.css` — Site styles (TB red accent, dark navbar).
- `assets/` — Logo and favicon (drop in `starsim-logo-dark.png` and `favicon.ico`).

The content mirrors covasim.org section-by-section:

| covasim.org section            | tbsim.org section                            |
|--------------------------------|----------------------------------------------|
| Overview                       | Overview                                     |
| Key features                   | Key features                                 |
| Publications (foundational)    | Schwalb et al. 2025 + Starsim reference      |
| Papers from development team   | Papers from the TBsim development team       |
| Papers from external authors   | Papers from external authors                 |
| Contact                        | Contact (info@starsim.org)                   |

## Build

```bash
# One-time
brew install --cask quarto

# Preview locally
quarto preview

# Render static site to _site/
quarto render
```

## Deploy

Push `_site/` to any static host (GitHub Pages, Netlify, Vercel, S3). If
hosting on `starsim.org/tbsim/`, this landing page can live at the root and
link into the full docs site (also Quarto).

## To fill in

- `assets/starsim-logo-dark.png` and `assets/favicon.ico` (copy from
  `../tbsim/docs/assets/`).
- Real list of TBsim development-team papers (currently a placeholder).
- Real list of external-author papers using TBsim.
- Confirm the TBsim recommended citation once the methods paper is out.
