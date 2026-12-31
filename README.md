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

## Disclaimer and license / 주의 사항

This is an unofficial project and is not endorsed by Riot Games, nor does it reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Everything here is published for studying and analyzing data structures and patch changes.

**What this repository licenses.** The compilation published here — the schema, the selection and arrangement of the records, the diff history, and the documentation in this repository — is offered under [Creative Commons Attribution-ShareAlike 4.0 International][cc-by-sa] (CC BY-SA 4.0). Credit the source with a link to the license, state whether you changed anything, and share any derivative under the same license. The full license text is in [`LICENSE`](LICENSE).

**What it does not license.** The underlying material is not this project's to relicense:

- Patch deployment metadata, RMAN manifest entries, normalized `.utoc` internal asset paths, localized names, and CDN URLs originating from Riot Games properties may remain the property of Riot Games, Inc. They are recorded here for study and analysis; no game binaries or media files are stored in this repository.
- Structured content metadata and media URLs cross-referenced from [`valorant-api.com`](https://valorant-api.com/) remain subject to their respective sources and rights holders.
- Riot Games, VALORANT, and all associated properties, trademarks, logos, and brand assets are trademarks or registered trademarks of Riot Games, Inc. or their respective owners and are not covered by CC BY-SA 4.0.

Please do not repost this work elsewhere as your own discovery.

이 저장소는 Riot Games와 무관하게 운영되는 비공식 프로젝트입니다. Riot Games의 공식 승인이나 지원을 받지 않으며, Riot Games 또는 관련 자산의 제작·관리에 공식적으로 관여하는 사람의 견해를 반영하지 않습니다. 이곳에 발행된 데이터는 데이터 구조와 패치 변화를 연구하고 분석하기 위한 용도로 제공합니다.

**이 저장소가 제공하는 라이선스.** 여기에 발행된 편집물 — 스키마, 레코드의 선택과 배열, 변경 이력, 이 저장소의 문서 — 은 [크리에이티브 커먼즈 저작자표시-동일조건변경허락 4.0 국제][cc-by-sa] (CC BY-SA 4.0)에 따라 이용할 수 있습니다. 출처와 라이선스 링크를 표시하고, 변경한 경우 그 사실을 밝히며, 2차적 저작물은 동일한 라이선스로 공유해 주세요. 라이선스 전문은 [`LICENSE`](LICENSE)에 있습니다.

**이 라이선스가 미치지 않는 부분.** 아래 자료는 이 프로젝트가 재라이선스할 수 있는 대상이 아닙니다.

- Riot Games 자산에서 비롯된 패치 배포 메타데이터, RMAN 매니페스트 항목, 정규화된 `.utoc` 내부 에셋 경로, 현지화 명칭, CDN URL의 권리는 Riot Games, Inc.에 있을 수 있습니다. 연구와 분석 목적으로 기록하며, 이 저장소에는 게임 바이너리나 미디어 파일을 보관하지 않습니다.
- [`valorant-api.com`](https://valorant-api.com/)에서 대조해 기록한 콘텐츠 메타데이터와 미디어 URL은 각 출처와 권리자의 조건을 따릅니다.
- Riot Games, VALORANT 및 관련 자산, 상표, 로고, 브랜드 자산은 Riot Games, Inc. 또는 각 권리자의 상표이거나 등록상표이며 CC BY-SA 4.0의 적용 대상이 아닙니다.

노력이 담긴 결과물이므로, 이곳의 자료를 다른 SNS나 커뮤니티에 자신이 직접 발견한 것처럼 퍼가는 일은 삼가 주세요.

[cc-by-sa]: https://creativecommons.org/licenses/by-sa/4.0/
