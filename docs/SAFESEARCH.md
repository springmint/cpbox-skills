# SafeSearch Defaults by Endpoint

Different search endpoints use different SafeSearch defaults and supported values. This document explains the rationale.

| Endpoint        | Default   | Supported Values      | Reason |
|-----------------|-----------|------------------------|--------|
| **news-search** | `strict`  | `off`, `moderate`, `strict` | News content is often consumed in professional or general contexts; stricter default reduces inappropriate results. |
| **videos-search** | `moderate` | `off`, `moderate`, `strict` | Video platforms vary widely; moderate balances safety with discoverability (e.g., tutorials, how-tos). |
| **images-search** | `strict`  | `off`, `strict` only    | Images are highly visual; no `moderate` tier exists for the upstream provider — only off or strict. Default strict for family-safe defaults. |
| **web-search**  | `moderate` | `off`, `moderate`, `strict` | General-purpose web search; moderate is a common default for mixed content types. |
| **answers**     | `moderate` | `off`, `moderate`, `strict` | AI answers aggregate multiple sources; moderate aligns with typical chat/assistant usage. |

## Summary

- **Images**: Only `off`/`strict` (upstream constraint); default `strict`.
- **News**: Default `strict` for editorial safety.
- **Videos, Web, Answers**: Default `moderate`; all three values supported.

Override via the `safesearch` parameter when needed. Response may include `query.show_strict_warning: true` when strict filtering hid potentially relevant results.
