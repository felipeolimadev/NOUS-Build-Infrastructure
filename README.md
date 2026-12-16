# NOUS Build Infrastructure

GitHub-hosted runners are the default; self-hosted runners are explicit opt-in for authorized trusted builds. Reusable workflows must be called at an immutable commit SHA. See docs/policy.md.

## FAST ordering

For FAST, publish the exact signature-verified APK before the validation job becomes eligible. Unit tests and lint run afterwards against the same pinned source, and the validation record is attached only to the exact published digest after success. Validated/full retain their pre-publication gates.

[TODO oficial de infraestrutura](https://github.com/users/felipeolimadev/projects/1/views/9).
