English | [中文](../zh/Welcome-Page)

# Welcome Page

Visiting the service root (e.g., `http://localhost:8888/`) returns a JSON welcome/status page showing server state, config summary, and configured mocks—useful for health checks.

## Example
With mock configs:
```json
{
  "status": "running",
  "message": "Intercept Wave Mock server is running",
  "server": { "port": 8888, "baseUrl": "http://localhost:8080", "interceptPrefix": "/api" },
  "mockApis": { "total": 3, "enabled": 2 },
  "apis": [
    {"path": "/api/user/info", "method": "GET", "enabled": true},
    {"path": "/api/posts", "method": "ALL", "enabled": true}
  ]
}
```

## Uses
- Verify the server is running
- Quickly view mock list and enabled counts
- Simple health check endpoint (returns HTTP 200)

Fields and implementation details are documented in the repository’s `WELCOME_PAGE.md`.

Back to [[en/Home]].
