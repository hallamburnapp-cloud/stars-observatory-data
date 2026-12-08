# STARS Observatory — Daily Data Archive

Companion archive for [STARS Observatory](https://starsobservatory.org) ([source](https://github.com/hallamburnapp-cloud/stars-observatory)).

Every hour, a scheduled workflow in this repository checks the observatory's deployed dataset. The first time it sees a new snapshot, it attaches it to the rolling [`data-archive`](https://github.com/hallamburnapp-cloud/stars-observatory-data/releases/tag/data-archive) release as `snapshot-YYYY-MM-DD.tar.gz` and lists it in [`snapshots.csv`](snapshots.csv) with its SHA-256 checksum. The observatory refreshes once a day, but GitHub can start scheduled runs hours late, so the archive does not assume a time of day. Between 10 November and 7 December 2026 GitHub delivered only 81 of the archive's 672 hourly scheduled runs, once 26 hours apart, so a timer (`.github/workflows/archive-timer.yml`) also starts an archive run every two hours without relying on GitHub's schedule. The timer is a chain of runs: each waits two hours on the wait timer of the repository's `archive-timer` environment, during which no machine is in use, and then requests an archive run and the chain's next run.

- **Archived files are never replaced.** If a different dataset is later published under a date that is already archived, for example after a late re-run, it is kept alongside as `snapshot-YYYY-MM-DD-HHMMZ.tar.gz`, where HHMM is the time that dataset was fetched (UTC).
- **Staleness alarm.** The observatory refreshes once a day. If the live snapshot is more than 30 hours old, the archive opens an issue in this repository that @-mentions the maintainer, and each of its hourly runs fails until a fresher snapshot is live; the issue then closes itself. This also catches a day on which no refresh ran at all, which no failure alert can report. If the repository has had no commit for 50 days, the workflow adds an empty one, so that GitHub, which switches off a public repository's scheduled workflows after 60 days without activity, keeps this check running.
- **Coverage.** The archive starts on 23 September 2026. It has no file for 25 September 2026: under the earlier once-a-day schedule, that snapshot went live after the day's archive run and was replaced before the next one. It has no files for 28 to 31 October 2026: the observatory's daily refresh failed on each of those days, so no new snapshot was published, and the site kept showing the snapshot of 27 October 2026. The refresh of 1 November 2026 also failed at 06:00 UTC; that day's snapshot was fetched at 21:57 UTC, after the faults were fixed. The gap is not backfilled, because a reconstruction would not be the dataset the site showed.

## Why

STARS Observatory's OSCOLA citation identifies the software by an archived, DOI-registered release and the evidence by a **data snapshot date**. The live site refreshes daily, so without this archive a cited snapshot would become irretrievable the next morning. Each `snapshot-YYYY-MM-DD.tar.gz` preserves the exact generated dataset behind that day's figures:

- `sats.json` — the propagated object population (element sets, ownership, registration join)
- `stats.json` — catalog-wide statistics (by type, owner, registration, constellation)
- `citation.json` — the citation manifest deployed that day (version, DOIs, snapshot date)

Snapshots made before STARS Observatory v1.8.0 also contain `national_law.json`, the national space legislation join, which was withdrawn from the instrument in v1.8.0.

## Retrieving a cited snapshot

If a source cites *STARS Observatory (version 1.6.0, data snapshot 23 September 2026 …)*, download `snapshot-2026-09-23.tar.gz` from the [data-archive release](https://github.com/hallamburnapp-cloud/stars-observatory-data/releases/tag/data-archive) to obtain the dataset behind every figure shown that day. To confirm that a download is the archived original, compare its SHA-256 checksum (for example `sha256sum snapshot-2026-09-23.tar.gz`) with the `sha256` column of [`snapshots.csv`](snapshots.csv). The `sats_generated` column gives the time the dataset was fetched (UTC).

## Licence

Generated data: [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/) (attribution: Hallam Burnapp, STARS Observatory). Upstream sources retain their own terms: CelesTrak GP/SATCAT, Jonathan McDowell's GCAT (CC-BY), UNOOSA public documents.
