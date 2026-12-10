# NOUS Build Infrastructure

Trusted main builds use the NOUS ARM64 self-hosted runner; hosted runners are opt-in or for untrusted contexts. Reusable workflows must be called at an immutable commit SHA. See docs/policy.md.

## Manual application builds and FAST ordering

Only Design-System-NOUS may trigger CI automatically on commits. Applications and NOUS-Components use `workflow_dispatch` only; upstream publication must not trigger consumer builds. For FAST, publish the exact signature-verified APK before the validation job becomes eligible. Unit tests and lint run afterwards against the same pinned source, and the validation record is attached only to the exact published digest after success. Validated/full retain their pre-publication gates. Do not dispatch builds merely to validate CI configuration changes.
