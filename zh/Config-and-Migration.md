[English](../en/Config-and-Migration) | 中文

# 配置文件与迁移

## 文件位置
项目根目录：

```
.intercept-wave/
└── config.json   # 全局配置与多配置组
```

## v2.0 配置示例
```json
{
  "version": "2.0",
  "proxyGroups": [
    {
      "id": "UUID-1",
      "name": "用户服务",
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
          "mockData": "{\"code\":0,\"data\":{\"name\":\"张三\"}}",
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

## 从 v1.x 升级到 v2.0
- 旧配置会自动迁移为新的多配置组结构
- 同时在同目录生成 `config.json.backup` 作为备份
- 迁移后旧配置成为“默认配置组”，无需手动操作

更多字段说明与行为细节请参见 [[zh/Configuration-Guide|配置指南]] 与 [[zh/Path-Matching|路径匹配规则]]。
