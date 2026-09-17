# MQ 包

消息队列封装。Kafka 与 Pulsar 两种后端，统一的生产者/消费者抽象 + DLQ + OTel 链路追踪。

## 包列表

| 包 | 用途 | 稳定性 | 覆盖率 |
|---|---|---|---|
| [xkafka](xkafka) | Kafka 客户端（confluent-kafka-go，DLQ + OTel） | Stable | 88.5% |
| [xpulsar](xpulsar) | Pulsar 客户端（pulsar-client-go，DLQ + OTel） | Stable | 99.5% |

## 共享底层

- `internal/mqcore`：通用消费循环 `RunConsumeLoop`，**handler panic 不补 recover，刻意 fail-fast**（见 [Fail-Fast 消费循环](Fail-Fast-消费循环模式)）

## 选型指南

| 场景 | 用 |
|---|---|
| 已有 Kafka 集群、需要兼容现有生态 | [xkafka](xkafka) |
| 多租户、延迟队列、灵活订阅模式 | [xpulsar](xpulsar) |

## 相关

- [Fail-Fast 消费循环模式](Fail-Fast-消费循环模式)
- [可观测性栈](可观测性栈)
- [API 清单 MQ 段](API-清单)
