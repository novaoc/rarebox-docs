# Serverless Functions

Rarebox runs in the browser. Vercel hosts the built app and a small set of
Python functions; it does not hold a cloud copy of users’ collections.

| Endpoint | Purpose |
| --- | --- |
| `/api/og` | Generate the social link preview image. |
| `/api/op-jp-card-image` | Serve Japanese One Piece card artwork for supported lookups. It isn't a price feed. |
| `/api/pricecharting_grades` | Look up supported graded PriceCharting guide entries. |

Functions are under `api/`. The app’s `vercel.json` sets the Python runtime
and a 30-second maximum duration for those functions. Application routes
use the Vite app shell; API routes are excluded from that rewrite.

## Deck snapshots

Meta Decks reads published `/meta-decks/{game}.json` files, not an on-demand
tournament scraper. It can retain a saved copy, or show labeled examples
when a publishing source isn’t available. For the meaning of the source
and completeness labels, see [Deck Builder](/guide/deck-builder#meta-decks).
