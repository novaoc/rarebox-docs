# Price Snapshot System

Rarebox saves collection snapshots locally. Shelf **Value History** can show
one of two separate series: **Recorded prices** for exact items or older
**Saved shelf estimates**. Neither series adds values to unobserved dates.

## Local storage and observation identity

`recordSnapshot` in `src/stores/portfolio.js` stores rows per shelf and UTC
recording day. A row includes the time it was saved, `values` keyed by item ID,
and `marketQuotes` for exact dated quotes. The recording step does not itself
call a price provider. Saving a cached exact quote later preserves the
provider's observation date.

`PortfolioChart.vue` builds **Recorded prices** from exact matching card
archive observations, sealed-product archive observations, and compatible
saved or current quotes with known dates. `shelfValuation.js` checks item
identity, including game, language, and variant or grade when relevant. There
is no newly sourced slab history; graded items rely on compatible dated
guide records.

The separate **Saved shelf estimates** series uses item-level `values` from
local snapshots. Older records could include purchase-cost fallbacks. A
legacy zero is not treated as a known estimate unless the snapshot format
explicitly records estimates. These values are never mixed into the
recorded-price series.

## Sealed archive

Static files under `/sealed-history/` hold positive USD guide observations
from previously published Rarebox sealed-index snapshots. The initial archive
uses 58 source dates, not 58 consecutive days of prices for each SKU. Each
observation uses the source's recorded date, not the Git commit date.
The guide comes from TCGplayer Market Price or Listed Median via TCGCSV;
it is not a transaction record. Missing, zero, or conflicting source
values are not made into archive prices.

The browser fetches the file for a game and language, then looks up the
exact TCGplayer product ID locally. A shelf ID, item name, quantity, or
SKU is not included in that request. The Japanese One Piece partition
contains previously published guides only; it isn't a live feed.

## What the chart calculates

`portfolioHistory.js` filters each candidate series to the selected UTC
calendar window before choosing a comparable group. Recent windows end
today; **All** keeps older recorded dates. The selected line uses the same
holdings and current quantities for all points. It may use a subset if a
whole shelf doesn’t share dates. The UI exposes which source was used,
how many holdings were counted, and how many dates they share.

A recorded and a saved series are considered separately for each range.
The chart favors a usable trend over a single observation, then takes
coverage into account. A single observation is shown without a line.
Conflicting same-day observations for a holding are omitted, and dates
without observations stay empty. Current estimates and purchase
comparisons use separate rules; see [Price Charts & Snapshots](/guide/price-charts).

## Retention and cleanup

The store caps the local snapshot list at 1,095 recording days per shelf.
The size cap is not a promise of daily quotes or a time limit on the public
price archive. When holdings are deleted, cleanup removes orphaned item
entries. Full JSON backups include applicable snapshots.
