# 生命周期 / 卡死 / 黑屏修复

> **AI 生成的安全研究。** 项目所有者设备 + Apple 已发布固件；采用协调披露方式。目标：iPhone 16e（\`iPhone17,5\`），iOS 27.0 RC \`24A435\`。

## 症状

将 lara 切换到后台/最小化，或触发 lara 的 Respring 后，重新打开应用可能会卡住或显示黑屏，而系统本身仍然正常运行（没有 kernel panic）。如果 socket-carrier KRW 处于活动状态时应用被强制结束，关闭仍安装着伪造 mbuf 的 carrier socket 时，内核也可能在 \`sbflush\` 中发生 panic。

## 根本原因

1. **Respring 覆盖层未解除。** \`laramgr.respring()\` 将 \`showrespring = true\`，但之后从未重置。 \`lara.swift\` 会在整个应用上方渲染一个全屏 \`respringview\` WKWebView，并应用 \`.brightness(-1.0)\`；\`updateUIView\` 还会在每次 SwiftUI 更新时重新加载 HTML。SpringBoard 重新启动后，黑色覆盖层仍然留在应用上方。
2. **缺少生命周期拆除流程。** \`handleScenePhase\` 只会在 \`rcready\` 为 true 时调用 \`mgr.rcdestroy()\`，而 \`rcdestroy\` 是异步执行的。它从未关闭 socket-carrier KRW、从未恢复 carrier socket 队列/页面，也没有在应用终止时进行清理。应用被挂起/强制结束后，carrier 可能仍处于活动状态，和/或 RemoteCall exception 状态（合成线程、原始线程 exception actions、JOP-disable 位、\`task_exc_guard\`）仍附着在 SpringBoard 上，导致目标 UI 卡死。
3. **日志捕获交互问题。** 在 autorun 模式下，stdout 会被重定向到 \`lara_autorun.log\`；之后 \`Logger.stopcapture()\` 会恢复原始 stdout，从而隐藏生命周期诊断信息。生命周期测试模式现在会绕过 Logger 捕获，以确保记录日志完整。
4. **RemoteCall 初始化消息顺序竞争。** 创建合成线程期间，\`thread_resume\` 可能使合成线程的 guard trap 先于原始线程在 \`FAKE_LR\` 处的返回故障到达。旧调用路径假设第一条消息是原始线程返回故障，因此错误识别 guard，并留下损坏的回退会话。\`rc_term_resume_synthetic()\` 现在会根据 exception 类型/PC 收集两条消息，然后再切换线程。

## 修复内容

- \`laramgr.respring()\` 现在会先拆除 KRW/RemoteCall，再显示一次性覆盖层，并在 2 秒后自动清除（进入前台时也会清除）。\`respringview\` 通过 Coordinator 只加载一次 respring HTML。
- \`laramgr.teardownForLifecycle(reason:)\` 会在 \`scenePhase\` 变为 \`.inactive\`/\`.background\` 以及收到 \`UIApplication.willTerminateNotification\` 时运行：
  1. 将 UI 状态设为不可用（\`dsready=false\`、\`rcready=false\`、VFS/SBX false）；
  2. 在串行清理队列上销毁 \`RemoteCall\`（\`sbProc\` 和延迟创建的 \`ytProc\`）；
  3. 调用 \`ds_fini()\` → \`krw_fini()\` → \`SOCKET_CARRIER DEINIT\`（恢复 socket 队列、关闭 fd、解除映射已锁定的 16 KiB 页面、卸载 ANE 模型）；
  4. 等待（有 3 秒上限的 semaphore），确保在挂起前完成 teardown。
- 进入前台时（\`handleSceneBecameActive\`），lara 会清除 respring 覆盖层；如果进入后台前处于就绪状态，则重新运行 \`mgr.run()\`（通过 \`SLIDE_CACHE HIT/VERIFIED\` 验证 slide/cache，并重新初始化 carrier），然后在当前 SpringBoard 目标上重新初始化 RemoteCall。
- \`ds_request_cancel()\` / \`krw_request_cancel()\` 会取消正在进行的 exploit 初始化循环；生命周期 teardown 会延迟到 \`ds_run\` 退出后执行，以防止 carrier/init 竞争。
- \`libkrw.m\` 会安装致命信号清理处理程序（\`SIGSEGV/SIGBUS/SIGILL/SIGTRAP/SIGABRT/SIGTERM/SIGINT\`），在调用 \`_exit\` 前执行 \`krw_socket_close()\`。
- 只有在调用 YouTube tweak 时才会延迟创建 \`ytProc\`（应用启动时不初始化 RemoteCall）。
- RemoteCall destroy 在写入 \`task_exc_guard\`/线程标志前保留目标存活检查（\`procbypid\` + \`proc_task\`），因此不会触碰已重新启动/退出的目标。

## 设备验证（\`slopius/phase27/receipts/\`）

- \`-lifetest\` 后台/前台循环：\`scene inactive\` → \`perform teardown begin\` → \`cleanupQueue: destroy remote call done\` → \`ds_fini\` → \`SOCKET_CARRIER DEINIT PASS queue_restored=1\` → \`scene active\` → \`SLIDE_CACHE HIT/VERIFIED\` → \`SOCKET_CARRIER ACTIVE\` → RemoteCall 合成线程切换成功。SpringBoard pid 保持稳定（\`37\`）。
- Respring 测试路径：\`mgr.respring()\` 会在显示覆盖层前执行相同的同步 teardown；覆盖层只显示一次并自动清除。
- 重启后的最终设备状态：iOS 27.0（24A435），已启动/解锁，没有新增 kernel panic（panic count 52；最新记录仍是此前的临时诊断 panic 52）。

## 额外的 carrier 加固

- Socket carrier 现在由递归互斥锁保护。Carrier 设置、teardown、读取和写入无法交错执行，因此清理队列上的生命周期挂起不会在 exploit 初始化或 RemoteCall 工作线程仍在使用共享页面时关闭 fd/解除页面映射。
- 后台挂起还会设置 carrier-suspended 标志。如果并发的 \`krw_init\` 在应用处于后台时进入 socket 设置流程，则会被拒绝，并改为继续使用 ANE 后端，而不是激活可能被系统终止的 carrier。前台时会清除该标志；如果 exploit 初始化在 ANE 上完成，或 carrier 设置被跳过，则会在应用活动后通过 \`SceneResume\` 授权恢复一次 carrier。
- Status-port 会话身份现在读取共享 CHRemote session 的 pid 和单调递增的进程 generation，因此同一个 SpringBoard 的后台/前台切换会保留有效身份，而 SpringBoard 重新启动会使过期指针失效。
- 正常终止（\`willTerminate\`）会请求取消，并最多等待两秒，让正在执行的 \`ds_run()\` 退出；之后才会在清理队列上运行 \`ds_fini()\`/\`krw_fini()\`，避免 ANE teardown 竞争。
