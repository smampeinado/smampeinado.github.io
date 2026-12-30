# smampeinado.github.io

Personal website, built with Jekyll and hosted on GitHub Pages at https://smampeinado.github.io.

## Editing

- **Name, email, LinkedIn, Substack:** `_config.yml`
- **Footer links:** `_includes/footer.html`
- **Homepage copy:** `index.html`
- **About page:** `about/index.html`
- **Work page (résumé):** `_data/work.yml`
- **Styles:** `assets/css/style.css`
- **PhD defense puzzles (`/phd-defense/`):** a built copy of the separate `our-puzzles` app. To update it, run `npm run build` in `our-puzzles`, then replace this folder's contents with its `dist/` folder.

Push to `main` and GitHub Pages rebuilds the site in about a minute.
