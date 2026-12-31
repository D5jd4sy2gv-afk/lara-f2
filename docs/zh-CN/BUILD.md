# 构建、签名与安装（中文说明）

> 原英文文档记录的参考设备为 iPhone 16e（`iPhone17,5`），系统版本为 iOS 27.0 RC（`24A435`）。文档标注的配置数据库覆盖范围为 iOS 27.0–27.2.1。该范围是项目文档声明，不等于每台设备均已完成实机验证。

## 环境要求

- macOS、Xcode 和 iOS SDK。
- 项目目标架构为 arm64e，最低部署版本为 iOS 16.0，并链接 `IOKit`。
- 如需在设备上安装签名版本，需要可用于该设备的签名团队和 Bundle Identifier。请替换工程中上游预设的 `DEVELOPMENT_TEAM`，不要直接沿用他人的团队标识。
- 首次启动需要联网，以便应用获取并缓存签名配置文件；也可以按项目原始文档预先准备缓存目录。

## 1. 未签名构建检查

在仓库根目录执行：

```bash
xcodebuild -project lara.xcodeproj -scheme lara -configuration Release -sdk iphoneos \
  -derivedDataPath /tmp/lara_dd build CODE_SIGNING_ALLOWED=NO
```

此步骤用于检查工程能否完成 iPhoneOS Release 编译。未签名构建成功不代表 IPA 可以直接安装。

## 2. 打包 IPA

```bash
rm -rf /tmp/lara_pkg && mkdir -p /tmp/lara_pkg/Payload
cp -R /tmp/lara_dd/Build/Products/Release-iphoneos/lara.app /tmp/lara_pkg/Payload/
(cd /tmp/lara_pkg && zip -qry lara-f2.ipa Payload)
shasum -a 256 /tmp/lara_pkg/lara-f2.ipa > /tmp/lara_pkg/lara-f2.ipa.sha256
```

## 3. 检查构建产物

```bash
APP=/tmp/lara_dd/Build/Products/Release-iphoneos/lara.app
plutil -p "$APP/Info.plist"
ls "$APP"/{en,zh-Hans,zh-Hant}.lproj/Localizable.strings
plutil -lint "$APP"/{en,zh-Hans,zh-Hant}.lproj/Localizable.strings
```

本地化资源使用 UTF-8 编码的 `Localizable.strings`。Xcode 会在应用包中将其编译为二进制 plist。检查时应确认三个语言资源均存在且格式有效。

## 4. 签名构建

```bash
xcodebuild -project lara.xcodeproj -scheme lara -configuration Release -sdk iphoneos \
  -derivedDataPath /tmp/lara_dd_signed -allowProvisioningUpdates build \
  DEVELOPMENT_TEAM=<YOUR_TEAM_ID> PRODUCT_BUNDLE_IDENTIFIER=<your.bundle.id> \
  CODE_SIGN_STYLE=Automatic
```

将占位符替换为你自己的签名团队 ID 和 Bundle Identifier。不要将个人签名信息提交到公开仓库。

## 安装说明

签名构建完成后，可使用 Xcode Devices and Simulators 或 Apple 提供的设备部署工具安装。安装前确认设备 UDID、签名证书、描述文件和 Bundle Identifier 匹配。

## 重要提醒

- 先备份设备数据。
- 不要在主力设备上直接测试未经验证的系统级功能。
- 未签名构建成功、静态检查通过或模拟测试通过，都不能替代目标设备上的完整验证。
- 如遇到启动异常、系统崩溃或设备重启循环，应停止继续测试并优先恢复设备。
