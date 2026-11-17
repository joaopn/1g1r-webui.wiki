User settings live in two places: `compose.yaml` (or `.env`) for anything about the container, and the web UI for everything else. The web UI saves to `/data/library.yaml`. Every default and every bound comes from `defaults.yaml` in the image, and nothing else needs editing.

## compose.yaml / .env

| Setting | Default |
|---|---|
| `ROMS` (mounted at `/roms`) | required |
| more ROM folders under `/mnt/<name>` | none |
| `PORT` | 8077 |
| `PUID` / `PGID` (owner of moved and converted files) | 1000 / 1000 |

## Web UI: Settings pages, in sidebar order

| Page | Holds |
|---|---|
| Platform DATs | each platform's DATs: download, upload, pin a version, order, on/off; Remove DATs |
| Which DATs to use? | global on/off per source (Multiplatform, Single platform tabs) |
| Romset management | one row per set: platform, target format (shared by every set of the platform), ROM extensions, naming template, hide/remove; renaming switch |
| Online lookups | Hasheous on/off (off by default) |
| Advanced | parallel scans, parallel conversions, rows per page (default 50), igir threads per scan, auto-check interval (default 1440 minutes); the effective config, read-only |

## Web UI: on the set pages

| Setting | Where |
|---|---|
| ranking criteria, region and language order | Matching & 1G1R |
| DAT order for the platform | Matching & 1G1R, DAT order menu |
| kept version override, manual matches | Matching & 1G1R table |
| delete originals of conversions | Conversion |
| console keys (boot9, seeddb) | Conversion, on 3DS sets |
| prod.keys, update Keep | Updates & DLC |
| ignore patterns and files | Ignored |
| auto-check | badge on the set header or Home card |

Per-browser view state (Simplified/Extended, Home badges, collapsed sidebar, column choices, tour finished) stays in the browser and isn't shared.

## Decisions

**No user config file.** The maintainer decided that everything a user changes is either in compose or in the UI.

**No magic numbers.** Every bound shown in the UI comes from `defaults.yaml`, and the API refuses values outside it.
