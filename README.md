# lara-f2 2.0.4-terminus（中文说明）

> 本仓库中文说明对应上传的 `lara-f2-2.0.4-terminus.zip`。项目包含 iOS 调整工具、TweakLoader、构建脚本、配置资源和开发文档。请先阅读原项目许可证与安全声明，再决定是否构建或运行。

## 项目简介

lara-f2 是一个面向侧载 iPhone 的系统定制工具分支。此版本围绕配置文件驱动的设备适配与内核读写后端进行调整。设备相关参数由签名配置文件提供，应用会验证签名与数据完整性，并缓存已验证的配置。

## 版本信息

- 版本：2.0.4-terminus
- 目标系统：项目文档标注 iOS 27.0–27.2.1
- 版本重点：修复 MTE 设备上 ANE 相关崩溃风险，并收紧不兼容路径的处理策略。
- 构建状态：上传版本说明记录了未签名 iPhoneOS 构建成功；这不代表所有设备均已完成实机验证。

## 中文界面

项目压缩包已包含简体中文和繁体中文本地化资源：

- `lara/zh-Hans.lproj/Localizable.strings`：简体中文
- `lara/zh-Hant.lproj/Localizable.strings`：繁体中文
- `lara/en.lproj/Localizable.strings`：英文源字符串

如需检查界面翻译，请优先对照英文源字符串与简体中文资源。不要翻译或改动代码标识符、系统 API、文件路径、配置键、命令、URL、签名值和协议字段。

## 目录概览

| 路径 | 内容 |
|---|---|
| `lara/` | iOS 应用源代码、界面、本地化和内核读写相关组件 |
| `TweakLoader/` | Tweak 加载器及其 Swift Package、示例和测试 |
| `tweaks/` | 调整模块源码 |
| `docs/` | 技术说明、构建说明与接口文档 |
| `Config/` | Entitlements 配置 |
| `scripts/`、`ipabuild.sh` | 构建脚本 |
| `.github/workflows/` | GitHub Actions 工作流 |
| `OverwriteFiles/` | 系统界面资源覆盖文件 |

## 构建

请先查看：

- [构建说明](docs/BUILD.md)
- [TweakLoader 说明](docs/TWEAK_LOADER.md)
- [自动偏移量说明](docs/AUTO_OFFSETS.md)

构建环境、签名方式和设备支持范围以项目文档及实际构建结果为准。不要将未签名构建成功理解为可直接安装或适用于所有设备。

## 安全与使用边界

此项目涉及系统级定制与内核读写研究。仅应在自己拥有或明确获准测试的设备上进行研究。错误的配置或操作可能造成系统不稳定、数据丢失或设备无法正常启动。请提前备份，并遵守适用法律、平台条款和各依赖项目许可证。

## 许可证与致谢

请查看仓库内的 `LICENSE`、第三方组件许可证及各目录中的 NOTICE 文件。不同子组件可能采用不同许可证，使用或分发前应分别核对。
