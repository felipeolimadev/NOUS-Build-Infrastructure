# Build policy

- Never cache secrets, keystores, raw configuration cache, or signed APKs as a reusable Gradle cache.
- setup-gradle manages dependency/task cache; do not duplicate Gradle User Home with actions/cache.
- Configuration cache requires encryption and passing strict compatibility probes; use only trusted main builds.
- Cache Python/npm/Maven/Go by lockfiles only when the project uses them; Docker BuildKit optional for actual containers.
- Benchmarks distinguish uncached task outputs from cold dependencies; record medians, individual samples and runner image. No claim of cold-runner speed from same-host repetitions.
- Fast prereleases must explicitly identify unvalidated status; validated releases require exact commit, digest and gate results.
- Use the dedicated ARM64 self-hosted runners on trusted main, with the global build lock and persistent per-runner caches.

## Manual application builds and FAST ordering

Only Design-System-NOUS may trigger CI automatically on commits. Applications and NOUS-Components use `workflow_dispatch` only; upstream publication must not trigger consumer builds. For FAST, publish the exact signature-verified APK before the validation job becomes eligible. Unit tests and lint run afterwards against the same pinned source, and the validation record is attached only to the exact published digest after success. Validated/full retain their pre-publication gates. Do not dispatch builds merely to validate CI configuration changes.
