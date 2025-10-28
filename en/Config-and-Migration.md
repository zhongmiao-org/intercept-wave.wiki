English | [中文](../zh/Config-and-Migration)

# Config Files & Migration

## Location
Project root:

```
.intercept-wave/
└── config.json   # Root config with multiple proxy groups
```

## v2.0 Example
```json
{
  "version": "2.0",
  "proxyGroups": [
    {
      "id": "UUID-1",
      "name": "User Service",
      "port": 8888,
      "interceptPrefix": "/api",
      "baseUrl": "http://localhost:8080",
      "stripPrefix": true,
      "globalCookie": "sessionId=abc123",
      "enabled": true,
      "mockApis": [
        {
          "path": "/user/info",
          "enabled": true,
          "mockData": "{\"code\":0,\"data\":{\"name\":\"Alice\"}}",
          "method": "GET",
          "statusCode": 200,
          "useCookie": true,
          "delay": 0
        }
      ]
    }
  ]
}
```

## Upgrade from v1.x to v2.0
- Old configs are auto-migrated to the new multi-group structure
- A `config.json.backup` is created in the same folder
- The migrated configuration becomes the “Default Group”; no manual action needed

See [[en/Configuration-Guide]] and [[en/Path-Matching]] for details.

Back to [[en/Home]].
