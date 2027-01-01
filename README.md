# api.foo 对 New API 的修改 · Modifications to New API used by api.foo

[api.foo](https://api.foo) 运行的是开源项目 [New API](https://github.com/QuantumNous/new-api)（GNU AGPL v3.0）加上本仓库里的补丁。
按 AGPL v3 第 13 条，这里公开我们改过的全部源码。

api.foo runs the open-source project [New API](https://github.com/QuantumNous/new-api) (GNU AGPL v3.0) with the patches in this repository applied.
Per Section 13 of the AGPL v3, this repository publishes the complete set of our source modifications.

## 怎么得到完整源码 · How to get the complete source

线上版本号见 `https://api.foo/api/status` 里的 `version`（与官方版本号相同）。

The running version is the `version` field of `https://api.foo/api/status` (same as the upstream release tag).

```bash
git clone --depth 1 --branch <version> https://github.com/QuantumNous/new-api.git
cd new-api
git apply ../apifoo-drain.patch
git apply ../apifoo-group-price.patch
git apply ../apifoo-async-image.patch
git apply ../apifoo-alpha-search.patch
git apply ../apifoo-reasoning-usage.patch
git apply ../apifoo-sse-error-partial-usage.patch
printf '%s' "<version>" > VERSION
docker build -t new-api-patched .
```

## 补丁说明 · What the patches do

### apifoo-drain.patch

`apifoo-drain.patch` 只改 `relay/helper/stream_scanner.go`（另加一个测试文件）：

- 默认行为与官方完全一样。
- 设置 `APIFOO_DRAIN_ON_CLIENT_GONE=true` 后，流式请求中客户端中途断开时，不再立即关闭上游连接，而是丢弃输出、读完上游响应，按上游返回的真实用量计费（最长 30 分钟）。
- `APIFOO_DRAIN_HOSTS`：只对这些上游域名生效（逗号分隔，按域名后缀匹配；空 = 全部上游）。
- 另修了官方的一个空指针（2026-12-09，不受上面开关控制）：`relay/helper/stream_result.go` 的 `Stop` / `Error` 把「带类型的空 `*types.NewAPIError`」当成没有错误。官方 Claude → Responses 流式处理在上游中途出错、已发出 `response.failed` 后用一个空指针错误停流，原来会让数据处理协程 panic。
- 退出清理恢复原始 `c.Request` 与 `c.Writer`（防止重入时沿用残留 `drainWriter` 跳过 `WithoutCancel` 与 `APIFOO_DRAIN_HOSTS` 校验），`drainWriter` 单次刷新并缓存结果给 `FlushError()` 避免每帧双次底层 `Flush()`；进程收到停止信号时调用 `helper.NotifyShutdown()` 使在途续读进入最多 25 秒的关机宽限收尾。

It changes only `relay/helper/stream_scanner.go` (plus a test file):

- Default behavior is identical to upstream.
- With `APIFOO_DRAIN_ON_CLIENT_GONE=true`, when a client disconnects mid-stream the upstream connection is kept open, output is discarded, and the request is billed by the upstream's reported usage (up to 30 minutes).
- `APIFOO_DRAIN_HOSTS`: comma-separated upstream host suffixes the behavior applies to (empty = all upstreams).
- Also fixes an upstream nil-pointer panic (2026-12-09, independent of the switch above): `Stop` / `Error` in `relay/helper/stream_result.go` treat a typed-nil `*types.NewAPIError` as no error. The Claude → Responses stream handler stops with such a nil error after delivering `response.failed` when the upstream fails mid-stream, which used to panic the data handler goroutine.
- Restores both the original `c.Request` and `c.Writer` on exit so retry re-entry never reuses a stale `drainWriter` or skips `APIFOO_DRAIN_HOSTS`, and coalesces `Flush()` / `FlushError()` to avoid double underlying flushes per SSE chunk.

### apifoo-group-price.patch

分组专属价：让某个分组对「按表达式计价」的模型使用自己的价格。

- 新配置 `billing_setting.group_billing_expr`：JSON `{"分组::模型": "计价表达式"}`（热更新构建不可变原子快照，无锁 O(1) 查表）。没有或为 `{}` 时与官方完全一样。
- 只对全站计价方式是 `tiered_expr` 的模型生效；表达式编译失败会被忽略，退回全站价格。
- 预扣、结算、自动分组 / 跨组重试换组时都按请求实际所在分组的价格计算（`BillingSnapshot` 记录 `PricedByGroupExpr` 与实时 `PricedGroup`），分组倍率照常再乘。请求开始时就把全站价要读的请求参数 / 出图张数 / 参考图张数一并冻结，中途换到用全站价的组也收对；两边都没有分组价时，换组价格照官方冻结在请求开始时。
- `/api/pricing` 返回 `group_billing_expr`，模型广场按选中的分组显示该组价格，按价格排序也按该组实付价（含分组倍率）；「全部分组」显示真实收费最低的那个组的价格。
- 生图请求的计价入参多一个参考图张数，表达式里用 `param("ref_images")` 读（优先读已解析的 `request.Extra` 并兼容大小写，JSON 走零拷贝扫描 `ojson.GetBytesNoCopy`，避免大 base64 全量反序列化；上传改图表单不含 `mask`；只放张数，不放图片内容），且与 `image_count` 解耦；生图实际最大分辨率在每次尝试入口重置并用于结算（结算门控同步清理 `parameters` 子对象里的旧 `size`/`resolution`）。

Per-group prices for models billed by expression:

- New option `billing_setting.group_billing_expr`: JSON `{"group::model": "billing expression"}` (pre-indexed into an immutable atomic snapshot for lock-free O(1) lookups). Absent or `{}` means upstream behavior.
- Applies only to models whose billing mode is `tiered_expr`; an override that fails to compile is ignored (the model price is used).
- Reservation, settlement and auto-group / cross-group retries all use the price of the group the request is actually in (`BillingSnapshot` tracks `PricedByGroupExpr` and `PricedGroup`); the group ratio still applies. Request inputs (params / image count / ref images) are frozen at the start even when a group price is used, so a mid-request switch to a group on the model price still bills correctly; with no group price on either side, a group switch keeps the price frozen as upstream does.
- `/api/pricing` returns `group_billing_expr`, and the pricing page shows (and price-sorts by) the selected group's effective price including its group ratio; "all groups" shows the lowest price some group actually charges.
- Image requests expose the number of reference images to billing expressions as `param("ref_images")` (parsed via zero-copy `ojson.GetBytesNoCopy` without unmarshaling multi-MB base64 payloads, decoupled from `image_count`, `mask` excluded), and reset actual output resolution at each image relay attempt.

### apifoo-async-image.patch

异步生图：给 `/v1/images/generations` 和 `/v1/images/edits` 加异步版本，请求格式与同步接口相同。

- `POST /v1/images/generations/async`、`POST /v1/images/edits/async`：走与同步接口完全相同的中间件链（鉴权、限流、任务插件路由、渠道分配），马上返回 `202` 和任务号；后台用请求体的副本执行同步接口原本的处理函数（`RelayTaskPluginEndpoint` → `Relay`），预扣、重试、结算都与同步一致，补丁本身不写任何计费逻辑。`stream` 为真的请求被拒绝（与同步接口的判断方式相同）。
- `GET /v1/images/tasks/<task_id>`：只读令牌校验，只对提交时的那把令牌可见，不限流、不计费。任务记录存在 Redis（24 小时，最终结果写入失败会重试）；运行中的任务每分钟写一次心跳，超过 5 分钟没有心跳（进程已不在）才报失败；提交后超过 60 分钟仍未完成的任务不再写心跳、报超时失败。上游返回 2xx 但只有错误（中转会退款）时任务记为失败。
- `GET /v1/images/files/<task_id>-<n>.<ext>` 与 `GET /v1beta/media/<op_id>-<n>.<ext>`：默认把生成的图片存到本地目录（单张解码/下载上限默认 256MB，支持 `APIFOO_ASYNC_IMAGE_MAX_DOWNLOAD_MB` 覆盖至最高 1024MB，采用流式零拷贝 base64 解码适配 8K 无损 PNG，兼容数组与单对象 `{"data":{...}}`；Gemini 仅对 `thought=true` 草图异常静默跳过，正式图全部存盘失败时绝不删成空对象 `{}` 而是触发完整响应落盘 `*-response.json` 避免丢图与灌爆 Redis），24 小时后由启动时即拉起的清理协程自动删除；**可选直传 S3 兼容对象存储（如 Cloudflare R2）**：启用 `APIFOO_ASYNC_R2_ENABLED=true` 后，成图通过内置 AWS SigV4 客户端直接上传至对象存储并返回 24 小时预签名直链（或公开基础域名拼接链接），支持客户端并发限流 6 与 408/429/5xx 自动重试，上传异常时可按 `APIFOO_ASYNC_R2_FALLBACK_LOCAL`（默认开启）自动兜底存回本地，已落盘的历史本地直链路由保持完全兼容。上游返回图片链接时先下载（使用 New API 自带的防 SSRF 客户端，与任务主 ctx 解耦保留 2 分钟下载超时）。后台任务退出时独立清理自身注册的 `FileSource`。
- Gemini 原生异步接口 `POST /v1beta/models/{model}:asyncGenerateContent` 路由中间件仅做路径校验与重写，请求体模态检查置于鉴权与过载保护之后。
- 进程收到停止信号时默认最多等 50 秒（配合容器 65 秒宽限期）；异步生图上游 HTTP/表单请求均通过 `http.NewRequestWithContext(c.Request.Context(), ...)` 绑定执行上下文，超时仍未扣费的任务立即取消真实上游请求并等待预扣退费完成后再标失败；存图并发限流 6，存图后释放 `billed` 与响应缓冲内存，心跳在锁外写 Redis 并串行防晚到心跳覆盖完成记录，流式错误与下载失败均走关键词脱敏。
- 环境变量：`APIFOO_ASYNC_IMAGE=true` 开启（默认关闭，与官方完全一样）；`APIFOO_ASYNC_IMAGE_DIR`、`APIFOO_ASYNC_IMAGE_PUBLIC_BASE`、`APIFOO_ASYNC_IMAGE_MAX_DOWNLOAD_MB`（单图解码/下载上限，默认 256，上限 1024）、`APIFOO_ERR_REDACT_KEYWORDS`（可选，逗号分隔报错关键词脱敏）、`APIFOO_ASYNC_IMAGE_MAX_INFLIGHT`（默认 200）、`APIFOO_ASYNC_IMAGE_MAX_INFLIGHT_PER_USER`（默认 20）、`APIFOO_ASYNC_IMAGE_MAX_INFLIGHT_MB`（默认 1024）；可选对象存储环境变量：`APIFOO_ASYNC_R2_ENABLED`（默认关闭）、`APIFOO_ASYNC_R2_ENDPOINT`、`APIFOO_ASYNC_R2_BUCKET`、`APIFOO_ASYNC_R2_PREFIX`、`APIFOO_ASYNC_R2_ACCESS_KEY_ID`、`APIFOO_ASYNC_R2_SECRET_ACCESS_KEY`、`APIFOO_ASYNC_R2_PUBLIC_BASE_URL`（留空则签发预签名直链）、`APIFOO_ASYNC_R2_PRESIGN_HOURS`（默认 24，上限 168）、`APIFOO_ASYNC_R2_FALLBACK_LOCAL`（默认 true）。需要 Redis。

Async image generation for `/v1/images/generations` and `/v1/images/edits`, with the same request format as the synchronous endpoints:

- `POST /v1/images/generations/async` and `POST /v1/images/edits/async` run behind exactly the same middleware chain as the synchronous endpoints (auth, rate limit, task plugin routing, channel distribution) and answer `202` with a task id at once; a copy of the request is then run through the synchronous endpoint's own handler (`RelayTaskPluginEndpoint` → `Relay`) in the background, so reservation, retries and settlement are unchanged — the patch adds no billing code. Requests with `stream` set are rejected (parsed the same way as the synchronous endpoint).
- `GET /v1/images/tasks/<task_id>`: read-only token check, visible only to the token that submitted the task, not rate limited, not billed. Task records live in Redis for 24 hours (the final save is retried); a running task writes a heartbeat every minute and is reported as failed only after five minutes without one (its process is gone); a task still running 60 minutes after submission stops its heartbeat and is reported as timed out. A 2xx carrying only an error (refunded by the relay) fails the task.
- `GET /v1/images/files/<task_id>-<n>.<ext>` and `GET /v1beta/media/<op_id>-<n>.<ext>`: by default generated images are stored locally under the random task/operation id (with a configurable 256MB default decode/download cap via `APIFOO_ASYNC_IMAGE_MAX_DOWNLOAD_MB` up to 1024MB, streaming zero-copy base64 decoding for lossless 8K PNGs, both array and single-object `data` support, per-part fault tolerance for Gemini `thought` drafts while preserving failed final images via intact `*-response.json` disk spill rather than stripping to `{}` or bloating Redis) and removed after 24 hours by a cleaner started on boot. **Optional S3-compatible object storage (e.g., Cloudflare R2)**: when `APIFOO_ASYNC_R2_ENABLED=true`, generated images are uploaded directly via a pure-stdlib AWS SigV4 client (6-slot upload concurrency cap, retry on 408/429/5xx) and returned as 24-hour presigned GET URLs (or public-base URLs), with automatic fallback to local disk (`APIFOO_ASYNC_R2_FALLBACK_LOCAL=true` by default) while keeping existing local media routes fully compatible. Images returned as URLs are downloaded via New API's SSRF-protected client using `context.WithoutCancel(execCtx)` with a 2-minute download timeout. Background tasks clean up their own `FileSource` registrations on exit.
- Gemini native async `POST /v1beta/models/{model}:asyncGenerateContent` validates/rewrites only the path before auth, moving body-based modality inspection behind auth and overload protection.
- On a stop signal the process waits up to 50 seconds (paired with a 65s container stop grace period), cancels any still-unbilled tasks and waits for pre-consume refund completion before marking them failed, while preserving already-billed tasks.
- Environment: `APIFOO_ASYNC_IMAGE=true` enables it (off by default, identical to upstream); `APIFOO_ASYNC_IMAGE_DIR`, `APIFOO_ASYNC_IMAGE_PUBLIC_BASE`, `APIFOO_ASYNC_IMAGE_MAX_DOWNLOAD_MB` (per-image decode/download cap in MiB, default 256, max 1024), `APIFOO_ERR_REDACT_KEYWORDS` (optional comma-separated error message redaction keywords), `APIFOO_ASYNC_IMAGE_MAX_INFLIGHT` (default 200), `APIFOO_ASYNC_IMAGE_MAX_INFLIGHT_PER_USER` (default 20), `APIFOO_ASYNC_IMAGE_MAX_INFLIGHT_MB` (default 1024); optional S3/R2 storage vars: `APIFOO_ASYNC_R2_ENABLED` (default false), `APIFOO_ASYNC_R2_ENDPOINT`, `APIFOO_ASYNC_R2_BUCKET`, `APIFOO_ASYNC_R2_PREFIX`, `APIFOO_ASYNC_R2_ACCESS_KEY_ID`, `APIFOO_ASYNC_R2_SECRET_ACCESS_KEY`, `APIFOO_ASYNC_R2_PUBLIC_BASE_URL` (empty = presigned GET URL), `APIFOO_ASYNC_R2_PRESIGN_HOURS` (default 24, max 168), `APIFOO_ASYNC_R2_FALLBACK_LOCAL` (default true). Requires Redis.

### apifoo-alpha-search.patch

Codex 联网搜索：让地址在名单里的 OpenAI 类型渠道也能转发 `POST /v1/alpha/search`。

- 官方只让 Sub2API / NewAPI / Codex / 高级自定义类型的渠道转发这个地址；api.foo 从上游中转站进货的渠道是 OpenAI 类型，改渠道类型会连带改变普通聊天的转发方式，所以只在联网搜索入口按地址放行。
- 新配置 `APIFOO_ALPHA_SEARCH_HOSTS`：逗号分隔的上游域名（按域名后缀匹配）。为空（默认）时与官方完全一样。
- 放行后的转发和计费都是官方原来的流程：原样转发到 `<渠道地址>/v1/alpha/search`，成功按一次 `web_search_preview` 计费，上游报错不计费。
- 改动：新文件 `relay/apifoo_alpha_search.go`（另加测试），`relay/alpha_search_handler.go` 入口多一个判断。

Codex web search: lets OpenAI-type channels whose host is listed also relay `POST /v1/alpha/search`.

- Upstream only allows Sub2API / NewAPI / Codex / Advanced Custom channels on this path. api.foo's channels to its upstream relay are OpenAI-type, and changing their type would also change how ordinary chat requests are relayed, so the path is allowed by host instead.
- New option `APIFOO_ALPHA_SEARCH_HOSTS`: comma-separated upstream host suffixes. Empty (the default) means upstream behavior.
- Relaying and billing are upstream's own: the body is forwarded as-is to `<channel base>/v1/alpha/search`, a success bills one `web_search_preview` call, and an upstream error bills nothing.
- Changes: new file `relay/apifoo_alpha_search.go` (plus a test); one extra check at the entry of `relay/alpha_search_handler.go`.

### apifoo-reasoning-usage.patch

思考 token 照样按输出计费：有的上游（如 xAI / Grok）的 `completion_tokens` 只算正文，思考 token 单独写在 `completion_tokens_details.reasoning_tokens`，`total_tokens` = 输入 + 正文 + 思考；OpenAI 类型渠道原来只按 `completion_tokens` 计费，思考部分没算钱。

- 只在 `reasoning_tokens` > 0 且 `total_tokens` 正好等于 输入 + `completion_tokens` + 思考 时，把思考 token 加进输出 token 计费；纯思考截断单（`total_tokens <= 0` 且 `completion_tokens == 0`、`reasoning_tokens > 0`）按 `reasoning_tokens` 计输出防零扣费。标准 OpenAI 写法（`completion_tokens` 已含思考）对不上这个等式，不受影响。
- 非流式 `prompt_tokens == 0` 构造 `fallbackUsage` 前先折入并保留 `CompletionTokenDetails`；折入后同步更新 `usage.BillingUsage.OpenAIUsage`（Completion/Output/TotalTokens）与结算快照 `info.Generation.Usage`，覆盖 `/v1/chat/completions`（流式/非流式）、Chat → Responses 跨协议转发与 `/v1/responses`（`service.ApplyResponsesUsage` 非流式/流式/WebSocket）。
- 改动：新文件 `relay/channel/openai/apifoo_reasoning_usage.go`（另加测试），`relay/channel/openai/usage.go`、`relay/channel/openai/relay-openai.go`、`relay/channel/openai/responses_via_chat.go` 与 `service/responses_usage.go`。

Bills reasoning tokens as output: some upstreams (e.g. xAI / Grok) report only the visible text in `completion_tokens`, list reasoning tokens separately in `completion_tokens_details.reasoning_tokens`, and set `total_tokens` = prompt + completion + reasoning. OpenAI-type channels billed only `completion_tokens`, leaving reasoning unbilled.

- Only when `reasoning_tokens` > 0 and `total_tokens` equals exactly prompt + `completion_tokens` + reasoning are the reasoning tokens added to the billed completion tokens; pure-reasoning truncated responses (`total_tokens <= 0` and `completion_tokens == 0` with `reasoning_tokens > 0`) bill `reasoning_tokens` to prevent zero-billing. Standard OpenAI usage (reasoning already inside `completion_tokens`) never matches, so it is unaffected.
- Preserves `CompletionTokenDetails` and folds reasoning before `fallbackUsage` on non-stream `prompt_tokens == 0`, syncs `info.Generation.Usage` for settlement across `/v1/chat/completions` and Chat-to-Responses handlers, and applies the same fold to `/v1/responses` (`service.ApplyResponsesUsage` for non-stream, SSE, and WebSocket).
- Changes: new file `relay/channel/openai/apifoo_reasoning_usage.go` (plus tests), plus calls in `relay/channel/openai/usage.go`, `relay/channel/openai/relay-openai.go`, `relay/channel/openai/responses_via_chat.go`, and `service/responses_usage.go`.

### apifoo-sse-error-partial-usage.patch

Claude SSE 流内报错保计费：当 Claude 上游在 SSE 流里已经下发 `message_start`（含 `input_tokens`、`cache_creation_input_tokens`、`cache_read_input_tokens` 等非零用量）后，在尚未向客户端输出正文前又中途返回 `event: error`（如 `upstream_error` / `api_error` / `overloaded_error`）时，官方按 `!started` / `!hasOutput` 退回预扣、记 0 计费。如果上游已经为缓存写入/输入扣费，中转站就会白赔。

- 仅当错误来自 Claude 上游 `event: error`（`error_type == claude_error`）且已观测到非零 Claude 用量（输入、输出、缓存读、缓存写 5m/1h 任一 > 0）时生效；客户端写失败、JSON 解析损坏、传输超时等保持官方原样。
- 保留上游已报告的精确用量照常计费（不跑本地文本估算，避免把被过滤的 thinking 虚增进输出）、向客户端透传一次错误帧（含 `apiErr.GetErrorCode()` 提取的 `code`）、显式跳过重试且不触发渠道自动禁用；`logs.other.stream_status` 仍记录 `response_status: "failed"` 便于排查。
- 尚未观测到任何 token 前报错（如首帧 `event: error`、`ping` 后报错、或 `message_start` 全 0 token 后报错）仍保持官方原样 0 计费与 failover/重试。
- 覆盖 Claude 原生 `/v1/messages`、OpenAI Chat 兼容 `/v1/chat/completions`、OpenAI Responses `/v1/responses`、Gemini 兼容、AWS Bedrock 流式及 `apifoo-drain` 断开续读协同。
- 改动：新文件 `relay/channel/claude/apifoo_sse_error_partial_usage.go`（另加测试），`relay/channel/claude/relay-claude.go` 与 `relay/channel/claude/relay_responses.go` 收尾判断。

Bill observed Claude stream usage on mid-stream SSE errors: when a Claude upstream sends `message_start` with non-zero usage (such as `input_tokens`, `cache_creation_input_tokens`, or `cache_read_input_tokens`) and then emits an SSE `event: error` before visible output is delivered, upstream New API refunds the request (`!started` / `!hasOutput`). When upstream relays bill for those cache writes/reads, the gateway absorbs the loss.

- Applies only when the error is a Claude upstream error event (`error_type == claude_error`) and non-zero Claude usage has already been observed; client write failures, malformed JSON frames, and transport errors keep upstream behavior.
- Bills the exact upstream-reported usage without running local text estimation, forwards a single protocol error event to the client, marks the error skip-retry (preventing retries and automatic channel disabling), and preserves `stream_status.response_status = "failed"` in the log metadata.
- Errors before any token is observed (first-frame errors, errors after `ping`, or all-zero `message_start` usage) remain unbilled and eligible for failover/retry.
- Covers Claude `/v1/messages`, OpenAI Chat `/v1/chat/completions`, OpenAI Responses `/v1/responses`, Gemini-compat streams, AWS Bedrock streams, and `apifoo-drain` client-disconnect draining.
- Changes: new file `relay/channel/claude/apifoo_sse_error_partial_usage.go` (plus tests), and stream-finish handling in `relay/channel/claude/relay-claude.go` and `relay/channel/claude/relay_responses.go`.

## 许可证 · License

GNU Affero General Public License v3.0，见 [LICENSE](LICENSE)。原项目版权和附加条款（NOTICE）归 New API 贡献者：
Frontend design and development by New API contributors.
