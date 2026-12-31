# RemoteCall / vm_map 修复（iOS 27.0，24A435）

> **AI 生成的安全研究。** 项目所有者设备 + Apple 已发布固件；采用协调披露方式。目标：iPhone 16e（\`iPhone17,5\`），iOS 27.0 RC \`24A435\`。

## 1. 基于 Cyanide 的合成工作线程

参考：\`kolbicz/Cyanide\`（\`Cyanide/TaskRop/RemoteCall.m\`、\`VM.m\`、\`Thread.m\`）。

我们最初基于 Terminus 的移植版本会在整个会话期间暂停目标的活动/主线程（造成明显 UI 卡顿）。现在改为遵循 Cyanide 的架构：

1. 仅在目标线程上运行一个短生命周期的 Terminus 会话，以便在目标进程内部运行 \`pthread_create_suspended_np\`。
2. 查找新线程，并通过 \`remoteRead64\` + \`pthread_mach_thread_np\` 解析其 Mach port。
3. 通过内核授权的 TRO 交换辅助函数，在合成线程上安装我们的 exception port（不直接写入 \`thread_ro\`）：在 \`lck_mtx_lock\` 中阻断 \`thread_set_exception_ports_internal\`，修补保存在栈上的 \`tro\` 局部变量（位于 \`fp-0x48\`；24A435 在锁之后的 LR 为 \`0xfffffff00abe5564\`），然后释放辅助函数。
4. 验证 action[12]（EXC_GUARD）和 action[1]（BAD_ACCESS）是否指向我们的 port。
5. 禁用目标线程的 user JOP（\`thread+0x100\` bit 0），使 exception-reply 状态使用 NO_PTRAUTH 转换路径（SpringBoard 等平台任务所必需）。
6. 注入 guard AST（\`task_exc_guard\` MP_DELIVER + \`mach_exc_info\` + thread/CPU AST），恢复合成线程运行，并让它停留在 guard exception 上。
7. 恢复原始线程的原始状态，**但保留其 JOP-disable 位，直到销毁时才清除**（在 \`statereply\` 后立即清除会与内核异步 exception-reply 转换产生竞争，并导致恢复后的线程故障）。回复前清除 guard AST/\`mach_exc_info\`，避免恢复后的线程再次触发 guard。
8. 会话调用现在在合成线程上运行；SpringBoard 主线程不会被暂停。

\`rc_term_resume_synthetic()\` 会收集原始线程的返回故障（\`pc == 0x401\`）和合成线程的 EXC_GUARD 陷阱，不论它们以何种顺序到达；旧代码错误地假设第一条消息一定是原始线程的返回故障。

## 2. 清理 / 目标存活检查

- 销毁时，会向合成线程待处理的 exception 回复 \`pthread_exit(0)\`（禁用 JOP 后可接受原始 PC），确认该线程已离开目标线程列表，恢复原始线程的 JOP 标志，通过 port 0 的 TRO 交换清除原始线程的 exception action，清除 guard 状态，恢复 \`task_exc_guard\`，然后销毁 port。
- \`rc_term_task_still_alive()\`（遍历 \`procbypid(pid)\` → \`proc_task\`）会对每次目标 task/thread 写入进行门控，防止目标重新启动/退出后发生 \`proc_task\` UAF 写入。
- 不会直接写入 \`thread_ro\`。

## 3. vm_map 64 位带标签指针 / VM_OBJECT_NULL 自动 fault

27.0 的 \`vm_map_entry\`（大小 \`0x40\`）包含位于 \`+0x00\` 的 4 字节 \`vm_entry_lock\`、位于 \`+0x08\` 的 next、位于 \`+0x10\` 的 start、位于 \`+0x18\` 的 end、位于 \`+0x20/+0x24\` 的 bitfields，以及位于 \`+0x28\` 的**64 位带标签 object 指针**：

| 原始值 | 含义 |
|---|---|
| \`0\` | \`VM_OBJECT_NULL\`（新建匿名映射，尚未 fault） |
| \`raw & 3 == 0\` | 直接的 \`vm_object*\`（\`raw & ~3\`） |
| \`raw == 1\` | \`kernel_object_default\` 哨兵值（不可映射） |
| \`raw & 3 == 3\` | submap（\`raw & ~3\`） |

\`vmgetptr\` 会显式处理标签。\`vmcreateshmemwithobj\` 写入的 \`vm_map_copy\` 条目会存储 64 位 tag-0 object 指针。\`vmmapentryneedsfault()\` 会检查 \`entry+0x28 == 0\`，并从 \`entry+0x38\` 返回保护位；\`get_shmemForPage:\` 会通过远程 \`memset(page,0,PAGE_SIZE)\`（可写）或 \`memchr(page,0xff,1)\`（只读）自动 fault 目标页面，然后重试 \`vmmapremotepage\`。

## 4. 已验证的设备结果

24A435 上的最终 build（\`slopius/phase26/receipts/build_signed13.log\`）：

- \`RemoteCall init OK\`（合成线程已切换；SpringBoard 原始线程已恢复）
- \`remote getpid ret=0x25 (37) target_pid=37 match=1\`
- \`remote mmap ret=0x7fb4c1c000\`
- \`(vm) VM_OBJECT_NULL ... (unfaulted anon)\` → 自动 fault 后重试
- \`remote_write64 wr=1 remoteRead64=0x4141414141414141 match=1\`
- \`target alive=1 pid=37\`，\`original thread actions cleared=1\`
- \`SOCKET_CARRIER DEINIT PASS queue_restored=1\`
- SpringBoard pid 在前后均稳定为 \`37\`；主线程没有被暂停。

参见 \`slopius/93_cyanide_remotecall.md\`、\`slopius/94_vmmap_fix.md\`、\`slopius/96_vmmap_device.md\` 和 \`slopius/97_lifecycle_fix.md\`，其中包含验证记录/内核 panic 记录。
