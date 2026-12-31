# libkrw 后端 API

> **AI 生成的安全研究。** 项目所有者设备 + Apple 已发布固件；采用协调披露方式。目标仅限：\`iPhone17,5\` / iOS 27.0 RC \`24A435\`。

\`lara/kexploit/libkrw.m\` 是此分支使用的独立 F2 内核读/写后端，用于替代 lara 上游原始 exploit。其声明位于 \`lara/kexploit/libkrw.h\`，由 \`krw_bridge.m\` 中的 \`ds_*\` wrapper 以及所有 post-exploit 功能调用（\`pe/vfs.m\`、\`pe/sbx.m\`、\`pe/apfs.m\`、\`decrypt.m\`、\`TaskRop/vm.m\`、\`ota.m\`、\`screentime.m\`）。

---

## 1. 生命周期

### \`int krw_init(void)\`

1. 准备 \`Documents/krw_tmp\`（生成的模型）和 \`Documents/krw_leak\`（decmpfs 泄漏文件）；移除过期的 \`krw_*\` / \`leak_*\` 文件。
2. \`krw_init_open()\`：对 \`AppleNeuralEngine\` 执行 \`dlopen\`，解析 \`_ANEModel\`、\`_ANESandboxingHelper\`、\`_ANEDaemonConnection\`，保留 \`daemonConnection\`（回退到 \`userDaemonConnection\`），打开一个持久的 type-1 \`ANEDriver\` 连接。
3. 从应用 bundle 加载 \`f2leak_tpl.hwx\`（21-op）和 \`leak23.hwx\`（23-op）到 \`NSMutableData\`。
4. \`krw_pin_slide()\`：CVE-2026-132412 decmpfs 泄漏 + 每轮循环 512 个 sel0 线程；扫描四个已知 sel0 返回位置；要求至少 12 次命中、覆盖全部 4 个 LR，且数量至少为第二高候选的 2 倍；随后释放无害模型。
5. 使用 Target B（\`0xfffffff0074475b8 + slide\`，预期值 \`0x2e6d6f63006d6172\`）校准 \`C\`；验证 Target A（\`0xfffffff008c1ba80 + slide\`，预期值 \`0xa9ba6ffcd503237f\`）。
6. \`krw_find_task()\`：\`P = kread64(g_ANEDriver)\`（\`0xfffffff00b8b4380 + slide\`）；遍历 \`P+0x798\` buckets（\`P+0x7a0\` count，\`P+0x7c8\` lock）；bucket node → \`cc = kread64(node+0x18)\`；匹配 \`cc+0xe8\` 的低 32 位是否等于 \`getpid()\`；\`task = kread64(cc+0xe0)\`；\`proc = task − 0x768\`。
7. 验证 \`proc+0x60\` pid 和 \`task+0x6c8 & 1\`；\`proc+0x18 → proc_ro\`；\`proc_ro+0x00 == proc\`；\`proc_ro+0x08 == task\`；\`proc_ro+0x30 → ucred\`；\`ucred+0x18 == geteuid()\`；\`ucred+0x1c == getuid()\`；\`task+0x28 → vm_map\`；\`vm_map+0x58 → pmap\`；\`kernel_pmap\` 位于 \`0xfffffff00b774990 + slide\`，其 \`tte\`/\`ttep\` 位于 \`+0\`/\`+8\`。
8. \`krw_fix_ane_cap()\`：\`D = kread64(P+0x90)\`；如果 \`*(u32*)(D+0x7c) == 0x80\`，则写入 \`0x7fffffff\` 并读回验证（回退方式：将 \`P+0x780 = 0\` 重置，并停用自动卸载）。
9. 标记为就绪，记录 \`init ok slide=… C=… proc=… task=… proc_ro=… ucred=… pmap=…\`。

成功时返回 \`0\`，否则返回负数阶段代码：

| 代码 | 阶段 |
|---:|---|
| \`-6\` | 模板加载失败 |
| \`-7\` | slide pin 失败（具有概率性；可重试） |
| \`-8\` / \`-9\` / \`-10\` | calB 加载失败 / Target A 加载失败 / Target A 不匹配 |
| \`-11\` | ANE hash 遍历失败 |
| \`-12\` / \`-13\` | proc pid/flag 读取失败 / pid 或 flag 不匹配 |
| \`-14\` / \`-15\` | proc_ro/vm_map 读取失败 / 非规范值 |
| \`-16\` / \`-17\` | proc_ro back/owner/ucred 读取失败 / 验证失败 |
| \`-18\` / \`-19\` | ucred uid 读取失败 / uid/euid 不匹配 |
| \`-20\` / \`-21\` | pmap 读取失败 / 非规范值 |
| \`-22\` / \`-23\` | kernel_pmap tte/ttep 读取失败 / 无效 |
| \`-24\` | ANE cap 修复失败 |

\`ds_run()\` 最多重试 \`krw_init()\` **10 次**，每次尝试之间执行 \`krw_fini()\` 并休眠 1.5 秒；UI 会显示日志和 exploit 进度。

### \`void krw_fini(void)\`

卸载 op 和无害模型，关闭 type-1 连接，释放模板/daemon connection，释放泄漏缓冲区/计数器，移除过期的 \`krw_*\`/\`leak_*\` 文件，并清除 \`gInited\` 和 \`gCtx.ready\`。

### \`const krw_ctx_t *krw_ctx(void)\)

返回只读上下文（\`libkrw.h\` 中的 \`krw_ctx_t\`）：

| 字段 | 含义 |
|---|---|
| \`ready\` | 初始化成功后为 1 |
| \`slide\` / \`kernel_base\` | 已固定的 KernelCache slide / \`0xfffffff007004000 + slide\` |
| \`C\` | sel0 校准常量（\`out+0x80 − *(u64*)T\`） |
| \`P\`、\`buckets\`、\`lock\`、\`cc\` | \`g_ANEDriver\` 对象、\`P+0x798\`、\`P+0x7c8\`、我们的 ANE client context |
| \`task\`、\`proc\`、\`proc_ro\`、\`ucred\` | 我们的 task/proc 及其只读结构 |
| \`vm_map\`、\`pmap\` | 我们的 \`vm_map\` 和 pmap |
| \`kernel_pmap\`、\`kp_tte\`、\`kp_ttep\`、\`kp_delta\` | kernel pmap 和页表指针 |
| \`ane_D\`、\`ane_max\`、\`cap_mode\` | ANE cap 对象 \`D\`、原始 max、模式 1（已提高）或 2（计数已重置） |
| \`pa_ucred\`、\`pa_proc_ro\` | 始终为 0（\`krw_va_to_pa\` 已停用） |

---

## 2. 读/写 API

| 函数 | 行为 |
|---|---|
| \`int kread64(uint64_t T, uint64_t *out)\` | 验证规范内核指针（\`T >= 0xffffff8000000000\`）；使用 \`V64 = T − 0x70\`、\`delta20=0x08\`、\`delta28=0xffffe180\` 修补 21-op 模板；通过 \`aned\` 加载模型；执行 \`sel0(programHandle)\`；\`*out = out80 − C\`；卸载模型。**\`T\` 必须已映射**——加载路径会在返回前解引用 \`T\`。 |
| \`int kread32/16/8(uint64_t a, ...)\` | 读取 \`a & ~7\` 处对齐的 8 字节字，并按 \`(a & 7) * 8\` 位移位 |
| \`int kread_buf(uint64_t addr, void *buf, size_t len)\` | 循环读取对齐的 8 字节字，并复制请求的字节 |
| \`int kwrite64(uint64_t T, uint64_t V)\` | 修补 23-op 模板：保存的 \`x20 = T\`（\`P=0x16d/0x16e\`、\`0x524\` 低/高位），保存的 \`x21 = V\`（\`P=0x16b/0x16c\`），\`P=0x129\` 的 \`0x656=0x18\`（将 \`x28\` store 移动到 \`resource+0x1f38\`），\`P=0x171\` 的 \`0x656=0\`；加载模型（无需 \`sel0\`）；卸载模型 |
| \`int kwrite32/16/8(uint64_t a, ...)\` | RMW：通过 \`kread64\` 读取对齐字，拼接字节，再调用 \`kwrite64\` |
| \`int kwrite_buf(uint64_t addr, const void *buf, size_t len)\` | 循环处理对齐的 8 字节字；完整对齐 qword 直接写入，部分字使用 RMW |
| \`int krw_selftest(void)\` | 打印上下文，读取 Target B/Target A，检查 kread32/16/8，使用 64/32/16/8 位模式写入/恢复 \`proc+0x28\`，打印平均延迟；成功时返回 0 |

每次 \`kread64\`/\`kwrite64\` 都会重新加载模型（读取还会执行一次 \`sel0\`）；设备上的延迟约为 2–5 ms。\`kread_buf\`/\`kwrite_buf\` 会组合多次模型加载，因此应保持缓冲区较小，并限制循环次数。

---

## 3. 地址辅助函数

- \`uint64_t kslide(void)\` — 已固定的 slide。
- \`uint64_t kbase(void)\` — \`0xfffffff007004000 + slide\`。
- \`uint64_t ksym(const char *name)\` — 小型 24A435 符号表（\`kernel_base\`、\`g_ANEDriver\`、\`gRegistryRoot\`、\`kernel_pmap\`、\`kernproc\`、\`allproc\`、\`targetB\`、\`targetA\`、\`AppleSmartIO_vtable\`、\`AppleSmartIOControl_vtable\`、\`IODARTMapper_vtable\`、\`AppleT8110DART_vtable\`、\`sel0_lr_0..3\`），返回值会加上 slide。
- \`int krw_is_kptr(uint64_t v)\` — 规范内核指针检查。
- \`int krw_is_mapped(uint64_t va)\` — 保守的非解引用有效性检查。
- \`int krw_va_to_pa(uint64_t va, uint64_t *pa)\` — **已停用**（返回 \`-1\`）；在此 build 上尚未证明内核页表 VA aperture 可安全 kread（run10 panic 21）。
- \`void krw_set_verbose(int v)\` / \`void krw_set_auto_unload(int v)\` / \`int krw_load_count(void)\` — 诊断/模型生命周期控制。

---

## 4. lara 的 \`ds_*\` wrapper

\`lara/kexploit/krw_bridge.m\` 将 lara 的功能 API 映射到 libkrw：

| lara API | libkrw 实现 |
|---|---|
| \`ds_run()\` | \`krw_set_verbose(1)\`；最多执行 10 次 \`krw_init()\`，每次之间执行 \`krw_fini()\` 并等待 1.5 秒；运行 \`krw_selftest()\`；设置 \`kernel_base\`/\`kernel_slide\`/\`our_proc\`/\`our_task\`；将 \`g_ds_ready\` 标记为就绪 |
| \`ds_is_ready()\` | \`g_ds_ready\` |
| \`ds_get_kernel_base/slide\` | \`krw_ctx()->kernel_base\` / \`->slide\` |
| \`ds_get_our_proc/task\` | \`krw_ctx()->proc\` / \`->task\` |
| \`ds_kread64/32/16/8\` | \`kread64/32/16/8\`；\`ds_kread64_checked\` 最多重试 8 次，并要求两次读取结果一致 |
| \`ds_kwrite64/32/16/8\` | \`kwrite64/32/16/8\`；\`ds_kwrite64_checked\` 最多重试 6 次，并进行读回验证 |
| \`ds_kread/kreadbuf/kwrite/kwritebuf\` | \`kread_buf\` / \`kwrite_buf\` |
| \`ds_kwritezoneelement\` | \`kwrite_buf\` |
| \`ds_kreadptr/smrptr/kallocarrdec/isvalid\` | 基于 libkrw 读取实现 lara 语义；\`t1sz_boot\` 来自 offsets（A15+ 为 \`0x19\`） |
| \`ds_get_pcbinfo/rw_socket_pcb\` | 0（未使用 socket primitive） |
| \`ds_supports_kcall()\` | false |

---

## 5. 相关 Terminus 移植版本

另一个实验性移植版本（\`laraTERMINUS\`，保存在本仓库之外）原样保留 Terminus 公共头文件 \`krw.h\`，并在同一个 F2 后端之上实现其 API（\`krw_init(logger)\`、\`krw_deinit\`、\`krw_kreadbuf\`、\`krw_kwritebuf\`、\`krw_kwrite64_exact\`、\`krw_kzero64\`、\`krw_kmax64\`、\`krw_kread_bulk_session_begin/end\`、\`krw_kwrite64_observed\`、\`krw_transport_quiesce\`、\`krw_is_ready\`、\`krw_info\`、\`krw_last_error\`、\`krw_run_probe\`、\`krw_run_bulk_probe\`）。它还增加了精确的 \`iphone17,5-24a435\` Terminus profile 和 profile 派生工具。在该移植版本中：

- 后端入口重命名为 \`lara_krw_init\`/\`lara_krw_fini\`，以释放 Terminus 的 \`krw_init\` 符号；
- Terminus HWX carrier 模板会记录在 profile 中，但不会执行（\`templates_validated=false\`、\`runtime_validated=true\`）；
- bulk \`host_statistics64\` session、observed write 和 bulk probe 会默认拒绝（\`-4\`/\`NotReady\`），而 \`kmax64\` 是先比较再写入，并非单次硬件事务；
- 写入会先创建快照，读回验证，并在不匹配时回滚。

本仓库不包含 \`lara/kexploit/terminus/\`、\`device_profiles/\` 或 \`tools/\`；它会直接调用 \`libkrw\` API。

---

## 6. 已知限制

- **Leak-pin 波动**：每次尝试的成功率具有概率性；文档规定的恢复方式是重试 + 重启。
- **读取目标必须已映射**：绝不要读取未经验证的候选地址。
- **每次操作都会加载新模型**：每次 kread/kwrite 都会加载一个 294,912 字节的模型；大型缓冲区 I/O 需要多次加载。
- **不写入 RO/SPTM**：写入只读区域会触发 fault 和 panic。
- **\`krw_va_to_pa\` 已停用**。
- **\`proc+0x08\` 不是 ucred**：在 27.0 上，\`proc+0x18 → proc_ro → +0x30 → ucred\`；设备结果显示 \`proc+0x08\` 是 \`p_list.le_prev\`（\`allproc\` 列表头指针）。
- **ANE cap**：每次启动超过 128 次模型加载需要将 \`D+0x7c\` 提高到 \`0x7fffffff\`；此分支会在每次 init 时执行一次，并验证读回结果。
