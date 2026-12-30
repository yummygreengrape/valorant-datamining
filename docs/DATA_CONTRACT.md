# Public Data Contract

All JSON files under `data/` follow an **additive, optional-only** evolution policy:
existing keys keep their meaning and type, and new fields are added as optional.

## `data/latest_changes.json`

Summary of the most recent published change cycle for bot and webhook consumers.

| Field | Type | Description |
| --- | --- | --- |
| `extractor_version` | `integer` | Schema/extractor revision number |
| `timestamp` | `string` (ISO-8601 UTC) | Publication timestamp |
| `manifest_id` | `string \| null` | Latest primary manifest ID (16-char uppercase hex) |
| `previous_manifest_id` | `string \| null` | Previous primary manifest ID |
| `version` | `string \| null` | Version string from `valorant-api.com/v1/version` |
| `shard_changes` | `array<object>` | Shards whose `manifest_id` changed in this cycle |
| `manifest_diff_summary` | `object` | Counts and byte delta (`added`, `removed`, `modified`, `size_delta_bytes`) |
| `asset_path_changes` | `object` | Added/removed normalized `.utoc` paths (`added_count`, `removed_count`, optional `highlights`, `added`, `removed`, `truncated`) |
| `content_changes` | `object` | Per-endpoint added/removed/modified entity summaries |
| `utoc_status` | `string` | `"ok"`, `"baseline"`, `"skipped"`, `"aes_key_required"`, or `"partial_error"` |

## `data/web/meta.json`

Current state snapshot object (`extractor_version`, `updated_at`, `primary_manifest_id`, `shards`, `api_version`, `utoc_status`, `release_count`, `asset_path_baseline` with optional `codename_counts`, `content_baseline`).

## `data/web/releases.json`

Top-level object `{"extractor_version", "updated_at", "releases": [...]}` where each element in `releases` records an observed release (`manifest_id`, `first_seen_at`, `shards_first_seen`, `manifest_sha256`, `total_files`, `total_bytes`, `version`, `branch`, `engine_version`).

## `data/web/manifest-diffs.json`

Top-level object `{"extractor_version", "updated_at", "diffs": [...]}` where each element in `diffs` records a manifest-to-manifest file diff (`from_manifest_id`, `to_manifest_id`, `detected_at`, `summary`, `added`, `removed`, `modified`). File entries carry a `category`: `paks_utoc`, `paks_ucas`, `paks_pak`, `binaries`, `movies` (`.mp4`/`.webm`), `locale`, or `other`. `movies` was introduced before any diff was published, so no published entry uses another category for a movie file.

## `data/web/asset-paths.json`

Top-level object `{"extractor_version", "updated_at", "utoc_status", "baseline", "history": [...]}` containing initial baseline counts (`total_paths`, `utoc_files`, `categories`, optional `codenames`) and per-transition `added`/`removed` normalized paths (high-signal `PrimaryAsset`/`UIData`/`.umap` paths prioritized first, plus optional `highlights` summarizing added/removed codenames and primary assets; text paths only, no binary payloads).

## `data/web/content-diffs.json`

Top-level object `{"extractor_version", "updated_at", "baseline", "history": [...]}` containing initial per-endpoint entity counts and per-version UUID-level `added`, `removed`, `modified` records (with optional `displayName_ko` and `locale_only_change`) across 16 endpoints: `agents`, `weapons`, `maps`, `bundles`, `gamemodes`, `buddies`, `playercards`, `playertitles`, `sprays`, `contracts`, `seasons`, `events`, `themes`, `flex`, `gear`, `ceremonies`.

Since `extractor_version` 3, `added`, `removed`, and `modified` records and the entries in `added_skins`/`removed_skins` may carry an optional `media` object. The same records appear in `content_changes` of `data/latest_changes.json`. `media` holds HTTPS URLs reported by `valorant-api.com` (hosts `media.valorant-api.com` and `*.riotcdn.net`); this repository stores no media files, and the URLs may stop resolving.

- Entities: any of `displayIcon`, `displayIcon2`, `fullPortrait`, `bustPortrait`, `splash`, `largeArt`, `wideArt`, `smallArt`, `fullTransparentIcon`, `fullIcon`, `animationGif`, `verticalPromoImage`, `listViewIcon`, `storeFeaturedImage` (string).
- Weapon skins: any of `displayIcon`, `wallpaper`, `fullRender` (string), `chromaRenders`, `streamedVideos` (array of strings).
