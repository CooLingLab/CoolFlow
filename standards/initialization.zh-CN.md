# 项目初始化契约

[English](initialization.md) | **简体中文**

**Skill 调用方式：**“使用 coolflow-init 初始化这个空项目。”

这是**初始化，不是产品发现或实现**。

## 范围与空目录前提

coolflow-init Skill 仅用于全新的空目标项目。

- 目标根目录必须不包含任何条目，或只包含一个名为 .git 的根级条目。
- .git 条目可以是目录（普通 Git 仓库）或普通文件（Git worktree）。
- 只有当 Claude Code 创建的根级 .claude/ 目录满足下方严格的
  [Agent harness 元数据豁免](#agent-harness-元数据豁免)规则时才被忽略。
- 检查所有根目录条目，包括隐藏文件。应用豁免后，任何其他文件、目录或符号链接都会使目标变为
  非空。
- 如果目标非空、有歧义、不可访问或无法可靠检查，Skill 必须**在写入任何内容之前**停止。它不得
  为了满足目录条件而删除、移动、重命名或覆盖文件。
- 不要把 Skill 自身的安装目录或 CoolFlow 源仓库误认为目标项目。

此限制适用于 coolflow-init。**不要对已有项目使用该 Skill。** 请遵循
[Getting Started 中的已有项目采用流程](../GETTING_STARTED.zh-CN.md)。

### Agent harness 元数据豁免

Claude Code 会在它打开的每个目录中、在 Skill 运行之前创建根级 `.claude/` 目录。这是 Agent
元数据而非项目内容，因此预检只在以下约束下忽略它：

- `.claude` 必须是真实目录，不能是普通文件或符号链接。
- 其直接子条目（如果有）必须全部是以下之一：
  - `.cc-writes/`：Claude Code 用于原子写入暂存的真实目录。它通常为空；将其内容视为临时
    Agent 状态，不进行检查。
  - `settings.local.json`：用户批准本地权限时创建的普通文件。
- 空的 `.claude/` 目录在豁免范围内。
- `.cc-writes` 必须是真实目录，`settings.local.json` 必须是普通文件；同名符号链接不在豁免
  范围内。
- `.claude/` 中的任何其他条目——包括 `settings.json`、`commands/`、`agents/` 或 `skills/`
  ——都会使目标不合格。

豁免只影响资格判断。Skill 不得读取 `settings.local.json` 的内容，不得修改、删除、复制或记录
该元数据，也不得在 `.claude/` 内创建文件，但用户在[可选的项目级 CoolFlow Skill](#可选的项目级-coolflow-skill)
中接受安装的 Skill 文件夹除外。除这些文件夹外，初始化后该元数据保持不变。

根级的 `CLAUDE.md`、`.mcp.json`、`.gitignore`、`.DS_Store` 或任何其他条目仍不合格。其他
Agent 的项目配置目录不在豁免范围内；未经更新本契约，不得扩展此规则。

## 必需结果

- 遵循[标准应用文档树](documentation.zh-CN.md#标准应用文档树)；不要在该文档树之外发明额外的
  默认文件夹或文件。
- 空目录前提通过后，创建：
  - AGENTS.md
  - README.md
  - docs/documentation.md
  - docs/coolflow.yml
  - docs/development-flow.md
  - docs/product.md（项目级 Product Brief，**不是 PRD**）
  - docs/roadmap.md
  - docs/domain.md
- 使用 .gitkeep 确保 docs/features/、docs/work/ 和 docs/work/archive/ 作为仅存在于 Git 的空
  目录而存在。
- 初始化期间**不要**创建 docs/solutions/ 或 docs/adr/；两者都是可选的，只有当已验证的可复用
  发现或重要决策需要时才出现。
- **AGENTS.md** 保留稳定的工作规则，并指向本地文档规范和[上下文偏好](documentation.zh-CN.md#coolflow-上下文偏好)。
- 复制默认 `context_mode: auto` 的 `docs/coolflow.yml`，以及可离线按需查阅八阶段和三个 Loop 的本地参考 `docs/development-flow.md`。
- 将完整的 templates/project/docs/documentation.md 复制到 docs/documentation.md。初始化后它
  是项目的本地标准，可以独立演进，无需访问 CoolFlow。
- 用**模板**填写其他文档，而不是编造产品事实。模板已带 `status: not_started` 和 `related_steps`
  的第 1～5 步进展卡片；不要添加用户未提供的进展或下一步。如果用户提供实际事实，只填写其授权
  的部分；否则正文占位保持 `To decide`。
- **不要**创建 docs/work/001-mvp/、spec.md、PRD、原型、任务文件、应用代码、依赖项、CI 或架构
  决策。
- 对路径和必需标题运行一致性检查，然后提出[可选的项目级 Skill 安装](#可选的项目级-coolflow-skill)。
  报告创建的文件、已安装的 Skill、任何验证限制以及下一个可选操作。停止，不开始 Brainstorm。

## 可选的项目级 CoolFlow Skill

除 `coolflow-init` 外，CoolFlow Skill 都作用于单个项目，因此推荐默认装在该项目中：不会出现在无关
项目里，随仓库共享给团队，并保持项目初始化时的版本。没有这些 Skill，项目仍然完整可用；这是推荐
做法，不是必需安装。

必需结果创建并验证后，Skill 提出一次安装：

- 提供 `coolflow-advisor`、`coolflow-docs-review`、`coolflow-docs-update` 和
  `coolflow-skill-creator`。绝不把 `coolflow-init` 装进目标项目；它在项目存在之前运行，保留在
  用户级。
- 写入前先以**多选**方式询问：四个 Skill 各为一个独立选项，用户可选任意子集、全选或全不选。宿主有
  多选提问工具时使用它；否则列出选项并接受用户指明的子集。每个选项附一行触发场景说明（取自权威仓库归档中该 Skill 的 description；Skill 在询问前先把归档下载到本次运行的临时目录，用户选择之前不向目标写入任何内容），并说明目标目录。不预选任何项；只安装用户明确选中的 Skill。用户一个都不选、
  拒绝或未答复时，不写入任何 Skill 文件，并说明以后如何安装。
- 使用当前 Agent 文档规定的项目级 Skills 目录，例如 Claude Code 的 `.claude/skills/<skill-name>/`。
  如果 Agent 不支持项目级 Skill 或其目录没有文档说明，不要猜测路径；说明情况，不安装任何内容。
- 从权威仓库的 `main` 分支（与模板来源相同）复制每个已接受 Skill 的完整文件夹，保留名称和全部
  文件。逐字节获取，例如从下载到本次运行临时目录中的仓库归档提取；不得重新输入或概括 Skill 文件。
- 不覆盖同名的已有 Skill 文件夹，Agent 配置目录中的其他条目保持不变。
- 如果宿主阻止写入，例如用户拒绝了权限提示，说明哪些 Skill 未安装；不要绕过限制。
- 报告安装路径，说明提交这些文件即可与团队共享，并提醒移除用户级的同名副本，让 Agent 只加载一个
  版本。

已有项目可以在批准的采用计划中以项目级安装同样的 Skill。用户级安装仍然可用，例如在决定采用
CoolFlow 之前先评估一个项目。

## 已有项目采用（与本 Skill 分开）

- 绝不要在非空项目中调用 coolflow-init。
- 对于已有项目，遵循 [Getting Started](../GETTING_STARTED.zh-CN.md)
  中的先检查流程。
- 先检查现有架构、指令、文档、约定和相关工作。总结实际状态，并提出最小、有用的选择性采用计划。
- 在用户批准具体计划之前，不要创建完整的 CoolFlow 文档树或修改任何文件。
- 批准后，只修改已商定的文件。保留现有内容、项目特定指令、代码和未提交工作。报告冲突，而不是
  悄悄替换任何内容。
- 采用 CoolFlow 不要求从 Idea 重新开始，也不要求采用每一个 CoolFlow 阶段。

## 模板来源与路径解析

标准模板位于 CoolFlow 源仓库的 `templates/project/`。当 coolflow-init 作为 Skill 全局安装时，
它必须在目标目录预检通过后，从权威 CoolFlow GitHub 仓库获取标准与模板。

- 不要从 Skill 安装路径、Agent 配置目录或目标项目目录推断 CoolFlow 仓库根目录。
- 不要期望 `standards/` 或 `templates/` 位于已安装 Skill 旁边或 Agent 配置目录内。
- 不要在目标应用中创建 CoolFlow `standards/` 或 `templates/` 的本地副本。只复制本契约列出的
  必需项目文件。
- 逐字节获取每个源文件。会摘要、转换或截断内容的工具不算获取了源文件。
- 如果无法完整获取权威源文件，请在写入前停止并报告不可用的来源。

将必需文件复制到目标路径；只替换明确支持的占位符。文档模板实现[源标准](documentation.zh-CN.md)，
且不包含仅 CoolFlow 使用的文件链接；修改标准时保持两者一致。

## 验收检查

1. 七个必需文档和 `docs/coolflow.yml` 均存在。配置默认为 `auto`，本地文档规范和流程参考均可离线使用。
2. 必需目录在 Git 中存在。
3. 没有创建意外的代码、依赖项、产品计划或初始工作目标。
4. Skill 接受空目录、仅包含根级 .git 元数据（目录或普通文件）的目录，以及上述任一情况加上
   仅限豁免范围内的 Claude Code harness 元数据（`.claude/` 为空，或仅包含 `.cc-writes/`
   和/或 `settings.local.json`）；该元数据保持不变。
5. Skill 在任何来源查找、网络请求或写入之前，拒绝所有其他根级条目——包括隐藏文件和
   `.claude/` 中未识别的条目；拒绝时保持目标不变，且不触发标准/模板路径搜索。
6. 已有项目采用流程先检查，在用户批准具体计划前不做任何修改。
7. 文件和报告不包含编造事实。
8. Skill 在安装项目级 Skill 前以多选方式询问，每个 Skill 一个选项，附一行触发说明，且不预选。拒绝、
   一个都不选或未答复时不留下任何 Skill 文件；接受时在 Agent 文档规定的项目级目录中，只安装选中的、
   与权威来源一致的完整 Skill 文件夹，绝不包括 `coolflow-init`，且不改变 `.claude/` 中已有的条目。

**翻译说明：** 本文是英文 [Project initialization contract](initialization.md) 的中文翻译。英文
是权威版本；如出现歧义，以英文为准。
