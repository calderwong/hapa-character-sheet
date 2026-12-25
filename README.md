# Hapa Character Sheet

> [!WARNING]
> **Deprecated on December 25, 2026.** This app is no longer developed. Please go to:
>
> - **[Living Resume](https://calderwong.github.io/hapa-living-resume/)**: Calder Wong's work, skills and history ([repository](https://github.com/calderwong/hapa-living-resume))
> - **[Hapa Constellations](https://calderwong.github.io/hapa-ecosystem-flowcraft/Hapa-Constellations/)**: the map of Hapa, with the current character sheet and skill tree ([repository](https://github.com/calderwong/hapa-ecosystem-flowcraft))

Hapa Character Sheet is a local-first portfolio and character-sheet app over Hapa Second Brain. It turns skills, node work, timelines, media, profile dossiers, board state, and evidence lineage into a game-style UI, CLI, loopback API, export packet, and Electron desktop shell.

This repository is public by Calder's choice. The checked-in snapshot is Calder's own Character Sheet of June 2026. It counts AI conversations and does not contain them. Raw Second Brain databases, local vaults, dependency folders, and app bundles are not part of the repo.

## What is included

- `hapa_character_sheet/`: Python runtime shared by the CLI and loopback API.
- `bin/hapa-character-sheet`: local CLI entrypoint.
- `outputs/hapa-character-sheet-prototype.html`: data-driven browser UI.
- `outputs/hapa-character-sheet-data.json` and `outputs/hapa-character-sheet-data.js`: current snapshot for local opening.
- `outputs/HAPA_CHARACTER_SHEET_*.md`: protocol, runtime, refresh, timeline, ranking, and profile-mining runbooks.
- `outputs/hapa-character-sheet.manifest.json`: Hapa node manifest.
- `outputs/hapa-character-sheet.openapi.json`: API contract draft.
- `desktop/`: Electron shell source and launch script.
- `schema/`: app-owned SQLite schema draft.
- `fixtures/`: visibility/redaction fixture.
- `work/build_character_sheet_projection.py`: projection builder for refreshing from local sources.

## Quick start

```bash
./bin/hapa-character-sheet health --deep
./bin/hapa-character-sheet capabilities
./bin/hapa-character-sheet smoke
./bin/hapa-character-sheet serve --host 127.0.0.1 --port 8794
```

Open `outputs/hapa-character-sheet-prototype.html#presentation-hero` directly in a browser, or run the Electron shell:

```bash
cd desktop
npm install
npm start
```

## Refreshing data

The current snapshot is checked in so that the sheet can be reproduced. To rebuild it from a local Second Brain database:

```bash
export HAPA_SECOND_BRAIN_DB=/path/to/hapa_second_brain.db
./bin/hapa-character-sheet refresh --from-second-brain
```

A refresh adds conversations to the snapshot. Do not commit a refreshed snapshot here.

Optional local source paths used by the builder:

- `HAPA_AVATAR_INDEX`
- `HAPA_AVATAR_DASHBOARD_LINK`
- `HAPA_ASSET_VIEWER_REGISTRY`
- `HAPA_ASSET_VIEWER_APP`
- `HAPA_SECOND_BRAIN_MEDIA_REGISTRY`

If an optional source is missing, the builder skips that enrichment and keeps the rest of the projection moving.

## Privacy boundary

- `owner` visibility may expose local paths and full private projection details.
- `public` and `agent` visibility redact local paths and limit raw history.
- Raw `.db` files, Electron `node_modules`, generated `.app` bundles, and local launchers stay out of git.
- Calder chose to publish this snapshot, without the conversations. Before publishing anybody else's sheet, export a public-only projection and leave owner-tier data out.

## GitHub/doc registration

The app is registered as `hapa-character-sheet` in the Hapa docs/catalog layer. Its Kanban project id is `hapa-app-hapa-character-sheet`, and its local API defaults to `http://127.0.0.1:8794`.

<!-- HAPA_NODE_ATLAS_DEMO:START -->
## See It In Action

<a href="https://calderwong.github.io/hapa-node-atlas/">
  <img src="https://calderwong.github.io/hapa-node-atlas/assets/atalas-hero-loop-poster.jpg" alt="Hapa Node Atlas live demo" width="360">
</a>

[Open the Hapa Node Atlas demo](https://calderwong.github.io/hapa-node-atlas/)
<!-- HAPA_NODE_ATLAS_DEMO:END -->
