# Build policy

- Never cache secrets, keystores, raw configuration cache, or signed APKs as a reusable Gradle cache.
- setup-gradle manages dependency/task cache; do not duplicate Gradle User Home with actions/cache.
- Configuration cache requires encryption and passing strict compatibility probes; use only trusted main builds.
- Cache Python/npm/Maven/Go by lockfiles only when the project uses them; Docker BuildKit optional for actual containers.
- Benchmarks distinguish uncached task outputs from cold dependencies; record medians, individual samples and runner image. No claim of cold-runner speed from same-host repetitions.
- Fast prereleases must explicitly identify unvalidated status; validated releases require exact commit, digest and gate results.
- No external cache or self-hosted runners.
