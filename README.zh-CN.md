# sanitize

[English](README.md) | 简体中文

基于 [`lin-community/url`](https://github.com/lin-community/url) 与 [`lin-community/bytes`](https://github.com/lin-community/bytes) 构建的纯 Lin 白名单 HTML 净化库。

## 功能特性

- **三种内置策略**：
  - `StrictPolicy()` — 移除全部标签及危险容器内容，返回转义后的纯文本。
  - `UgcPolicy()` — 面向用户评论的安全格式与链接策略，强制添加 `rel="noopener noreferrer nofollow"`。
  - `RichTextPolicy()` — 支持富文本排版、表格、安全图片与受限内联 CSS 属性白名单。
- **自定义 `PolicyBuilder`**：支持链式配置允许元素、全局/按标签属性、URL 协议、相对路径、位图 `data:image/*` 开关、安全 CSS 子集、`ForceLinkRel`、`MaxDepth` 与 `MaxInputBytes`。
- **纵深防御**：
  - 丢弃 `<script>`、`<style>`、`<iframe>`、`<object>`、`<embed>`、`<form>`、`<svg>`、`<math>`、`<noscript>`、`<template>` 等危险容器及其内部内容。
  - 丢弃全部 `on*` 事件属性、`srcdoc`、`xmlns`、`formaction`、HTML 注释、DOCTYPE/CDATA 与处理指令。
  - 通过多轮 HTML 实体解码（含无分号数字实体及双重编码）并剥离 ASCII 控制字符/空白后调用 `url.Parse` 校验 URL 协议，阻断 `javascript:`、`java\tscript:`、`&#106;avascript:`、`vbscript:`、`data:text/html` 与 `data:image/svg+xml`。
  - 仅放行安全 CSS 属性子集，拒绝 `url(`、`expression(`、`@import`、`behavior:`、`-moz-binding`、反斜杠及注释。
  - 以 LIFO 顺序自动闭合未闭合标签，并强制执行 `MAX_HTML_DEPTH = 64` 与 `MAX_INPUT_BYTES = 1048576` 防护嵌套/体积炸弹。

## 使用示例

```lin
import sanitize

let clean = sanitize.SanitizeUgc("<p>你好 <a href=\"https://example.com\">世界</a></p><script>alert(1)</script>")

var builder = sanitize.PolicyBuilder.New()
builder.AllowElements(["p", "strong", "a"])
builder.AllowAttrsOn("a", ["href"])
builder.ForceLinkRel("noopener noreferrer nofollow")
let policy = builder.Build()
let checked = policy.SanitizeChecked("<p><strong>安全内容</strong></p>")

let sb = StringBuilder.New()
_ = policy.SanitizeInto("<p><strong>零分配复用</strong></p>", sb)
```

## 性能基线

在 `sanitize 0.1.4` 与官方 `Lin 0.22.0`（`aarch64-macos`，`0 unsafe` 纯 Lin）下实测：

```bash
lin bench --opt speed --samples 5 --time 200ms .
```

| 基准 | 中位数（`0.1.4`） | 吞吐量 | B/op | allocs/op |
|---|---:|---:|---:|---:|
| `BenchSanitizeUgcArticle` | **3.5 µs** | 41.0 MB/s | 216 B | 2 |
| `BenchSanitizeUgcArticleInto` | **3.2 µs** | 44.2 MB/s | **0 B** | **0** |
| `BenchSanitizeRichTextTable` | **5.2 µs** | 42.0 MB/s | 361 B | 2 |
| `BenchSanitizeRichTextTableInto` | **5.0 µs** | 44.2 MB/s | **0 B** | **0** |

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
