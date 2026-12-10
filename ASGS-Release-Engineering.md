ASGS maintains a current operational release, a release candidate for testing, and a stable fallback. The `YYYY.1` release is the baseline for that year's Atlantic hurricane season. The `YYYY.2` release carries the season-ending operational code into winter. The winter `YYYY.2.rc-N` series tests changes for the following spring's `YYYY+1.1` release.

For operational installs, check out the exact published tag. For winter 2026–27, use [`2026.2.release-0`](https://github.com/StormSurgeLive/asgs/releases/tag/2026.2.release-0). The season-ending fallback is [`2026.1.stable`](https://github.com/StormSurgeLive/asgs/releases/tag/2026.1.stable), and the first winter preview is [`2026.2.rc-0`](https://github.com/StormSurgeLive/asgs/releases/tag/2026.2.rc-0).

## Schedule through December 2027

| When | Operational release | Candidate and support changes |
| --- | --- | --- |
| **December 2026 (published)** | `2026.2.release-0` carries forward the operational code from `2026.1.release-2`, where we ended hurricane season. | The same season-ending code becomes `2026.1.stable`. `2026.2.rc-0` takes the newer code from `master` for winter testing. |
| **January–April 2027** | Use the latest `2026.2.release-N`. Increment the suffix only when shipping a critical operational fix. | Develop on `master` and publish `2026.2.rc-1`, `-2`, and so on as there are new snapshots to test. |
| **Mid-to-late April 2027 (target)** | Freeze features, finish operator testing, and promote the accepted `2026.2.rc-N` snapshot to `2027.1.release-0`. If acceptance runs into May, use the remaining preseason window to finish before June 1. | When `2027.1.release-0` ships, the latest `2026.2.release-N` becomes `2026.2.stable`. `2026.1.stable` reaches end of life. |
| **June–November 2027** | Run the latest `2027.1.release-N`. Tag critical in-season fixes as `2027.1.release-1`, `-2`, and so on. | Develop and review fixes on `master`, then cherry-pick the needed fixes onto the operational line and verify them there. `2026.2.stable` remains the fallback. |
| **December 2027 (planned)** | Promote the final `2027.1.release-N` to `2027.2.release-0` as the winter baseline. | Designate that same season-ending code `2027.1.stable` and retire `2026.2.stable`. Cut `2027.2.rc-0` from `master` for the winter development cycle leading to `2028.1.release-0`. |

A release or stable promotion can update the `VERSION` file while keeping the tested operational code. Use a fresh tag for each published snapshot. Branches such as `master`, `stable`, and `2026.2.release` can point at different commits over time. The versioned tags identify the snapshots above.

## Version history in plain English

**What do the suffixes mean?** `release-0` is the first operational release in a series. `release-1` is its first update. `rc-0` is the first release candidate, a preview people can install and test, and `rc-1` is the next preview. A `.stable` tag marks the outgoing operational baseline that's kept as a fallback. End of life (EOL) means active support has ended and the tag remains available for reproducing old runs.

**What did we do before this cadence?** In December 2025 we published `2025.2.rc-0` with the intention of making a `2025.2` release. We kept testing through `2025.2.rc-11` in June 2026. That candidate became `2026.1.release-0` in August, with only the version stamp changed. During the testing period, `2025.1.release-1` and `2025.1.release-2` kept the older operational line going with backported fixes. [First winter candidate](https://github.com/StormSurgeLive/asgs/releases/tag/2025.2.rc-0) · [Operational backport](https://github.com/StormSurgeLive/asgs/releases/tag/2025.1.release-2) · [Promotion to 2026.1](https://github.com/StormSurgeLive/asgs/releases/tag/2026.1.release-0)

**Where were the `2026.2.rc-N` versions during hurricane season?** Work that would go into the next candidate was on `master`. The season ran on the `2026.1.release-N` line and ended at `2026.1.release-2`. The first published tag in the `2026.2.rc-N` series was `2026.2.rc-0` on December 10. It captured the newer code from `master`, including RRFS acquisition from NOMADS and PRVI26 mesh support. Later numbered RCs will record subsequent test snapshots as needed. [Season-ending release](https://github.com/StormSurgeLive/asgs/releases/tag/2026.1.release-2) · [First 2026.2 candidate](https://github.com/StormSurgeLive/asgs/releases/tag/2026.2.rc-0)

**Why are there both a `2026.2.release-0` and a `2026.2.rc-0`?** The release comes from the code operators finished the season on. The candidate includes newer changes for testing. If a fix ships in the winter release, it gets a new `release-N` tag. When the winter candidate is accepted in spring, it supplies the code for `2027.1.release-0`. [Compare the winter release and candidate](https://github.com/StormSurgeLive/asgs/compare/2026.2.release-0...2026.2.rc-0)

See the [ASGS release history](https://github.com/StormSurgeLive/asgs/releases) for release notes and the [release process in the repository](https://github.com/StormSurgeLive/asgs/blob/master/READMEs/README-release-process.txt) for the original tier definitions.
