# Agent Instructions

This is a zero-dependency, pure-Blood package (`deps: []`, `caps: []`) providing only the web primitives not covered by Blood `0.0.26`'s official `html` and `http` packages: in-memory BLAKE3 asset fingerprinting/ETag matching (`web.assets`) and the opaque `web.Secret<T>` wrapper.

## Workflow & Checks

- Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
- Run `blood check`, `blood test`, `blood lint`, and `bandage --fail-on warn` after edits.
- Preserve `deps: []` and `caps: []` in `package.blood`. Do not re-add HTML escapers, URL parsers, or DOM/HTML5 attribute helpers covered by Blood's official `html` package or plain HTML.
- Keep `src/bench.blood` in `unloaded` so dependents do not compile benchmark code.
- Keep all code, identifiers, filenames, comments, and docs in **English**.
- Update `README.md` when public APIs change.
