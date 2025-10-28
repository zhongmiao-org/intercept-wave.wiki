English | [中文](../zh/Configuration-Guide)

# Configuration Guide

## Proxy Groups (Multi-Service)
- Each group runs its own mock/proxy server on a dedicated port
- Use the “+” tab to add groups; delete or reorder with left/right arrows (keep at least one)
- Only groups with “Enabled” checked are affected by “Start All”

## Per-Group Settings
- Name: label for the tab (any language)
- Port: unique port per group (e.g., 8888, 8889)
- Intercept Prefix: path prefix to intercept (default `/api`)
- Base URL: target server for proxying (e.g., `http://localhost:8080`)
- Strip Prefix: when enabled, matching uses the path with the prefix removed
  - Example: request `/api/user` matches mock path `/user`
- Global Cookie: e.g., `sessionId=abc123; userId=456`
- Enabled: include this group in “Start All”

## Mock API Table
For each row, configure:
- Path: e.g., `/user/info` or `/api/user/info` (depends on Strip Prefix)
- Method: ALL, GET, POST, PUT, DELETE, PATCH, HEAD, OPTIONS
- Status Code: HTTP code (default 200)
- Delay (ms): network delay simulation (default 0)
- Mock Data: JSON string; “Format JSON” formats content
- Enabled: enable/disable this rule
- Use Global Cookie: add configured cookies via `Set-Cookie` in response

## Proxy Behavior
When no enabled mock rule matches:
- The request is forwarded to the Base URL (method, headers, User-Agent, body, cookies preserved)
- CORS headers are added automatically

See [[en/Path-Matching]] for matching details.

Back to [[en/Home]].
