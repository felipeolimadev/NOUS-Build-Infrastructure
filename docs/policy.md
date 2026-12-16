# Build policy

- Never cache secrets, keystores, raw configuration cache, or signed APKs as a reusable Gradle cache.
- setup-gradle manages dependency/task cache; do not duplicate Gradle User Home with actions/cache.
- Configuration cache requires encryption and passing strict compatibility probes; use only trusted main builds.
- Cache Python/npm/Maven/Go by lockfiles only when the project uses them; Docker BuildKit optional for actual containers.
- Benchmarks distinguish uncached task outputs from cold dependencies; record medians, individual samples and runner image. No claim of cold-runner speed from same-host repetitions.
- Fast prereleases must explicitly identify unvalidated status; validated releases require exact commit, digest and gate results.
- GitHub-hosted runners are the default. Dedicated ARM64 self-hosted runners are explicit opt-in for authorized trusted builds, with a global build lock and isolated caches.

## FAST ordering

For FAST, publish the exact signature-verified APK before the validation job becomes eligible. Unit tests and lint run afterwards against the same pinned source, and the validation record is attached only to the exact published digest after success. Validated/full retain their pre-publication gates.

## Hosted runner optimization (2026-12-14)

- GitHub-hosted runners remain the default for these app pipelines. Production build and validation on trusted main may save their respective Gradle task caches; benchmark/probe remain read-only.
- Size the Gradle daemon heap to 2/3/4 GiB from available host RAM and cap workers at four to avoid competing with Kotlin/native compilers. Keep explicit dependency verification, signing and all release gates.
- Keep configuration cache disabled in distribution until the strict same-source probe proves compatibility and reuse with encrypted cache. Do not confuse warm same-host benchmark task time with fresh hosted-runner end-to-end release time.
- Experimental immutable Maven pins may reuse cached dependencies only after online provenance and package verification; no dynamic versions or offline fallback.

CI must verify the committed exact immutable dependency pin. Updating a consumer pin is a separate authorized reviewed change, not a build step.
