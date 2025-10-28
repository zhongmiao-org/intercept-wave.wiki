[English](../en/FAQ) | 中文

# 常见问题（FAQ）

## 服务启动失败？
- 检查端口是否被占用，修改配置中的端口重试

## 接口没有被 Mock？
- 确认路径完全匹配且该条 Mock 已启用
- 检查是否启用了“剥离前缀”，从而需要调整 `path`
- 参考 [[zh/Path-Matching|路径匹配规则]] 的通配与优先级

## 如何查看请求日志？
- 启动服务后，IDEA 底部 Run 工具窗口显示 “Intercept Wave Mock Server”
- 彩色实时日志包含命中 Mock/代理的信息

## 支持 HTTPS 吗？
- 当前为 HTTP，HTTPS 在规划中（见 [[zh/Roadmap|路线图]]）

## 全局 Cookie 如何工作？
- 在配置组设置 Cookie，并在具体 Mock 勾选“使用全局 Cookie”
- 响应通过 `Set-Cookie` 返回给客户端

## 修改配置后是否需要重启？
- 运行中的服务会自动停止以应用变更；必要时重新启动
