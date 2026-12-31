# Tweak Loader（调整加载器）

在 **lara** 中，打开 **调整 → Tweak Loader**。应用会将相同的 TweakCore 和 TweakUI 源码构建为 arm64e 静态库。有关 SpringBoard 效果、回滚，以及 SnowBoard Lite 独立复制和应用操作，请参阅 [lara 宿主接入指南](../../docs/TWEAK_LOADER.md)。

## 独立演示应用

打开 `LoaderDemo.xcodeproj`，并在 iOS 17 或更高版本的模拟器中运行 **LoaderDemo**。仓库中的项目仅使用本地 Swift Package。如果目标或应用文件发生变化，可运行 `xcodegen generate` 重新生成项目。该应用拥有独立的 Bundle Identifier、沙盒和共享 Scheme。它只会修改应用内部的 SwiftUI 主屏幕，不需要接入 lara、设备服务或代码注入。

### 试用方法

- 打开 Snow、IconShapes、IconBounce、Cylinder 或 Gravity 开关。点击某一行可查看内联设置。编辑会立即更新草稿和实时预览，不会调用宿主。存在尚未应用的更改时，使用 **Apply Changes（应用更改）** 保存并提交给宿主，或使用 **Revert（还原）** 丢弃草稿编辑。使用工具栏中的 **…** 菜单可执行 **Apply saved（应用已保存配置）** 或 **Reapply（重新应用）**。可以点击图标、滑动页面、点击页面圆点或展开预览。“减少动态效果”会抑制动画效果。
- Ink 是随附示例。使用 **+** 导入 `Examples/Midnight.json` 或创建调整项。在创建器中向左滑动字段可将其删除。导入和新建的调整项默认关闭。展开某一行可重置设置，或将其配置值导出为默认值。自定义行也支持删除。可以逐个关闭内置项目，也可以使用 **… → Turn off all tweaks（关闭所有调整项）**。
- **Host（宿主）** 按钮会打开 **Host Controls（宿主控制）**。可以断开连接或拒绝下一次应用操作，然后修改一项设置并点击 **Apply（应用）**。如果宿主拒绝应用，之前的宿主配置和未应用的草稿都会保留。重新连接后可再次应用，或选择 **Revert（还原）**。**Reapply（重新应用）** 会发送当前已保存的完整快照，包括图标设置。
- **SnowBoard** 支持未打包的、包含 `IconBundles/` 的 `.theme` 主题目录、`IconBundles` 目录本身，或只包含 PNG 文件的平铺目录。点击主题名称可搜索所有 Bundle ID。“恢复经典图标”只会更改图标；其他选项需要分别重置。导入文件夹会替换当前图标集合。

## 数据格式

配方使用 lara v1 JSON 格式，并采用 `@param:type|key|label|default` 声明。内置配方见 `Sources/TweakCore/Resources/Catalog.json`。限制为：每个配方最多 9 个唯一控件、32 KiB、总计 100 条。加载器只接受已知的声明式设置，不接受可执行代码。`Setting` 枚举定义开关、颜色和滑块的取值范围。后启用的配方会按键覆盖先前配方。Snow、bounce、cylinder 和 gravity 会在原格式上增加可选的预览专用控件。其他加载器必须支持这些键，才能导入相应配方。

SnowBoard 2.0 图标兼容性遵循仓库中的 [`TWEAK_LOADER.md`](../../docs/TWEAK_LOADER.md)。加载器可以读取单独提供或放在所选文件夹中的二进制或 XML 格式 `IconOptions.plist`。读取的键包括：

- `CustomCornerRadiusEnabled`
- `CustomCornerRadius`（0–30）
- `CustomIconSizeEnabled`
- `CustomIconSize`（0.3–1.5）
- `HideLabels`

未知键会原样保留。已启用配方中的值会在预览和导出时覆盖这些基础偏好设置。使用 **Export SnowBoard files（导出 SnowBoard 文件）**，可通过“文件”应用保存二进制 plist、平铺的 IconBundles 文件夹，或同时包含 IconBundles 与 IconOptions.plist 的主题目录。

每个 Bundle ID 的图标选择顺序为：`-large.png`、`@3x.png`、`@2x.png`、`@1x.png`、普通 `.png`。第一个有效的正方形 PNG 文件会被采用。限制为：2,048 个 ID、图片最长边 2,048 px、单张图片 2 MiB、总量 48 MiB。导出时会保留所选 PNG 的原始字节，并使用规范的 `-large.png` 文件名。加载器不会解包归档文件，也不会复现非图标主题扩展、遮罩、其他分辨率或任意主题元数据。

## 集成

将此目录添加为本地 Package 依赖，并链接 **TweakUI** 和 **TweakCore**。在主线程（Main Actor）上，保留一个使用自定义 `TweakHost` 和私有目录初始化的 `LoaderSession`。展示 `TweakLoaderView(session: session)`，或传入尾随 SwiftUI 闭包以添加宿主专用控件。

初始化和首次显示只会加载并预览已保存配置，不会调用 `host.apply` 或 `host.reapply`。宿主需要实现 `name`、可选的 `isAvailable`，以及异步方法 `apply(_:)`。仅更新草稿时调用 `session.edit`；调用 `session.revert()` 可丢弃草稿并恢复到 `saved` 状态；等待 `session.apply()` 或 `session.reapply()` 可将配置提交给宿主（单步保存宿主操作也可使用 `session.update`）。

需要强制刷新未发生变化的设置时，使用 `reapply(_:)`。Session 会拒绝重叠事务。发生失败时，宿主必须补偿部分生效的操作并抛出错误。空的活动 ID 列表会移除所有配方效果。设置、最终生效的图标偏好和主题图片会包含在同一个快照中。

演示应用使用 `Application Support/TweakLoader/Library.plist`，并为每个导入主题创建独立目录。如果清单写入失败，会触发宿主回滚。默认回滚方式是重新应用之前的快照。共享可编辑偏好的宿主可以实现 `makeRollback(for:)`，在编辑前捕获准确的值，并返回异步撤销闭包。

## 验证

在此目录中运行以下命令。必要时更改模拟器名称。

```sh
swift test
xcodebuild -project LoaderDemo.xcodeproj -scheme LoaderDemo -derivedDataPath build \
  -destination 'platform=iOS Simulator,name=iPhone 18 Pro' -parallel-testing-enabled NO test
xcodebuild -project LoaderDemo.xcodeproj -scheme LoaderDemo -derivedDataPath build \
  -destination 'platform=iOS Simulator,name=iPhone 18 Pro' -configuration Release build
```

生成产物位于 `build/Build/Products/Release-iphonesimulator/LoaderDemo.app`。UI 测试会为每个用例使用隔离的临时库。核心测试在 macOS 上运行。TweakUI 仅支持 iOS。

配方验证、兼容性逻辑、测试和 Ink 示例改编自 lara 的声明式配方。应用图标、Solarium 壁纸和 Cyanide Classic 图标来自 lara v1.0.31。请参阅[仓库许可证](../../LICENSE)。
