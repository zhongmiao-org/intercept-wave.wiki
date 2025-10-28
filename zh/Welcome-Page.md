[English](../en/Welcome-Page) | 中文

# 欢迎页面

访问服务根路径（如 `http://localhost:8888/`）返回欢迎页 JSON，展示服务状态、当前配置与已配置的 Mock 列表，便于健康检查与自查。

## 示例
有 Mock 配置时返回：
```json
{
  "status": "running",
  "message": "Intercept Wave Mock 服务运行中",
  "server": { "port": 8888, "baseUrl": "http://localhost:8080", "interceptPrefix": "/api" },
  "mockApis": { "total": 3, "enabled": 2 },
  "apis": [
    {"path": "/api/user/info", "method": "GET", "enabled": true},
    {"path": "/api/posts", "method": "ALL", "enabled": true}
  ]
}
```

## 用途
- 检查服务是否正常运行
- 快速查看 Mock 列表与启用情况
- 作为简单健康检查端点（返回 200）

更多字段与实现说明见仓库 `WELCOME_PAGE.md`。
