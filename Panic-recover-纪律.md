# Panic recover 纪律

## 何时 recover、何时不 recover

| 场景 | 决策 | 理由 |
|---|---|---|
| 包**内拥有** goroutine 的回调（xpool worker, xhealth statusListener, xelection observe, xconf onChange） | **必须 recover** | goroutine 是包的资产，panic 会让整个进程崩，必须隔离 |
| 业务方传入的 handler 在**业务方代码**触发 panic（xkafka/xpulsar `ConsumeLoop` 的 handler） | **刻意不 recover**（fail-fast） | handler 是业务代码，panic 表明业务 bug；自动 recover 掩盖问题 |
| 用户调用 `MarshalJSON` 等接口实现 | 入口包装 recover | 防御第三方代码污染调用栈 |

## XKit 实际案例

### Recover 的：
- [xpool.safeHandle](xpool)：worker 包装 handler，外层 recover 防止 worker 死亡
- [xhealth.statusListener](xhealth)：状态回调（FG-M fix 添加 recover）
- [xconf.safeCallback](xconf)：配置变更回调
- [xelection.observe](xelection)：watch 中断/session 过期回调
- [xjson.PrettyE](xjson)：拦截 MarshalJSON panic 转 ErrMarshal
- [xdbg.safeCallback](xdbg)

### 不 recover 的：
- [mqcore.RunConsumeLoop](internal-mqcore) → 透传给 xkafka/xpulsar ConsumeLoop
- 业务方传给 xrun 的 Job

## 嵌套 recover：防 logger 二次崩

```go
func safeHandle(handler func(T), task T) {
    defer func() {
        if r := recover(); r != nil {
            // 外层 recover 防 handler panic
            defer func() {
                _ = recover()  // ← 内层 recover 防 logger 自身 panic
            }()
            logger.Error("handler panic", slog.Any("panic", r))
        }
    }()
    handler(task)
}
```

理由：handler panic 后 logger 也可能 panic（如 typed-nil handler），不能让 logger 把 worker 拖死。

## panic value 保留 error 链

如果 `recover()` 返的值实现 `error` 接口，用 `%w` 保留：

```go
defer func() {
    if r := recover(); r != nil {
        if e, ok := r.(error); ok {
            err = fmt.Errorf("xjson: %w: %w", ErrMarshal, e)
        } else {
            err = fmt.Errorf("xjson: %w: %v", ErrMarshal, r)
        }
    }
}()
```

（xjson 实例）

## 相关

- 概念：[错误处理策略](错误处理策略)、[并发安全](并发安全)
- 模式：[Fail-Fast 消费循环](Fail-Fast-消费循环模式)
- 包：[xpool](xpool)、[xhealth](xhealth)、[xjson](xjson)、[mqcore](internal-mqcore)
