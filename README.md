# web.blood

Zero-dependency, pure-Blood (`deps: []`, `caps: []`) helpers filling only what Blood `0.0.26`'s official packages do not provide: in-memory **BLAKE3 asset fingerprinting & ETag matching** (`web.assets`) and an opaque **`web.Secret<T>`** wrapper.

For HTML escaping, safe URLs (`html.Url.parse` / `html.Url.parse_local`), sealed `html.Html` values, entity decoding, and context-aware templates (`html.strict"..."?`), use Blood's official **`html`** package (`source: .Blood`, `caps: []`). For native HTML5 attributes (`closedby="any"`, `popover="auto"`, `commandfor="..."`), write plain HTML directly.

## Installation

```sh
blood pkg add github:calionauta/web.blood@v0.2.0 --name web
blood pkg lock
```

Or in `package.blood`:

```blood
Dep {
    name: "web"
    source: .Git { url: "https://github.com/calionauta/web.blood.git", tag: "v0.2.0" }
    caps: []
}
```

## Modules

### `web.assets` — in-memory BLAKE3 asset fingerprinting & ETag matching

- `blake3_short`, `blake3_short_str`, `etag_for`, `etag_for_str`, `matches_etag` (`*`, comma lists, `W/`).
- `fingerprint_path`, `parse_fingerprinted_path`, `immutable_headers`, `CACHE_CONTROL_IMMUTABLE`.
- `AssetManifest` — `new`, `len`, `entries`, `clone_manifest`, `register_bytes` (single BLAKE3 pass), `register_str`, `url`, `resolve` (valid hash → `is_immutable: true`; tampered hash → `.None`; canonical path → `is_immutable: false`), `rewrite_html_refs`, `rewrite_css_urls`.

### `web.Secret<T>` — opaque secret wrapper

- `Secret.new`, `Secret.expose`, `Secret.into_inner` — intentionally omits `Show` and `std.Json` so credentials cannot leak into logs or JSON responses.

## Quickstart (with Blood's official `html` package)

```blood
let manifest = web.assets.AssetManifest.new()
let css_url = manifest.register_str("/assets/app.css", "body { margin: 0; }")
let token = web.Secret.new("sk-example")
let _ = token.expose()

let link_url = html.Url.parse_local("/settings")?
let out = std.text.Builder.new()
out.push_str("<link rel=\"stylesheet\" href=\"$css_url\">")
out.push_str("<a href=\"${html.escape_attr(link_url.into_str())}\">${html.escape_text("Settings")}</a>")
out.push_str("<dialog id=\"settings\" closedby=\"any\"></dialog>")
let page = out.finish()
```

## Checks

```sh
blood check && blood test && blood lint && bandage --fail-on warn
```

## License

MIT License — see [LICENSE](LICENSE).
