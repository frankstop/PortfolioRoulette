# 0001. URL-visible current option

## Status

Accepted

## Context

PortfolioRoulette needs to feel like a random chooser on refresh while still allowing a specific Portfolio Entrant to be selected directly. Public UI should not expose a spin control or describe the mechanic as rigged.

## Decision

Use `option` as the URL parameter for the current Portfolio Entrant. When no valid option exists, choose an entrant and update the URL to `?option=<slug>`.

## Consequences

- Specific entrants can be shared directly.
- Refresh can produce a different Current Option when no option is supplied.
- The selection mechanism stays quiet in the interface.
- Entrant slugs become public URLs and should be treated as stable.
