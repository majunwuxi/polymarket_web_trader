## ADDED Requirements
### Requirement: 常见球队中文名兜底
组合其他场次 SHALL 对已识别的球队提供中文显示。
#### Scenario: 未维护中文名的已识别球队
- **WHEN** 来源名称匹配已知球队且没有维护中文名
- **THEN** 对阵和选项使用相同的中文名称。
