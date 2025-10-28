English | [中文](../zh/Path-Matching)

# Path Matching (Wildcards)

You can use wildcards in mock API `path`. `stripPrefix` and `interceptPrefix` behavior remains the same.

## Wildcards
- Single-segment `*`: matches one path segment (no slash)
  - Example: `/a/b/*` matches `/a/b/123`, not `/a/b/123/456`
- Multi-segment `**`: matches multiple segments (can include slashes)
  - Example: `/a/b/**` matches `/a/b/123` and `/a/b/123/456`
- Middle-segment wildcard: `*` allowed in the middle
  - Example: `/order/*/submit` matches `/order/123/submit`

## Priority (high → low)
- Exact path
- Fewer wildcards
- More specific method (non-ALL)
- Longer pattern (more specific)

## Notes
- Matching applies to the path only (query string ignored)
- `/a/b/**` does not match `/a/b` itself; add an exact `/a/b` if needed
- With “Strip Prefix” enabled, write `path` using the stripped path

Back to [[en/Home]].
