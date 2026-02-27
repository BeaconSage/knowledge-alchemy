---
name: knowledge-alchemy
description: >
  Use this skill to capture and organize any content into structured Obsidian knowledge notes via R-P-T decomposition,
  or to initialize a new R-P-T knowledge base. Always invoke this skill when the user: (1) uses words like "知识炼金",
  "炼金", "卡片化", "原子笔记", "Atom 笔记", "R-P-T 拆解", "Paradigm 笔记", "范式笔记"; (2) wants to archive, organize,
  or record any content (URL, article, code, dialogue, concept) into their Obsidian vault or knowledge base; (3) pastes
  content and says "整理", "记录", "归档", "存到知识库", "做成笔记"; (4) wants to initialize or set up a new knowledge base
  with phrases like "初始化知识库", "创建知识库", "搭建 R-P-T 环境", "init knowledge base", "setup knowledge alchemy".
  Don't wait for explicit "knowledge alchemy" phrasing — if the user is trying to capture and structure knowledge into
  Obsidian or set up the infrastructure for it, use this skill. This skill guides a structured dialogue to extract
  Resource-Problem-Tool dimensions and creates properly formatted Atom notes.
compatibility:
  tools:
    - obsidian:defuddle
    - obsidian:obsidian-markdown
    # - obsidian:obsidian-cli  # 可选：若已启用 Obsidian CLI，可提升 wikilink 解析和 property 更新体验
---

# 知识炼金（Knowledge Alchemy）

将任意原始输入转化为结构化 Obsidian 笔记，或初始化新的 R-P-T 知识库。严格按照以下阶段执行，**每轮对话只问一个问题**。

---

## Stage -2 — 意图路由（自动执行）

判断用户意图，选择执行路径。

**优先级顺序**（若同时匹配多个意图，按此顺序选择）：
初始化 > 批量炼金 > 搜索 > 质量评分 > 炼金

---

**初始化意图**（用户说以下任一表述）：
- "初始化知识库" / "创建知识库" / "搭建 R-P-T 环境"
- "init knowledge base" / "setup knowledge alchemy"
- "创建知识炼金环境" / "新建知识库"

→ 读取 `references/init.md` 并执行初始化流程

**批量炼金意图**：
- "批量炼金" / "处理 Inbox" / "batch alchemy"
- "批量处理 Inbox" / "批量处理待办"
- "批量整理" / "批量记录" / "批量归档"

→ 读取 `references/inbox-batch.md` 并执行批量炼金流程

**搜索意图**：
- "在知识库里找" / "搜索笔记" / "查找 Atom"
- "知识库里有没有" / "vault 里搜索"
- "检索" / "全文搜索" / "查找相关笔记"
- "search knowledge base" / "search notes"

→ 读取 `references/natural-language-search.md` 并执行搜索流程

**质量评分意图**：
- "评估质量" / "质量评分" / "quality score"
- "检查笔记质量" / "生成质量报告"
- "评分" / "质量检查"

→ 读取 `references/quality-scoring.md` 并执行评分流程

**炼金意图**（其他情况）：
- 用户提供了 URL、文章、代码、对话等内容
- 用户说"炼金"、"整理"、"记录"等

→ 继续 **Stage -1**（环境检测）

---

## Stage -1 — 环境检测（自动执行，用户无感）

在开始炼金流程前，自动检测 vault 配置，按以下顺序：

**1. 检查当前工作目录**
- 使用 Glob 查找 `.obsidian/` 目录
- 若存在 → 当前目录即为 `$VAULT_ROOT`，目录名为 `$VAULT_NAME`

**2. 检查 AGENTS.md 配置**（若步骤 1 失败）
- 读取当前目录的 `AGENTS.md`
- 查找配置块：
  ```yaml
  knowledge_alchemy:
    vault_root: /path/to/vault
    vault_name: vault-name
  ```
- 若存在 → 使用配置的路径

**3. 向上查找 vault**（若步骤 2 失败）
- 从当前目录向上遍历父目录，查找 `.obsidian/`
- 找到 → 使用该目录作为 `$VAULT_ROOT`

**4. 询问用户**（若以上都失败）
- 提示："未检测到 Obsidian vault，请提供 vault 根路径"

**5. 验证目录结构**
- 确认以下目录存在：
  - `01-Atoms/`
  - `02-Paradigms/`
  - `03-Sources/`
  - `00-Inbox/`
  - `_Templates/`（必须存在，包含 Atom.md、Source.md、Paradigm.md、Inbox.md）

**若目录结构不完整**：
- 询问用户："检测到知识库结构不完整，是否现在初始化？"
- 用户确认 → 读取 `references/init.md` 并执行初始化流程
- 用户拒绝 → 终止，提示用户手动创建或稍后初始化

**6. 批量任务检测**（若用户触发批量炼金）
- 检查 `00-Inbox/` 目录是否存在且可读
- 扫描 `.md` 文件（排除 README、_reports、隐藏文件）
- 若目录为空 → 提示用户并终止
- 若有文件 → 继续批量炼金流程

检测完成后，将路径存储为变量供后续使用：
- `$VAULT_ROOT`：vault 根路径（绝对路径）
- `$VAULT_NAME`：vault 名称（目录名）

---

## Auto-Mode（自动模式）

为避免评测/批处理被交互阻塞，支持 Auto-Mode。在 Auto-Mode 下，所有需要用户确认的步骤都会使用默认行为或自动跳过。

### 激活方式（按优先级）
1. 环境变量：`KNOWLEDGE_ALCHEMY_AUTO=1`
2. `AGENTS.md` 配置：
   ```yaml
   knowledge_alchemy:
     auto_mode: true
   ```
3. 用户输入中包含关键词：`auto-mode` / `自动模式`

### 全局默认行为
- **无需提问即继续**：所有"是否/确认/选择"类问题自动选择默认项。
- **展示但不等待**：需要"先展示再确认"的步骤，仍展示内容，但不等待用户确认，直接继续。
- **空值允许**：R/P/T/domain 若缺失，允许为空值继续（domain 默认 `misc`）。
- **URL 输入默认创建 Source**：若输入为 URL，则默认创建 Source 笔记并在 Atom 的 `source` 字段中关联。

### 各阶段默认行为（摘要）
- Stage -1 环境检测：
  - 未检测到 vault → 默认使用当前工作目录。
  - 结构不完整 → 自动执行初始化（不询问）。
- Stage 0 多主题输入 → 自动选择首个/最显著主题。
- Stage 1 URL 提取失败 → 若用户提供摘要则使用摘要；否则创建 Source-only。
- Stage 2 R/P/T/domain → 使用用户提供；缺失则置空；domain 默认 `misc`。
- Stage 2 文件名确认 → 自动接受生成文件名；冲突自动追加 `-2/-3`。
- Stage 3 关联搜索 → 默认"新建 Atom（不合并）"，不要求选择。
- Stage 4 决策树 → 默认"新建 Atom"；Paradigm 创建默认"否"；URL 输入默认创建 Source。
- Stage 5 写入确认 → 展示内容后自动通过并写入。

---

## 全局约束

- vault 根路径：`$VAULT_ROOT`（由 Stage -1 自动检测）
- 所有文件操作使用 Read / Write / Edit / Grep / Glob 工具
  - 若已启用 Obsidian CLI，可替换为 `obsidian:obsidian-cli` skill 以获得更好的 wikilink 解析
- 文件命名规则：`<domain>-<R核心词>-<P核心词>`，kebab-case，≤60 字符
  - 去除停用词（的、了、是、在、a、the、of、for）
  - domain 为空时使用 `misc` 作为默认值
  - 超长时优先截断 P 部分，保留 domain 和 R
  - 冲突时追加 `-2`、`-3` 等序号
- 搜索顺序：T 精确短语 → R 核心词 → P 关键词（T 优先体现跨域连接价值）
- Paradigm 创建条件：T 明确可跨域 **且** 用户主动确认（不强制）
- 写入文件前必须向用户展示内容并确认（Auto-Mode 下该确认视为自动通过）

---

## Stage 0 — 输入识别

判断输入类型，选择处理路线：

| 输入类型 | 识别特征 | 处理路线 |
|---------|---------|---------|
| URL | 以 `http://` 或 `https://` 开头 | → Stage 1（defuddle 提取） |
| 代码 | 含代码块或明显编程语法 | → Stage 2（直接使用） |
| 对话 | 多轮问答格式 | → Stage 2（直接使用，kind=dialogue） |
| 文本/文章 | 其他 | → Stage 2（直接使用） |

**批量处理模式**（若用户明确要求）：
- 进入 Inbox 批量炼金子流程（详见 `references/inbox-batch.md`）
- 每个文件独立执行 Stage 0-5
- 支持进度展示、重复检测、错误处理

**多候选主题处理**：若输入包含多个独立主题，先问：
> "我看到输入中有多个主题，本次想处理哪一个？"

---

## Stage 1 — 内容提取（仅 URL）

使用 `obsidian:defuddle` skill 提取干净 markdown。

**降级策略**（defuddle 失败或输出为空时）：
> "页面提取失败，你可以：① 粘贴文章正文继续炼金；② 仅记录 Source 笔记（保存链接和摘要）"

---

## Stage 2 — R-P-T 引导对话

**每轮只问一个问题**，收到回答后简短复述（"好的，R = ..."）再继续。
允许用户回答"不确定"或"跳过"，记录为空值，流程继续。

### 问题序列

**问题 1 — R（Resource / 物理约束）**

> "这个技术/概念背后，受限于什么硬件或物理边界？
> 示例：内存带宽、网络延迟、人类注意力上限、热力学第二定律
> （不确定可说'跳过'）"

**问题 2 — P（Problem / 痛点）**

> "它在解决哪种'经典难受'？
> 示例：缓存失效导致性能抖动、分布式系统的一致性困境、用户流失的第一步
> （一句话即可）"

**问题 3 — T（Tool / Paradigm / 范式）**

> "它归属于哪种底层数学或物理模型？
> 示例：最优化理论、信息论、控制论、博弈论、热力学
> （不确定可说'跳过'）"

**问题 4 — domain（领域）**

> "它主要属于哪个领域？
> 示例：AI、生物、工程、经济、认知科学、软件架构
> （多个领域请选主域）"

**问题 5 — 确认文件名**

根据以上信息生成拟定文件名：`<domain>-<R核心词>-<P核心词>`

> "拟定文件名为 `___`，路径为 `01-Atoms/___.md`，可以吗？需要修改吗？"

---

## Stage 3 — 关联搜索（增强版）

采用多维度、分层搜索策略，最大化发现相关内容，避免信息孤岛。

**搜索逻辑复用**：
本 Stage 的多维度搜索逻辑可被自然语言搜索功能复用。
详见 `references/natural-language-search.md`。

### 3.1 多维度搜索

按以下维度依次搜索，**每个维度都要执行**，汇总所有结果：

**维度 1：Paradigm（范式）搜索**
- 搜索 T 的精确短语（如："最优化理论"）
- 搜索 T 的核心词（如："最优化"、"优化"）
- 目的：发现使用相同范式的 Atoms（可能跨域）

**维度 2：Resource（资源约束）搜索**
- 搜索 R 的核心词（如："内存带宽"）
- 搜索 R 的同义词（如："显存带宽"、"HBM"、"VRAM"）
- 目的：发现面临相同物理约束的 Atoms

**维度 3：Problem（问题）搜索**
- 搜索 P 的关键词（如："缓存失效"）
- 搜索 P 的相关词（如："缓存不一致"、"cache miss"）
- 目的：发现解决类似问题的 Atoms

**维度 4：Domain（领域）搜索**
- 搜索相同 domain 的所有 Atoms
- 使用 Grep 搜索 frontmatter：`domain: <domain>`
- 目的：发现同领域的相关内容

### 3.2 结果去重与排序

- 合并所有维度的搜索结果
- 去除重复（同一个 Atom 可能在多个维度被找到）
- 按相关度排序：
  - **高相关**：在 2+ 个维度被找到
  - **中等相关**：在 1 个维度被找到，且是 Paradigm 或 Resource 维度
  - **低相关**：仅在 Problem 或 Domain 维度被找到

### 3.3 分层展示与确认

**第一轮：展示高相关度结果（Top 5）**

展示格式：
```
找到以下高度相关的笔记：

1. [标题] (匹配维度：Paradigm + Resource)
   - R: [资源约束]
   - P: [问题]
   - T: [范式]

2. [标题] (匹配维度：Paradigm)
   ...
```

询问：
> "这些笔记与你的内容相关吗？
> - 选择编号：合并到该笔记
> - 输入'关联'：创建新 Atom 但建立关联
> - 输入'更多'：查看更多搜索结果
> - 输入'新建'：创建独立 Atom"

**第二轮（如果用户选择'更多'）：展示中等相关度结果（Top 10）**

展示中等相关度的结果，询问：
> "还有这些可能相关的笔记，需要关联吗？
> - 选择编号：建立关联
> - 输入'完成'：不再关联，继续创建"

**搜索结果为空时**：直接告知"未找到相关笔记，将创建新 Atom"，继续 Stage 4。

### 3.4 搜索技巧

- 使用 Grep 的 `-i` 参数（不区分大小写）
- 搜索 frontmatter 和正文内容
- 对于英文术语，同时搜索全称和缩写（如："HBM" 和 "High Bandwidth Memory"）
- 对于中文术语，考虑常见同义词（如："内存" vs "显存"，"训练" vs "学习"）

---

## Stage 4 — 决策树

| 用户选择 | 执行动作 |
|---------|---------|
| 合并到已有 Atom | 更新该 Atom 的 `related`、`source`、正文补充；仍可选择创建 Source 笔记 |
| 关联（新增） | 创建新 Atom，在 `related` 字段中添加选中的 Atoms；同时更新被关联 Atoms 的 `related` 字段 |
| 新建 Atom | 创建新 Atom 文件，填充所有 frontmatter（`related` 为空） |
| 仅记录 Source | 仅创建 Source 笔记，不创建 Atom |

**Paradigm 判断**（在决策后执行）：
若 T **不为空** 且明确可跨域（如"最优化"可用于 AI/经济/生物），询问：
> "T 显示这个范式可跨域应用，是否同时创建 Paradigm 笔记？（可选）"

若 T 为空或仅限单域，跳过 Paradigm 判断。

---

## Stage 5 — 笔记创建

以 `_Templates/` 目录下的对应模板为基础创建笔记。

**重要：所有笔记必须创建在对应的子目录中，不能直接创建在 vault 根目录！**

**操作流程**：
1. 用 Read 工具读取模板文件（如 `_Templates/Atom.md`）
2. 替换占位符：`{{title}}` → 用户确认的标题，`{{date}}` → 今日日期（YYYY-MM-DD）
3. 填入 R-P-T 字段值
4. **关键步骤**：用 Write 工具写入目标路径：
   - Atom 笔记 → `01-Atoms/<filename>.md`
   - Source 笔记 → `03-Sources/<filename>.md`
   - Paradigm 笔记 → `02-Paradigms/<filename>.md`
5. 若需更新已有笔记，用 Edit 工具精确替换 frontmatter 字段或追加正文

<!-- 若已启用 Obsidian CLI，可用以下命令简化：
- obsidian read path="_Templates/Atom.md" vault="$VAULT_NAME"
- obsidian create name="xxx" content="..." vault="$VAULT_NAME"
- obsidian property:set name="related" value=[...] file="xxx" vault="$VAULT_NAME"
- obsidian append file="xxx" content="..." vault="$VAULT_NAME"
-->

### 5.1 Atom 笔记（01-Atoms/）

**文件路径格式**：`$VAULT_ROOT/01-Atoms/<filename>.md`

读取 `_Templates/Atom.md`，替换占位符，然后填入：
- frontmatter：`domain`、`resource`（R 一句话）、`problem`（P 一句话）、`paradigm`（T 对应的 Paradigm 标题，若有）、`related`（Stage 3 选择的关联 Atom）、`source`（Source 笔记标题，若有）
- 正文各节：Resource / Problem / Tool·Paradigm 详细说明、关键结论、应用场景、原始来源

### 5.2 Source 笔记（03-Sources/，可选）

**文件路径格式**：`$VAULT_ROOT/03-Sources/<filename>.md`

读取 `_Templates/Source.md`，替换占位符，然后填入：
- frontmatter：`kind`、`domain`、`url`、`author`、`year`、`related_atoms`
- 正文：摘要、关键观点、可复用结论、关联原子

### 5.3 Paradigm 笔记（02-Paradigms/，可选）

读取 `_Templates/Paradigm.md`，替换占位符，然后填入：
- frontmatter：`domains`（跨域列表）、`keywords`
- 正文：范式定义、底层模型、适用边界、关联原子、跨域连接

---

## 完成总结

创建完成后，简短输出：
- 创建/更新的文件列表（含路径）
- 核心 R / P / T / domain
- 笔记间的链接关系
