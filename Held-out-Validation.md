# Held-out Validation

`src/validation/heldout.ts` runs after generation; it is the only module that reads `public/data/validation/`.
The generator never sees this data. The panel is, however, the signal `scripts/tune.ts` optimises the
scoring weights against (see below), so the agreement numbers are in-sample for those weights.

## The panel

Every active hero has a panel of 5 representative top players, picked automatically by
`node scripts/fetch-data.mjs --validation-only` (add `--heroes 1,31` for a subset, `--select-only` to
print the selection without fetching matches):

1. Candidates: the 25 players with the most games on the hero in Phantom+ lobbies over the analytics
   window (`/v1/analytics/scoreboards/players`, `min_average_badge=90`, last 30 days).
2. Each candidate's lifetime games on the hero and last-played date come from `/v1/players/{id}/hero-stats`.
3. Score = `recent_games × (1 + 0.15 · ln(1 + lifetime_games)) × recency`, with
   `recency = exp(−days_since_last_played / 14)` floored at 0.25. More games on the hero and more recent
   play both raise the score; recent Phantom+ volume dominates.
4. Filters: at least 5 recent games, and a recent win rate of at least 40 % when there are 10 or more.
   The top 5 by score are kept; if fewer than 5 pass, the best unfiltered candidates fill the panel.
5. For each player the 20 most recent matchmaking games on the hero (Unranked or Ranked, Normal mode)
   are fetched with `/v1/matches/{id}/metadata`. Matches with no purchase data are skipped. A 429 with a
   retry-after longer than 45 s skips that match instead of waiting.

Result: 190 sets over 38 heroes, listed in `manifest.json` under `validation_sets` with each player's
`selection` (rank, recent games and wins, lifetime games, last played, score). Files are
`public/data/validation/<account>-<hero>.json`.

## The metric

* **Core set** (per player): items bought in ≥ 30 % of the player's sampled matches, with wins weighted
  1.5× and losses 1×. Items under 30 % are that player's experiments and are excluded.
* **Agreement** (per player) = 0.7 × overlap + 0.3 × order.
  Overlap = F1 of the build's item set vs. the core set (precision × recall harmonic mean).
  Order = fraction of shared-item pairs whose order in the build matches the order of their median buy times.
* **Panel agreement** = mean of the per-player agreements weighted by each player's selection score.
* **Consensus**: an item is panel consensus when it is core for at least ⌈reps / 2⌉ players (3 of 5). The
  UI badges every tile with how many reps have it as core, lists the consensus items the build is
  missing, and shows the per-player table. `npm run generate <id>` prints the same, plus each player's
  core set. `npm run verify` prints the per-hero agreement and the median.

## Results (2026-09-06, after tuning)

Median panel agreement across heroes is 70 %, mean 70.7 %. Before tuning (weights from the wiki's
Judgment Calls history) the median was 64 % and the mean 64.0 %.

| hero | % | hero | % | hero | % |
|---|---|---|---|---|---|
| Sinclair | 85 | Calico | 76 | Wraith | 66 |
| Dynamo | 83 | Infernus | 75 | Silver | 65 |
| Vyper | 83 | Venator | 75 | McGinnis | 65 |
| Apollo | 81 | Vindicta | 75 | Bebop | 64 |
| Pocket | 80 | Holliday | 74 | Haze | 64 |
| Shiv | 80 | The Doorman | 73 | Seven | 63 |
| Mina | 79 | Mo & Krill | 71 | Paradox | 63 |
| Grey Talon | 78 | Abrams | 70 | Ivy | 61 |
| Victor | 77 | Lady Geist | 70 | Paige | 61 |
| Graves | 77 | Celeste | 69 | Lash | 58 |
| Kelvin | 77 | Mirage | 69 | Drifter | 54 |
| Billy | 68 | Rem | 68 | Warden | 52 |
| Viscous | 68 | Yamato | 66 | | |

## Tuning against the panel

`npx tsx scripts/tune.ts` runs coordinate descent over the values in `PARAMS` (`src/generator/stats.ts`):
each parameter is swept over a fixed grid, the change that most raises the mean panel agreement is kept,
and passes repeat until nothing improves. It takes a few minutes. The values it chose are documented in
[How the Build Generator Works](How-the-Build-Generator-Works) and the reasoning in
[Judgment Calls](Judgment-Calls). Because the same 190 sets are both the objective and the report card,
treat the numbers above as a fit, not a forecast: re-run `fetch-data --validation-only` after a patch to
get a fresh panel and see how much of the gain survives.
