# How the Build Generator Works


`src/generator/` is a deterministic, pure function of (hero assets, item catalog, aggregate analytics). It never reads per-player
data; `npm run verify` greps the module for any Zergggy reference and checks two runs give identical output.

One build is produced per hero (`stats.ts` → `ARCHETYPES` holds the single **Recommended build**). Its
stat multipliers are neutral (1.0) and it has no slot bias: hero fit comes from the kit term, the slot mix
from what the population buys. The archetype table is kept so a second build can be added later.

## Scoring function

For each candidate item *i* (shopable, cost > 0, relative usage ≥ 3 %):

```
score(i) = 1.0 · sqrt(pop)            pop     = matches_i / matches of the hero's most-bought item
         + 1.0 · winLift               winLift = (shrunkWR_i − heroMeanWR) × 10 × pop
         + 0.2 · eff / max(eff)        eff     = Σ_stat |value| · UNIT_VALUE[stat] · archetypeMult[stat] / cost
         + 0.2 · kit / max(kit)        kit     = Σ_stat |value| · UNIT_VALUE[stat] · kitMult[stat]       / cost
         + 0.1 · [is active item]
         , × slotBias[archetype][slot]
         + 0.5 · synergy               synergy = mean pair win-lift (×10) with items already chosen (permutation-stats)
```

* `shrunkWR = (wins + K·mean) / (matches + K)` with `K = max(200, 5 % of the top item's matches)`
  (Bayesian shrinkage; rare items regress to the hero mean instead of dominating on noisy win rates).
  The lift is then multiplied by `pop`: shrinkage handles small samples, not selection bias. An item
  bought in 5 % of games is bought in games that are already going well, and that bias does not shrink
  with more matches, so its win rate is only trusted in proportion to how widely it is bought.
* `UNIT_VALUE` (souls per stat unit, `stats.ts`) converts stat lines from the assets `properties` into a
  soul-equivalent so value-per-soul is comparable across tiers. Values are hand-set from tier-1 item prices.
* `kitMult` (`kit.ts`) comes from the hero assets: number of ability properties that scale with
  `ETechPower`/`ETechDuration`, bullet/weapon keywords in ability text, and `standard_level_up_upgrades`
  (bullet-damage vs tech-power growth). Infernus has a documented override: spirit ×1.6, spirit % ×1.5,
  fire rate ×1.5, ability duration ×1.4, bullet/ability lifesteal ×1.3, cooldown ×1.2, move speed ×1.2 —
  Afterburn is a bullet-applied burn scaling with spirit, so fire rate and spirit both feed it, and burn
  duration items extend Afterburn/Napalm.
* Game phase: each item's `avg_buy_time_s` for the hero (from item-stats) drives buy order and the
  early (<10 min) / mid (<22 min) / late grouping. Tier / soul-investment thresholds: at least 3 tier-1 and
  3 tier-2 items are forced in, at most 5 items per slot type, at most 3 active items, 14 final items
  (minimum 12). An item and the item it upgrades into may both be picked, as in the in-game shop: the
  component is listed first, the upgrade shares its slot and pays only the cost difference (`paidCost`).
  Each component can be upgraded once; at most 4 such upgrade steps are added on top of the 14.
* Selection is greedy: repeatedly take the highest-scoring admissible item (ties → lower item id), then sort
  the chosen set by average buy time (ties → cost, id) and accumulate the running soul total.

## Ability order

From `ability-order-stats`: sequences restricted to the hero's 4 signature abilities, scored by
`shrunkWR × ln(1 + matches)`; the top sequence is used . Each entry is decoded as
`unlock` (first appearance) then `T1/T2/T3` upgrade tiers. Names and icons come from the abilities asset.
