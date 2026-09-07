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
* When a hero has more than one build ([Build Styles](Build-Styles)), each player is scored against every
  build and takes the best; the weighted mean of those is the hero's agreement (`panelAgreementAcrossBuilds`).
  A rep is never penalised for playing the other established style.
* **Consensus**: an item is panel consensus when it is core for at least ⌈reps / 2⌉ players (3 of 5). The
  UI badges every tile with how many reps have it as core, lists the consensus items the build is
  missing, and shows the per-player table. `npm run generate <id>` prints the same, plus each player's
  core set. `npm run verify` prints the per-hero agreement and the median.
* **Consensus agreement** (`consensusAgreement`): the same 0.7 × F1 + 0.3 × order, but against one core set
  for the whole panel — the items that are core for at least 2 reps, with the median of their median buy
  times. It removes single-player noise: an item only one rep buys lowers that rep's agreement with every
  possible build and says nothing about the generator. `npm run verify` prints it next to the per-rep number.

## Results (2026-09-07, after tuning and build styles)

| Metric | Mean | Median | Lowest |
| --- | --- | --- | --- |
| Per-rep panel agreement (generator) | 73.1 % | 74 % | Lash 62 %, Silver 63 %, Seven 63 %, Haze 64 %, Warden 64 % |
| Per-rep panel agreement, **ceiling** (see below) | 75.7 % | 76 % | 62 % |
| Consensus agreement (generator) | 81.4 % | 82 % | Lash 65 %, Warden 69 %, Celeste 74 % |
| Consensus agreement, **ceiling** | 84.3 % | 83 % | 71 % |

History of the per-rep number: before tuning the median was 64 % (mean 64.0 %); after tuning 70 % (70.7 %);
after build styles 74 % (72.7 %); after the retune on the per-style builds 74 % (73.1 %). Per-hero numbers
and the panel split between builds are in [Build Styles](Build-Styles#results-2026-09-06).

## The ceiling

`npx tsx scripts/ceiling.ts` scores an *oracle* build for every hero: the items that are core for the most
reps (weighted by selection score), 16 of them, ordered by the reps' own median buy times. It has read the
answer key, so no generator can beat it without seeing the panel. It reaches a mean of only **75.7 %** on
the per-rep metric (77.4 % with 20 items), against the generator's 73.1 %.

The gap between 75.7 % and 100 % is the reps disagreeing with each other: one build cannot match five
players whose core sets differ, and a rep's core set is itself noisy at the 30 % threshold (a mean of 19.6
core items per rep). The gap between the generator and the oracle, 2.6 points, is all a better generator
could gain on this panel, and it would be a fit to the same panel. Two findings that follow:

* Where the score goes: precision 0.65, recall 0.71 (F1 0.68), order 0.87. Builds average 21.5 entries
  (16 finals plus upgrade steps) against 19.6 core items, so adding items trades precision for recall
  one for one — more items (16 → 24) and looser slot caps both lower the mean.
* The buy order is at its practical ceiling. The aggregate average buy time beats every other key tried
  (relative time, all-rank time, cost, tier, sell-time blends), and the remaining discordance is
  per-player (one rep buying Titanic Magazine at 30 min against a 14-min average).

A look at the four lowest heroes (2026-09-07) confirms it. Silver, Seven and Haze are panel disagreement:
pairwise Jaccard between reps' core sets of 0.13–0.44 and oracle scores of 68–71 %, with one high-weight rep
each on a build too small to be a style (Silver's rank-1 rep: Kinetic Dash, 158 games, 4 % share). Lash is the
one real defect: all five reps play spirit Lash (Spirit Burn is core for 5/5 at 13 % population usage) but
the 13.5 %-share style fails `minDisplacement` (0.228 vs 0.3) in `scripts/styles.mjs`, so the build is gun
Lash. With the style injected by hand Lash goes 62 → 80 % and the mean +0.45; lowering the threshold to 0.2
needs a full re-fetch (~1,900 conditional calls) to check for spurious styles on other heroes.

So treat 73 % as "near the top of what this panel can measure", not "27 % wrong". The consensus metric
has more room (81.4 % against an 84.3 % ceiling, or 90.8 % with a 20-item oracle) because it removes the
single-player noise; a bigger panel would raise both numbers.

## Tuning against the panel

`npx tsx scripts/tune.ts` runs coordinate descent over the values in `PARAMS` (`src/generator/stats.ts`):
each parameter is swept over a fixed grid, the change that most raises the mean panel agreement is kept,
and passes repeat until nothing improves. It takes a few minutes. The values it chose are documented in
[How the Build Generator Works](How-the-Build-Generator-Works) and the reasoning in
[Judgment Calls](Judgment-Calls). Because the same 190 sets are both the objective and the report card,
treat the numbers above as a fit, not a forecast: re-run `fetch-data --validation-only` after a patch to
get a fresh panel and see how much of the gain survives.
