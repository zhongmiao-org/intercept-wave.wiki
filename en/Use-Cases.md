English | [中文](../zh/Use-Cases)

# Use Cases

## 1) Parallel Microservices (v2.0)
Create groups for user/order/payment services, each on its own port:

```javascript
// User service (port 8888)
fetch('http://localhost:8888/api/user/info').then(r => r.json())

// Order service (port 8889)
fetch('http://localhost:8889/order-api/orders').then(r => r.json())

// Payment service (port 8890)
fetch('http://localhost:8890/pay-api/checkout').then(r => r.json())
```

## 2) Mock Specific APIs
```javascript
fetch('http://localhost:8888/api/user/info')
  .then(res => res.json())
  .then(console.log)
```
Sample mock:
```json
{
  "code": 0,
  "data": { "id": 1, "name": "Alice", "email": "alice@example.com" },
  "message": "success"
}
```

## 3) Auto Proxy for Unconfigured APIs
```javascript
// If no mock matches, the request is proxied to baseUrl
fetch('http://localhost:8888/api/posts').then(r => r.json())
```

## 4) Auth/Session Simulation
- Set “Global Cookie”: `sessionId=abc123; userId=456`
- Check “Use Global Cookie” in the specific mock; response includes `Set-Cookie`

## 5) Delay/Error Simulation
- Configure delay (ms) and status code (e.g., 404/500) to test error handling

## 6) Multi-Environment
- Create groups for dev/test/staging and switch easily

See also [[en/Advanced-Features]].

Back to [[en/Home]].
