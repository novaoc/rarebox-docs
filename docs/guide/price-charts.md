# Price Charts & Snapshots

There are two different charts: individual **Price History** for a printing and **Value History** for the holdings on your shelf. Neither chart guarantees a resale price.

## An individual printing

Open a card’s detail to see its recorded price history, when available. Choose a finish or printing in the selector if there are multiple series. Normal, foil, special editions, and graded cards may have different coverage; don't use another printing's history as a substitute.

Rarebox uses the [public price archive](/data/rarebox-data#price-history-charts) and other compatible sources. The archive has observations as early as February 2024, but most printings start later and a print may have no series at all. The archive samples observations, rather than recording every day.

## A shelf’s value history

**Value History** uses your current quantities for the same holdings at each point. Select a shelf or **All shelves** in Binder. Each time range is checked separately for holdings with shared dates, so switching ranges can change which holdings are included. The chart shows the holding count and the dates it covers. It’s not a record of what you owned on those dates or of your realized profit or loss.

**7D** means the seven UTC calendar dates ending today, not the seven days before the last price. The other recent ranges also end today. Choose **All** to see older observations. If there’s just one dated observation, Rarebox shows the amount and date without drawing a trend.

### What the chart labels mean

- **Recorded prices** uses compatible, dated guides for exact items. Each plotted point needs a recorded price for every holding represented in that line. Conflicting prices for the same holding on the same UTC day aren’t used.
- **Saved shelf estimates** is a separate view Rarebox can use when older local snapshots provide a better comparison. Those estimates may include prices you paid, not just market guides. Rarebox doesn’t splice them into the recorded-price line or use them as evidence of a historical market price.

In either view, the line connects only the dates with usable records. It doesn’t make up daily prices, carry a quote into a missing day, or count a missing price as zero.

### Sealed products and graded slabs

A sealed product can add dated USD guide history to a shelf when its exact product ID, game, and language match archived Rarebox sealed-index records. The archive was built from previously published snapshots. Not every product has a record on every date, and a record isn’t a completed sale or a live quote.

There’s no new historical archive for graded slabs. An exact, dated grade-specific guide saved by Rarebox can still contribute recorded prices. The normal card's history isn’t used for a slab.

## Current value and local snapshots

**Estimated value** uses the latest usable estimates, which can come from different dates and need not equal the final chart point. **Recorded purchase cost** includes holdings with a saved cost, even if they don’t have an estimate. **Estimated gain or loss** compares only holdings with both. See [how shelf totals work](/guide/portfolios#read-value-and-purchase-cost).

Rarebox can save dated observations and shelf estimates locally. Opening the app doesn’t create a new market quote. See the [snapshot internals](/architecture/snapshots).
