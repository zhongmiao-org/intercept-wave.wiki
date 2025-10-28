English | [中文](../zh/Advanced-Features)

# Advanced Features

## Global Cookie
- Configure `sessionId=...; token=...` at the group level
- Check “Use Global Cookie” in a mock to return it via `Set-Cookie`

## CORS
Responses include:
```
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
Access-Control-Allow-Headers: Content-Type, Authorization
```

## Proxy Mode
When no mock matches:
- Forward to `baseUrl` preserving method, headers, User-Agent, body, cookies
- Combine with prefix stripping and path join

## Delay & Status Code
- Configure `delay (ms)` and `statusCode` per mock to simulate slow/failed responses

## Request Logs (IDE)
- After starting, the Run tool window shows “Intercept Wave Mock Server”
- Color logs with timestamps, method, path, mock vs. proxy
- With multiple services, logs include the group name (e.g., `[User Service] ➤ GET /api/user`)

See also [[en/Welcome-Page]] and [[en/Use-Cases]].

Back to [[en/Home]].
