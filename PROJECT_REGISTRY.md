# Project Registry

## 用途

集中登记未来创建的所有 AI 项目，为项目发现、责任确认、状态追踪和恢复提供最小索引。本文件只保存项目级元数据，不保存具体业务上下文。

## 字段定义

| 字段 | 说明 |
|---|---|
| Project ID | 项目的唯一、稳定标识；创建后不得复用 |
| Name | 项目的正式名称 |
| Purpose | 项目目的的简短说明，不包含敏感或详细业务上下文 |
| Status | 项目生命周期状态 |
| Repository | 项目权威版本库地址或位置 |
| Owner | 对项目最终负责的人员或角色 |
| Current Phase | 当前执行阶段；应与项目的 `PROJECT_STATE.md` 一致 |

## 状态值

- `Proposed`：已提出，尚未批准启动。
- `Active`：正在执行。
- `Paused`：经确认暂时停止。
- `Completed`：已满足结束条件。
- `Archived`：已完成归档流程。
- `Cancelled`：经确认终止。

## 登记规则

1. 项目正式创建时新增一行，并指定唯一 Project ID 和 Owner。
2. 状态、仓库、Owner 或 Current Phase 变化时更新对应行。
3. `Current Phase` 以项目自身 `PROJECT_STATE.md` 为权威来源；本登记表是索引，不替代项目状态文件。
4. 项目归档后保留登记行，不删除或复用其 Project ID。
5. 未明确的信息填写 `待确认`，不得自行推断。

## 项目登记表

| Project ID | Name | Purpose | Status | Repository | Owner | Current Phase |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — |

