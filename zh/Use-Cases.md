[English](../en/Use-Cases) | 中文

# 使用场景

## 1. 微服务并行开发（v2.0）
为“用户/订单/支付”等服务分别创建配置组，使用不同端口并行运行：

```javascript
// 用户服务（端口 8888）
fetch('http://localhost:8888/api/user/info').then(r => r.json())

// 订单服务（端口 8889）
fetch('http://localhost:8889/order-api/orders').then(r => r.json())

// 支付服务（端口 8890）
fetch('http://localhost:8890/pay-api/checkout').then(r => r.json())
```

## 2. Mock 特定接口
```javascript
fetch('http://localhost:8888/api/user/info')
  .then(res => res.json())
  .then(console.log)
```
示例 Mock 数据：
```json
{
  "code": 0,
  "data": { "id": 1, "name": "张三", "email": "zhangsan@example.com" },
  "message": "success"
}
```

## 3. 未配置接口自动代理
```javascript
// 未命中 Mock 时自动转发至 baseUrl
fetch('http://localhost:8888/api/posts').then(r => r.json())
```

## 4. 认证/会话模拟
- 在组内设置“全局 Cookie”：`sessionId=abc123; userId=456`
- 在该条 Mock 配置勾选“使用全局 Cookie”，响应会附带 `Set-Cookie`

## 5. 网络延迟/错误模拟
- 在 Mock 条目设置延迟（ms）与状态码（如 404/500），用于前端异常处理测试

## 6. 多环境调试
- 为 dev/test/staging 建立不同配置组，快速切换与并行联调

更多可参考 [[zh/Advanced-Features|高级功能]]。
