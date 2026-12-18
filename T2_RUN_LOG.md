# T2 run log

Measurement T2 of the re-measurement protocol (tag `protocol-v1`, DOI 10.5281/zenodo.25338196).
All runs are on 2026-12-17 (UTC), except the repeat run of the Open Icon Sets Dataset on 2026-12-18 (section 5.1). The scripts are at the commits in section 2 of the protocol.
AI tool (protocol 5.4): Claude, model Claude Opus 5.5, started the scripts and wrote this log.
Deviations: see `DEVIATIONS.md` (rows of 2026-12-17 and 2026-12-18).

## Summary

| Dataset | Commit | Where | Status |
|---|---|---|---|
| Design System Artefacts Dataset | `eab93b8` | author's Mac; PatternFly in the cloud workspace | complete |
| Design Systems Documentation Dataset | `7301238` | author's Mac | complete |
| Design System Open Fonts Dataset | `9941f27` | cloud workspace | complete |
| Design Systems Dataset | `280ea01` | cloud workspace | data collected; build stopped at `30_component_audit.py` |
| Open Icon Sets Dataset | `ad7a0e0` | author's Mac (2026-12-18) | complete (repeat run, section 5.1); first attempts stopped at HTTP 429 |

Environments:

- Author's Mac: macOS, arm64, Python 3.15.2, git 2.50.1 (Apple Git-155).
- Cloud workspace: Linux, Python 3.13.18, git 2.43.0, fontTools 4.67.0, brotli from `requirements.txt`.

## 1. Design System Artefacts Dataset

Commands (Mac, 17:54 to 18:31 UTC):

    python3 scripts/measure/collect.py
    python3 scripts/measure/run_compare_from_evidence.py evidence/20261217T175455Z
    python3 scripts/measure/compare_runs.py evidence/20261118T112446Z evidence/20261217T175455Z

Event: the disk of the Mac became full during the clone of PatternFly (about 1.6 GB of reference images).
The run recorded PatternFly as `measured = no (clone failed)`. This is a pipeline error.
PatternFly was measured again in the cloud workspace (18:33 to 18:36 UTC):

    python3 scripts/measure/collect.py --only "PatternFly"      run 20261217T183336Z

Result: `measured = yes`. All values are equal to T1. Only the commit changed.

Results (T1 run `20261118T112446Z` against T2, with PatternFly from the re-run):

- Repositories compared: 220. Measured at T2: 213. The 7 clone failures are the same 7 repositories as at T1.
- Same commit, different value: 1 (Spark Design System, `test_files` 185 to 184).
- Commit changed and at least one value changed: 91 repositories. Changed values in all: 266.
- Note: `compare_runs.py` reports 335 values. It counts the column `latest_tag` two times (the column is
  in `MEASURE_RULES` and is added again), and it includes the failed PatternFly clone. 335 - 52 - 17 = 266.

Release draft (not published): local branch `t2-2026-12-17` on the author's Mac, commit `19bcec2`.
`evidence/20261217T-T2-release/` holds byte copies of the T2 run with PatternFly from the re-run;
`MERGED_FROM.md` lists the source run and SHA-256 of each file. `release_from_evidence.py` built
`data/artefacts.csv` from it. One test fails as expected: `test_release_summary_numbers` holds the T1
count of Storybook (86); T2 has 87. The version number, the CHANGELOG and this test are for the author.

## 2. Design Systems Documentation Dataset

Commands (Mac, the same route as T1):

    python3 scripts/collect.py --repo-source git
    python3 scripts/collect_package.py
    python3 scripts/collect_package.py --ids <89 IDs>

Event: `collect_package.py` stopped at record 211 with "No space left on device". No file was damaged.
The script was run again for the 89 remaining IDs. All 221 package files have T2 values.

Results (T1 evidence at commit `7301238` against T2):

| Field | Same | Changed | Evidence lost | Evidence gained | Both missing |
|---|---|---|---|---|---|
| docs.http_status | 186 | 13 | 1 | 0 | 97 |
| docs.final_url | 173 | 6 | 1 | 13 | 104 |
| docs.body_sha256 | 81 | 98 | 1 | 13 | 104 |
| repo.default_branch | 214 | 0 | 0 | 0 | 83 |
| repo.latest_tag | 114 | 49 | 0 | 0 | 134 |
| repo.tag_count | 134 | 87 | 0 | 0 | 76 |
| repo.spdx_licence | 184 | 0 | 0 | 0 | 113 |
| repo.pushed_at_utc | 90 | 124 | 0 | 0 | 83 |
| status | 283 | 14 | 0 | 0 | 0 |
| package root.version | 124 | 28 | 0 | 0 | 69 |

Evidence status at T2: ok 275, partial 11, failed 11 (T1: ok 263, partial 23, failed 11).
A changed `body_sha256` shows that the bytes of the page changed. It does not show that the accessibility
content changed. Many pages have dynamic content.

Draft (not published): local branch `t2-2026-12-17`, commit `29b2d73`.

## 3. Design System Open Fonts Dataset

Commands (cloud workspace, 19:29 to 19:31 UTC for the build; the sources were fetched before it):

    git clone --depth 1 https://github.com/mishamyrt/Lilex upstream/lilex     (see DEVIATIONS.md)
    sh scripts/00_fetch_sources.sh
    NPM_CACHE=<outside the repository> sh scripts/run_all.sh

Disk use of the sources: about 13 GB (original repositories 11 GB, of which IBM Plex 2.8 GB and
Monaspace 3.2 GB; Google Fonts files 2.1 GB).

Results: 2049 Google Fonts families measured, 0 errors. 143 npm packages, 0 errors, 904 declarations.
190 families from original repositories, 0 errors. Specimen URLs not 200: 94. All 23 tests pass.
Google Fonts has 2049 families at T2 and 2042 at T1: 7 new families, 0 removed. By protocol section 4,
the new families are new units. They must be left out of the analyses of the protocol.

Output: `t2_fonts_2026-12-17.tgz` (`data/`, `docs/`), SHA-256
4dd84089b259c4421901da1f32cb4612ae810ae4692e82f4ef2fd0e5539f4a63.

## 4. Design Systems Dataset (v33 to v34)

Settings changed (protocol 5.2, `REFRESH.md` step 1): in `scripts/common.py`, `CHECK_DATE` 2026-12-17,
`VERSION` v34, `PREVIOUS` v33. Nothing else was changed.

Commands (cloud workspace):

    python3 scripts/16_homepage_scan.py
    python3 scripts/06_reachability.py
    python3 scripts/18_wikidata_category.py
    sh scripts/run_all.sh
    python3 scripts/01_repo_facts.py HubSpot/canvas TDRA-ae/aegov-designsystem barnardos/design-system-core cultureamp/kaizen-design-system
    sh scripts/run_all.sh                                       (repeat, REFRESH.md step 4)

Results of the live probes: reachable 267, blocked or error 70, dead (domain does not resolve) 7,
not checked 1. After the re-collection, `05_github_candidates.py` reports no repository as not collected.

Stop: both runs of `run_all.sh` stop at `30_component_audit.py`. The script checks 15 hand-audited
component counts against the package versions of v33. Three revised packages have a new version at T2:
`@aws-amplify/ui-react` 6.15.7 to 6.15.8, `@sumup-oss/circuit-ui` 12.6.0 to 12.8.2, `@wikimedia/codex`
2.8.0 to 2.9.0. The scripts after it (build of v34, validation, release) did not run.
A change to this check is a change to a script. It needs the author's decision and a row in `DEVIATIONS.md`.

Output: `t2_main_dataset_2026-12-17.tgz` (`scripts/common.py`, `work/` without the caches named in
`REFRESH.md`, `out/`), SHA-256 0e1d7771a84a3363a98d8e66ed7f3187af34cb1847d23da4325f98990cfbbb38.
Logs: `main_t2.log`, `main_t2_repeat.log`.

## 5. Open Icon Sets Dataset

Settings changed (protocol 5.2): in `collect/common.py`, every date moves 31 days, from the collection day
2026-11-16 to 2026-12-17. The length of each window stays the same:
`COLLECTION_DAY` 2026-12-17, `CUTOFF` 2026-12-17 23:59:59 UTC, `DL30` 2026-11-17 to 2026-12-16,
`DL30_PREV` 2026-10-18 to 2026-11-16, `DL365` 2025-12-18 to 2026-12-16, `JSDELIVR_WINDOW` 2026-11-16 to 2026-12-15.
The label in the report of `7_compare.py` keeps the text "collection day 2026-11-16"; the script was not changed.

Result: `1_iconify.py` stopped with HTTP 429 (Too Many Requests) from `api.iconify.design`, first in the cloud
workspace and then on the Mac. The script retries five times with a short back-off. The limit lasted longer.
The script was not changed. The run must be repeated before 2026-12-22 with the dates moved to that day.

### 5.1 Repeat run, 2026-12-18 (author's Mac, Python 3.15.2, git 2.50.1; dataset commit `ad7a0e0`)

Settings: every date in `collect/common.py` moves one more day, to the collection day 2026-12-18:
`COLLECTION_DAY` 2026-12-18, `CUTOFF` 2026-12-18 23:59:59 UTC, `DL30` 2026-11-18 to 2026-12-17,
`DL30_PREV` 2026-10-19 to 2026-11-17, `DL365` 2025-12-19 to 2026-12-17, `JSDELIVR_WINDOW` 2026-11-17 to 2026-12-16.
Script changes, each recorded in `DEVIATIONS.md` before the run that used it:
`get_json` waits for `Retry-After` on HTTP 429 (attempt 2 still stopped: the API accepted one request per hour);
`1_iconify.py` reads `iconify_categories_n` from the package `metadata.json` (check against T1: same value for all 156 sets
whose package version did not change; file `checks/categories_pkg_vs_t1.csv`).

Run: started 2026-12-18 09:26:36 UTC, ended 10:44:28 UTC, `run_collect exit 0`. All seven steps ran.
Result: 571 rows collected (the release has 571). `7_compare.py`: 122 columns compared, 35,439 values match, 6,103 differ
(report `tests/collection_compare.md`; its heading still says "collection day 2026-11-16", the script was not changed).
The differences are not classified yet (protocol section 7).

Files (author's Mac, `~/design-systems-t2/`):

| File | SHA-256 |
|---|---|
| `t2_icons_2026-12-18.tgz` (collected.csv, work/*.json without clones, compare report, changed scripts, the three logs) | 326ada7432ad21593193772a74a3e83d18cbce1f1f57f58537095c6893cb1597 |
| `t2_icons_scripts_2026-12-18.patch` (diff of `collect/` against `ad7a0e0`) | ce066641f73855f8329921bb0c5d7fcbade0ab000061e5dd8c6484d1f34f2514 |
| `collect/work/collected.csv` | 9c96929e371701b6498ce56665a96796909d96861aea71f8f1cc6e7ffe5eac77 |
| `tests/collection_compare.md` | 5180ed47646cb1d06f5c2803b9cf135636dce8f21bc8e41c83c121980c3db829 |
| `icons_t2.log` (run log) | e5168136b9c197214cb4ddf6afb6dcd1b7c27c49d3fab1f55d7c1743eba8a87f |


## Not done

- No table of S against C and no table of a predictor against S or C was computed.
- The field `accessibility` (variable S) was not coded again. The pages with a changed `body_sha256` are the
  candidates for coding under protocol section 7.
- `analysis/out/t2_change_classification_draft.csv` (714 rows) proposes a class for each change. The author
  assigns the final class (column `author_class`).
- No new dataset version was published.
