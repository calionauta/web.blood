# web.blood

Zero-dependency, pure-Blood (`deps: []`, `caps: []`) helper filling the one web-asset gap not yet shipped by Blood `0.0.30`: in-memory **BLAKE3 asset fingerprinting, HTML/CSS asset rewriters, and standalone `If-None-Match` ETag matching** (`web.assets`).

Use Blood's built-in packages for everything else:
- **HTML escaping, safe URLs, sealed `html.Html`, entities, and templates** (`html.escape_text`, `html.Url.parse_local`, `html.strict"..."?`) → Blood's official `html` package (`source: .Blood`, `caps: []`).
- **Redacted secrets & tokens** → `std.Redacted<T>` (or `std.crypto.Secret<T>` for heap-isolated, zeroized key material).
- **Native HTML5 attributes** (`closedby="any"`, `popover="auto"`, `commandfor="..."`) → plain HTML.

## Installation

```sh
blood pkg add github:calionauta/web.blood@v0.3.3 --name web
blood pkg lock
```

Or in `package.blood`:

```blood
Dep {
    name: "web"
    source: .Git { url: "https://github.com/calionauta/web.blood.git", tag: "v0.3.3" }
    caps: []
}
```

## Module: `web.assets`

- `blake3_short`, `blake3_short_str`, `etag_for`, `etag_for_str`, `matches_etag` (`*`, comma lists, `W/`).
- `fingerprint_path`, `parse_fingerprinted_path` (rejects traversal, backslashes, control bytes, and dot-prefixed segments matching Blood `0.0.27`'s `http.DotfilePolicy.Forbid`), `immutable_headers`, `CACHE_CONTROL_IMMUTABLE`.
- `AssetManifest` — `new`, `len`, `entries`, `clone_manifest`, `register_bytes` (single BLAKE3 pass), `register_str`, `url`, `resolve` (rejects dot-prefixed/unsafe paths; valid hash → `is_immutable: true`; tampered hash → `.None`; canonical path → `is_immutable: false`), `rewrite_html_refs`, `rewrite_css_urls`.

## Quickstart (with Blood's official `html` package)

```blood
let manifest = web.assets.AssetManifest.new()
let css_url = manifest.register_str("/assets/app.css", "body { margin: 0; }")

let link_url = html.Url.parse_local("/settings")?
let out = std.text.Builder.new()
out.push_str("<link rel=\"stylesheet\" href=\"$css_url\">")
out.push_str("<a href=\"${html.escape_attr(link_url.into_str())}\">${html.escape_text("Settings")}</a>")
out.push_str("<dialog id=\"settings\" closedby=\"any\"></dialog>")
let page = out.finish()
```

## Scope & Sunset Policy

`web.blood` is an intentional bridge package. It will be **archived** once `anomalyco/blood` (`pkg/http`, `pkg/html`, or a dedicated `pkg/assets`/`pkg/web` package) ships equivalent in-memory content-hashed asset manifest/fingerprinting, HTML/CSS asset URL rewriting, and standalone ETag matching.

Last checked against Blood `0.0.30` (`api-sigs.tar.gz` / `pkg.sig`):
- Criterion 1 (official `assets`, `web`, or `static` package): not present.
- Criterion 2 (in-memory BLAKE3 fingerprinting, HTML/CSS rewriters, standalone `If-None-Match`): not present (`http.open_static_file`, `http.file_etag`, and `http.check_conditions` remain disk- and `WireRequest`-coupled).

A monthly GitHub Action (`.github/workflows/upstream-sunset-check.yml`) monitors `anomalyco/blood`'s latest release `api-sigs.tar.gz` and opens an issue if potential upstream replacements appear.

## Checks

```sh
blood check && blood test && blood lint && bandage --fail-on warn
```

## License

MIT License — see [LICENSE](LICENSE).
