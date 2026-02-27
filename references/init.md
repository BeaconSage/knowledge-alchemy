# 知识库初始化流程

本文档描述如何为用户搭建完整的 R-P-T 知识库结构。

---

## Auto-Mode 说明

在 Auto-Mode 下：
- Init.1：不询问路径，从 prompt 中解析路径；若无则使用当前目录。
- Init.2：不询问确认，自动执行"覆盖/追加"策略（若已有结构则备份 _Templates/ 后继续；非空目录则直接追加结构）。

---

## Init.1 确认目标路径

询问用户：
> "将在哪个目录初始化知识库？（默认为当前目录）"

若用户未指定，使用当前工作目录。记录为 `$INIT_PATH`。

---

## Init.2 检查目录状态

使用 Glob 和 Bash 检查 `$INIT_PATH`：

**情况 A：目录为空或不存在**
- 直接进入 Init.3

**情况 B：目录已有 `.obsidian/` 且有 R-P-T 结构**
- 提示："检测到已有知识库结构，是否覆盖？（会备份现有 _Templates/）"
- 用户确认 → 备份 `_Templates/` 到 `_Templates.backup-<timestamp>/`，继续 Init.3
- 用户拒绝 → 终止
（Auto-Mode：默认执行"备份并继续"）

**情况 C：目录非空但无知识库结构**
- 提示："目录非空，是否在此基础上添加知识库结构？"
- 用户确认 → 继续 Init.3
- 用户拒绝 → 询问是否换路径，或终止
（Auto-Mode：默认执行"直接添加结构"）

---

## Init.3 创建目录结构

使用 Bash 创建以下目录（若不存在）：

```bash
mkdir -p "$INIT_PATH"/{00-Inbox,01-Atoms,02-Paradigms,03-Sources,_Templates}
```

---

## Init.4 拷贝模板文件

从 skill 的 `assets/templates/` 目录拷贝四个模板文件到 `$INIT_PATH/_Templates/`：

```bash
cp <skill-path>/assets/templates/Atom.md "$INIT_PATH/_Templates/"
cp <skill-path>/assets/templates/Source.md "$INIT_PATH/_Templates/"
cp <skill-path>/assets/templates/Paradigm.md "$INIT_PATH/_Templates/"
cp <skill-path>/assets/templates/Inbox.md "$INIT_PATH/_Templates/"
```

其中 `<skill-path>` 为 knowledge-alchemy skill 的根目录路径。

---

## Init.5 创建 Home.md

使用 Write 工具在 `$INIT_PATH/Home.md` 创建知识库首页：

```markdown
---
type: home
created: {{date}}
---

# 认知炼金 · Knowledge Root

> 不是信息的停尸房，而是底层直觉的炼金炉。

## 导航

| 区域 | 说明 |
|------|------|
| [[00-Inbox/README\|00-Inbox]] | 原始输入暂存，待对话炼金 |
| [[01-Atoms/README\|01-Atoms]] | R-P-T 拆解后的知识原子 |
| [[02-Paradigms/README\|02-Paradigms]] | 跨域范式节点（神经连接汇聚点） |
| [[03-Sources/README\|03-Sources]] | 原始来源存档 |
| [[知识地图]] | Bases 知识地图（多维度浏览） |

## 工作流

\`\`\`
输入（链接/代码/视频/对话）
    ↓
00-Inbox  ──→  对话炼金（R-P-T 拆解）
    ↓
01-Atoms  ──→  实时关联已有 Atom / Paradigm
    ↓
02-Paradigms  ──→  定期批量重构（发现跨域连接）
\`\`\`

## Domain 枚举

\`frontend\` · \`os\` · \`database\` · \`algorithm\` · \`network\` · \`distributed\` · \`security\` · \`ai\`

## Source Kind 枚举

\`article\` · \`video\` · \`book\` · \`paper\` · \`github\` · \`podcast\` · \`dialogue\`
```

**注意**：将 `{{date}}` 替换为实际的今日日期（YYYY-MM-DD 格式）。

---

## Init.6 完成总结

输出初始化结果：

```
✓ 知识库初始化完成

创建的目录：
- 00-Inbox/
- 01-Atoms/
- 02-Paradigms/
- 03-Sources/
- _Templates/

创建的文件：
- _Templates/Atom.md
- _Templates/Source.md
- _Templates/Paradigm.md
- _Templates/Inbox.md
- Home.md

下一步：
1. 在 Obsidian 中打开此目录作为 vault
2. 使用 knowledge-alchemy skill 开始炼金："帮我把这篇文章炼金成 Atom 笔记"
```
