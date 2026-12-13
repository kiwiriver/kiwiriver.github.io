# Meng Gao — personal research website

Version 2.0.0

Research-first personal website exploring Earth through polarized light and computation. Plain HTML and CSS; no build dependencies.

## Structure

- `index.html`: homepage, research themes and resources.
- `papers.html`: research-story landing page.
- `assets/style.css`: shared responsive dark theme.

- `science/`: research directory and seven topic pages with scientific questions, methods, papers and tools.
- `assets/theme.js`: persistent light/dark toggle.

## Local preview

Run `python3 -m http.server 8000` from the repository root and open http://localhost:8000.

## Deployment

In GitHub Settings → Pages, select Deploy from a branch, `main`, `/ (root)`. The website is intended for https://kiwiriver.github.io/.

## Design direction

Keep the name and affiliation understated. Prioritize research, paper ideas and tools. Use a light theme by default, preserve the original dark navy theme as an option and use refined scientific illustrations selectively. Use the original FastMAPOL ATBD logo only for its documentation link when the asset is added.

## Next steps

Add verified paper summaries, original ATBD logo, polished scientific illustrations and working interactive tools. Publish only public information and assets. This is a personal site, not an official NASA website.
