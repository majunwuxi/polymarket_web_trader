## ADDED Requirements
### Requirement: 赛事市场选项顺序
赛事市场列表 SHALL 按选项索引升序返回各市场的选项。
#### Scenario: 批量读取多个市场
- **WHEN** 原始选项记录未按索引保存
- **THEN** 每个市场的选项仍按索引升序返回。
