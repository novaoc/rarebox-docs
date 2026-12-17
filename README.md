# Rarebox Docs

Documentation for [Rarebox](https://rarebox.io), the privacy-first collection and card-show app.

Covers Binder, Booth, Show day, Sets, Trade Analyzer, the current **Case Rail** design, data, and contributing. The Tactile guide remains available as a historical reference.

**Live at [docs.rarebox.io](https://docs.rarebox.io)**

Built with [VitePress](https://vitepress.dev).

## Development

```bash
npm install
npm run dev
```

Opens at http://localhost:5173

## Build

```bash
npm run build
```

Output in `docs/.vitepress/dist/`.

## Structure

```
docs/
├── index.md                    # Landing page
├── guide/                      # User-facing documentation
│   ├── overview.md             # Binder, Booth, Show day, and privacy
│   ├── getting-started.md      # First visit, adding cards, scanning, decks
│   ├── portfolios.md           # Shelves, estimated values, purchase costs
│   ├── sealed-and-graded.md    # Sealed products, graded slabs, pricing
│   ├── deck-builder.md         # Multi-TCG decks, ownership, meta decks
│   ├── price-charts.md         # Recorded prices and shelf history
│   ├── backup-and-transfer.md  # Export, backup, QR/clipboard, Collectr import
│   └── pwa.md                  # Installation, offline support
├── architecture/               # Developer documentation
│   ├── project-structure.md    # Codebase layout, key files
│   ├── data-flow.md            # Pinia → IDB, card preload, multi-TCG search
│   ├── api-integrations.md     # All 9 external APIs documented
│   ├── serverless.md           # Vercel Functions and deck snapshots
│   ├── snapshots.md            # Price snapshot system internals
│   └── components.md           # All Vue components and patterns
├── contributing/               # Contributor guides
│   ├── setup.md                # Dev environment, adding TCGs/APIs
│   ├── code-style.md           # Conventions, patterns, error handling
│   ├── pull-requests.md        # PR guidelines
│   └── rate-limits.md          # API rate limits
└── reference/                  # Technical reference
    ├── data-schema.md          # All data structures (Portfolio, Deck, Trade, etc.)
    ├── env-vars.md             # Environment variables
    └── deployment.md           # Vercel deployment, self-hosting
```

## Supported TCGs

Pokémon, Magic: The Gathering, Yu-Gi-Oh!, Disney Lorcana, One Piece, Riftbound

## License

MIT
