English | [中文](../zh/Developer-Guide)

# Developer Guide

## Prerequisites
- JDK 21+
- IntelliJ IDEA 2024.1+
- Git (uses project Gradle wrapper)

## Get the Code
```bash
git clone https://github.com/YOUR_USERNAME/intercept-wave.git
cd intercept-wave
git remote add upstream https://github.com/zhongmiao-org/intercept-wave.git
```

## Open in IDE
- File > Open, select `build.gradle.kts`
- Wait for Gradle sync

## Run & Debug
Gradle tool window: `Tasks > intellij > runIde`, or:
```bash
./gradlew runIde
```

## Tests
```bash
./gradlew test            # Unit tests
./gradlew testUi          # UI tests (if applicable)
./gradlew koverXmlReport  # Coverage report
```

## Structure (Summary)
```
src/main/kotlin/org/zhongmiao/interceptwave/
  listeners/  model/  services/  toolWindow/  ui/
src/main/resources/META-INF/plugin.xml
```

See [[en/Contributing]] or repository `CONTRIBUTING.md` for full workflow and style.

Back to [[en/Home]].
