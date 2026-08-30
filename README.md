<img width="1280" height="1000" alt="screenshot" src="https://github.com/user-attachments/assets/2fb56c51-02c5-4142-89c3-aa67d499aa4b" />
# Classic Cocktail Library

![Screenshot](screenshot.png)

A free, single-page reference of 102 classic and modern-classic cocktail recipes, sourced from the official [IBA](https://iba-world.com/cocktails/) list (The Unforgettables, Contemporary Classics, New Era Drinks), [Difford's Guide](https://www.diffordsguide.com/) and [PUNCH](https://punchdrink.com/).

**Live page:** https://iiskwzii.github.io/cocktail-library/

## What's inside

- 102 recipes: composition (in ml), method, glassware, garnish, and a source link on every card
- Search by cocktail name or ingredient, plus filter chips by base spirit (gin, whiskey, rum, brandy/cognac, vodka, tequila, mezcal, other)
- Full English/Russian toggle — interface and all 102 recipes, not just the UI labels
- Historical notes where the source documents a recipe's origin

## How it's built

Single self-contained `index.html` — no frameworks, no build step, no external requests. All recipe data is baked directly into the page, so it works equally well opened locally (double-click) or served from GitHub Pages.

`cocktails.json` holds the same data on its own, in case it's useful elsewhere (e.g. reused in a costing tool).

## Curation notes

"Classic" excludes IBA's more clearly 1970s–90s additions (Cosmopolitan, Long Island Iced Tea, and similar). Where a recipe has more than one plausible version, the source's plain/classic formula was preferred over a bartender's personalized modern riff. Historical notes are only included where the cited source actually documents the origin — nothing invented.
