# web.blood

Zero-dependency, pure-Blood (`deps: []`, `caps: []`) web primitives extracted from [`datastar.blood`](https://github.com/calionauta/datastar.blood) so any Blood web app can use them without pulling in a frontend SDK.

No DOM tree builder is included — compose HTML directly into `std.text.Builder` with `web.safe.esc_html`.

## Installation

```sh
blood pkg add github:calionauta/web.blood@v0.1.0 --name web
blood pkg lock
```

Or in `package.blood`:

```blood
Dep {
    name: "web"
    source: .Git { url: "https://github.com/calionauta/web.blood.git", tag: "v0.1.0" }
    caps: []
}
```

## Modules

### `web.safe` — context-aware escaping & sealed wrappers

- `esc_html(s)` — clean fast-path escaper (`& < > " '` → `&#39;`).
- `esc_attr_val(s)` — double-quoted attribute value escaper (`& " < >`).
- `escape_script_json(json)` — escapes `<`, `>`, `&`, `U+2028`, `U+2029` for inline `<script>` embedding.
- `SafeHtml` — `empty`, `escaped`, `raw_trusted`, `join`, `as_str`, `into_str`.
- `SafeUrl` — `parse`, `local`, `or_fallback`, `as_str` (rejects `javascript:`, `vbscript:`, `data:`, `//`, `/\`, leading `\`, and control bytes).
- `is_safe_url`, `is_safe_data_image_url`, `extract_url_scheme`, `is_local_path`, `is_safe_attr_name`, `is_url_attr`.
- `Secret<T>` — intentionally omits `Show` and `std.Json` so credentials cannot leak into logs or JSON responses.

### `web.assets` — BLAKE3 asset fingerprinting & rewriters

- `blake3_short`, `blake3_short_str`, `etag_for`, `etag_for_str`, `matches_etag` (`*`, comma lists, `W/`).
- `fingerprint_path`, `parse_fingerprinted_path`, `immutable_headers`, `CACHE_CONTROL_IMMUTABLE`.
- `AssetManifest` — `new`, `len`, `entries`, `clone_manifest`, `register_bytes` (single BLAKE3 pass), `register_str`, `url`, `resolve` (valid hash → `is_immutable: true`; tampered hash → `.None`; canonical path → `is_immutable: false`), `rewrite_html_refs`, `rewrite_css_urls`.

### `web.native` — Tier 0 native HTML5 attributes

- `ElementId` — bare DOM ID validator (`parse`, `as_str`).
- `popover_attr(.Auto | .Manual | .Hint)` and `popover_target_attrs(id, .Toggle | .Show | .Hide)`.
- `command_attrs(id, .ShowModal | .Close | .TogglePopover | .ShowPopover | .HidePopover)`.
- `dialog_closedby_attr(.Any | .CloseRequest | .None)`.
- `details_group_attr(group)`.

## Quickstart

```blood
let manifest = web.assets.AssetManifest.new()
let css_url = manifest.register_str("/assets/app.css", "body { margin: 0; }")

let modal_id = web.native.ElementId.parse("settings")?
let link_url = web.safe.SafeUrl.local("/settings")?

let html = std.text.Builder.new()
html.push_str("<link rel=\"stylesheet\" href=\"${css_url}\">")
html.push_str("<a href=\"${web.safe.esc_attr_val(link_url.as_str())}\">${web.safe.esc_html("Settings")}</a>")
html.push_str("<button ${web.native.command_attrs(modal_id, .ShowModal)}>Open</button>")
let page = html.finish()
```

## Checks

```sh
blood check && blood test && blood lint && bandage --fail-on warn
```

## License

MIT License — see [LICENSE](LICENSE).
