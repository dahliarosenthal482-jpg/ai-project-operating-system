# Knowledge Entry Template

## 用途

定义内容进入 `KNOWLEDGE_LIBRARY/` 时必须具备的标准字段和审核信息，确保跨项目知识可复用、可追溯、可复核且不会携带项目专属上下文。

## 使用要求

1. 每个知识条目使用独立文件，并填写所有必填字段。
2. 未通过审核的条目不得标记为 `Approved`，也不得被项目默认加载。
3. 不适用的字段填写 `不适用` 并说明原因，不得静默删除字段。
4. 条目不得包含凭据、个人敏感数据、客户数据或项目专有内容。

## 标准字段

### 标识

- Knowledge ID：[必填；唯一且不可复用]
- Title：[必填]
- Purpose：[必填；说明该知识解决什么通用问题]
- Foundation Version：[必填]

### 内容

- Summary：[必填；通用知识摘要]
- Guidance：[必填；可执行的通用指导]
- Validation Method：[必填；如何验证内容仍然有效]

### 来源与边界

- Source Category：[必填；公开资料 / 组织标准 / 经批准的项目提炼 / 其他]
- Source Reference：[必填；可追溯来源，不嵌入受限内容]
- Applicable Scope：[必填]
- Non-Applicable Scope：[必填]
- Known Limitations：[必填]
- Sensitivity Classification：[必填]

### 治理

- Owner：[必填]
- Reviewer：[必填]
- Approval Status：[Draft / Under Review / Approved / Deprecated / Withdrawn]
- Approval Date：[Approved 时必填]
- Last Reviewed Date：[必填]
- Next Review Date：[必填]

### 依赖与生命周期

- Dependencies：[必填；无则填写“无”]
- Supersedes：[无则填写“无”]
- Superseded By：[无则填写“无”]
- Change Summary：[必填]

## 知识正文

[只填写已经去项目化并符合适用范围的通用内容。]

