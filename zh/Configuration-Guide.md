[English](../en/Configuration-Guide) | 中文

# 配置指南

## 配置组（多服务）
- 每个配置组在独立端口上运行一个 Mock/代理服务
- 顶部“+”可新增配置组；支持删除与左右移动排序（至少保留 1 组）
- 仅勾选“启用”的配置组会被“启动所有”包含

## 组内设置
- 配置组名称：用于标签展示（可中英文）
- 端口号：每个组独立端口（如 8888、8889）
- 拦截前缀：需要拦截的路径前缀（默认 `/api`）
- 目标地址：未命中的代理转发目标（如 `http://localhost:8080`）
- 剥离前缀：启用后匹配时会去掉 `拦截前缀`
  - 例：请求 `/api/user` 匹配 Mock 路径 `/user`
- 全局 Cookie：如 `sessionId=abc123; userId=456`

## Mock 接口配置（表格）
新增行并填写：
- 路径：如 `/user/info` 或 `/api/user/info`（取决于是否剥离前缀）
- 方法：ALL、GET、POST、PUT、DELETE、PATCH、HEAD、OPTIONS
- 状态码：HTTP 响应码（默认 200）
- 延迟（毫秒）：模拟网络时延（默认 0）
- Mock 数据：JSON 字符串；支持一键“格式化 JSON”
- 启用：是否启用该条规则
- 使用全局 Cookie：响应中通过 `Set-Cookie` 返回全局 Cookie

## 代理转发
当请求路径未命中任何启用的 Mock 规则时：
- 将请求按原状转发至“目标地址”（包含方法、请求头、User-Agent、请求体、Cookie 等）
- 自动添加 CORS 响应头，便于前端跨域开发

路径匹配细节见 [[zh/Path-Matching|路径匹配规则]]。
