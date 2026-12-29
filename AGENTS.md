# Agent Instructions

This is a zero-dependency, pure-Blood package (`deps: []`, `caps: []`) providing frontend-agnostic web primitives for Blood: safe HTML/URL/Secret types (`web.safe`), BLAKE3 asset fingerprinting (`web.assets`), and Tier 0 native HTML5 attributes (`web.native`).

## Workflow & Checks

- Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
- Run `blood check`, `blood test`, `blood lint`, and `bandage --fail-on warn` after edits.
- Preserve `deps: []` and `caps: []` in `package.blood`. Do not add HTTP server or frontend framework dependencies.
- Keep `src/bench.blood` in `unloaded` so dependents do not compile benchmark code.
- Keep all code, identifiers, filenames, comments, and docs in **English**.
- Update `README.md` when public APIs change.
