# Build a Bakery Ingredient Guide

Static page. Shows all 24 ingredients in the Roblox game Build a Bakery &mdash; rarity, kind (Base, Flavor or Harvest), price, stock per delivery, where to buy or find it, flavor bonus, and how many recipes use it. Filter by section, rarity or kind, search by name, sort by any column, and click a row to see the full list of recipes that use that ingredient.

## Data

Parsed directly from `../source.html` (not the text dump) via `../parse.py` into `../parsed.json`, then converted into `data.js` by `../build_data.py`. Source: bloxodes.com/wiki/build-a-bakery/ingredients, page "Updated December 2, 2026", fetched 2026-12-09.

Labels are not uniform across the 24 ingredients, so the parser walks each ingredient's own fact list and reads values by label text, never by a fixed field count or offset. 24 ingredients total, split 18 Market / 6 Grown and made, matching the page's own section headings. 21 of 24 ingredients carry a "Flavor bonus" label (the 3 that don't &mdash; Flour, Butter, Milk &mdash; are never usable as a flavor); of those 21, 4 (Egg, Almond, Starter, Matcha Leaf) show "-" because they have the label but no bonus. 18 of 24 (the Market section only) carry a "Stock per delivery" label; the 6 Grown-and-made ingredients come from a person or place instead of a stall and have no stock figure. All of these counts were cross-checked against the parsed data, not assumed.

Five Grown-and-made ingredients (Pear, Orange, Matcha Leaf, Matcha Powder, Anko) have no stall price; their listed price is a counted value, not an amount paid, and the page itself says so. These are flagged `priceIsValueNote: true` in the data and shown with their raw "... value" text in the table.

## Files

- `index.html` &mdash; the page
- `data.js` &mdash; the 24 ingredients, also usable from Node via `module.exports`
- `test.js` &mdash; known-answer tests, run with `node test.js`

## Caveat

Single source, game version unstated. Prices, stock and recipe lists may change with game updates. Verify in game before buying in bulk.
