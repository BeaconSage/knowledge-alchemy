# Examples

本目录包含使用 Knowledge Alchemy Skill 的示例和参考资料。

---

## Vault 目录结构

使用 Knowledge Alchemy Skill 需要一个符合 R-P-T 框架的 Obsidian vault。标准结构如下：

```
your-vault/
├── .obsidian/              # Obsidian 配置（自动生成）
├── 00-Inbox/               # 原始输入暂存，待炼金处理
├── 01-Atoms/               # R-P-T 拆解后的知识原子（核心）
├── 02-Paradigms/           # 跨域范式节点（神经连接汇聚点）
├── 03-Sources/             # 原始来源存档（文章、视频、对话等）
└── _Templates/             # Atom / Source / Paradigm / Inbox 模板
    ├── Atom.md
    ├── Source.md
    ├── Paradigm.md
    └── Inbox.md
```

---

## 初始化新 Vault

### 方式 1：使用 Skill 自动初始化（推荐）

在你想要创建 vault 的目录中，对 Agent 说：

```
初始化知识库
```

Skill 会自动创建所有必要的目录和模板文件。

### 方式 2：手动创建

1. 在 Obsidian 中创建新 vault
2. 复制 `assets/templates/` 目录到 vault 的 `_Templates/` 目录
3. 手动创建以下目录：
   - `00-Inbox/`
   - `01-Atoms/`
   - `02-Paradigms/`
   - `03-Sources/`

---

## 笔记模板说明

### Atom.md

知识原子笔记模板，包含 R-P-T 三维结构：

```yaml
---
domain: ""           # 领域（frontend/ai/database/etc）
resource: ""         # R: 物理约束（一句话）
problem: ""          # P: 痛点（一句话）
paradigm: ""         # T: 对应的 Paradigm 标题
related: []          # 关联的其他 Atoms
source: ""           # 来源 Source 笔记
created: {{date}}
---

# {{title}}

## Resource（物理约束）
[详细说明]

## Problem（痛点）
[详细说明]

## Tool·Paradigm（范式）
[详细说明]

## 关键结论
[核心要点]

## 应用场景
[实际应用]

## 原始来源
[引用和链接]
```

### Source.md

原始来源存档模板：

```yaml
---
kind: ""            # article/video/book/paper/github/podcast/dialogue
domain: ""
url: ""
author: ""
year: ""
related_atoms: []
created: {{date}}
---

# {{title}}

## 摘要
[内容概要]

## 关键观点
[主要论点]

## 可复用结论
[可提取的知识]

## 关联原子
[链接到相关 Atoms]
```

### Paradigm.md

跨域范式笔记模板：

```yaml
---
domains: []         # 跨域列表
keywords: []
created: {{date}}
---

# {{title}}

## 范式定义
[核心概念]

## 底层模型
[数学/物理模型]

## 适用边界
[适用条件和限制]

## 关联原子
[使用此范式的 Atoms]

## 跨域连接
[不同领域的应用]
```

### Inbox.md

待处理输入模板：

```yaml
---
status: pending     # pending/processing/done
created: {{date}}
---

# {{title}}

[原始内容]
```

---

## Domain 枚举

推荐使用以下 domain 值以保持一致性：

- `frontend` - 前端开发
- `backend` - 后端开发
- `os` - 操作系统
- `database` - 数据库
- `algorithm` - 算法
- `network` - 网络
- `distributed` - 分布式系统
- `security` - 安全
- `ai` - 人工智能
- `software-arch` - 软件架构
- `misc` - 其他

---

## Source Kind 枚举

- `article` - 文章
- `video` - 视频
- `book` - 书籍
- `paper` - 论文
- `github` - GitHub 项目
- `podcast` - 播客
- `dialogue` - 对话

---

## 文件命名规则

Atom 文件名格式：`<domain>-<R核心词>-<P核心词>.md`

规则：
- 使用 kebab-case（小写，连字符分隔）
- 总长度 ≤60 字符
- 去除停用词（的、了、是、在、a、the、of、for）
- domain 为空时使用 `misc`
- 超长时优先截断 P 部分，保留 domain 和 R
- 冲突时追加 `-2`、`-3` 序号

示例：
- `ai-hbm-bandwidth-attention-io-cost.md`
- `frontend-single-thread-sync-render-jank.md`
- `database-schema-deploy-unsync.md`

---

## 配置 AGENT.md（可选）

如果你的 vault 不在当前工作目录，可以在项目根目录或 vault 根目录创建 `AGENT.md`：

```markdown
# Knowledge Alchemy 配置

knowledge_alchemy:
  vault_root: /Users/you/Documents/my-vault
  vault_name: my-vault
```

---

## 示例工作流

### 1. 炼金一篇文章

```
炼金这篇文章：https://example.com/deep-learning-optimization
```

Skill 会：
1. 提取文章内容
2. 引导你回答 R-P-T 问题
3. 搜索相关笔记
4. 创建 Atom 和 Source 笔记

### 2. 批量处理 Inbox

将待处理内容放入 `00-Inbox/`，然后：

```
批量炼金 Inbox
```

### 3. 搜索和关联

```
在知识库里找关于"内存带宽"的笔记
```

Skill 会搜索 R-P-T 各维度并展示相关笔记。

---

## 最佳实践

1. **保持 Atom 原子性**：每个 Atom 只关注一个核心概念
2. **重视 Paradigm 连接**：识别跨域范式能带来最大价值
3. **定期质量评分**：使用质量评分功能检查笔记质量
4. **善用搜索**：在创建新 Atom 前先搜索，避免重复
5. **批量处理 Inbox**：定期清理 Inbox，保持知识流动

---

## 故障排除

### Vault 检测失败

如果 skill 无法检测到 vault：
1. 确保 `.obsidian/` 目录存在
2. 在 `AGENT.md` 中手动配置 vault 路径
3. 或在 skill 询问时手动提供路径

### 模板文件缺失

如果提示模板文件不存在：
1. 运行「初始化知识库」重新创建模板
2. 或手动从 `assets/templates/` 复制到 `_Templates/`

### 搜索结果为空

如果搜索总是返回空结果：
1. 检查 vault 路径是否正确
2. 确保 `01-Atoms/` 目录中有笔记
3. 尝试使用更通用的关键词

---

## 更多资源

- [R-P-T 框架详解](../README.md#什么是-r-p-t-框架)
- [ROADMAP](../ROADMAP.md) - 未来功能规划
- [Obsidian 官方文档](https://help.obsidian.md/)
