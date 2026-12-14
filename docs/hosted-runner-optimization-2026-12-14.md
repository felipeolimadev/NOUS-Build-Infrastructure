# Hosted-runner optimization
Baseline retrieved from completed app benchmark artifacts on December 14 (original runs December 10). The benchmark task succeeded even though the separate metrics job failed. Five same-host repetitions, not full CI delivery times.

| Project | Uncached task median | Cached task median |
|---|---:|---:|
| Folio | 38 s | 4 s |
| Orbit | 25 s | 4 s |
| Lens | 66 s | 22 s |
| Design System (previous report) | 32 s | 3 s |

Source run IDs: Folio 48572168306; Orbit 48572262137; Lens 48572175296; Design System 48571486566. Actual Folio experimental build 105.1: Gradle 168 s, build+publish 215 s, no dependency-publication wait beyond 2 s.

Changes: resource-aware daemon heap and worker count for three app pipelines; writable validation task cache on trusted main; strict configuration-cache probes retained; no signing, source pin, artifact or publishing policy changes. Immutable caller pin rollout and new-run performance validation must be tracked separately.
