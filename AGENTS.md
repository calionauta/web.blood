# Agent Instructions

This is a zero-dependency, pure-Blood package (`deps: []`, `caps: []`) providing only `web.assets`: in-memory BLAKE3 asset fingerprinting, HTML/CSS asset rewriters, and standalone `If-None-Match` ETag matching.

## Workflow & Checks

- Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
- Run `blood check`, `blood test`, `blood lint`, and `bandage --fail-on warn` after edits.
- Preserve `deps: []` and `caps: []` in `package.blood`.
- Never re-add HTML escapers, URL parsers, or DOM/HTML5 attribute helpers (use Blood's official `html` package or plain HTML).
- Never re-add secret/redaction wrappers (use `std.Redacted<T>` or `std.crypto.Secret<T>`).
- Keep `src/bench.blood` in `unloaded` so dependents do not compile benchmark code.
- Keep all code, identifiers, filenames, comments, and docs in **English**.
- Update `README.md` when public APIs change.

## Upstream Sunset Check (Run on Every Toolchain Bump)

Whenever `toolchain` in `workspace.blood` is bumped:

1. Inspect the new Blood release's `share/skill/pkg.sig` (or `blood guide packages` / `api-sigs.tar.gz`) for:
   - **Criterion 1:** a new official package named `assets`, `web`, or `static`.
   - **Criterion 2:** in-memory content-hashed asset manifest/fingerprinting, HTML/CSS asset URL rewriting, and standalone `If-None-Match` ETag matching in `pkg/http` or `pkg/html`.
2. If upstream Blood covers `web.assets`, stop expanding `web.blood` and flag the maintainer to migrate consumers and archive the repository.
