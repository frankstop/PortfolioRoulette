# PortfolioRoulette

PortfolioRoulette is a chooser-gallery for Frank Valdez portfolio experiences. It exists to present multiple portfolio entrants while allowing either random-feeling discovery or intentional selection.

## Language

**PortfolioRoulette**:
The chooser-gallery context for selecting among Frank Valdez portfolio experiences.
_Avoid_: PorfolioRoulette, Portfolio Roulette

**Portfolio Entrant**:
A distinct portfolio experience eligible to be shown by PortfolioRoulette.
_Avoid_: portfolio, project, entry

**Roulette Selection**:
A refresh-driven selection that gives the visitor one Portfolio Entrant without exposing the choosing mechanism.
_Avoid_: spin, true random, fair spin

**Direct Pick**:
An intentional selection of a specific Portfolio Entrant.
_Avoid_: override, rigged pick, forced result

**Current Option**:
The Portfolio Entrant identified in the visible URL after selection.
_Avoid_: hidden result, internal state

## Relationships

- **PortfolioRoulette** presents one or more **Portfolio Entrants**
- A **Roulette Selection** chooses exactly one **Portfolio Entrant**
- A **Direct Pick** chooses exactly one **Portfolio Entrant**
- The **Current Option** identifies exactly one **Portfolio Entrant**

## Example dialogue

> **Dev:** "Should a **Roulette Selection** show a spin control?"
> **Domain expert:** "No. Refresh should produce a **Current Option** in the URL while keeping the selection mechanism invisible."

## Flagged ambiguities

- "portfolio" can mean the existing GitHub Pages site or any selectable entrant. Resolved: use **Portfolio Entrant** for selectable experiences.
- "rigged" describes intentional selection behavior. Resolved: use **Direct Pick** in domain language.
- "spin" implies a visible game control. Resolved: **Roulette Selection** happens on refresh without public spin language.
