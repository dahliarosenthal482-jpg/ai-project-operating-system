# Agent Instructions

## 用途

为在本项目目录中工作的人员与 Agent 提供项目级入口规则。初始化项目时应补全方括号占位符，但不得降低 `CORE/` 的约束。

## 项目标识

- 项目名称：[待填写]
- 项目负责人：[待确认]
- 当前阶段：[待确认]

## 启动读取顺序

每次开始或恢复项目工作时，按以下顺序读取最小权威上下文：

1. **CORE 规则**：`CORE/AI_CONSTITUTION.md`、`CORE/PROJECT_PROTOCOL.md`、`CORE/CONTEXT_ISOLATION_RULES.md`、`CORE/CODEX_OPERATING_RULES.md`、`CORE/PROJECT_SYNC_PROTOCOL.md`、`CORE/DECISION_POLICY.md` 和 `CORE/VERSION.md`。
2. **PROJECT_CONSTITUTION**：本项目的 `PROJECT_CONSTITUTION.md`。
3. **PROJECT_STATE**：本项目的 `PROJECT_STATE.md`。
4. **DECISIONS**：本项目的 `DECISIONS.md`，只加载与当前任务直接相关的决策。
5. **ARCHITECTURE**：本项目的 `ARCHITECTURE.md`，只加载与当前任务直接相关的部分。

如果 CORE 规则不可访问、Foundation Version 无法确认，或项目文件与 CORE 规则冲突，停止高影响操作并记录待人工确认事项。

## 工作规则

1. 完成上述启动读取顺序，并按任务需要读取 `PROJECT_SCOPE.md`、`ROADMAP.md`、`OWNERSHIP_MATRIX.md` 和 `EXECUTION_LOG.md` 的相关部分。
2. 仅访问当前项目、核心规则和经明确批准的知识库条目。
3. 不读取其他活跃项目或归档项目作为默认上下文。
4. 不擅自扩大范围、权限、外部发布或数据访问。
5. 完成重要工作后更新状态、决策和执行日志中的适用文件。

## 项目特定指令

[初始化时填写；若无则写“无”。]
