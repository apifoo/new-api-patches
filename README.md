# api.foo 对 New API 的修改 · Modifications to New API used by api.foo

[api.foo](https://api.foo) 运行的是开源项目 [New API](https://github.com/QuantumNous/new-api)（GNU AGPL v3.0）加上本仓库里的补丁。
按 AGPL v3 第 13 条，这里公开我们改过的全部源码。

api.foo runs the open-source project [New API](https://github.com/QuantumNous/new-api) (GNU AGPL v3.0) with the patch in this repository applied.
Per Section 13 of the AGPL v3, this repository publishes the complete set of our source modifications.

## 怎么得到完整源码 · How to get the complete source

线上版本号见 `https://api.foo/api/status` 里的 `version`（与官方版本号相同）。

The running version is the `version` field of `https://api.foo/api/status` (same as the upstream release tag).

```bash
git clone --depth 1 --branch <version> https://github.com/QuantumNous/new-api.git
cd new-api
git apply ../apifoo-drain.patch
printf '%s' "<version>" > VERSION
docker build -t new-api-patched .
```

## 补丁说明 · What the patch does

`apifoo-drain.patch` 只改 `relay/helper/stream_scanner.go`（另加一个测试文件）：

- 默认行为与官方完全一样。
- 设置 `APIFOO_DRAIN_ON_CLIENT_GONE=true` 后，流式请求中客户端中途断开时，不再立即关闭上游连接，而是丢弃输出、读完上游响应，按上游返回的真实用量计费（最长 30 分钟）。
- `APIFOO_DRAIN_HOSTS`：只对这些上游域名生效（逗号分隔，按域名后缀匹配；空 = 全部上游）。

It changes only `relay/helper/stream_scanner.go` (plus a test file):

- Default behavior is identical to upstream.
- With `APIFOO_DRAIN_ON_CLIENT_GONE=true`, when a client disconnects mid-stream the upstream connection is kept open, output is discarded, and the request is billed by the upstream's reported usage (up to 30 minutes).
- `APIFOO_DRAIN_HOSTS`: comma-separated upstream host suffixes the behavior applies to (empty = all upstreams).

## 许可证 · License

GNU Affero General Public License v3.0，见 [LICENSE](LICENSE)。原项目版权和附加条款（NOTICE）归 New API 贡献者：
Frontend design and development by New API contributors.
