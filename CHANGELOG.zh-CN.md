# 更新日志

[English](CHANGELOG.md)

按版本记录主要改动。日期为发布日期（UTC+8）。下载文件和验证说明见 [GitHub Releases](https://github.com/sihuangtech/probelune-contracts/releases)。

## [0.1.1] - 2026-11-03

v0.1.1 的源码快照于 2026-11-04 更新过。

### 新增

- UDP 检测，支持限定长度的文本或十六进制请求，以及可选的响应断言。
- 共享检测类型目录，区分持续监测和一次性诊断，通过 `GET /check-types` 提供。
- 共享的节点能力要求，调度和手动诊断使用同一套规则。
- 可用性历史接口，监测和公开状态页都可以设置回看范围和色块时长。
- 监测原始历史支持按时间、状态、阶段和节点筛选，并支持分页。
- 诊断任务新增可选的 `batch_id` 和 `monitor_id`，现有 v1 客户端可以忽略。

### 变更

- README 介绍所有 Probelune 组件，并说明重新发布的标签如何直接拉取模块。

## [0.1.0] - 2026-11-03

### 新增

- 协议 v1 数据模型，覆盖持续监测、节点租约、一次性诊断和结果。
- 检测参数校验、稳定的运行标识、CIDR 访问策略和 DNS 地址固定。
- 可选的 `certificate_min_days` 断言（0 表示关闭，范围 1-365 天）。节点必须声明 `certificate_expiry` 能力才会收到这类检测。
- 协议和 API 文档、JSON Schema 和 OpenAPI 入口。

### 说明

- `v0.1.0` 标签重新发布过。公共 Go 代理和校验数据库中的旧记录无法替换。

[0.1.1]: https://github.com/sihuangtech/probelune-contracts/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/sihuangtech/probelune-contracts/releases/tag/v0.1.0
