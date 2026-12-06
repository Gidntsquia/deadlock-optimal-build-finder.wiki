# Data Pipeline

Everything is fetched by `npm run fetch-data` (`scripts/fetch-data.mjs`) into `public/data/`. Flags: `--analytics-only`, `--validation-only` (with `--heroes 1,31` and `--select-only`), `--brawl`.

| file | source | used by |
|---|---|---|
| `items.json` | `assets…/v2/items/by-type/upgrade` (all 251 upgrade items; `shopable`/`disabled` flags kept) | generator, UI |
| `heroes.json` | `assets…/v2/heroes`, filtered to `player_selectable && !disabled && !in_development` (38 heroes) | generator, UI |
| `abilities.json` | `assets…/v2/items/by-type/ability` for active heroes | generator, UI |
| `analytics/<hero_id>.json` | `/v1/analytics/item-stats`, `ability-order-stats` (top 400 by matches), `item-permutation-stats` (pairs, top 600); fetched twice: all ranks, and under `top` with `min_average_badge=90` (Phantom+ lobbies). Under `top.styles`: one extra `item-stats` + `ability-order-stats` population per detected build style, fetched with `include_item_ids` / `exclude_item_ids` (see [Build Styles](Build-Styles)) | **generator only** |
| `validation/<account>-<hero>.json` | for each hero, 5 top players picked from `/v1/analytics/scoreboards/players` (see [Held-out Validation](Held-out-Validation)); `/v1/matches/{id}/metadata` for each player's 20 most recent matchmaking games on the hero | **validation and `scripts/tune.ts` only** |
| `img/…` | webp images for items, heroes, signature abilities | UI (no network needed) |

* Window: games since the latest patch only. `scripts/patch.mjs` holds `PATCH_NAME` and `PATCH_SINCE` (the
  unix time the patch went live); item stats, sell stats, ability sequences, styles, panels, hero-stats and
  item-stats all start there, and no hero has its own earlier window. Every data file records the
  `min_unix_timestamp` it was fetched with, and `npm run verify` prints them per hero and fails on any game
  from before the patch. `--since` earlier than the patch exits with an error.
  `node scripts/fetch-data.mjs --analytics-only` refreshes just the analytics files, keeping the same window.
* **Rank mix**: builds are generated from Phantom+ games only when the hero's most-bought item has
  ≥ 500 high-rank matches (ability sequences: best sequence ≥ 200 matches). A hero under a threshold uses
  all ranks since the patch with each Phantom+ game counted 4 times (`TOP_GAME_WEIGHT`), so high-rank
  games still lead. Items and ability sequences are decided separately. Details says which mix a hero
  used. Badge ≥ 90 was chosen as the highest bracket where all three endpoints are still well
  populated for every hero (≥ 100 leaves Infernus ability sequences with < 100 matches); it was fixed
  before the resulting agreement was looked at.
* **Pinned player**: for a hero in `VALIDATION_PINS` (Mikaels on Shiv), the fetch also saves that player's
  games since the patch into `analytics/<hero_id>.json` under `pin`. The hero's main build first takes
  every item he bought in at least two thirds of those games, placed at his average buy time, and uses his
  most-used ability order (on a tie, the order from his most recent game); the stats fill the remaining
  slots. With fewer than 2 games since the patch the hero is built from the stats alone. The hero's other
  styles are built normally. Because the build is made from his games, his agreement in the panel is not
  a held-out check for that hero; Details says so.
* "Real matchmaking" = `match_mode` 1 (Unranked) or 2 (Ranked) and `game_mode` 1 (Normal); private lobbies, bot, hero-labs and street-brawl games are dropped.
* Rate limit is 200 req/min; the script sleeps 350 ms between calls and honours `retry-after` on 429 up to
  45 s. Old match metadata sometimes answers 429 with an hour-long retry-after; that match is skipped.
* The catalog has 251 items of which 173 are currently `shopable` (the other 78 are disabled/legacy). The
  generator only considers shopable, non-disabled items with a cost.
