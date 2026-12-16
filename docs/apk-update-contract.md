# Android update distribution contract

All official APK publishing workflows use one monotonically numbered publishing workflow per Android package. The existing Orbit convention is the suite contract:

- CI versionCode = GITHUB_RUN_NUMBER * 1000 + GITHUB_RUN_ATTEMPT (run 1..2099999, attempt 1..999).
- versionName = product base version + "-ci.<run>.<attempt>". Local builds keep a local/base version; never publish local APKs.
- Do not replace/recreate the publishing workflow with a lower run-number sequence without a migration plan and verification against the highest installed/published code. Benchmarks and device-test workflows are not distribution sources. Only owner-approved active experimental branches with distinct package IDs and publishing workflows are additional distribution channels.
- Publish the exact signed APK and update.json as assets of the permanent non-draft channel prerelease (main or normalized branch name). The actual APK manifest is authoritative. Never infer versionCode for a legacy APK from its tag.
- update.json schema 1: appName, packageName, versionName, versionCode (integer), minSdk (integer), apkName, sha256 (lowercase hex), signingSha256 (lowercase hex), channel (exact branch name; "ci" only for historical main manifests), schemaVersion (1).
- Keep SHA256SUMS.txt, signing.txt and build-info.json for existing consumers; update.json is additive.
- The updater allowlists repository/package/asset and pins the unified NOUS signing certificate. Refuse downgrades, wrong signatures, wrong packages and mismatched digests. Android user approval is still required.
- Create the first channel release as a draft. On replacement, serialize publishers, reject lower versionCode and same-version different APKs, upload the APK and checksums first and update.json last, and update the exact refs/tags/<channel> pointer to the built SHA. The tag is mutable; never move a branch ref. GitHub does not provide an atomic multi-asset replacement, so clients must fail closed on inconsistent metadata and retry. Remove obsolete validation.json before replacement and bind later validation to the exact APK digest. Never publish signing secrets. Keep private repositories private; public clients cannot read private releases without an authorized authentication flow.

## Consumers

Lens, Folio, Orbit, Design System catalog, Updates and the approved Lens Next and Spatial Sample experimental channels. Hub by NOUS remains private and is not distributed by the unauthenticated updater.

The existing reusable pipelines call repository-local publication scripts; the contract is additive and does not require changing the currently pinned workflow revisions.

## Canonical APK asset names

- main: `<App>.apk` (Hub.apk, Lens.apk, Orbit.apk, Folio.apk, Updates.apk, Design-System.apk).
- Other approved distribution branches: `<App>-<branch>.apk` with each slash replaced by a hyphen (Lens-lens-next-raw-first.apk).
- No run number, attempt, commit, build type or version suffix in the published filename; those remain in the release tag, manifest and provenance. Reject ambiguous future normalized branch names; obtain explicit owner authorization before creating any branch.
- Every release checksum, update.json apkName and upload path must refer to the exact canonical asset. Keep historical releases unchanged. The updater can accept exact legacy aliases for the same active channel during migration, not create extra app entries.

## Permanent channel tags

Each authorized active distribution channel owns one rolling release. The official Artefact catalog has tag `artefact-catalog-main`, logical channel `main`, package `com.nous.catalog.artefact` and asset `Design-System.apk`. Organic Spatial channels are historical, not active. Previous numbered releases are retained as historical assets; do not create new numbered releases. The Updates client queries permanent tags directly and falls back to recognized historical CI tags only until the first permanent release is published. Version codes and signatures remain unchanged in meaning. No new branches without explicit owner approval.

## Changelog obrigatório

Cada alteração deve ter uma mensagem de commit descritiva, identificando funcionalidades, correções, melhorias e limitações reais. Agentes não devem inventar mudanças ou resultados de testes. Antes da publicação permanente, use tools/release_changelog.py para comparar o SHA do APK com o SHA da publicação anterior do mesmo canal. Na primeira publicação, identifique a lista como histórico recente, não como delta completo. Publique CHANGELOG.md na release, acrescente o mesmo texto às release notes e inclua sourceCommit, changelog e changelogSha256 em update.json (schema 1, campos aditivos). Publique o changelog antes do update.json. O Updates apresenta o texto embutido, sem download adicional. Se o histórico estiver indisponível, informe explicitamente a limitação. Não altere a visibilidade de repositórios privados. Nunca crie branches sem autorização expressa do proprietário.

## Changelog híbrido (obrigatório para agentes)

Antes de encerrar uma tarefa, acrescente ao CHANGELOG.md da branch uma linha após o marcador `<!-- NOUS-CHANGELOG-ENTRIES -->`, no formato `- [id-unico] [branch-exata] **Correções:** Descrição em português, verificável e voltada ao usuário.` Categorias: Novidades, Melhorias, Correções, Design, Desempenho, Problemas conhecidos. Use IDs únicos e permanentes; não apague nem reescreva entradas publicadas. Inclua um trailer `Changelog: id-unico` por entrada no commit que implementa a alteração; associe apenas mudanças realmente cobertas pela nota. Várias entradas usam trailers separados. O gerador compara o arquivo no SHA publicado anterior e no SHA do APK; agrupa as notas novas do canal exato e inclui todos os commits sem vínculo verificável em Outros commits. Primeira publicação sem base: sinaliza histórico recente, não delta completo. Preserve o histórico existente; não invente mudanças/testes, não inclua segredos nem dados pessoais. Nenhuma API de IA é usada no CI. Agentes e subagentes escrevem as notas durante o desenvolvimento. Não criar branches sem autorização expressa.
