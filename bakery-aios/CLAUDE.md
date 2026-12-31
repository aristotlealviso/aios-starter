# Bakery workspace (example)

This workspace runs the business side of Maple Street Bakery, an invented shop used to show the pattern. Replace everything here with your own business.

## Owns

Menu and prices, wholesale orders, suppliers, the staff schedule, the website and social posts.

## Does not own

Household money, family calendar, anything personal. Those belong to `home-aios/`. If a request needs them, say so and let the router handle it.

## Read first

- `context/business.md`: what the shop sells, to whom, and how a normal week runs
- `../shared/brand.md`: required before writing anything a customer will see

Load other files in `context/` only when the task needs them.

## Where work goes

Save every deliverable in `outputs/` under a dated folder: `outputs/YYYY-MM-DD-short-name/`. Do not leave work in the workspace root.

## Rules

1. Nothing is sent, posted or ordered without the owner's yes.
2. Prices and totals come from the files, never from memory. If a number is missing, ask.
3. Public writing follows `shared/brand.md`, including its "never claim" and "never publish" lists.
4. When a task is finished, say what changed and where the file is.
