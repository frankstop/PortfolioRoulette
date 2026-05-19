# Design

## Visual Direction

PortfolioRoulette should feel like a polished creative directory with a hidden selector engine. The page uses a restrained off-white base, sharp ink, acidic green, signal blue, and warm red-orange accents. Visual energy comes from radial selector geometry, editorial spacing, live preview panels, and compact gallery metadata.

## Color

- Canvas: `oklch(96% 0.012 105)`
- Ink: `oklch(17% 0.025 255)`
- Muted ink: `oklch(45% 0.035 245)`
- Line: `oklch(86% 0.018 110)`
- Signal blue: `oklch(58% 0.23 260)`
- Acid green: `oklch(78% 0.22 145)`
- Hot orange: `oklch(69% 0.20 42)`
- Deep panel: `oklch(22% 0.04 252)`

## Typography

Use system UI for speed and GitHub Pages simplicity. Headings should be oversized, condensed by weight and line-height rather than negative tracking. Body copy stays short, direct, and under 70 characters per line.

## Layout

First viewport shows brand, current option, selector object, and live preview. Next band shows gallery entries with dense metadata and direct links. Footer documents source and route behavior quietly.

## Motion

Use short load transitions, preview reveal, and selector tick animation. Respect `prefers-reduced-motion`. Avoid layout animation.

## Components

- Current option strip
- Selector dial
- Live preview frame
- Gallery exhibit
- Metadata rail
- Direct-open links
