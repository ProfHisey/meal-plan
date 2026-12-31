# Meal plan page

A one-page weekly meal planner for Colin and Lydia, served by GitHub Pages at
https://profhisey.github.io/meal-plan/ from `main`. The planner lives in
`index.html`: inline CSS, inline JavaScript, no build step. Favorites added
to the recipe book are in `recipes.js`. Pages rebuilds
about a minute after a push.

Colin and Lydia both push to `main`. Pull before you start, and keep each
commit to one described change, so a bad one is easy to revert.

**This repo is public.** Don't add addresses, neighborhoods, workplaces, email
addresses or other personal details, here or in the page.

## Food rules

These come from the household. Don't add or change a planner recipe in a way
that breaks them. The recipe book (`recipes.js`) is exempt: it holds favorites of
all kinds. Flag those that break a rule with `flags`.

- **Never:** mushrooms, olives, tofu.
- **No red meat for Lydia** (beef, pork, lamb). Chicken sausage is fine, but
  flag it if a brand uses pork casings.
- **Air fryer first.** The air fryer is a Ninja Crispi Pro: 6 qt and 2.5 qt
  glass dishes with snap-lock lids, up to 450°F, and only one dish cooks at a
  time. There is also a gas stove and oven, and a small, simple on/off rice
  cooker (no pressure cooker yet).
- **Shopping:** Aldi first. Target and Devon Market are the backups; Devon
  Market is the place for spice blends, pita, naan and garlic sauce (toum).
  Don't build a regular meal around an Aldi Find, since those rotate out.
- **Mexican-style dishes:** plenty of onion and peppers.
- **Dinners lean on shrimp and chicken thighs.** Meatballs are weekend-only.

### By meal

- **Colin's lunch (`LUNCH`):** one recipe cooked on Sunday, 5 portions,
  frozen and reheated in a work microwave. Always includes a starch. Runs on
  a six-week rotation (`rot` 1–6).
- **Lydia's breakfast (`BFAST`):** eggs, batch-made in the oven or on the
  stove a week or more at a time, and freezer-friendly. No hard-boiled eggs.
- **Lydia's lunch (`LYD`):** one batch of 3 servings, cooked at home and eaten
  over 3 days, usually no starch. Two picks cover the week. Every lunch has a
  `keep` note on days 2 and 3. Variety is welcome.
- **Dinners (`DIN`):** for two, and each one makes two nights. Every dinner
  has an `n2` note on reheating night two. Frozen shortcuts are marked
  `fresh: true`: the list buys two nights' worth, but they're cooked fresh
  each night.
- **Sides (`SIDES`):** optional fresh sides, sized for two nights for two,
  picked from Quick add or the recipe book. A dinner can point to
  one with `side: "<side id>"`, which adds a link on its page.

## How the page works

The script near the end of the file runs in this order:

- `U` is the unit table. `I` is the grocery catalog:
  `key: [name, section, unit, packSize?, packLabel?]`. Each section must be
  one of `SECS`. `P` holds pantry staples (`key: name`), which show under
  "Pantry check" instead of being bought every week.
- `LUNCH`, `BFAST`, `LYD`, `DIN` and `SIDES` are the recipes. Shared fields: `id`, `s`
  (short name), `n` (full name), `kind`, `act` and `tot` (minutes active and
  total), `serves`, `af` (the cooking tag), `blurb`, optional `tip`, `ing`,
  `p` and `steps`.
  - `ing` is a list of `[catalogKey, quantity, note?]`. The quantity is in the
    catalog item's unit (lb, eggs, cups of dry rice, or a count). The note,
    if any, is shown on the card in place of the quantity.
  - `p` lists pantry staple keys.
  - Lunches add `rot`, `pro` and `rice`. Dinners add `cat` (filter tags:
    shrimp, chicken, fish, shortcut, weekend), `n2`, and optional `fresh`
    and `side`. Sides add `n2`. Lydia's lunches add `keep`.
- **Every `ing` key must exist in `I`, and every `p` key in `P`,** or the
  page stops rendering. The shopping list adds up `ing` quantities across the
  week's picks by catalog key.
- The week's plan is `{lunch, bf[], din[], ly[], sd[], bk[]}`, holding recipe ids. `DEF`
  is the default week, and `clean()` drops ids it doesn't recognize.

**Don't rename or delete a recipe `id` without a reason.** Saved plans and
shared week links (`?w=lunch~bf,..~din,..~ly,..~sd,..~bk,..`) store ids, and a renamed
one quietly drops out of someone's week. Adding recipes is always safe.
Links made before sides existed have four parts, and links made
before the recipe book have five; they still load, with nothing picked for the
missing parts.

**Storage.** In a normal browser, the plan, the checkmarks and added items
save to `localStorage` (key `airfryer-plan-v1`), separately on each device.
"Copy week link" moves the week's picks from one phone to the other. A copy
of this page also runs as a Claude artifact, where `window.claude.use("db")`
provides a shared database (doc `plan/week`, collections `checks` and
`extras`). Keep that code, meaning `connect()` and the `hot` lines at the
very end. On GitHub Pages it falls back to local mode on its own.

**Tabs.** `route()` shows one view at a time by hash: `#list`, `#book`,
`#r-<key>` for one recipe, and the meal plan for anything else. Elements belong to
a view through `data-view`.

**Alexa.** Amazon ended outside access to Alexa lists in July 2024, so "Copy for
Alexa" (`alexaText()`) copies the unticked items as a request to paste into
Alexa's chat.

**Favorites.** The meal plan offers only favorites, under Quick add. Everything
else is added from the book. Each recipe has a shared default in this repo:
planner recipes are favorites unless they have `fav: false`, and `recipes.js` ones
only with `fav: true`. Tapping ★ saves the difference on that device, in
`localStorage` key `airfryer-favs-v1`.

**Design.** Colors are CSS variables at the top of `<style>`, written with
`light-dark()` so dark mode follows the phone's setting. The font is Archivo
from Google Fonts. The page has to work at phone width (375 px) without
sideways scrolling. Keep the `noindex, nofollow` robots meta tag.

## The recipe book

The book tab lists every recipe: the planner's own (`LUNCH`, `BFAST`, `LYD`,
`DIN`, `SIDES`) plus the household's favorites in `recipes.js` (`BOOK`). `ALL`
joins them, with keys that are the plain id for planner recipes and `bk:<id>` for
`BOOK` ones. Picks from `BOOK` go in `plan.bk`. If `recipes.js` is missing (as in
the artifact copy), the page still works with the planner recipes alone.

Planner recipes get their tags from `tagsOf()`: "Air fryer" from the `af` tag,
"Bulk" for Colin's lunches and the breakfasts, and the rest from `cat` and `kind`.

Fields for a `recipes.js` recipe:

- Required: `id`, `n` (name), `type` (one of `BOOK_TYPES`), `ing`, `steps`.
- Optional: `serves`, `time`, `blurb`, `src` (source name), `url`, `by` (who added
  it), `notes`, and `flags`, such as `["red meat"]`, for recipes that break a
  food rule. A flag shows a heads-up; the recipe can still be added to the week.
- `fav: true` makes it a favorite on both phones by default.
- `tags`: any of `BOOK_TAGS`. "Air fryer" means it cooks in the air fryer; "Bulk"
  means a big batch for leftovers or the freezer. They show as filters.
- `ing` is a list of `[text, key?, quantity?]`. A plain string is a subheading.
  - With a key from `I` and a quantity in that item's unit, the line merges into
    the shopping list. Use this wherever the item is in the catalog.
  - With a key from `P`, it goes under "Pantry check".
  - With the key `"skip"`, it stays off the list (water, for example).
  - With no key, the text is listed as written under "Recipe book".
- Write steps in our own words and credit the source. Copy quantities exactly,
  and ask when handwriting is unclear instead of guessing.

## Checking a change

Serve the folder and open it in a browser, for example with
`python -m http.server 8000` and then http://localhost:8000. Check that the
recipe book, a single recipe, the week board and the shopping list all render, and that the
browser console shows no errors. Test week links through the server: opening
the file directly drops the `?w=` part.

## Writing style

American English. Short, plain sentences in recipe steps. Temperatures in
°F, and cooking tags in the form "400°F · 15–18 min".
