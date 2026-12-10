# Android update distribution contract

All official APK publishing workflows use one monotonically numbered publishing workflow per Android package. The existing Orbit convention is the suite contract:

- CI versionCode = GITHUB_RUN_NUMBER * 1000 + GITHUB_RUN_ATTEMPT (run 1..2099999, attempt 1..999).
- versionName = product base version + "-ci.<run>.<attempt>". Local builds keep a local/base version; never publish local APKs.
- Do not replace/recreate the publishing workflow with a lower run-number sequence without a migration plan and verification against the highest installed/published code. Benchmarks and device-test workflows are not distribution sources. Only owner-approved active experimental branches with distinct package IDs and publishing workflows are additional distribution channels.
- Publish the exact signed APK and update.json as assets of a completed, non-draft CI prerelease tagged ci-<run>-<attempt>. The actual APK manifest is authoritative. Never infer versionCode for a legacy APK from its tag.
- update.json schema 1: appName, packageName, versionName, versionCode (integer), minSdk (integer), apkName, sha256 (lowercase hex), signingSha256 (lowercase hex), channel ("ci" for historical main manifests; exact branch for experimental channels), schemaVersion (1).
- Keep SHA256SUMS.txt, signing.txt and build-info.json for existing consumers; update.json is additive.
- The updater allowlists repository/package/asset and pins the unified NOUS signing certificate. Refuse downgrades, wrong signatures, wrong packages and mismatched digests. Android user approval is still required.
- Upload complete assets to a draft before exposing it. Never publish signing secrets. Keep private repositories private; public clients cannot read private releases without an authorized authentication flow.

## Consumers

Lens, Folio, Orbit, Design System catalog, Updates and the approved Lens Next and Spatial Sample experimental channels. Hub by NOUS remains private and is not distributed by the unauthenticated updater.

The existing reusable pipelines call repository-local publication scripts; the contract is additive and does not require changing the currently pinned workflow revisions.

## Canonical APK asset names

- main: `<App>.apk` (Hub.apk, Lens.apk, Orbit.apk, Folio.apk, Updates.apk, Design-System.apk).
- Other approved distribution branches: `<App>-<branch>.apk` with each slash replaced by a hyphen (Lens-lens-next-raw-first.apk, Design-System-experiment-organic-spatial.apk).
- No run number, attempt, commit, build type or version suffix in the published filename; those remain in the release tag, manifest and provenance. Reject ambiguous future normalized branch names; obtain explicit owner authorization before creating any branch.
- Every release checksum, update.json apkName and upload path must refer to the exact canonical asset. Keep historical releases unchanged. The updater can accept exact legacy aliases for the same active channel during migration, not create extra app entries.
