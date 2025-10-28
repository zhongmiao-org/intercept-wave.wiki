[English](../en/Advanced-Features) | 中文

# 高级功能

## 全局 Cookie
- 在配置组中设置 `sessionId=...; token=...`
- 在具体 Mock 条目勾选“使用全局 Cookie”后，响应通过 `Set-Cookie` 返回

## CORS 支持
Mock/代理响应自动添加：
```
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
Access-Control-Allow-Headers: Content-Type, Authorization
```

## 代理模式
当未命中 Mock 时：
- 按原样转发至 `baseUrl`（保留方法、请求头、User-Agent、请求体、Cookie）
- 支持前缀剥离与路径拼接

## 延迟与状态码
- 在 Mock 条目设置 `delay(ms)` 与 `statusCode`，模拟慢网与异常

## 请求日志（IDE 内）
- 启动服务后，IDEA 底部 Run 工具窗口出现 “Intercept Wave Mock Server”
- 实时彩色日志包含时间戳、方法、路径、命中 Mock/代理等
- 多服务日志中会标注配置组名（如 `[用户服务] ➤ GET /api/user`）

更多可参考 [[zh/Welcome-Page|欢迎页面]] 与 [[zh/Use-Cases|使用场景]]。
