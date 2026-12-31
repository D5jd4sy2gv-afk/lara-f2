# 系统与相机偏好设置调整

此分支在现有仅处理数据的 VFS/SBX 接口之上，增加了由偏好设置驱动的调整项页面。它们不会使用 RemoteCall 或内核写入；而是编辑 SpringBoard 和 Camera 应用读取的相同偏好设置 plist。

## 新增内容

### 系统调整（`Tweaks → System → System Tweaks`）

一个可搜索、可折叠的 SpringBoard 和系统偏好设置开关列表，按以下类别分组：主屏幕、锁定屏幕、电源、状态栏、通知、显示、Safari、剪贴板、辅助功能、手势、AirDrop、书写方向、日期与时间、Spotlight、开发者、功能标志和实验性功能。

主要功能：

- SpringBoard 动效和布局：停止快速操作标题截断，并允许 iOS 26 及以上版本中的所有应用进行有限窗口大小调整（动画专用开关位于下方的 Animation Tweaks 中）。
- 锁定屏幕和电源：隐藏返回应用面包屑提示、隐藏锁定屏幕通知、充电时保持屏幕常亮、停用自动调暗、隐藏充电横幅和低电量提醒。
- 状态栏和通知：以数字显示 RSSI、单击打开控制中心、在状态栏显示 build number、抑制“无 SIM 卡”提醒、允许屏幕共享期间显示通知。
- 系统行为：Safari 标签页数量不受限制、Safari 自动深色模式、停用通用剪贴板、播报/提示粘贴操作、隐藏轻点背面确认横幅、增强音乐触感反馈、抬起唤醒触感反馈、AirDrop“所有人”模式、强制 RTL/LTR 书写方向、系统时间显示秒数。
- 功能标志：`CornerPocket` 会覆盖 SpringBoard 在启动时缓存的功能标志 plist（需要新的 Spotlight UI，并且需要重启）。
- 实验性功能组：隐藏的 Dynamic Island 键、隐藏内部应用、硬件按钮水滴效果，以及 `SBForceButterfly`。

### 动画调整（`Tweaks → User Interface → Animation Tweaks`）

- **UI animation speed（UI 动画速度）**滑块：将 `UIAnimationDragCoefficient` 写入 `com.apple.UIKit.plist`（数值越低速度越快；1.00 为原生值；0.58/0.68 是较合适的快速值），并在 `/private/var/preferences/FeatureFlags/Domain/UIKit.plist` 中启用 `UIPreferences` 标志。UIKit 和功能标志会在启动时缓存，因此界面会将此项标记为需要重启。
- **Reduce Motion（减弱动态效果）**（`com.apple.Accessibility` 中的 `ReduceMotionEnabled`），用于全系统减少动态效果。
- **System Animations（系统动画）**：与动画有关的 SpringBoard 开关（跳过解锁图标飞入动画、停用 App 切换器快照、停用视差效果、停用页面圆点视差效果、冻结时钟图标的秒针）。

### Flag Flipper（`Tweaks → System → Flag Flipper`）

用于编辑 `/private/var/preferences/FeatureFlags/Domain/*.plist` 的通用编辑器：列出发现的每个 domain 文件及其标志，将每个覆盖项切换为 `{ Enabled = true/false }`，并允许为尚不存在的标志输入自定义 domain 和标志名称。每个发生更改的标志都会在写入前备份；**Restore Changed Flags（恢复已更改的标志）**会恢复并删除快照。功能标志会在启动时缓存，因此每次写入都会提示需要重启。

### Solarium 安全停用（`Tweaks → SpringBoard → Liquid Glass`）

一种较温和的 iOS 27 停用方式，避免使用已知会破坏控制中心及其他界面的激进键 `com.apple.SwiftUI.DisableSolarium`。它会启用 `UISolariumForceFallback` 和 `SolariumForceFallback`，移除镜面高光、外部折射、透明玻璃阴影、搜索阴影、玻璃按钮和锁定屏幕玻璃效果，并清除 `DisableSolarium`，以保持 UI 可用。**Undo Safe Mode Keys（撤销安全模式键）**会移除安全模式键；**Reset Tweaks（重置调整项）**会恢复保存的 GlobalPreferences plist 原件。应用后请执行 respring。

### 功能标志（`Tweaks → System → System Tweaks → Feature Flags`）

- **CornerPocket**：将 `CornerPocket = { Enabled = true }` 写入 `/private/var/preferences/FeatureFlags/Domain/SpringBoard.plist`，与 @itspdfu 分享的 iOS 27 覆盖路径一致。该标志还需要新的 Spotlight UI，并且会在启动时缓存，因此需要重启。
- **UIKit/UIPreferences**：会随动画速度覆盖项自动启用（将 `UIPreferences = { Enabled = true }` 写入 `/private/var/preferences/FeatureFlags/Domain/UIKit.plist`）。

### 相机调整（`Tweaks → Apps → Camera Tweaks`）

隐藏的相机偏好设置分为取景器、拍摄、视频和高级四组：实时直方图、长焦变焦画中画、取景器专业指示器、始终显示快门/白平衡/光圈/对焦读数、方向辅助线、单次拍摄自拍计时器、保留所有设置、夜间星芒抑制、C2PA 来源信息、前后摄像头双录、视频静音、备用相机布局，以及个人摄影师（iOS 27，受设备条件限制）。

### Liquid Glass 新增项（`Tweaks → SpringBoard → Liquid Glass`）

补充了缺失的 iOS 26/27 玻璃效果开关（透明玻璃投影、搜索栏阴影、玻璃按钮、锁定屏幕玻璃效果、磨砂灰色 UIKit 回退、开发者退出覆盖、硬件检查以及所有镜面高光）。恢复操作现在会真正将保存的 GlobalPreferences plist 写回磁盘；此前它只替换了内存中的字典。

## 存储和安全模型

`lara/views/tweaks/systemtweaks/PreferenceStore.swift` 中的 `PreferenceStore`：

1. 解析 `/private/var/mobile/Library/Preferences/` 下的实时偏好设置文件；如果存在旧路径，则回退到 `/var/Managed Preferences/mobile/`。
2. 在首次写入前，将每个被更改键的原始值（包括“原本不存在”）保存到 `Documents/LaraPreferenceBackups/<domain>.plist`。恢复时会将这些原始值写回并删除快照。
3. 在读取前和写入后，通过 `_CFPreferencesFlushCachesForIdentifier`（使用 `dlsym` 查找；如果不可用则降级为空操作）刷新 `cfprefsd`，避免缓存偏好设置覆盖直接磁盘编辑。
4. 通过 `laramgr.lara_overwritefile` 写入，优先使用 SBX，并仅在安全的回退情况下使用 VFS。对于仅使用 VFS 的写入，会将二进制 plist 填充到与原文件完全相同的大小，并使用保留的 `laraPrefsPadding` 字符串；VFS 写入器会将尾部字节清零，否则可能破坏二进制 plist 的尾部结构。如果新 plist 无法容纳，写入会失败，并提示需要 Sandbox escape，而不是截断文件。
5. 读回 plist，并在报告成功前验证每个已更改/已移除的键；随后发送 domain 的 Darwin 重新加载通知（Accessibility 和 Sharing），并建议对面向 SpringBoard 的 domain 执行 respring。

SpringBoard 键会同时写入 `.GlobalPreferences` 和 `com.apple.springboard`（镜像），因为根据 iOS build 的不同，绑定的 SpringBoard defaults 可能从任一 domain 读取。如果主要 domain 写入成功，但 SpringBoard 镜像写入失败，则会报告警告，而不是失败。

功能标志覆盖项使用 `/private/var/preferences/FeatureFlags/Domain/` 下的独立路径（`SpringBoard.plist` 和 `UIKit.plist`），绕过 cfprefsd，并将 UI 结果标记为需要重启，而不是提供 respring 选项。Flag Flipper 会在 `Documents/LaraPreferenceBackups/FeatureFlags/` 下为每个键保存自己的备份，并通过读回文件验证每次切换。`UIAnimationDragCoefficient` 覆盖项也会写入现有的 `com.apple.UIKit.plist` 路径（如果存在 Managed Preferences 则使用该路径，否则使用 Library/Preferences）；TrollStore UI 速度工具历来会将该设置存储在此处。

### 已知限制

- 这些键属于私有偏好设置。特定 iOS build 或设备可能会忽略它们；部分键仅限内部版本（在 UI 中标记）。
- 仅使用 VFS 写入时无法扩大偏好设置 plist；请先运行 Sandbox escape。
- 某些更改需要 respring、强制退出目标应用（Camera/Safari），或完整重启后才会生效。
- 相机功能受设备条件限制：开关只会请求启用该功能；是否支持硬件由 Camera 应用决定。

## 同期完成的现有调整项修复

- `SpringboardColorManager.revertFiles` 不再在第一个文件成功后抛出异常；`applyColor` 现在会应用多文件类型中的每个文件，而不是只处理第一个。
- `SpringBoardView` 现在会通过 `MaterialKit.framework/Assets.car` 和内置的 `HomeBarAssets.car` 真正隐藏和恢复 Home Bar。
- `OTAView` 文本现在描述 VFS 写入器，而不是已移除的 launchd RemoteCall 路径。

## 偏好设置键来源致谢

键名称和 domain 来源于 [leminlimez/Nugget](https://github.com/leminlimez/Nugget) 以及 GPL-3.0 项目 [Facet](https://github.com/huami1314/Facet) / [Samae](https://github.com/Mikasa-san/Samae) 的目录。`CornerPocket` 的 FeatureFlags/Domain 路径和 plist 结构来自 @itspdfu 关于 iOS 27 的说明（在 X 上转载）；`UIAnimationDragCoefficient` / `UIKit/UIPreferences` 机制来自 TrollStore/Tapsmith 和 SBTweaker 的说明。SwiftUI 页面、存储层、填充/验证逻辑以及 lara 集成是为本项目编写的。
