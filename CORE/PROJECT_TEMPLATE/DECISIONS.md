# Decisions

## 用途

以轻量决策记录保存重要选择、理由、替代方案和后果，避免未来人员或 Agent 重复推断或无意推翻既有决定。

## 记录格式

### [Decision ID]：[标题]

- Decision ID：`DEC-[编号]`
- Decision Level：[Level 1 / Level 2 / Level 3]
- 日期：[YYYY-MM-DD]
- 状态：[提议 / 已批准 / 已否决 / 已替代]
- Problem：[需要解决的问题、约束和影响范围]
- Options Considered：[考虑过的选项及其主要利弊]
- Recommendation：[建议采用的选项及理由]
- Owner Approval：[Level 1 填写“不适用”；Level 2 或 Level 3 填写批准人和明确结论]
- Approval Date：[YYYY-MM-DD；未批准时填写“待批准”]
- Evidence：[批准记录、评审材料、验证结果或其他可追溯证据的位置]
- Rollback Plan：[回退条件、步骤和负责人；不可回退时明确说明]
- 后果与风险：[正面、负面及后续影响]
- 关联项：[文件、任务或替代本决策的新 Decision ID]

决策分级与批准要求以 `CORE/DECISION_POLICY.md` 为准。Level 2 和 Level 3 未取得所需批准前不得标记为“已批准”或执行。

## 决策记录

[从此处追加；Decision ID 必须唯一。不得回写历史结论，变更时新增记录并标明替代关系。]
