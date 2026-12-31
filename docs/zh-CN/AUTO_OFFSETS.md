# 自动偏移量集成

> **AI 生成的安全研究。** 仅限项目所有者设备和 Apple 已公开发布的固件上的授权工作；采用协调披露方式。

lara-f2 采用**仅配置文件（profile-only）**模式：所有特定设备/build 的值都来自由 [Ping-2o/ios-offsets-db](https://github.com/Ping-2o/ios-offsets-db) 生成的 Ed25519 签名配置文件。应用中**不捆绑配置文件，也没有硬编码/回退偏移量表**，并且没有基于设备型号或 build 字符串的门控。未知或不完整的 build 会以默认拒绝方式处理。

## 配置文件选择与缓存

\`offsets_init()\` → \`lara_profile_init()\` 会根据当前的 \`hw.machine\` + \`kern.osversion\` 选择签名配置文件：

1. **已缓存的签名配置文件** — 如果存在且完全有效，则使用 \`Library/Caches/offsets_profiles/<machine>-<build>.signed.v4.json\`（\`source=cached-signed\`）。
2. 否则，在启动时**同步获取** Worker 上的配置文件（\`https://lara-f2.pages.dev/v1/profile/<machine>/<build>.json\`），验证 Ed25519 信封并以原子方式缓存。
3. 如果无法加载有效的签名配置文件，则将其视为不可用，并平稳停用 exploit（\`Unsupported device or iOS build: no signed profile available\`）；不会应用任何偏移量。后续启动会通过 \`If-None-Match\` ETag 重新验证并异步刷新。

有关 Worker 契约、信封格式、缓存布局和 CLI 标志，请参阅 [REMOTE_PROFILES.md](REMOTE_PROFILES.md)。

## 签名配置文件包含的内容

- **68 个 lara 偏移量**（\`lara_offsets\`）：thread/task/proc/ipc/vm_map/vnode/namecache/label 字段；验证时要求完整的 68/68，且 \`missing\` 为空。
- **Carrier 偏移量**（\`carrier_offsets\`）：proc→filedesc→fileproc→fileglob→socket 链、socket 队列/尾部/标志/缓冲区字段、mbuf 字段、pmap 根 TTE/TTEP、PTOV 表地址、socket 调试/哈希描述符。
- **额外数据库偏移量**（\`extra_db_offsets\`）：静态内核基址、text exec 基址、映像大小、\`allproc\`/\`kernproc\`/\`rootvnode\`、ANE helper/consumer/frame 字段、host stats 位置、scratch cell（\`scratch_base\`/\`scratch_size\`）、批量读取控制项、\`vm_map_pmap\`、\`proc_task_alloc\`、\`task_proc_ro\`、\`task_size\`、thread 偏移量、ANE 读/写 sink 字段、能力标志和 \`va_bits\`。
- **\`va_layout\`**：39 位经典或 42 位宽内核 VA 元数据（掩码、符号扩展、最高字节标签语义、可接受的内核 VA 范围）。
- **\`slide_pin\`**：KASLR 泄漏 LR 投票数据——候选低 36 位 VA、slide 最小值/最大值/步长、低位/掩码、最少命中数、最少不同候选数、比例、是否要求全部满足、候选数量。
- **\`slide_leak\`**：首选触发方式（\`lzfse_bvxn\` 与 \`resourcefork\` 二选一）、各触发方式的可用性、decmpfs 参数（magic/type/size/cut/groom/squeeze 设置）。
- **\`ane_template\`**：每个 build 对应的 ANE F2 slot 映射——存储偏移量、x20/x21/x28（或备用基址寄存器）的 slot 索引/增量、读/写增量、无害模型常量和模板补丁偏移量。
- **\`ane_hwx_cpu_subtype\`**：ANE 模板头部重定向 subtype，以及编译器克隆传输架构/token 映射（3→h12、4→h13、5→h14、6→h15、7→h16、9→h17、10→h18、11→h18g）。没有设备型号/build 字符串门控。

## 覆盖范围

编写本文档时，数据库覆盖 **41+ 款设备 / 701+ 个 build**，范围为 iOS 27.0–27.2.1（包括 27.0 beta 1 \`24A5355q\`、27.0 RC \`24A435\`/\`24A437\`、27.0.1 \`24A446\`、27.2 \`24B119\`、27.2.1 \`24B156\`，以及其他 27.x build）。新 build 通过在 \`ios-offsets-db\` 中生成并签署完整配置文件来添加；应用无需更新，即可从 Worker 获取它们。

## CLI 标志

- \`-profiletest\` — 本地签名/验证自检（接受缓存信封；拒绝被篡改的签名/设备型号/build/payload/kernel_uuid；未知 build 默认拒绝；远程宽 VA 配置文件检查）。
- \`-profilenet [-profilenetonly]\` — 远程获取/验证/缓存探测。
- \`-profilenetbad\` — 获取未签名配置文件；必须拒绝。
- \`-profilenetoffline\` — 端点不可访问；不得覆盖有效缓存。
- \`-profileclear\` — 探测前清除已缓存的签名配置文件/ETag/source。
