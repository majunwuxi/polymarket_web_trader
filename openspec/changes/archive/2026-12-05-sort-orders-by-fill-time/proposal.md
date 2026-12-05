# Proposal

## Why

交易记录按来源分组及创建时间分页，导致较早成交排在较晚成交之前。

## What Changes

- 单场订单按最近确认成交时间倒序，缺少成交时间的记录排在末尾。
- 钱包导入组合与本站组合按各自可核验的成交或确认时间合并倒序，分页保持顺序。

## Capabilities

### New Capabilities

### Modified Capabilities

- `sports-trading`: 交易记录按成交时间排序。

## Impact

影响交易记录页面、订单及组合列表接口和分页测试。
