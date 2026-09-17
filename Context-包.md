# Context 包

`context.Context` 上增强：追踪 / 租户 / 平台 / 环境信息的注入与提取。所有跨包传递语义都从此处规定。

## 包列表

| 包 | 用途 | 稳定性 | 覆盖率 |
|---|---|---|---|
| [xctx](xctx) | Context 增强（追踪/租户/平台融合入口） | Stable | 97.7% |
| [xtenant](xtenant) | 租户信息 HTTP+gRPC 双协议中间件 | Stable | 96.8% |
| [xplatform](xplatform) | 平台信息（部署类型/平台 ID）管理 | Stable | 100.0% |
| [xenv](xenv) | 环境变量读取与解析 | Stable | 95.6% |

## 选型指南

| 我要... | 用 |
|---|---|
| 在请求处理链上传递 traceID/tenantID | [xctx](xctx) |
| HTTP/gRPC 服务端自动提取租户 | [xtenant](xtenant) |
| 知道当前部署环境是 dev/test/prod | [xplatform](xplatform) |
| 读取 ENV 变量（含类型转换、默认值） | [xenv](xenv) |

## 相关概念

- [Interface defined by consumer](接口由使用方定义)
- [Nil context defense](Nil-context-防御)

## 相关 ADR

- [0002 接口由使用方定义](ADR-0002-interface-defined-by-consumer)

## 相关 API

- [API 清单 Context 段](API-清单)
