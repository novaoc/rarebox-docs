# Backup & Transfer

Open the workspace menu → **Settings, backup & transfer**. Rarebox keeps your collection on this browser and device; there is no account to restore it from if site data is lost. A plain shelf link also only works on the original browser.

## Excel Export

Export any shelf to an Excel (.xlsx) file with two sheets:

- **Summary** — shelf name, total value, cost basis, gain/loss
- **Items** — every item with name, type, set, quantity, cost basis, current price, gain/loss

You can also export **all shelves** into a single Excel file, with one sheet per shelf plus a combined summary sheet.

## JSON Backup

Under **Backup & Restore**, choose **Export Backup → Download**. The JSON contains your shelves, saved settings, snapshots, and applicable local decks, booths, saved shops, wantlists, and trade records. Save it privately. It is not a public Booth share or an account sync.

### Restore

On the other device, choose **Import Backup → Import** and select the JSON file. This is useful for:

- Moving to a new computer or browser
- Recovering after clearing browser data
- Keeping an offline backup

## Device Transfer

Need to move your collection from your laptop to your phone (or vice versa)?

### QR Code Transfer
Open **Transfer to Device → Send** on the source and **Transfer to Device → Receive** on the target. Scan the code in Rarebox. A larger payload can animate across several frames; keep pointing at the code until all parts arrive.

### Clipboard Transfer
You can also copy the transfer text on the sending device and paste it into **Receive**. Anyone with that text or QR can read the shared data, so don’t send it to strangers or use a booth display for it.

## Collectr Import

Migrating from Collectr? Rarebox can import your Collectr CSV or XLSX export directly:

1. Go to **Settings → Import from Collectr**
2. Upload your CSV or XLSX file
3. Rarebox parses card names, sets, quantities, conditions, grading info, and cost data
4. The importer supports Japanese cards, graded slabs, and sealed products; review any unresolved matches
5. Game type is auto-detected from card names and set codes

### What Gets Imported

- Card names and set codes
- Quantities and purchase prices
- Grading company and grade (PSA, BGS, CGC)
- Condition (Near Mint, Lightly Played, etc.)
- Japanese card detection
- Variant normalization (1st Edition, Reverse Holo, etc.)

## Data Integrity

- Stale data cleanup runs automatically — deleted cards don't linger in snapshots or backups
- JSON backups include schema version information for forward compatibility
- A backup restore or Local Sync import replaces the destination’s Rarebox data. Export the destination first if it also has data you want to keep.

::: tip
Get into the habit of downloading a JSON backup periodically. IndexedDB data is durable but not invincible — a browser reset or OS reinstall will clear it.
:::
