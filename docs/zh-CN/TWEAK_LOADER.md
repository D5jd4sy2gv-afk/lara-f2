# Tweak Loader（调整项加载器）

即使处于离线状态，也可以在 **Tweaks（调整项）** 列表顶部打开 **Tweak Loader**。展开已停用的调整项，可以在 Home 预览中查看其效果。收起该行即可退出预览；也可以启用调整项并调整控件，以更新实时草稿预览。使用 **+** 创建配方，或导入 JSON 文件、图标选项 plist 或主题文件夹。轻点某一行可编辑、重置或导出其设置。

新配方默认处于停用状态。已启用的配方按列表顺序生效；对于每项设置，最后一个配方的值优先。

## 对 lara 的影响

打开加载器只会预览已保存的配置，不会触碰设备。所有配方开关、滑块、导入、创建、重置、移除以及 SnowBoard 标签页编辑，都只会修改草稿和实时预览。存在尚未应用的更改时，底部会出现 **Apply Changes / Revert（应用更改 / 还原）** 栏，供你将更改提交到宿主，或放弃更改并恢复到已保存配置。

使用 **…** 菜单（或 **Host Controls（宿主控制）**）可在编辑前选择 **Apply saved（应用已保存配置）**，或选择 **Reapply（重新应用）**，强制重新同步已保存配置。

**Host（宿主）** 按钮会打开 **Host Controls**。打开 Lara 的第一个标签页（扳手图标），并在此初始化 SpringBoard RemoteCall，然后再应用设备效果。设备更改会先等待现有 Lara 辅助程序在工作线程上完成，再保存库。如果目标缺失或已被替换，该更改会被拒绝，并保留你的草稿，以便重试或还原。不需要设备操作时，纯预览编辑可以离线进行。重新连接后使用 **Apply（应用）** 或 **Reapply saved configuration（重新应用已保存配置）**。

| 配方设置 | SpringBoard 操作 | 限制 |
| --- | --- | --- |
| `scale` | Home Layout Extras 使用现有边距和 Dock 缩放设置应用主屏幕缩放 | 范围 0.5–1.5，四舍五入到整数百分比。iOS 26 使用共享布局配置（并带页面回退）；iOS 27 使用 `iconContentScale` + `adjustedIconContentScaleToFit`。 |
| `columns` | SBCustomizer 根据当前行数和 Dock 数量应用网格 | 范围 3–6。不调整页面排列，也不自动放置 Dock。可能需要刷新。 |
| `hideLabels` | SBCustomizer 隐藏/显示主屏幕标签（iOS 18 以下使用 `_shouldShowLabel` swizzle；iOS 18 及以上使用 `setShowsLabels:` + 实时图标视图更新） | 关闭时恢复 swizzle、`showsLabels` 和可见图标视图。 |
| `flakes`，可选 `speed`、`snowColor` | Snow 会替换 Home 窗口中指定的发射器。 | 雪花数量控制密度。速度会同时改变运动、生命周期和发射。颜色会为原始精灵图着色。 |
| `bounce`，可选 `lift` | IconBounce 为主屏幕及可用的 Dock 图标添加持续、错开的弹跳和摆动效果。 | 设为 false 会移除两种动画。lift 为 17 时，移动距离为 2.4 点。预览会在轻点时弹跳。 |
| `rotation`，可选 `reverse` | Cylinder 使主屏幕图标围绕垂直轴弯曲排列，不包含 Dock。 | 静态效果。90 对应 0.24 弧度的曲线。reverse 会反转旋转方向。只有预览会在页面滑动时播放动画。 |
| `gravity`，可选 `tilt` | Gravity Lite 启动物理效果并更新方向。停用时会停止。 | 下落距离除以 16 得到强度。tilt 是相对于向下方向的角度。预览使用偏移量和各图标独立旋转。仅设置 tilt 时只影响预览。 |

前三项设置与 Home Layout Extras 和 SBCustomizer Extras 共用偏好设置。超出范围的值仍会保留在预览中，并在 **Apply（应用）** 时释放对应偏好设置。停用某个配方后，会显示前一个已启用的值。释放最后一个值时，会恢复之前的偏好设置并重新应用；对于缺失的键，使用 Lara 默认值。手动更改在应用、重新应用、重新打开和停用后仍会保留。配方值发生变化时，可以再次接管控制。

Gravity 会使用 Gravity Lite 的其他控件，但不会编辑它们。保持 Lara 在前台，并停用配方（然后点击 **Apply**）以停止物理效果。

**Copy and select in SnowBoard Lite（在 SnowBoard Lite 中复制并选择）** 会将兼容的 PNG 导入为独立的本地主题。请检查已导入和已跳过的数量。导入器可能会跳过超过 256 KiB 的文件。**Apply SnowBoard Lite selection（应用 SnowBoard Lite 选择）** 会明确地将当前选择关联到此库并应用它。关联前，请先在 SnowBoard Lite 中恢复独立启用的主题。**Stop managing theme（停止管理主题）** 会停止关联主题，并在加载器仍拥有该主题时恢复原生图标。外部选择或启用状态的更改会被保留。配方开关和 Restore Classic 不会更改独立选择及关联状态。导入图标或 plist 不会隐式关联主题。

视觉插件会作用于当前已加载的 Home 视图。SpringBoard 重新创建视图或页面后，请重新应用。IconBounce 和 Cylinder 使用独立的动画键，因此移除动画时会保留底层图标缩放。网格或主题更改会刷新活动图标动画。关闭某个效果的最后一个配方时，会移除该效果。仅有修饰参数不会启用效果。加载器不会安装独立的 Cylinder 可见性 hook。圆角、图标色调、灰度、紧凑间距、墙纸和基础图标选项仍然仅用于预览。

设备操作成功结果表示现有辅助程序报告成功，并不代表已进行视觉回读。回滚使用之前的 Lara 偏好设置和加载器所有权记录，而不是 SpringBoard 视图层级的快照。设备调用失败时，屏幕可能已经发生部分更改。宿主会尝试在同一目标上撤销已尝试的更改，报告未完成的回滚，并保留较新的手动编辑。如果恢复失败，请检查 Lara 日志。

SpringBoard RemoteCall 操作会在单一工作线程上串行执行，并受生命周期排空门控保护。超时、意外返回故障、回复失败或会话损坏都会将该会话标记为不可用，并隔离其工作线程，防止第二个会话连接到同一个 SpringBoard 进程。Tweak Loader 会在 Host Controls 中显示 **SpringBoard session faulted（SpringBoard 会话故障）**。打开 Lara 的第一个标签页（扳手图标），轻点 **Respring**，然后重新初始化 RemoteCall，再次应用。

在 iOS 27 上，SnowBoard Lite 仅在可见应用图标上使用带遮罩的 `UIImageView` 覆盖层（不会进行 `SBIcon` 子类化、IconServices 预置、`overrideImage` 或共享图标缓存写入）。它会从 SpringBoard 的窗口收集列表视图，并在必要时回退到根文件夹的 `iconListViews`。不会覆盖小组件和文件夹。停止时会移除覆盖层和保留的图像；如果发生部分失败，会保留清理状态以供重试。覆盖层拆除、过期缓存释放以及 UIKit 图像的最终释放都会在 SpringBoard 主线程上执行。Home 图标缩放会按位置、设备和系统 build 保存带版本的基准值；如果旧值已被污染，则从未改动的 Folder 配置或原生图标缓存中恢复，并在请求的布局已经未发生变化时跳过页面重建。

Lara 的 `lara.log` 会跨启动持续追加（仅在超过 4 MB 时轮换），因此上一个会话的故障会在 respring 或重新启动后保留。高频 `libkrw` kread/model-load 行和其他噪声会从显示内容中过滤，内存限制为 4,000 行 / 1,000,000 个字符（包括合并后的日志块）。日志写入不再对每一行执行 fsync，因此大量 SpringBoard 日志不会阻塞主线程；Lara 进入后台时会同步文件。Home 预览会缓存已解码的主题图标图像，因此拖动和滑块编辑不会在每一帧重复解码所有 PNG。

## 文件和格式

配方采用声明式 v1 JSON。每个配方包含 1–9 个唯一控件，每个控件使用 `@param:type|key|label|default`。参见[内置配方](../../TweakLoader/Sources/TweakCore/Resources/Catalog.json)、[Ink](../../TweakLoader/Sources/TweakCore/Resources/Ink.json)和[Midnight 示例](../../TweakLoader/Examples/Midnight.json)。加载器将每个配方限制为 32 KiB，整个库最多 100 个条目。它不会运行脚本。

| 类型 | 键和范围 |
| --- | --- |
| `switch` | `dark`、`compact`、`hideLabels`、`grayscale`、`bounce`、`reverse` |
| `color` | `accent`、`snowColor`，格式为 `#RRGGBB` |
| `slider` | `radius` 0–30、`scale` 0.3–1.5、`columns` 2–6（整数） |
| `slider` | `flakes` 10–200、`speed` 0.25–3、`lift` 5–24、`rotation` 30–180、`gravity` 4–24、`tilt` −15–15 |

**SnowBoard** 标签页会读取并导出 SnowBoard 2.0 图标选项和 PNG 主题。已启用的配方会在预览和导出时覆盖匹配的基础选项。支持的 plist 键、PNG 选择顺序和限制请参阅[软件包指南](../../TweakLoader/README.md#data-formats)。

`Application Support/TweakLoader/Library.plist` 保存库、基础选项、预览主题 ID 和可选的已关联设备主题 ID。每个导入主题都有自己的 UUID 目录，与清单文件并列。加载器会创建新库，不会迁移旧的保存文件。清单写入失败时，会执行相同的设备和偏好设置回滚。

## 目标和验证

lara 项目会从 `TweakLoader/Sources` 中同步的目录，将 **TweakCore** 和 **TweakUI** 构建为原生静态库。它们继承项目的 arm64e 架构，并与 lara 一样以 iOS 16 为目标。应用会将五个资源复制到主 bundle。SwiftPM 使用相同源码，并通过 `Bundle.module` 供包客户端和独立演示程序使用。演示程序的模拟控件与 lara 宿主相互独立。

lara target 会在 Frameworks 中链接并嵌入 SnowTweak、IconBounceTweak 和 CylinderTweak。它们在 `tweaks/TweakABI.h` 中定义了类型化接口，用于描述视觉参数。`lara/classes/TweakLoader.m` 通过现有工作线程处理 Home 渲染。配方无法从用户存储加载库。演示程序和 Swift 包不会链接这些设备插件。

在装有 Xcode 的 Mac 上，从仓库根目录运行：

```sh
swift test --package-path TweakLoader
sh TweakLoader/Tests/LaraHost/run.sh
xcodebuild -project lara.xcodeproj -scheme lara -configuration Release \
  -destination 'generic/platform=iOS' CODE_SIGNING_ALLOWED=NO build
```

宿主检查会使用临时文件和隔离的 defaults suite。它们会在设备边界记录请求的操作，并覆盖就绪状态、偏好设置所有权、范围处理、重新打开、部分失败、目标替换、主题关联、插件设置、移除和回滚。同一脚本还会运行原生检查，验证精灵图解码、计时、曲线方向和图层缩放保留。它也会测试工作线程被阻塞、重复事件和失效完成回调时的前台调度。这些检查不会实际运行 SpringBoard，也不会测试仅限 iOS 的 SnowBoard Lite 导入器。

控件语法遵循 Cyanide 的 `@param` 约定。图标兼容性遵循 SparkDev 的 SnowBoard 2.0.6 格式。
