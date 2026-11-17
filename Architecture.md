One Docker container serves the web UI and the API on port 8077. The user mounts their ROM folder (and any other disks) and a `data/` folder. Everything else is in the image.

```mermaid
flowchart TB
  subgraph Browser
    UI[React UI<br/>Vite, TanStack Query, Tailwind]
  end
  subgraph Container
    API[FastAPI backend<br/>src/g1r]
    DB[(SQLite<br/>/data/state.db)]
    LIB[/library.yaml<br/>user choices/]
    DEF[/defaults.yaml<br/>every constant/]
    subgraph Tools
      IGIR[igir]
      CHD[chdman]
      DOL[dolphin-tool]
      SZ[7-Zip]
      RET[Retool clone lists]
      PY[pyctr: 3DS decrypt]
    end
  end
  ROMS[(/roms and /mnt/*<br/>user's ROM folders)]
  HAS[(Hasheous<br/>optional)]
  DATS[(DAT downloads:<br/>libretro mirror, redump.info,<br/>FBNeo, TOSEC, titledb)]
  UI <--> API
  API --> DB
  API --> LIB
  API --> DEF
  API --> Tools
  Tools <--> ROMS
  API --> HAS
  API --> DATS
```

## What the app wraps

| Tool | Used for |
|---|---|
| igir | checksum matching against DATs; reads archives and CHDs. Shown live in the Matching box as a terminal render |
| chdman (MAME) | CD/DVD to CHD, and the round-trip check |
| dolphin-tool | GameCube/Wii to RVZ, and its verify |
| 7-Zip | listing and unpacking archives |
| Retool clone lists | which DAT entries are versions of one game |
| pyctr | 3DS decryption with the user's own keys |
| Hasheous | optional online lookup for files no DAT knows |

`docker run --rm <image> tool-versions` prints the versions in an image.

## Where things live

| Place | Holds | Who changes it |
|---|---|---|
| `compose.yaml` / `.env` | ROM mounts, port, PUID/PGID | the user |
| `/data/library.yaml` | sets, DAT choices, ranking, targets, every web UI setting | the web UI |
| `/data/state.db` | scans, file cache, identities, journal, notifications, caches | the app |
| `/data/dats/`, `/data/cache/` | DAT files, igir's per-folder cache | the app |
| keys folder in `/data` | boot9, seeddb, prod.keys uploaded in the UI | the web UI |
| `defaults.yaml` (in the image) | every number, list and text the code uses | code changes only |

## Decisions

**Standalone, not a RomM add-on.** It runs on its own and only needs to be pointed at the ROM folders. The Rename tab and Switch game folders exist so that tools reading the library afterwards (RomM and other frontends) find names and layouts they understand.

**No hardcoded magic numbers.** Every constant (timeouts, column widths, page sizes, region lists) is in `defaults.yaml`. A test fails if source code contains a number other than 0 or 1.

**User settings live only in compose or the web UI.** There is no config file for the user to edit. Console keys are uploaded in the UI, so nothing needs mounting except the ROMs.

**igir does the identifying.** igir keeps a per-folder cache across runs with different DATs, so repeated scans don't re-hash. The app computes a hash itself only when no source already has it: to compare duplicates, for Hasheous, and for header-stripped checks.

**Runs are journaled.** Every file operation is recorded in the database before it happens, so a crash or restart can finish or roll back cleanly (see [Discarded and undo](Discarded-and-undo)).

**Concurrency.** Scans run in parallel up to a limit set in Advanced. Conversions run one at a time across sets (each checks free space assuming no other conversion is writing), with parallel workers inside a run. Other runs (apply, restore, set-aside) run one per set.
