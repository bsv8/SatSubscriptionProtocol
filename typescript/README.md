# sat-subscription-protocol

SSP V1 无网络 SDK。客户端用 `newPublish`、`newSubscribe`、`newUnsubscribe` 和 `newSubscriptionsRequest` 构造请求。响应中 `ActionResult` 提供成功状态和错误码，`SubscriptionsResponse` 提供频道列表。认证、分帧和在线投递由应用负责。

```bash
pnpm install --frozen-lockfile
pnpm run build
pnpm test
```

[报文结构](../spec/v1/ssp.cddl) · [SDK 用法](../docs/SDK使用.md)
