# html-sanitize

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
import html_sanitize

let clean = html_sanitize.SanitizeUgc("<p>Hello <a href=\"https://example.com\">world</a></p><script>alert(1)</script>")

var builder = html_sanitize.PolicyBuilder.New()
builder.AllowElements(["p", "strong", "a"])
builder.AllowAttrsOn("a", ["href"])
builder.ForceLinkRel("noopener noreferrer nofollow")
let policy = builder.Build()
let checked = policy.SanitizeChecked("<p><strong>Safe</strong></p>")
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
