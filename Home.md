1g1r-webui is a self-hosted web UI, run with Docker Compose, for cleaning up a ROM collection one folder at a time. Every file is first converted losslessly to its platform's target format. Files that can't be converted go to `discarded/`. What remains is identified by checksum against DATs (through igir), with Hasheous as an optional online fallback. Then one version of each game is kept (1G1R) and the others are moved to `discarded/`. Nothing is deleted by default, and every move can be undone with a click.

| Page | What it covers |
|---|---|
| [Architecture](Architecture) | The container, the tools it wraps, where data and settings live |
| [Romsets](Romsets) | Sets (one folder, one platform), Home cards and badges, Check files, auto-check, the Ignored tab |
| [Conversion](Conversion) | One target format per platform, recipes, how each conversion is proven, stopping a run |
| [Matching and 1G1R](Matching-and-1G1R) | Scan, identification order, unmatched files, grouping, ranking, apply |
| [DAT sources](DAT-sources) | Where DATs come from, per-platform order, global switches, side sets, titledb |
| [Discarded and undo](Discarded-and-undo) | The `discarded/` layout, the journal, restore, guarded deletes, crash recovery |
| [Switch](Switch) | Title IDs instead of checksums, Updates & DLC tab, prod.keys, game folders |
| [Renaming](Renaming) | The Rename tab: naming templates, the renaming switch, revert to the original name |
| [Statistics](Statistics) | DAT coverage per set, missing games, sizes, delete all discarded |
| [Settings](Settings) | Every user setting and where it lives (compose, web UI, defaults.yaml) |

## The flow, per set

```mermaid
flowchart LR
  A[Add romset] --> B[Check files]
  B --> C{Every file in<br/>target format?}
  C -- no --> D[Conversion tab:<br/>convert, or move what<br/>can't be converted to discarded/]
  D --> B
  C -- yes --> E[Scan:<br/>DATs via igir,<br/>then Hasheous]
  E --> F[Matching & 1G1R:<br/>match leftovers,<br/>pick undecided versions]
  F --> G[Apply 1G1R:<br/>discarded versions<br/>to discarded/]
  G --> H[Optional: Rename,<br/>Switch updates]
```

The maintainer's rule behind the whole design: convert to one format, discard what can't be converted, then send the rest to igir/Hasheous for 1G1R. Deleting a game that was actually unique is not acceptable, so when the app is unsure it keeps the file.
