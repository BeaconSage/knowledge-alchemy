# Inbox 批量炼金流程

本文档定义 Inbox 批量炼金的完整流程，用于处理 `00-Inbox/` 目录中积压的待处理笔记。

---

## Auto-Mode 说明

在 Auto-Mode 下：
- 用户确认步骤全部自动继续。
- status=done 文件默认跳过。
- 空文件默认跳过（不删除）。
- 强/近似重复默认"跳过并保留 Inbox 文件"。
- 批量摘要后的"保存报告"默认"否"。
- 后续建议提示默认"否"。

---

## 触发条件

用户使用以下任一表述时触发批量炼金流程：
- "批量炼金" / "处理 Inbox" / "batch alchemy"
- "批量处理 Inbox" / "批量处理待办"
- "批量整理" / "批量记录" / "批量归档"

**注意**：避免使用"清空 Inbox"等可能被误解为"删除"的表述。

---

## 前置检查

### 1. 环境验证

确认以下条件满足：
- `$VAULT_ROOT` 已通过 Stage -1 检测
- `00-Inbox/` 目录存在且可读
- `01-Atoms/` 目录存在（用于重复检测）
- `_Templates/` 目录存在（用于创建笔记）

### 2. 文件扫描

使用 Glob 工具扫描 `00-Inbox/*.md`，排除：
- `README.md`
- `_reports/` 目录下的文件
- 隐藏文件（以 `.` 开头）
- 临时文件（以 `~` 结尾）

### 3. 空目录处理

若扫描结果为空：
```
00-Inbox 目录为空，没有待处理的笔记。

你可以：
1. 将待整理的内容放入 00-Inbox/
2. 使用单个炼金流程处理新内容
```

终止流程。

---

## 用户确认

展示待处理文件列表，询问用户：

```
检测到 00-Inbox 有 12 个待处理文件：

1. flash-attention-notes.md
2. react-fiber-discussion.md
3. database-mvcc-article.md
...
12. distributed-consensus-paper.md

是否开始批量炼金？(是/否)
```

**可选询问**（若检测到 frontmatter 中有 `status: done`）：
```
其中 3 个文件已标记为 status=done，是否跳过？(是/否)
```

用户拒绝 → 终止流程。
（Auto-Mode：自动"是"，且 status=done 默认跳过）

---

## 重复检测索引构建

在开始处理前，构建重复检测索引以提升效率。

### 强重复检测索引

**目的**：检测完全相同的内容（复制粘贴）

**算法**：
1. 读取所有现有 Atoms（`01-Atoms/*.md`）
2. 对每个 Atom：
   - 去除 frontmatter（`---` 之间的内容）
   - 统一小写
   - 去除多余空白（连续空格/换行 → 单个空格）
   - 计算 SHA-256 hash
3. 构建映射：`hash → Atom 文件路径`

**实现示例**（伪代码）：
```python
def normalize_content(content):
    # 去除 frontmatter
    if content.startswith('---'):
        parts = content.split('---', 2)
        if len(parts) >= 3:
            content = parts[2]

    # 统一小写，去除多余空白
    content = content.lower().strip()
    content = re.sub(r'\s+', ' ', content)
    return content

def build_strong_duplicate_index(atoms_dir):
    index = {}
    for atom_file in glob(f"{atoms_dir}/*.md"):
        content = read_file(atom_file)
        normalized = normalize_content(content)
        hash_value = sha256(normalized)
        index[hash_value] = atom_file
    return index
```

### 近似重复检测索引

**目的**：检测高度相似的内容（改写、摘录）

**算法**：5-gram Jaccard 相似度
1. 读取所有现有 Atoms
2. 对每个 Atom：
   - 取正文前 2000 字符（去除 frontmatter 后）
   - 生成 5-gram shingles（连续 5 个字符的滑动窗口）
   - 存储 shingles 集合
3. 构建映射：`Atom 文件路径 → (shingles 集合, 正文长度)`

**实现示例**（伪代码）：
```python
def generate_shingles(text, n=5):
    # 取前 2000 字符
    text = text[:2000]
    # 生成 n-gram
    shingles = set()
    for i in range(len(text) - n + 1):
        shingles.add(text[i:i+n])
    return shingles

def build_approximate_duplicate_index(atoms_dir):
    index = {}
    for atom_file in glob(f"{atoms_dir}/*.md"):
        content = read_file(atom_file)
        normalized = normalize_content(content)
        shingles = generate_shingles(normalized)
        length = len(normalized)
        index[atom_file] = (shingles, length)
    return index
```

---

## 循环处理流程

对每个 Inbox 文件，按以下步骤处理：

### 1. 进度展示

```
处理 3/12: react-fiber-discussion.md
```

### 2. 读取文件内容

使用 Read 工具读取文件内容。

**错误处理**：
- 若文件不可读 → 记录失败原因，继续下一个
- 若文件为空 → 询问用户是否跳过或删除
（Auto-Mode：默认跳过，不删除）

### 3. 重复检测

#### 3.1 强重复检测

计算当前文件的 hash，查询强重复索引：

```python
current_hash = sha256(normalize_content(current_content))
if current_hash in strong_duplicate_index:
    duplicate_file = strong_duplicate_index[current_hash]
    # 发现强重复
```

**若发现强重复**：
```
⚠️ 发现完全重复内容：
  当前: react-fiber-discussion.md
  已有: 01-Atoms/frontend-single-thread-sync-render-jank.md

选择操作：
1) 跳过（保留 Inbox 文件）
2) 删除 Inbox 文件
3) 查看两个文件的差异
```

用户选择后，执行相应操作，继续下一个文件。
（Auto-Mode：默认选择 1）跳过）

#### 3.2 近似重复检测

若未发现强重复，检查近似重复：

```python
current_shingles = generate_shingles(normalize_content(current_content))
current_length = len(normalize_content(current_content))

for atom_file, (atom_shingles, atom_length) in approximate_duplicate_index.items():
    # 计算 Jaccard 相似度
    intersection = len(current_shingles & atom_shingles)
    union = len(current_shingles | atom_shingles)
    jaccard = intersection / union if union > 0 else 0

    # 计算长度比
    length_ratio = min(current_length, atom_length) / max(current_length, atom_length)

    # 判断是否近似重复
    if jaccard >= 0.88 and 0.8 <= length_ratio <= 1.2:
        # 发现近似重复
```

**若发现近似重复**：
```
⚠️ 发现可能重复：
  当前: react-fiber-discussion.md
  已有: 01-Atoms/frontend-single-thread-sync-render-jank.md
  相似度: 92%

选择操作：
1) 跳过
2) 合并到已有 Atom（追加内容）
3) 新建但关联（创建新 Atom 并建立 related 链接）
4) 仅记录 Source（不创建 Atom，仅创建 Source 笔记）
5) 查看详细对比
```

用户选择后，执行相应操作。
（Auto-Mode：默认选择 1）跳过）

#### 合并策略（选项 2）

若用户选择"合并到已有 Atom"，按以下策略执行：

**1. 内容追加位置**：
- 追加到 `## 应用场景` 小节之前
- 如果没有该小节，追加到 `# Tool·Paradigm` 小节末尾
- 保持原有内容不变，新内容作为补充

**2. 来源记录**：
- 在追加内容前添加来源标识：
  ```markdown
  ---
  **补充来源**：[Inbox 文件名]（日期）
  ```
- 更新 frontmatter 的 `source` 字段（数组类型），添加 Inbox 文件引用：
  ```yaml
  source:
    - "[[原始 Source 笔记]]"
    - "[[flash-attention-v2-notes]]"  # 新增
  ```
- 如果 `source` 字段为空或不存在，初始化为数组
- 如果 `source` 字段是字符串，转换为数组后再追加
- 去重：避免重复添加相同的来源

**3. 去重处理**：
- 如果新内容与已有内容高度重复（Jaccard 相似度 ≥0.88），仅记录来源，不追加内容
- 如果新内容包含新的示例或观点，保留并追加
- 使用与近似重复检测相同的算法和阈值，确保一致性

**4. 关联更新**：
- 如果 Inbox 文件中提到其他 Atoms，更新 `related` 字段
- 保持双向链接一致性

**示例**：
```markdown
# Tool·Paradigm（范式）

Flash Attention 使用 IO 感知算法...

---
**补充来源**：flash-attention-v2-notes.md（2026-02-26）

Flash Attention 2 进一步优化了分块策略，将性能提升到 3-5 倍...

## 应用场景
...
```

### 4. 执行炼金流程

若未发现重复，或用户选择"新建但关联"，则执行标准炼金流程：

1. **Stage 0**：输入识别（已有内容，跳过）
2. **Stage 1**：内容提取（若是 URL，使用 defuddle；否则跳过）
3. **Stage 2**：R-P-T 引导对话
   - 问题 1：R（Resource）
   - 问题 2：P（Problem）
   - 问题 3：T（Tool/Paradigm）
   - 问题 4：domain
   - 问题 5：确认文件名
4. **Stage 3**：关联搜索
5. **Stage 4**：决策树
6. **Stage 5**：笔记创建

**简化模式**（可选）：
若 Inbox 文件的 frontmatter 中已包含 R/P/T/domain 字段，可跳过部分问题，直接使用预填值。

### 5. 错误处理

每个文件的处理独立进行，使用 try/catch 机制：

```python
for inbox_file in inbox_files:
    try:
        process_single_file(inbox_file)
        success_count += 1
    except Exception as e:
        failure_count += 1
        failures.append({
            'file': inbox_file,
            'error': str(e)
        })
        # 继续处理下一个文件
```

**常见错误**：
- 模板文件缺失 → 记录错误，跳过
- 用户中断对话 → 记录为"用户跳过"，继续
- 文件写入失败 → 记录错误，继续

### 6. 更新索引

每成功创建一个 Atom 后，立即更新重复检测索引：
- 将新 Atom 的 hash 加入强重复索引
- 将新 Atom 的 shingles 加入近似重复索引

这样后续文件可以检测到与新创建 Atom 的重复。

---

## 批量摘要

所有文件处理完成后，生成批量摘要：

```
✓ 批量炼金完成

总计: 12 个文件
成功: 9 个
跳过: 2 个（重复）
失败: 1 个

成功创建：
- 01-Atoms/ai-hbm-bandwidth-attention-io-cost.md
- 01-Atoms/frontend-single-thread-sync-render-jank.md
- 01-Atoms/database-mvcc-snapshot-isolation.md
...

跳过详情：
- react-fiber-discussion.md: 与 frontend-single-thread-sync-render-jank.md 重复（相似度 92%）
- flash-attention-notes.md: 与 ai-hbm-bandwidth-attention-io-cost.md 完全重复

失败详情：
- malformed-content.md: 模板占位符缺失

是否保存详细报告到 00-Inbox/_reports/batch-2026-02-26.md? (是/否)
```
（Auto-Mode：默认"否"）

---

## 报告保存

若用户选择保存报告，创建详细报告文件：

**文件路径**：`00-Inbox/_reports/batch-YYYY-MM-DD.md`

**报告内容**：
```markdown
---
date: 2026-02-26
type: batch-alchemy-report
total: 12
success: 9
skipped: 2
failed: 1
---

# Inbox 批量炼金报告

**执行时间**：2026-02-26 14:30:00

## 统计摘要

- 总计: 12 个文件
- 成功: 9 个（75%）
- 跳过: 2 个（17%）
- 失败: 1 个（8%）

## 成功创建

| Inbox 文件 | 创建的 Atom | Domain | Paradigm |
|-----------|------------|--------|----------|
| flash-attention-notes.md | ai-hbm-bandwidth-attention-io-cost.md | ai | 最优化理论 |
| react-fiber-discussion.md | frontend-single-thread-sync-render-jank.md | frontend | 协作式调度 |
| ... | ... | ... | ... |

## 跳过详情

| Inbox 文件 | 原因 | 相似 Atom | 相似度 |
|-----------|------|-----------|--------|
| react-fiber-discussion.md | 近似重复 | frontend-single-thread-sync-render-jank.md | 92% |
| flash-attention-notes.md | 完全重复 | ai-hbm-bandwidth-attention-io-cost.md | 100% |

## 失败详情

| Inbox 文件 | 错误原因 |
|-----------|---------|
| malformed-content.md | 模板占位符缺失 |

## 建议

1. 检查失败文件，手动修复后重新处理
2. 对于跳过的重复文件，可选择：
   - 删除 Inbox 文件
   - 合并到已有 Atom
   - 仅记录 Source 笔记
```

---

## 后续操作建议

批量炼金完成后，向用户提供后续操作建议：

```
后续建议：

1. 清理 Inbox：
   - 成功处理的文件可以删除或移动到归档目录
   - 跳过的重复文件可以删除

2. 质量检查：
   - 使用质量评分功能检查新创建的 Atoms
   - 补充缺失的 Paradigm 或 related 字段

3. 建立关联：
   - 使用自然语言搜索功能，为新 Atoms 建立跨域关联
   - 检查是否需要创建新的 Paradigm 笔记

是否需要执行这些操作？
```
（Auto-Mode：默认"否"）

---

## 性能优化

### 性能边界与适用范围

**适用范围**：
- **小型知识库**（<50 Atoms）：性能优秀，重复检测几乎无延迟
- **中型知识库**（50-200 Atoms）：性能良好，重复检测可能需要 1-3 秒
- **大型知识库**（>200 Atoms）：重复检测可能需要 5-10 秒，建议优化

**性能瓶颈**：
- 近似重复检测的时间复杂度为 O(N×M)，其中 N 为 Inbox 文件数，M 为已有 Atoms 数
- 对于大型知识库，建议：
  1. 分批处理（每批 10-20 个文件）
  2. 使用候选集缩小策略（先用关键词筛选）
  3. 考虑使用倒排索引优化

**性能优化建议**：
- 若知识库 >500 Atoms，建议实现倒排索引
- 若批量处理 >50 个文件，建议分批执行
- 可以在用户确认时提示预计处理时间

### 批量大小建议

- 小批量（≤10 个文件）：适合首次使用，便于熟悉流程
- 中批量（10-20 个文件）：推荐，平衡效率和用户体验
- 大批量（>20 个文件）：建议分批处理，避免对话过长

### 简化模式

若 Inbox 文件的 frontmatter 中已包含以下字段，可跳过对应问题：
- `resource`：跳过问题 1（R）
- `problem`：跳过问题 2（P）
- `paradigm`：跳过问题 3（T）
- `domain`：跳过问题 4

**示例 Inbox 文件**：
```markdown
---
resource: GPU HBM 带宽
problem: 注意力矩阵 IO 成本极高
paradigm: 最优化理论
domain: ai
---

# Flash Attention 笔记

...
```

处理此文件时，直接跳到问题 5（确认文件名）。

---

## 错误恢复

### 中断恢复

若批量炼金过程中用户中断（Ctrl+C 或关闭会话）：
- 已成功处理的文件不受影响
- 未处理的文件保留在 Inbox
- 下次触发批量炼金时，从剩余文件继续

### 失败重试

对于失败的文件，用户可以：
1. 手动修复文件内容
2. 再次触发批量炼金（仅处理剩余文件）
3. 或使用单个炼金流程逐个处理

---

## 注意事项

1. **用户参与度**：每个文件仍需用户参与 R-P-T 对话，批量炼金不是"全自动"
2. **对话长度**：处理大量文件会导致对话很长，建议分批处理
3. **重复检测准确性**：Jaccard 相似度阈值 0.88 可能需要根据实际情况调整
4. **索引更新**：每创建一个 Atom 后立即更新索引，确保后续文件能检测到新 Atom 的重复

---

## 未来优化方向

1. **语义嵌入**：使用 embedding 模型进行更准确的相似度计算
2. **预填优化**：从 Inbox 文件内容自动推断 R/P/T，减少用户输入
3. **并行处理**：支持多个文件并行处理（需要用户同时回答多个问题）
4. **增量索引**：持久化重复检测索引，避免每次重新构建
