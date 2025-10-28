[English](../en/Contributing) | 中文

# 贡献指南

感谢你对 Intercept Wave 的关注与贡献！

## 快速上手
1. Fork 仓库并克隆到本地
2. 在 IDEA 打开项目并完成 Gradle 同步
3. 使用 `./gradlew runIde` 启动沙箱 IDEA 调试
4. 完成修改并添加必要测试
5. 提交 PR 至上游仓库（请包含变更说明、相关 issue、截图/日志等）

## 分支与提交
- 分支命名：`feature/..`、`fix/..`、`docs/..`、`refactor/..`、`test/..`
- 提交信息：遵循约定式提交（如 `feat: ...`、`fix: ...`）

## 代码风格
- 遵循 Kotlin 编码规范，避免使用弃用 API
- 适当添加测试（单测/UI 测试）并通过 `./gradlew test`

## 报告问题 / 功能建议
- 提交 Issue 前先检索是否已存在
- 提供版本、复现步骤、期望/实际行为、截图与相关配置（脱敏）

更完整的贡献说明参见仓库 `CONTRIBUTING_zh.md`。
