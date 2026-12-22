# 本地构建 APK 指南

本分支 `docs/local-build-guide` 基于 `fix/smart-group-home-node`（commit `c18a60c`），用于说明在本地重新拉取代码后构建 APK 的步骤。本文不包含任何密钥、个人路径或内网地址；涉及凭据的地方请使用本机自己的配置。

## 1. 拉取代码

```bash
git clone -b docs/local-build-guide <fork 仓库地址> YumeBox
cd YumeBox
```

该分支包含 `fix/smart-group-home-node` 的源码和本文档。

## 2. 工具链

需要本机已安装：

- JDK 21 或更高（项目 `compileOptions` 的 source/target 为 Java 25，`build-logic` 要求 JVM 至少 21）
- Android SDK，包含 `platforms/android-37.2`（`compileSdk = 37.2`）和 `build-tools/37.0.0`
- Gradle 9.9.3（项目 `./gradlew` 会使用或下载同版本；也可用系统安装的 `gradle` 9.9.3）
- 仅当需要重新编译 native 组件时：NDK `30.0.16248370`、CMake `3.22.1`、Python 3.10+、Go、Rust nightly（见 `website/guide/build.mdx`）

设置环境变量（路径替换为本机路径）：

```bash
export JAVA_HOME=<jdk-21+ 目录>
export ANDROID_HOME=<android-sdk 目录>
```

## 3. 本机私有配置（不要提交）

- `local.properties`（已在 `.gitignore` 中）：供 `settings.gradle.kts` 和 `build-logic/src/MavenFiles.kt` 解析 GitHub Packages 上的 `io.github.YumeYucca:lucide-compose`

```properties
gpr.user=<你的 GitHub 用户名>
gpr.key=<有 read:packages 权限的 token>
```

也可以用环境变量 `GITHUB_ACTOR` / `GITHUB_TOKEN` 代替。请使用本机自己的凭据，不要写进仓库。

- 签名配置：
  - debug 构建默认使用 `~/.android/debug.keystore`；不存在时会按 Android 常规方式生成
  - release 构建需要本地 `signing.properties`（`key.alias`、`keystore.password`、`key.password`、可选 `keystore.path`，默认 `release.keystore`）和对应 keystore 文件；只在本地保存，不要提交
  - 需要不签名输出时可加 `-Pallow.unsigned=true`

## 4. 构建前准备

- native 库（被 git 忽略，不在仓库中）：`jniLibs/arm64-v8a/` 下需要

```
libcompat.so
libloader.so
libmihomocore.so
libmihomo.so
liboverride.so
libpreview.so
```

  - 重新编译：按 `website/guide/build.mdx` 同步内核源码后运行 `python3 scripts/native-build.py --core --channel Alpha`（按需替换 channel）
  - 或从已有构建目录复制这些 `.so` 到 `jniLibs/arm64-v8a/`

- geo 资源（仅 `-Pgeo.bundle=true` 构建 builtin 时需要）：`build/generated/assets/geo/` 下的 `geoip.metadb.xz`、`geosite.dat.xz`、`ASN.mmdb.xz`；默认 external 不需要

- Maven POM 缓存：打包任务会把运行时依赖的 POM 下载/收集到 `.kotlin/yumebox/maven/`（被 git 忽略）。公共依赖可自动下载；`io.github.YumeYucca:*` 的 POM 使用上面的 GitHub Packages 凭据，或复用上次构建的 `.kotlin/yumebox/maven/` 缓存

## 5. 构建命令

```bash
# 先确保 debug APK 生成，避免配置缓存引用过期的 app-debug-unsigned.apk 路径
./gradlew :app:assembleDebug --offline
./gradlew packageDebug --offline --no-configuration-cache
```

说明：

- 使用系统 gradle 时，把 `./gradlew` 换成 `gradle`
- `--offline` 仅在 Gradle 依赖缓存已齐全时使用；首次构建去掉
- `--no-configuration-cache` 避免配置缓存保留旧路径导致 `:packageDebug` 报 `Input file does not exist`
- 可选参数：
  - `-Pallow.unsigned=true`：不签名
  - `-Pgeo.bundle=true`：打包内置 geo（需上面的 geo 资源）
  - `-Pkernel.channel=<id>`：使用 `build/native/kernels/<id>/arm64-v8a/libmihomocore.so`

## 6. 输出与检查

- APK：`output_apk/debug/YumeBox-external.apk`
- 元数据：`output_apk/debug/YumeBox-external.apk.json`（variant、geo、versionCode、versionName、signed、sha256）
- 校验：`sha256sum output_apk/debug/YumeBox-external.apk`
- 打包工作区 `.kotlin/yumebox/runs/` 可能占用约 1GB，APK 约 214MB；请保证项目所在分区有 3GB 以上可用空间，不要放在容量很小的 tmpfs 目录
