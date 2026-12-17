# Deviations from the re-measurement protocol

This file records each deviation from `REMEASUREMENT_PROTOCOL.md` (tag `protocol-v1`).
Record the deviation before the run that it affects, if possible.

| Date | Section of the protocol | Deviation | Reason | Commit |
|---|---|---|---|---|
| 2026-12-17 | 12.3 | The GitHub release of `protocol-v1` was not archived by the Zenodo GitHub integration. The author deposited the archive of the tag `protocol-v1` (made with `git archive`) on Zenodo manually. DOI: 10.5281/zenodo.25338196. Published on 2026-12-17 at 17:45 UTC, before T2. SHA-256 of the archive: 18f719b90212d50f97c9c54c926c4f27b23b574c18f52ed7e59177f140bf6850. | Zenodo did not recognise a value in `.zenodo.json` and stopped the processing of the release. The file `.zenodo.json` stays unchanged in the tag. | The commit that adds this row |
