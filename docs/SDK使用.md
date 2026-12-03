# SSP SDK 使用

Go 从 `client` 构造请求和解析响应，TypeScript 可从 `sat-subscription-protocol` 根入口导入同类函数。完整用法见 [Go 示例](../examples/go/main.go) 与 [TypeScript 示例](../examples/typescript/main.mjs)。

- 用 `NewRequestID` / `newRequestId` 创建请求编号，再生成 Publish、Subscribe、Unsubscribe 或 SubscriptionsRequest。
- 把完整报文写入已认证长流。读取响应时按 Kind 和请求编号分流。发布投递也使用 Publish，编号由网关生成。
- `ActionResult.success` 表示操作是否成功，失败时读取 `error_code`。订阅查询成功读取 `SubscriptionsResponse.channels`。
- 服务端每条长流创建独立 Session，传入认证公钥、订阅 Backend 和广播 Dispatcher。Go 的订阅修改和广播只返回错误，查询返回频道列表和错误。TypeScript 修改与广播返回 void，查询返回频道列表，失败时抛错。
