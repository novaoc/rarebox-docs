# Price Charts & Snapshots

There are two different charts: individual **Price History** for a printing and **Value History** for the holdings on your shelf. Neither chart guarantees a resale price.

## An individual printing

Open a card’s detail to see its recorded price history, when available. Choose a finish or printing in the selector if there are multiple series. Normal, foil, special editions, and graded cards may have different coverage; don't use another printing's history as a substitute.

Rarebox uses the [public price archive](/data/rarebox-data#price-history-charts) and other compatible sources. The archive has observations as early as February 2024, but most printings start later and a print may have no series at all. The archive samples observations, rather than recording every day.

## A shelf’s value history

The dashboard and each shelf can show a dated comparison of its **current holdings using current quantities**. The same group of holdings is used at each point. The chart may cover fewer holdings than the shelf contains if there isn’t enough shared history. Check the counts and dates on the chart before comparing it with your current value.

A point needs a compatible, dated observation for every holding it represents. The line connects recorded dates; it doesn’t insert daily prices, carry the most recent price forward, or treat missing prices as zero. Conflicting observations for the same holding and date aren’t used. One comparable record is shown as an observation, not a trend. If there’s no compatible record, there’s no line to draw.

Use the time filters to focus on a recent part of the recorded series, or choose **All**. Dated records are in UTC. Buying or selling changes your current holdings; this chart is not a past inventory, trade ledger, or performance calculation.

## Current value and local snapshots

**Estimated value** uses the latest usable estimates, which can come from different dates. It need not equal the final chart point. The purchase comparison only uses holdings with both a price and a recorded cost.

Rarebox can save dated price observations locally. For example, a sealed product or graded slab may contribute history from a guide observation recorded on this device. Opening the app on a quiet day doesn’t create a new market price, and a snapshot without an exact compatible quote isn't enough to make a chart point. See the [snapshot internals](/architecture/snapshots).
