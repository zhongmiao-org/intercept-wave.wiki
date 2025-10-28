[English](../en/Developer-Guide) | 中文

# 开发者指南

## 前置环境
- JDK 21+
- IntelliJ IDEA 2024.1+
- Git（Gradle 使用项目自带 wrapper）

## 获取代码
```bash
git clone https://github.com/YOUR_USERNAME/intercept-wave.git
cd intercept-wave
git remote add upstream https://github.com/zhongmiao-org/intercept-wave.git
```

## 在 IDE 中打开
- File > Open，选择 `build.gradle.kts` 作为项目打开
- 等待 Gradle 同步完成

## 运行与调试
Gradle 工具窗口：`Tasks > intellij > runIde`，或命令行：
```bash
./gradlew runIde
```

## 测试
```bash
./gradlew test            # 单元测试
./gradlew testUi          # UI 测试（如适用）
./gradlew koverXmlReport  # 覆盖率报告
```

## 项目结构（摘要）
```
src/main/kotlin/org/zhongmiao/interceptwave/
  listeners/  model/  services/  toolWindow/  ui/
src/main/resources/META-INF/plugin.xml
```

更多贡献流程与代码风格请见 [[贡献指南]]。
