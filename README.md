# NOUS Build Infrastructure

Trusted main builds use the NOUS ARM64 self-hosted runner; hosted runners are opt-in or for untrusted contexts. Reusable workflows must be called at an immutable commit SHA. See docs/policy.md.

## FAST ordering

For FAST, publish the exact signature-verified APK before the validation job becomes eligible. Unit tests and lint run afterwards against the same pinned source, and the validation record is attached only to the exact published digest after success. Validated/full retain their pre-publication gates.
