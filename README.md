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
printf '%s' "<version>" > VERSION
docker build -t new-api-patched .
```

## 补丁说明 · What the patches do

### apifoo-drain.patch

`apifoo-drain.patch` 只改 `relay/helper/stream_scanner.go`（另加一个测试文件）：

- 默认行为与官方完全一样。
- 设置 `APIFOO_DRAIN_ON_CLIENT_GONE=true` 后，流式请求中客户端中途断开时，不再立即关闭上游连接，而是丢弃输出、读完上游响应，按上游返回的真实用量计费（最长 30 分钟）。
- `APIFOO_DRAIN_HOSTS`：只对这些上游域名生效（逗号分隔，按域名后缀匹配；空 = 全部上游）。

It changes only `relay/helper/stream_scanner.go` (plus a test file):

- Default behavior is identical to upstream.
- With `APIFOO_DRAIN_ON_CLIENT_GONE=true`, when a client disconnects mid-stream the upstream connection is kept open, output is discarded, and the request is billed by the upstream's reported usage (up to 30 minutes).
- `APIFOO_DRAIN_HOSTS`: comma-separated upstream host suffixes the behavior applies to (empty = all upstreams).

### apifoo-group-price.patch

分组专属价：让某个分组对「按表达式计价」的模型使用自己的价格。

- 新配置 `billing_setting.group_billing_expr`：JSON `{"分组::模型": "计价表达式"}`。没有或为 `{}` 时与官方完全一样。
- 只对全站计价方式是 `tiered_expr` 的模型生效；表达式编译失败会被忽略，退回全站价格。
- 预扣、结算、自动分组 / 跨组重试换组时都按请求实际所在分组的价格计算，分组倍率照常再乘。请求开始时就把全站价要读的请求参数 / 出图张数一并冻结，中途换到用全站价的组也收对；两边都没有分组价时，换组价格照官方冻结在请求开始时。
- `/api/pricing` 返回 `group_billing_expr`，模型广场按选中的分组显示该组价格。
- 生图请求的计价入参多一个参考图张数，表达式里用 `param("ref_images")` 读（JSON 的 `image` / `images`、上传改图表单里的 `image` / `image[]` 文件和网址，不含 `mask`；只放张数，不放图片内容），用于「参考图按张另收钱」的上游。

Per-group prices for models billed by expression:

- New option `billing_setting.group_billing_expr`: JSON `{"group::model": "billing expression"}`. Absent or `{}` means upstream behavior.
- Applies only to models whose billing mode is `tiered_expr`; an override that fails to compile is ignored (the model price is used).
- Reservation, settlement and auto-group / cross-group retries all use the price of the group the request is actually in; the group ratio still applies. The request inputs the model expression reads (params / image count) are frozen at the start even when a group price is used, so a mid-request switch to a group on the model price still bills correctly; with no group price on either side, a group switch keeps the price frozen as upstream does.
- `/api/pricing` returns `group_billing_expr`, and the pricing page shows the selected group's own price.
- Image requests expose the number of reference images to billing expressions as `param("ref_images")` (JSON `image` / `images`, multipart `image` / `image[]` files and URL values, `mask` excluded; only the count, never the image payload), for providers that bill each reference image.

## 许可证 · License

GNU Affero General Public License v3.0，见 [LICENSE](LICENSE)。原项目版权和附加条款（NOTICE）归 New API 贡献者：
Frontend design and development by New API contributors.
