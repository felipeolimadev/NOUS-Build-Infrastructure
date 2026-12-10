# Android update distribution contract

All official APK publishing workflows use one monotonically numbered publishing workflow per Android package. The existing Orbit convention is the suite contract:

- CI versionCode = GITHUB_RUN_NUMBER * 1000 + GITHUB_RUN_ATTEMPT (run 1..2099999, attempt 1..999).
- versionName = product base version + "-ci.<run>.<attempt>". Local builds keep a local/base version; never publish local APKs.
- Do not replace/recreate the publishing workflow with a lower run-number sequence without a migration plan and verification against the highest installed/published code. Other workflows (benchmarks, experimental branches, device tests) are not distribution sources.
- Publish the exact signed APK and update.json as assets of a completed, non-draft CI prerelease tagged ci-<run>-<attempt>. The actual APK manifest is authoritative. Never infer versionCode for a legacy APK from its tag.
- update.json schema 1: appName, packageName, versionName, versionCode (integer), minSdk (integer), apkName, sha256 (lowercase hex), signingSha256 (lowercase hex), channel ("ci"), schemaVersion (1).
- Keep SHA256SUMS.txt, signing.txt and build-info.json for existing consumers; update.json is additive.
- The updater allowlists repository/package/asset and pins the unified NOUS signing certificate. Refuse downgrades, wrong signatures, wrong packages and mismatched digests. Android user approval is still required.
- Upload complete assets to a draft before exposing it. Never publish signing secrets. Keep private repositories private; public clients cannot read private releases without an authorized authentication flow.

## Consumers

Lens (production), Folio, Orbit, NOUS Catalog, Updates. The private NOUS Android app uses the same metadata contract but is not distributed by the unauthenticated updater. Experimental Lens Next and spatial sample releases are independent and not eligible for this channel.

The existing reusable pipelines call repository-local publication scripts; the contract is additive and does not require changing the currently pinned workflow revisions.
