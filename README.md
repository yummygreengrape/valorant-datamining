# VALORANT Datamining Public Data

Automated, read-only JSON snapshots tracking VALORANT public patch deployment metadata, RMAN manifest file diffs, `.utoc` internal asset path diffs, and public content API diffs.

## Published Files

- `data/latest_changes.json` — Delta summary from the most recent detected change (used by downstream alert consumers).
- `data/web/meta.json` — Latest observed manifest ID, shard rollout status, engine/version metadata, and collector health flags.
- `data/web/releases.json` — Chronological release timeline and per-shard first-seen timestamps.
- `data/web/manifest-diffs.json` — File-level and chunk-level manifest diff history.
- `data/web/asset-paths.json` — Normalized `.utoc` internal asset path diff history (text paths only; no game binaries or media assets).
- `data/web/content-diffs.json` — Structured entity diff history cross-referenced from `valorant-api.com`.

See `docs/DATA_CONTRACT.md` for field definitions and compatibility guarantees.

## Legal Disclaimer

This project is not endorsed by Riot Games and does not reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games and all associated properties are trademarks or registered trademarks of Riot Games, Inc.
