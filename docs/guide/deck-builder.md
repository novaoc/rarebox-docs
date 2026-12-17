# Deck Builder

The deck builder lets you create and manage competitive TCG decks alongside your collection. It supports all 6 TCGs — Pokémon, MTG, Yu-Gi-Oh!, Lorcana, One Piece, and Riftbound — and cross-references deck lists against your shelves so you can see what you own and what you still need to buy.

## Creating a Deck

1. Open the workspace menu and select **Deck builder**
2. Select a TCG from the game filter pills
3. Click **New Deck** and give it a name
4. Search for cards and add them with one click
5. Adjust quantities with the +/− controls

## Ownership Tracking

Each card in a deck shows one of three states:

- **Need** — you don't own this card in any shelf
- **Owned** — you own it but haven't marked it
- **✓ Owned** — confirmed owned

Ownership is cross-referenced against **all shelves** and only counts **raw cards** (not graded slabs — you wouldn't sleeve a PSA 10 into a deck).

## Cost Calculation

The deck builder calculates the total cost to complete the deck — the sum of market prices for all cards you still **Need**. This gives you a quick answer to "how much would it cost me to build this deck right now?"

## Completion Percentage

A progress bar shows how close you are to having every card in the deck, based on ownership status.

## Meta Decks

Meta Decks can show a dated tournament snapshot, a saved copy of one, or example lists, depending on the game and whether a published snapshot is available. Check the source, date, and list label. A core card list is not the full played deck, and example lists aren’t current tournament rankings. The app doesn’t claim a live verified tournament feed for every game.

### Importing a Meta Deck

Open a list to see the cards it actually includes, then click **Import** to copy those cards into a new deck. You can then customize it and track ownership against your collection.

## Multi-TCG Deck Support

Each deck has a `game` field that determines which TCG's cards it contains. The deck builder uses `multiSearch` to find cards across all providers, so you can search for MTG cards in an MTG deck, Yu-Gi-Oh! cards in a Yu-Gi-Oh! deck, and so on.

Card images and prices are resolved from the appropriate API for the deck's game.
