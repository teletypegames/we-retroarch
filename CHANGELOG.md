# Changelog

## 2.2.0 — 2026-12-12

- Lists what the catalog gives its clients audience (WECP api 12); no status is assumed
- Metadata: site, repo and category for the catalog

## 2.1.0 — 2026-12-07

- we-core v2.1.0: reads WECP api 9 as well as api 8
- The software descriptor is `we.metadata.json` (was `metadata.json`)
- The removed platform is gone everywhere
- CI: the pipeline checks and packs with its own commands

## 2.0.0 — 2026-11-27

- we-core v2.0.0: the cartridge kind is `package` (WECP api 6)

## 1.4.1 — 2026-11-25

- we-core v1.7.1, and the release carries its source docs

## 1.4.0 — 2026-11-25

- we-core v1.7.0: a software that keeps out of the stores is not offered
- C64 runs on `vice_x64sc`, the core the WarpEngine platform and the web player use
- C64 and Plus/4: no `.prg` filter, so disk releases (`.d64`) install too

## 1.3.0 — 2026-11-22

First release from the WarpEngine catalog, as we-retroarch: a RetroArch store engine for WarpEngine catalogs.

- Updates itself from the catalog
- `playlist.icon` puts the store's icon on its playlists; the store home has its own name per engine
- The Commodore Plus/4 with the VICE `xplus4` core
- Purge and an uninstaller
- MIT licence
