 [English](../en/Home) | 中文

# Intercept Wave 文档中心

Intercept Wave 是一款为 IntelliJ IDEA 准备的本地 HTTP 拦截与代理插件，集成了类似 Nginx/Charles 的能力：可对指定路径返回 Mock 数据，或将未配置的请求按原样代理到目标服务。v2.0 起支持多服务、多端口、标签式管理，适配微服务与多环境开发。

## 导航
- [[zh/Installation|安装]]
- [[zh/Quick-Start|快速开始]]
- [[zh/Configuration-Guide|配置指南]]
- [[zh/Path-Matching|路径匹配规则]]
- [[zh/Config-and-Migration|配置文件与迁移]]
- [[zh/Use-Cases|使用场景]]
- [[zh/Advanced-Features|高级功能]]
- [[zh/Welcome-Page|欢迎页面]]
- [[zh/FAQ|常见问题]]
- [[zh/Developer-Guide|开发者指南]]
- [[zh/Contributing|贡献指南]]
- [[zh/Changelog|更新日志]]
- [[zh/Roadmap|路线图]]

## 主要特性
- 多服务代理：标签式界面、独立端口、可同时运行多个配置组
- 智能拦截：命中返回 Mock，未命中自动代理转发（保留请求头/方法/体）
- CORS 与 Cookie：自动 CORS，支持全局 Cookie 与延迟/状态码模拟
- 配置持久化：项目级 `.intercept-wave/config.json`，自动迁移 v1 → v2
- 可视化使用：工具窗口控制启停，Run 工具窗口实时彩色日志

## 获取与安装
- JetBrains Marketplace 搜索 “Intercept Wave” 安装
- 或参考 [[zh/Installation|安装]] 获取更多方式与说明

如需英文文档，请参见仓库 `README.md`。

