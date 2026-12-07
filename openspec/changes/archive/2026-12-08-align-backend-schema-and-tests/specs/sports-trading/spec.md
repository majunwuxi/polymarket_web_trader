## ADDED Requirements
### Requirement: 交易同步表结构受迁移检查覆盖
迁移检查 SHALL 跟踪订单同步和钱包组合活动表。
#### Scenario: 应用全部迁移
- **WHEN** 数据库升级至最新版本
- **THEN** 迁移检查不得将同步表判为应删除。
