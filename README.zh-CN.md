# lara-f2（简体中文说明）

**版本：** 2.0.4-terminus  
**原项目标注系统范围：** iOS 27.0–27.2.1

本文件是项目说明的简体中文版本。代码符号、系统 API、配置键、文件路径、命令和协议字段保留英文，避免影响构建与程序行为。

## 项目简介

lara-f2 是基于 lara 的 iPhone 侧载定制工具分支。项目采用远程签名配置文件描述设备与系统版本相关参数，并提供应用界面、主题与系统外观调整、文件管理及 Tweak Loader 等模块。

项目包含系统级研究组件。请仅在自己拥有或明确获准测试的设备上研究；错误操作可能导致系统不稳定或数据丢失。请先阅读仓库许可证、第三方组件声明和安全说明。

## 版本说明

2.0.4-terminus 主要围绕 MTE 设备上的 ANE 崩溃风险进行修复，并收紧不兼容路径的失败处理。详细记录见 [中文发布说明](RELEASE_NOTES_v2.0.4-terminus.zh-CN.md)。

原始发布记录称未签名 iPhoneOS Release 构建成功；同时明确指出 MTE 路径没有完成 MTE 实机验证。请勿将编译成功理解为所有设备均已验证。

## 主要模块

- **界面与设置：** SwiftUI 应用界面、设置、日志和设备信息。
- **本地化：** 英文、简体中文（`zh-Hans`）和繁体中文（`zh-Hant`）资源。
- **Tweak Loader：** 配方管理、预览及主题相关功能。
- **系统外观调整：** 主屏幕、图标、锁屏、状态栏和视觉效果相关模块。
- **构建资源：** Xcode 工程、Entitlements、脚本与 GitHub Actions 工作流。

## 语言资源

应用内已有三套本地化资源：

- `lara/en.lproj/Localizable.strings`：英文源语言。
- `lara/zh-Hans.lproj/Localizable.strings`：简体中文。
- `lara/zh-Hant.lproj/Localizable.strings`：繁体中文。

语言选择位于应用设置中。翻译界面文本时，应对照英文源字符串；不要改动 key、占位符、格式说明符或程序标识符。

## 目录结构

| 目录 / 文件 | 说明 |
|---|---|
| `lara/` | iOS 应用源码、界面、本地化资源及相关组件 |
| `TweakLoader/` | Tweak Loader Swift Package、演示程序和测试 |
| `tweaks/` | Tweak 模块源码 |
| `docs/` | 项目技术文档 |
| `Config/` | Entitlements 等构建配置 |
| `scripts/` | 辅助脚本 |
| `.github/workflows/` | GitHub Actions 工作流 |
| `OverwriteFiles/` | 界面资源覆盖文件 |
| `LICENSE` | 主项目许可证 |

## 构建

请先阅读 [中文构建说明](docs/zh-CN/BUILD.md)。构建需要 macOS、Xcode 和 iOS SDK。签名安装需要使用你自己的签名团队与 Bundle Identifier。

## 许可证与致谢

主项目及各第三方组件可能采用不同许可证。使用、修改或再分发前，请分别阅读根目录的 `LICENSE`、`PORT_NOTES.md`、各子目录中的 `LICENSE` 和 `NOTICE` 文件，并遵守对应条款。
