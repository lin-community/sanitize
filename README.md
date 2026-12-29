# sanitize

English | [简体中文](README.zh-CN.md)

Pure-Lin whitelist HTML sanitizer built on [`lin-community/url`](https://github.com/lin-community/url) and [`lin-community/bytes`](https://github.com/lin-community/bytes).

## Features

- **Three Built-in Policies**:
  - `StrictPolicy()` — strips all tags and dangerous raw-text containers, returning escaped plain text.
  - `UgcPolicy()` — safe formatting and links for user comments, enforcing `rel="noopener noreferrer nofollow"`.
  - `RichTextPolicy()` — formatting, tables, safe images, and filtered inline CSS declarations.
- **Custom `PolicyBuilder`**: fluent API to configure allowed elements, global/per-tag attributes, URL schemes, relative URLs, raster `data:image/*` allowlist, safe CSS subset, `ForceLinkRel`, `MaxDepth`, and `MaxInputBytes`.
- **Defense-in-Depth**:
  - Removes `<script>`, `<style>`, `<iframe>`, `<object>`, `<embed>`, `<form>`, `<svg>`, `<math>`, `<noscript>`, `<template>`, and related containers with their contents.
  - Drops all `on*` event handler attributes, `srcdoc`, `xmlns`, `formaction`, HTML comments, DOCTYPE/CDATA, and processing instructions.
  - Repeatedly decodes HTML entities (including semicolon-less numeric entities and double-encoding) and strips ASCII control chars/whitespace before validating URL schemes via `url.Parse` (blocking `javascript:`, `java\tscript:`, `&#106;avascript:`, `vbscript:`, `data:text/html`, and `data:image/svg+xml`).
  - Filters `style` attributes to a strict CSS property allowlist, rejecting `url(`, `expression(`, `@import`, `behavior:`, `-moz-binding`, backslashes, and comments.
  - Balances unclosed tags in LIFO order and enforces `MAX_HTML_DEPTH = 64` and `MAX_INPUT_BYTES = 1048576` against nesting/size bombs.

## Usage

```lin
import sanitize

let clean = sanitize.SanitizeUgc("<p>Hello <a href=\"https://example.com\">world</a></p><script>alert(1)</script>")

var builder = sanitize.PolicyBuilder.New()
builder.AllowElements(["p", "strong", "a"])
builder.AllowAttrsOn("a", ["href"])
builder.ForceLinkRel("noopener noreferrer nofollow")
let policy = builder.Build()
let checked = policy.SanitizeChecked("<p><strong>Safe</strong></p>")

let sb = StringBuilder.New()
_ = policy.SanitizeInto("<p><strong>Zero-alloc reuse</strong></p>", sb)
```

## Benchmarks

Measured with official `Lin 0.22.0-rc.1` on `aarch64-macos` (`0 unsafe`, pure Lin):

```bash
lin bench --opt speed --samples 5 --time 200ms .
```

| Benchmark | Median (`0.1.1` -> `0.1.2`) | Throughput | B/op | allocs/op |
|---|---:|---:|---:|---:|
| `BenchSanitizeUgcArticle` | 7.9 µs -> **4.7 µs** (1.68x) | 30.5 MB/s | 218 B (was 1.3 KB) | 2 (was 21) |
| `BenchSanitizeUgcArticleInto` | **4.4 µs** (1.80x) | 32.6 MB/s | **0 B** | **0** |
| `BenchSanitizeRichTextTable` | 16.7 µs -> **7.2 µs** (2.32x) | 30.4 MB/s | 345 B (was 2.2 KB) | 2 (was 40) |
| `BenchSanitizeRichTextTableInto` | **7.0 µs** (2.39x) | 31.5 MB/s | **0 B** | **0** |

## License

Apache-2.0 — see [LICENSE](LICENSE).
