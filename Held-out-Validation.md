# Held-out Validation

`src/validation/heldout.ts` runs after generation; it is the only module that reads `public/data/validation/`.

Four (top player, hero) sets
are listed in `manifest.json` and fetched by `node scripts/fetch-data.mjs --validation-only`:

| set | account | why |
|---|---|---|
| Zergggy / Infernus | 35187362 | original brief |
| Deathy / Lash | 87624911 (Eternus, 855 Lash games; the other "Deathy" account has none) | Lash main |
| Zergggy / Mina | 35187362 | same player, second hero |
| Yndio / Kelvin | 133544364 | #2 on the NA Kelvin leaderboard (`/v1/leaderboard/NAmerica/12`, 2026-09-04) with 2,151 Kelvin games; #1 Chounted (189 games, 9–21 in the sample) was tried first at 67 %. Added after every generator change above, so it is the only fully out-of-sample set |

Results, single Recommended build, 30 matches each:

| set | agreement | core items hit |
|---|---|---|
| Zergggy / Infernus | 73 % | 13 / 21 |
| Deathy / Lash | 64 % | 10 / 21 |
| Zergggy / Mina | 75 % | 13 / 20 |
| Yndio / Kelvin | 71 % | 13 / 21 |

* **Core set**: items bought in ≥ 30 % of the player's 30 sampled matches, with wins weighted 1.5× and
  losses 1×. Items under 30 % are their experiments and are excluded.
* **Agreement** = 0.7 × overlap + 0.3 × order.
  Overlap = F1 of the build's item set vs. the core set (precision × recall harmonic mean).
  Order = fraction of shared-item pairs whose order in the build matches the order of their median buy times.
* The UI shows a `core` / `not core` badge on every item, the percentage, and which core items were missed.
  It is a report card for the generator, not an input; no weight was tuned on it.

## Personalization

The user's (account `267836488`) standard-mode history gives median match length and median final net
worth (on the selected hero when ≥10 games, otherwise overall). Items whose running total exceeds that net
worth are tagged **stretch**: buy them only if the game runs long.
