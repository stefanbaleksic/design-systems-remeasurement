# Deviations from the re-measurement protocol

This file records each deviation from `REMEASUREMENT_PROTOCOL.md` (tag `protocol-v1`).
Record the deviation before the run that it affects, if possible.

| Date | Section of the protocol | Deviation | Reason | Commit |
|---|---|---|---|---|
| 2026-12-17 | 12.3 | The GitHub release of `protocol-v1` was not archived by the Zenodo GitHub integration. The author deposited the archive of the tag `protocol-v1` (made with `git archive`) on Zenodo manually. DOI: 10.5281/zenodo.25338196. Published on 2026-12-17 at 17:45 UTC, before T2. SHA-256 of the archive: 18f719b90212d50f97c9c54c926c4f27b23b574c18f52ed7e59177f140bf6850. | Zenodo did not recognise a value in `.zenodo.json` and stopped the processing of the release. The file `.zenodo.json` stays unchanged in the tag. | The commit that adds this row |
| 2026-12-17 | 5 | Artefacts Dataset, T2: the clone of PatternFly failed on the author's Mac because the disk was full. PatternFly was measured again with the same script (`collect/1.3`, commit `eab93b8`) in a cloud Linux workspace (Python 3.13.18, git 2.43.0). Run `20261217T183336Z`. | The disk of the Mac was full. The failure is a pipeline error, not a change of the repository. | The commit that adds this row |
| 2026-12-17 | 5 | Design Systems Dataset, Open Icon Sets Dataset and Design System Open Fonts Dataset, T2: the runs use a cloud Linux workspace (Python 3.13.18, git 2.43.0), not the author's Mac. The scripts are at the commits in section 2. | The Mac had about 5 GB of free disk. The fonts sources alone need about 12 GB. | The commit that adds this row |
| 2026-12-17 | 5 | Design System Open Fonts Dataset, T2: `scripts/00_fetch_sources.sh` clones Lilex from `github.com/Lilex/lilex`, which no longer resolves. Before the script ran, `upstream/lilex` was cloned from `github.com/mishamyrt/Lilex`, the source that `data/sources.csv` records for T1 (commit `0ce96ae` at T1 and at T2). The script was not changed. | The repository address in the fetch script is outdated. | The commit that adds this row |
