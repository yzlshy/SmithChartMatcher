# 史密斯圆图阻抗匹配工具 · 安卓 APK 编译指南

本工程为 **100% 纯离线安卓项目**（核心射频算法与史密斯圆图引擎已完整内嵌在 `app/src/main/assets/index.html`，无需联网即可在手机运行）。

## 方式一：用 Android Studio 本地一键打包（推荐）
1. 在电脑上安装并打开 **Android Studio**。
2. 点击 **Open**，选中解压后的 `SmithChartMatcher` 文件夹，等待 Gradle 自动同步完成。
3. 点击顶部菜单 **Build → Build Bundle(s) / APK(s) → Build APK(s)**。
4. 完成后点击右下角弹窗的 **locate**，即可在 `app/build/outputs/apk/debug/app-debug.apk` 找到安装包，传到安卓手机即可直接安装。

## 方式二：不想装 Android Studio？用 GitHub 云端免费自动打包
1. 在 GitHub 新建一个仓库，把本文件夹里的所有文件上传上去（包括 `.github/workflows/build-apk.yml`）。
2. 点开仓库顶部的 **Actions** 页面，等待约 2 分钟自动构建完成。
3. 在构建结果底部点击 **SmithChartMatcher-APK** 即可直接下载编译好的 `app-debug.apk` 安装到手机。
