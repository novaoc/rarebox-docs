# Price Snapshot System

Rarebox saves collection snapshots locally. The chart uses a narrower set of
records than the stored snapshot state: it needs a dated observation tied to
the exact item being compared.

## Local storage and observation identity

`recordSnapshot` in `src/stores/portfolio.js` stores rows per shelf and UTC
recording day. A row includes the saved time, `values` for legacy/general
snapshot use, and `marketQuotes` keyed by item ID. The recording step does not
itself call a price provider. An existing cached quote keeps its observation
date; storing it on a later day doesn’t create a new observation.

General `values` may include legacy estimates or purchase-based fallbacks.
`PortfolioChart.vue` only reads exact `marketQuotes` that still match the lot,
compatible current observations with a source date, and compatible card
archive observations. It does not plot legacy aggregate values. The code in
`shelfValuation.js` checks observation identity before using a saved row.

## What the chart calculates

The chart groups observations by UTC day in `portfolioHistory.js`. Duplicate
matching prices count as one observation; conflicting same-day prices for a
holding are omitted. It compares the same holdings with current quantities
on each plotted day and exposes the coverage count. If a group can’t be
compared across a range, the chart may use a smaller comparable group, or
show a single observation or no history.

Points are connected in time order. An unobserved date stays unobserved.
No last-known or purchase price is inserted to extend a trend. Current
estimates and purchase comparisons use separate rules; see
[Price Charts & Snapshots](/guide/price-charts).

## Retention and cleanup

The store caps the local snapshot list at 1,095 recording days per shelf.
The size cap is not a promise of daily quotes or a time limit on the public
price archive. When holdings are deleted, cleanup removes orphaned item
entries. Full JSON backups include applicable snapshots.
