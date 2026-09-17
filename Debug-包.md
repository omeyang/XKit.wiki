# Debug 包

运行时调试服务。通过 Unix Socket 暴露内省接口，避免 HTTP 调试端口被外部访问。

## 包列表

| 包 | 用途 | 稳定性 | 覆盖率 |
|---|---|---|---|
| [xdbg](xdbg) | Unix Socket 调试服务（goroutine/heap/stack 等） | Stable | 90.5% |

## 配套 CLI

- `cmd/xdbgctl`：命令行客户端（覆盖率 91.1%）

## 相关

- [概念：可观测性栈](可观测性栈)
- [API 清单 xdbg 段](API-清单#pkgdebugxdbg)
