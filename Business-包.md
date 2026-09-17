# Business 包

业务公共能力封装：与具体业务无关、但服务于业务的复用层（Token/认证客户端等）。

## 包列表

| 包 | 用途 | 稳定性 | 覆盖率 |
|---|---|---|---|
| [xauth](xauth) | 认证服务客户端（Token + 平台信息 + 双层缓存） | Stable | 95.0% |

## 相关

- [Storage 包](Storage-包) - xcache 是 xauth 的双层缓存底层
- [Context 包](Context-包) - 平台信息通过 xplatform 注入 ctx
- [API 清单](API-清单) - 公开 API 列表
