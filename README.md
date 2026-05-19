# PortfolioRoulette

PortfolioRoulette is a static chooser-gallery for Frank Valdez portfolio experiences.

Default behavior:

- Visit `/` and the page chooses one portfolio entrant, then exposes the selected option in the URL.
- Visit `/?option=capitolium` to open the Capitolium Scroll Swipe entrant.
- Visit `/?option=current` to open the current live GitHub Pages portfolio.

## Entrants

- `capitolium`: local copy of `frank-valdez-capitolium-scroll-swipe.html`
- `current`: `https://frankstop.github.io/Portfolio/`

## Files

- `index.html`: static gallery and chooser shell
- `portfolios.json`: entrant registry
- `entrants/capitolium-scroll-swipe.html`: first entrant
- `CONTEXT.md`: domain glossary
- `docs/adr/0001-url-visible-current-option.md`: selection behavior decision

## Deploy

Serve from GitHub Pages with the repository root as the Pages source.
