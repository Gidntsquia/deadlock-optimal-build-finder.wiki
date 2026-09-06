# Street Brawl Advisor

Code: `src/brawl/`, CLI: `scripts/brawl-cli.ts`.

Street Brawl is the 4v4 best-of-5 mode with no shop: before each round the game offers three sets of three
items and you keep one card per set, with one reroll of a set per round. [`docs/street-brawl-plan.md`](https://github.com/Gidntsquia/deadlock-build-optimizer/blob/main/docs/street-brawl-plan.md) has the
full plan. The draft shows **one set at a time** ("choice 1 of 3" … "3 of 3"), so live advice is per set and
the reroll decision is made with the current set only. There are no per-slot caps in Brawl; the 4-active-item
cap still applies. Rare cards are one tier higher than the set's normal tier; enhanced cards are the same
item with better numbers.

## Data (`node scripts/fetch-data.mjs --brawl`)

| file | source |
|---|---|
| `brawl-config.json` | `assets…/v2/generic-data` → `street_brawl`: souls per round (5600 / 7400 / 9400 / 11600 / 14000), 50 s buy phase, one reroll per round, and per round the normal / rare tier of each set plus the weight tables for how many of the nine cards are rare-bumped or enhanced |
| `analytics/brawl/<hero_id>.json` | `/v1/analytics/item-stats` and `item-permutation-stats` (pairs, top 600) with `game_mode=street_brawl`, plus `vs`: item-stats with `enemy_hero_ids=<id>` for every other hero (the counter term). One all-rank population: the API returns 400 for a badge filter in this mode |
| `validation/brawl-267836488.json` | the user's own Street Brawl matches (`game_mode` 4) from `/v1/matches/{id}/metadata`: per-match picks with times, round durations, both teams' heroes. **Validation only** |

Match metadata records what was picked and in which round, never the three cards that were offered.
The 23 tier-5 legendaries exist only in this mode; they are in `items.json` with icons (`shopable: false`,
cost 9999) and the brawl engine keeps them.

## Scoring

`adviseDraft({ round, owned, enemies, sets })` scores every card and returns the jointly best one-per-set
choice and a reroll suggestion. Everything is free and the order is fixed by round, so the normal-mode cost
efficiency and buy-time terms are gone:

```
score(card) = 1.0 · sqrt(pop)      pop     = matches / matches of the most-picked item OF THE SAME TIER
            + 1.0 · winLift        (shrunkWR − heroMeanWR) × 10 × pop, K = max(200, 5 % of the tier's top item)
            + 0.3 · kit            soul-equivalent stat value under the hero's kit multipliers, relative to
                                   the tier median, clipped at 2× (unpriced items = tier median, i.e. neutral)
            + 1.0 · (tier − 1)     a rare (tier-bumped) card is a whole tier above the rest of its set
            + 0.5 · counter        mean over known enemies of (lift vs that enemy − lift vs the field) × 10 × pop
            + 0.5 · synergy        mean pair win-lift (×10) with items already held (pairs with ≥ 20 matches)
            + 0.1 · [active]       − 0.5 if 4 actives are already held (Brawl keeps the 4-active cap)
            + 0.15 · [upgrades an item you hold]
            + 0.15 · [enhanced]    and kit × 1.25 (the enhanced multiplier is UNVERIFIED; the API has no numbers)
```

* Popularity and win-lift are normalised **within tier** because a tier-4 item is picked less often than a
  tier-1 item mostly because it is offered less often. Cross-tier usage says little about quality. That means
  the within-tier terms only rank a card among its own tier (spread about 0.2 worst .. 1.4 best, for every
  tier and hero), so the tier bonus is what compares a rare card with the normal cards next to it. One tier is
  worth the whole within-tier spread: a median tier-3 card beats the best tier-2 card, and only a tier-3 card
  that is useless for the hero loses to a top tier-2 pick (everything in the draft is free, so a 3200-soul
  item is nearly always the better take than a 1600-soul one).
* With several sets given at once (CLI, offline) the pick is the best of the one-per-set combinations,
  adding pair synergy between the picks themselves; two copies of the same item in one round are penalised.
  The app passes the single visible set.
* Reroll: for each set, the expected best score of three fresh cards is computed exactly from the round's
  tier pool (every draftable item of the tier, `P(max ≤ v) = Π_j F_j(v)` over the per-slot score distributions,
  mixing the normal and rare tier by the rare chance per card). An ENHANCED flag belongs to the slot and
  survives a re-roll, so an enhanced slot is drawn enhanced; unseen slots draw it at the enhanced chance. The
  rare and enhanced chances are the rates seen on screen (4 and 3 of the 27 fixture cards: 15 % and 11 %;
  `RARE_PER_CARD` / `ENHANCED_PER_CARD` in `engine.ts`), not the config's weight tables, which read as 39 % and
  26 % per card and made a fresh set look better than the best card of its tier. The set whose best card is
  expected to be beaten by a fresh draw is the reroll candidate; the value of saving the round's one re-roll
  for a later set (backward induction over the later sets' best-of-3 distributions) is shown alongside.

```
npm run brawl -- --hero 1 --pool                                   # top items per tier, sanity check
npm run brawl -- --hero 1 --round 2 --owned "Extra Charge,Duration Extender" --enemies "Lash,Seven" \
    --set "Improved Spirit,Enchanter's Emblem,Swift Striker" --set "Superior Duration,Toxic Bullets,Warp Stone+"
npm run brawl -- --validate [--hero 1]                             # held-out pick percentile
```

`+` after a name marks an enhanced card.

## Held-out check (`src/validation/brawl.ts`)

Offers are unrecorded, so agreement with a final item set cannot be measured per decision. Instead, for
every pick in the user's own brawl matches: where does the picked item rank, by engine score against what
was held before that round and the actual enemy team, among all items of its tier with brawl data? A random
picker averages 50 %; a player who always takes the engine's favourite of three random cards averages about
75 %. Popularity alone is reported next to it as the baseline. Picks are grouped into rounds by 40 s gaps
between purchase times. The numbers are printed by `npm run verify` and `npm run brawl -- --validate`.
