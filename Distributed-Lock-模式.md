# Distributed Lock

## 问题

跨进程互斥：多副本同时只能一个执行某操作。

## XKit 实现

[xdlock](xdlock) 提供两种后端：

| 后端 | 适用 |
|---|---|
| Redis NX + Lua | 已有 Redis；高频短期锁 |
| etcd concurrency.Mutex | 强一致；带 lease |

## 使用模板

```go
import "github.com/omeyang/xkit/pkg/distributed/xdlock"

l, err := xdlock.NewRedis(redisClient, "lock:my-op",
    xdlock.WithTTL(30*time.Second),
    xdlock.WithTries(10),
)
if err != nil { return err }
defer l.Close()

held, err := l.Lock(ctx)
if err != nil { return err }
if !held { return ErrBusy }
defer l.Unlock(ctx)

// 临界区
return doWork(ctx)
```

## 关键陷阱

### 1. 误释放他人的锁

A 持锁，TTL 30s，A 卡了 35s，TTL 过期 → 锁自动释放 → B 获得锁。此时 A 恢复，调 Unlock → **释放了 B 的锁**。

**XKit 解法**：每次 Lock 生成唯一 token，Unlock 用 Lua 比对 token 才删 key：

```lua
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
end
return 0
```

### 2. TTL 选择

- 太短：临界区还没结束就过期
- 太长：进程崩了之后久不释放

**Renew 模式**：临界区内主动续期（XKit 不内置心跳，由调用方决定）。

### 3. 时钟漂移

Redlock 算法依赖多 Redis 实例时钟一致。XKit 不实现 Redlock（单 Redis 已够大多数业务）。

## 何时选 xdlock vs 其他

| 场景 | 用 |
|---|---|
| 短期临界区互斥 | [xdlock](xdlock) |
| 长期持有 leader 身份 | [xelection](xelection) → [Leader Election](Leader-Election-模式) |
| 限并发（非互斥） | [xsemaphore](xsemaphore) |
| 定时任务去重 | [xcron](xcron)（内置锁） |

## 相关

- 包：[xdlock](xdlock)、[xsemaphore](xsemaphore)、[xelection](xelection)、[xcron](xcron)
- 模式：[Leader Election](Leader-Election-模式)
