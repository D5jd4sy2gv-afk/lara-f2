# 远程签名偏移量配置文件

> **AI 生成的安全研究。** 项目所有者设备 + Apple 已发布固件；采用协调披露方式。

lara-f2 **仅**从由 \`Ping-2o/ios-offsets-db\` 生成、并通过只读 Cloudflare Pages/Worker 边缘服务 **https://lara-f2.pages.dev** 提供的 Ed25519 签名配置文件加载偏移量。应用中不捆绑配置文件，也不存在硬编码偏移量回退；配置文件无效或不可用时，会平稳停用 exploit。

## Worker 端点

| 端点 | 用途 |
|---|---|
| \`GET /v1/index.json\` | 可用设备型号/build 配置文件清单，包含版本、kernel sha256、完整性、偏移量数量、实际提供的响应体 sha256/大小（41+ 款设备 / 701+ 个 build） |
| \`GET /v1/profile/{machine}/{build}.json\` | 原样返回签名配置文件信封（machine/build 不区分大小写；逗号需要 URL 编码，例如 \`iPhone17%2C5\`） |
| \`GET /v1/profile/{machine}/{build}.json.sha256\` | 独立 SHA-256 校验和（\`sha256sum -c\` 格式） |
| \`GET /stats\` | 人类可读的获取统计页面（Cloudflare D1 计数器） |
| \`GET /stats.json\` | 机器可读统计数据（\`totals\`、\`last_fetch_at\`、\`devices[]\`、\`builds[]\`、\`profiles[]\`、计数策略） |
| \`GET /healthz\` | 存活状态，不依赖上游服务 |
| \`GET /\` | 服务描述信息 |

Worker 为只读服务（非 GET/HEAD/OPTIONS 请求 → \`405\`），提供强 ETag（\`If-None-Match\` → \`304\`）、\`X-Content-SHA256\`/\`X-Profile-SHA256\` 响应头、带 stale-while-revalidate 的 \`Cache-Control\`，以及每个 isolate 的内存缓存。统计写入采用尽力而为策略，不会影响配置文件/索引响应。

## 签名信封格式

每个配置文件都是一个签名 JSON 信封：

\`\`\`json
{
  "schema": 1,
  "machine": "iPhone17,5",
  "build": "24A435",
  "kernel_uuid": "E575AB61-4149-373F-8E0E-A7AD26E41C12",
  "sha256": "<sha256 of canonical-json(profile)>",
  "signature_ed25519": "<hex Ed25519 signature>",
  "signature_encoding": "hex",
  "signed_payload": "canonical-json(profile)",
  "profile": { "lara_offsets": {}, "carrier_offsets": {}, "extra_db_offsets": {}, "va_layout": {}, "slide_pin": {}, "slide_leak": {}, "ane_template": {}, "ane_hwx_cpu_subtype": 0 }
}
\`\`\`

Canonical JSON 使用 UTF-8、按键排序，并使用 \`(",", ":")\` 分隔符。\`lara/kexploit/offsets_pubkey.h\` 中嵌入的公钥由 \`scripts/embed_offsets_pubkey.sh\` 生成（指纹 \`343b81c8997b11a1\`）。\`lara_profile_verify_signed_bytes()\` 会对 profile payload 进行 canonicalize，检查 \`sha256\`，通过 \`lara_swift_ed25519_verify()\` 使用 CryptoKit 验证 Ed25519，并检查信封中的 machine/build/kernel UUID；随后验证 schema、精确的 machine/build、完整性（68/68）、空的 \`missing\`、全部 68 个 \`lara_offsets\`、必需的 \`carrier_offsets\`、额外数据库字段，以及存在时的 VA layout/slide/ANE 元数据。任何不匹配都会导致配置文件被拒绝；未签名/扁平 JSON 会被拒绝（\`bad-signature-encoding\`）。

## 启动和更新流程

1. \`offsets_init()\` → \`lara_profile_init()\`：
   - 如果缓存的签名信封 \`Library/Caches/offsets_profiles/<machine>-<build>.signed.v4.json\` 存在且验证通过，则应用它（\`source=cached-signed\`）；
   - 否则，在启动时同步获取 Worker 配置文件（超时 6 秒），验证并应用；
   - 如果不可用/无效，则保持 \`lara_profile_ready() == false\`；应用报告 \`Unsupported device or iOS build: no signed profile available\`，并且不会运行。
2. \`RemoteProfileUpdater.startAsync()\` 会在启动后通过 utility 队列刷新：
   - 获取 \`/v1/index.json\`（可选；记录 build 数量）；
   - 如果缓存正文和 ETag 存在，则使用 \`If-None-Match\` 获取 \`/v1/profile/<machine>/<build>.json\`；
   - \`304\` → 再次验证缓存信封是否仍然有效（\`ETAG HIT\`）；如果 ETag 已过期且没有有效缓存正文，则丢弃 ETag 并无条件重新获取配置文件；
   - \`200\` → 验证签名/配置，然后将信封、ETag 和来源 URL 原子写入 \`Library/Caches/offsets_profiles/\`；
   - 网络/HTTP/验证失败 → 保留任何现有有效缓存；绝不接受未签名配置文件；新验证通过的缓存会在下次启动时应用。
   - 请求超时 8 秒；传输错误时最多重试 3 次，并采用短暂退避。

设备的 \`kern.uuid\` 通常不允许沙盒应用读取；验证器仍会强制检查信封 \`kernel_uuid\` 是否等于签名 payload 的 \`kernel_uuid\`，并在设备值可读取时与其比较。

## CLI 测试标志

- \`-profiletest\` — 接受缓存信封；拒绝被篡改的签名/machine/build/payload/kernel_uuid；未知 build 默认拒绝；远程宽 VA 配置文件验证（\`iPhone18,2/24A446\` 宽 VA 检查）。
- \`-profilenet [-profilenetonly]\` — 远程获取/验证/缓存（Worker）。
- \`-profilenetbad\` — 获取未签名的原始配置文件；必须拒绝。
- \`-profilenetoffline\` — 端点不可访问；不得覆盖有效缓存。
- \`-profileclear\` — 探测前清除已缓存的签名配置文件/ETag/source。

## 更新配置文件

配置文件由 \`Ping-2o/ios-offsets-db\` 中的 CI pipeline 生成；提交到其 \`profiles/lara/\` 目录后，Worker 会自动提供这些文件（无需重新部署 Worker，索引 TTL ≤ 60 秒）。编写本文档时的覆盖范围：41+ 款设备 / 701+ 个 build，完整度为 68/68。
