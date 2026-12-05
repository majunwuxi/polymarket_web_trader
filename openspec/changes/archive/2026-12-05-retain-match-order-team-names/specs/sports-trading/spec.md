## ADDED Requirements
### Requirement: 大小盘口显示对阵队名
本场订单的大小盘口 SHALL 显示对阵队名，优先使用对应赛事已维护的中文名。
#### Scenario: 跨赛事组合
- **WHEN** 组合包含本场和其他赛事大小盘口
- **THEN** 各自显示正确的对阵队名、方向和盘口。
