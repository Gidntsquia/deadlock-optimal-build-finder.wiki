# Screen Reader


`src/brawl/recognise.ts` is pure pixel code shared by the browser and the fixture test. On a 2560×1440 draft screen the three card icons
are centred at (712, 855), (1280, 527) and (1848, 855), 185 px square; other sizes scale linearly. Each
icon is located by searching ±24 px and four scales around its anchor, box-filtered to 24×24 and compared by
normalised cross-correlation (per channel, the tier-numeral corner masked) against `brawl-icons.json`, which
holds every non-disabled item icon flattened on the card colour (`npm run icon-index`). The tier numeral
(I–V) is read by counting dark strokes in the icon's top-right corner, which also separates items that share
an icon file (Spirit Armor / Spirit Resilience). "RARE!" is teal text above the icon and "ENHANCED" a blue box
under the name; both are detected by colour fraction in their region. A card counts as present when its icon
scores ≥ 0.75, or ≥ 0.45 with a readable numeral; the scoreboard screenshots read as no cards.

The same capture also reads the labels: "ROUND n" above the timer and "CHOICE n OF 3" under the title are
thresholded on their text colour, cropped to the digit's bounding box, resampled onto an 8×12 grid and matched
against digit templates taken from the screenshots (round 5 is hand-drawn: no screenshot of it yet; an unreadable
digit leaves the tab's own counter alone). The eight portraits in the top bar are matched, with a circular mask,
against each hero's card art cropped to the head (`brawl-icons.json` carries those too). The player's own
portrait is the one drawn as a square-topped tile rather than a circle (`readSelfSlot`: two full-height vertical
edges about a portrait apart, with the tile fill differing from the bar background beside it); the capture
switches the app to that hero, so the advisor works for whichever hero is being played without picking it by hand.
While the "round starting" banner is up every slot is a tile, so such frames are skipped. The side holding the
player's hero is the player's team and the other four are the enemies. A hovered portrait (teal highlight)
reads as unknown, so the enemy list fills in over a few frames. 96/99 labels on the 9 screen fixtures.

```
npm run brawl:see -- --fixtures            # 27 labelled card crops from 9 screenshots: item, tier, rare, enhanced
npm run brawl:see -- --screens             # 9 screen fixtures: round, choice and the eight hero portraits
npm run brawl:see -- screenshots/x.png     # name the three cards of a full screenshot
npm run brawl:see -- --save-fixture s7 screenshots/brawl/s7.png "Mystic Regeneration,Extended Magazine,Spirit Strike"
```

Fixture accuracy is 27/27 (target ≥ 95 %); `npm run verify` runs the fixture check. The screenshots
themselves stay out of git, only the card crops under `scripts/fixtures/brawl-cards/` are committed.

## Reading your picks

buttons remain as a fallback. An empty slot with a background line through it can look like a dark streaky
icon, so an item that was never offered in this game needs a near-perfect match (≥ 0.85) while offered or owned
items need ≥ 0.6. Nothing is sent to the game; only pixels are read.

**Phone display** (for exclusive fullscreen, where no overlay can show). The Brawl tab's **Phone display**
button shows a QR code and an 8-letter code. Scan the QR code with the phone, or open `phone.html` on the site
and type the code. The phone then shows the ranked cards, the re-roll verdict and the "Took X" line, updated

## Speed

Recogniser speed: icon matching is coarse-to-fine, the nominal window is scored against all 173 icons and the
position / scale search runs on the top 12 only; hero portraits shortlist from five windows. Same 27/27 cards and
87/90 labels as the exhaustive search, at about a fifth of the time.
