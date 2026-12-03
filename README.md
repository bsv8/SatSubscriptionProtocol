# SSP V1

SatSubscriptionProtocol 是免费的订阅广播协议。外层连接提供认证公钥和完整 SSP 帧，Go 和 TypeScript SDK 负责确定性 CBOR、请求校验、订阅状态机与 Session 内请求去重。

libp2p 协议 ID 为 `/ssp/1.0.0`。外层 Wire 为 `[1, kind, document_cbor]`，其中 `kind` 是消息类型，`document_cbor` 是内层文档的原始 CBOR 字节。

| Kind | 消息 | 内层文档 |
| --- | --- | --- |
| 1 | Publish，发布和广播投递 | `[request_id, channel, content_json]` |
| 2 | Subscribe，订阅频道 | `[request_id, channel]` |
| 3 | Unsubscribe，取消订阅 | `[request_id, channel]` |
| 4 | SubscriptionsRequest，查询订阅 | `[request_id]` |
| 5 | SubscriptionsResponse，订阅列表 | `[request_id, channels]` |
| 6 | ActionResult，动作结果 | `[request_id, success, error_code]` |

`request_id` 是 32 字节请求编号。成功时 `error_code` 为空，失败时为 `INVALID_REQUEST`、`REJECTED` 或 `INTERNAL_ERROR`。同一 Session 内重复编号静默丢弃。发布只表示服务端接受请求，投递由网关负责。

网关、钱包和 CLI 应从同一版源码构建并一起切换。V1 严格解析当前数组结构，旧的四字段动作结果、三字段订阅列表和账单消息都会被拒绝。

- [正式 CDDL](spec/v1/ssp.cddl)
- [SDK 用法](docs/SDK使用.md)
- [SDK 设计](docs/SDK设计.md)
- [身份与传输](docs/身份与传输层设计.md)

本地验证使用 `go test ./...`、`pnpm --dir typescript test` 和 `bash scripts/test-integration.sh`。跨语言入口比较确定性 Wire、双向解析、稳定错误码、订阅状态与 Session 响应。
