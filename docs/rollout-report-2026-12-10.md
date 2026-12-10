# NOUS Build Pipeline V2 — rollout report (2026-12-10)

## Scope
GitHub-hosted runners only. No remote external cache, Maven proxy, VPS or self-hosted runner.

## Deployed
- Private reusable preflight, app workflows (Folio, Lens, Orbit), library benchmarks, optional Docker workflow and optional JVM shard workflow.
- Immutable reference pins in callers; separate sync, build, validation, publish and metrics jobs; private prereleases with artifact digest, signed APK and validation status.
- Manual profiles: fast, validated, full (instrumentation APK compilation only), benchmark, probe. Fast publishes before source validation and attaches validation.json only after the parallel source checks pass.
- Exact published Design System lock verification; no forced dependency refresh; publication dispatch verified to reach consumer workflow runs.
- Design System library publish avoids repeated lint/unit checks in the main catalog job; device test workflow compiles instrumentation APK once and reuses it across the matrix.
- Public NOUS Components uses local copies of non-sensitive workflows (cannot call private reusable workflows).
- NOUS Android retains its migration guard and manual trigger; no APK benchmark until the source is portable and remote package migration is complete.
- Configuration-cache encryption secret wired into setup-gradle. Production configuration cache remains disabled pending strict compatibility tests. Native SDK and ccache options are opt-in; no measured gain yet.

## Measured controlled library benchmarks
Five repetitions per scenario, same source per project, generated build outputs cleaned outside measured interval; dependencies and daemon may be warm. Not end-to-end CI times.

| Project | No task cache samples (s) | Build cache samples (s) | Build + configuration cache samples (s) |
|---|---|---|---|
| Design System | 95,45,32,30,28 | 4,4,3,3,3 | 3,2,2,2,2 |
| Components | 40,16,12,10,10 | 3,2,2,2,2 | 1,1,1,1,1 |

Medians: Design System 32 / 3 / 2 s; Components 12 / 2 / 1 s.
Source: https://github.com/felipeolimadev/Design-System-NOUS/actions/runs/48571486566 and https://github.com/felipeolimadev/NOUS-Components/actions/runs/48572452117.

## Application benchmarks
- Folio: https://github.com/felipeolimadev/Folio-by-NOUS/actions/runs/48572168306
- Lens: https://github.com/felipeolimadev/Lens-by-NOUS/actions/runs/48572175296
- Orbit: https://github.com/felipeolimadev/Orbit-by-NOUS/actions/runs/48572262137

In progress at time of report. Do not infer final app speedups from library benchmarks.

## Remaining acceptance
- Confirm all consumer release jobs and retry-only publication. Latest Orbit and Lens publication jobs failed; GitHub log blob unavailable during inspection; build jobs succeeded.
- Verify consumer lockfiles after dispatch; rapid rollout commits cancelled earlier notifications; notification rerun requested.
- Validate device matrix and compare baseline captures after instrumentation refactoring.
- Run strict configuration-cache probes for complete production task graphs; activate only where safe.
- Measure optional NDK and C++ caches before activation; evaluate Git LFS and additional package cache only when used and beneficial. Historical-duration test balancing and adaptive heap/worker tuning remain follow-up work.
- Collect controlled fresh-runner cold/warm dependency-cache metrics, end-to-end time to APK, and total runner minutes. No benchmark currently measures cold downloads in isolation.
