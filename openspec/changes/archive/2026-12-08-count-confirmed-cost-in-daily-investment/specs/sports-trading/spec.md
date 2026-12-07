## ADDED Requirements
### Requirement: 每日投入包含已确认买入成本
每日盈亏 SHALL 将已确认的成交成本计入投入，即使盈亏待核实。
#### Scenario: 已确认成本但盈亏待核实
- **WHEN** 已确认成本的站内买入无法核实盈亏
- **THEN** 当日投入包含成交成本，返奖和已结算盈亏不受影响。
