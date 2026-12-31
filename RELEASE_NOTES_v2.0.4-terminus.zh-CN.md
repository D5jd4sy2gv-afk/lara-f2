# v2.0.4-terminus — MTE / aned 崩溃修复

> 本文件为原始英文发布说明的中文翻译。函数名、字段名、系统组件名和错误码保持原样。

这是 `terminus-only` 分支上的预发布版本；原始说明称 main/release 分支未被修改。

## 问题原因

原始记录包含两份 MTE 设备崩溃报告。两份报告都指向 `aned` 中的 `AppleH16ANEInterface` 路径，并出现同步 MTE 标签检查故障（`ESR 0x96000011`）。原始研究认为，ANE HWX 解析器的 DMA 越界写入可能破坏指针标签，随后在工作循环中触发崩溃。

## 修复内容

- 将 MTE 设备的默认策略调整为 beta-5 的 socket-carrier-only 策略。
- 在 MTE 设备上拒绝 `-terminusdirect` 和 `-terminusbulk` 路径。
- MTE 配置、几何信息或 socket 初始化失败时采用 fail-closed 策略，不回退到旧路径。
- socket 激活后保留运行时状态，避免不必要的拆卸与公开 ANE 模型加载。
- 增加 MTE 相关对象检查与保护逻辑；无法确认候选对象时直接失败关闭。
- 在 MTE 设备上延后旧版 F2 ANE 模型卸载和 `IOServiceClose`，并通过 teardown guard 避免提前释放。
- MTE 自检改用 socket 只读路径，不调用 ANE runtime。
- 更新 42 位 aperture 检查：允许逻辑带标签的 aperture 指针，同时继续拒绝 39 位地址段。

## 验证记录

原始发布说明记录：

- iPhoneOS 未签名 Release 构建成功，版本为 2.0.4（52）。
- 构建产物包含预期的 MTE 修复标记。
- 两份受影响设备配置文件通过静态字段检查。
- 在非 MTE 设备配置上完成回归检查，相关自检返回成功。
- **MTE 实机不可用**：MTE 路径仅完成编译与静态验证，尚未完成 MTE 设备上的实机验证。

## SHA-256

原始发布说明给出的 IPA 哈希：

`944faf2427878e3bcefd4547c8ec4c5ccbfcf08ccfe42248ad0f21313cf10dc4`

请注意：哈希对应原始发布说明中的 `lara-f2.ipa`，并不代表当前仓库中已包含该 IPA。
