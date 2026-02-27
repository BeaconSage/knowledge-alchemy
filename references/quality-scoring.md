# Atom 质量评分流程

本文档定义 Atom 质量评分的完整流程，用于评估知识库中 Atom 笔记的质量，并提供改进建议。

---

## Auto-Mode 说明

在 Auto-Mode 下：
- 若未指定目标，默认执行"批量评分"。
- "是否查看详细评分"默认"否"。
- "是否保存报告"默认"否"。

---

## 触发条件

用户使用以下任一表述时触发质量评分流程：
- "评估质量" / "质量评分" / "quality score"
- "检查笔记质量" / "生成质量报告"
- "评分" / "质量检查"

---

## 核心流程

```
用户触发 → 选择评分模式（单个/批量）→
读取 Atom 内容 → 多维度评分 →
计算综合得分 → 生成改进建议 → 展示结果
```

---

## 评分维度

### 1. 完整性（30%）

评估 Atom 的结构完整性和内容完整性。

**评分标准**：
- frontmatter 所有必需字段存在且非空（domain, resource, problem, paradigm）：12 分
- R/P/T 三个小节都有内容（非空）：9 分
- 正文长度 ≥200 字：9 分

**检查逻辑**：
```python
def check_completeness(atom):
    score = 0

    # 检查 frontmatter（每个字段 3 分）
    required_fields = ['domain', 'resource', 'problem', 'paradigm']
    for field in required_fields:
        if field in atom.frontmatter and atom.frontmatter[field]:
            score += 3

    # 检查 R/P/T 小节（每个小节 3 分）
    sections = ['# Resource', '# Problem', '# Tool·Paradigm']
    for section in sections:
        if section in atom.content and has_content_after(section):
            score += 3

    # 检查正文长度
    body_length = len(atom.body)
    if body_length >= 200:
        score += 9
    elif body_length >= 100:
        score += 5
    elif body_length >= 50:
        score += 2

    return min(score, 30)
```

### 2. 关联性（25%）

评估 Atom 与其他笔记的关联程度。

**评分标准**：
- related 字段非空（有关联的 Atoms）：10 分
- 被其他 Atoms 引用（反向链接）：10 分
- 有 Source 笔记：5 分

**检查逻辑**：
```python
def check_connectivity(atom, all_atoms):
    score = 0

    # 检查 related 字段
    if atom.frontmatter.get('related'):
        score += 10

    # 检查反向链接
    backlinks = find_backlinks(atom, all_atoms)
    if len(backlinks) > 0:
        score += 10

    # 检查 Source 笔记
    if atom.frontmatter.get('source'):
        score += 5

    return min(score, 25)
```

### 3. 深度（20%）

评估 Atom 内容的深度和质量。

**评分标准**：
- 正文长度 ≥300 字：7 分
- 有具体示例（代码、图表、案例）：7 分
- 有关键结论（"关键结论"小节）：6 分

**检查逻辑**：
```python
def check_depth(atom):
    score = 0

    # 检查正文长度
    body_length = len(atom.body)
    if body_length >= 300:
        score += 7
    elif body_length >= 200:
        score += 4

    # 检查是否有示例
    has_example = (
        '```' in atom.content or  # 代码块
        '示例' in atom.content or
        '例如' in atom.content
    )
    if has_example:
        score += 7

    # 检查是否有关键结论
    if '## 关键结论' in atom.content:
        score += 6

    return min(score, 20)
```

### 4. 准确性（15%）

评估 Atom 的元数据准确性。

**评分标准**：
- domain 正确（在枚举列表中）：5 分
- 文件名符合规范（kebab-case, ≤60 字符）：5 分
- Paradigm 明确（paradigm 字段非空）：5 分

**检查逻辑**：
```python
VALID_DOMAINS = ['ai', 'frontend', 'database', 'distributed', 'os', 'network', 'algorithm', 'security', 'software-arch', 'misc']

def check_accuracy(atom):
    score = 0

    # 检查 domain
    domain = atom.frontmatter.get('domain')
    if domain in VALID_DOMAINS:
        score += 5

    # 检查文件名
    filename = atom.filename
    if is_valid_filename(filename):  # kebab-case, ≤60 字符
        score += 5

    # 检查 Paradigm
    if atom.frontmatter.get('paradigm'):
        score += 5

    return min(score, 15)
```

### 5. 网络价值（10%）

评估 Atom 在知识网络中的价值。

**评分标准**：
- 跨域关联（related 中有不同 domain 的 Atoms）：5 分
- 作为 hub 节点（≥5 个关联）：5 分

**检查逻辑**：
```python
def check_network_value(atom, all_atoms):
    score = 0

    # 检查跨域关联
    related_atoms = get_related_atoms(atom, all_atoms)
    domains = set([a.frontmatter.get('domain') for a in related_atoms])
    if len(domains) >= 2:
        score += 5

    # 检查是否为 hub 节点
    total_connections = len(atom.frontmatter.get('related', [])) + len(find_backlinks(atom, all_atoms))
    if total_connections >= 5:
        score += 5

    return min(score, 10)
```

---

## 综合评分

```python
def calculate_quality_score(atom, all_atoms):
    scores = {
        'completeness': check_completeness(atom),
        'connectivity': check_connectivity(atom, all_atoms),
        'depth': check_depth(atom),
        'accuracy': check_accuracy(atom),
        'network_value': check_network_value(atom, all_atoms)
    }

    total = sum(scores.values())
    return total, scores
```

---

## 改进建议生成

根据评分结果生成具体的改进建议：

```python
def generate_suggestions(atom, scores):
    suggestions = []

    # 完整性建议
    if scores['completeness'] < 20:
        if not atom.frontmatter.get('paradigm'):
            suggestions.append("补充 Paradigm 字段，建立跨域连接")
        if len(atom.body) < 200:
            suggestions.append("扩充正文内容，至少 200 字")

    # 关联性建议
    if scores['connectivity'] < 15:
        if not atom.frontmatter.get('related'):
            suggestions.append("使用自然语言搜索功能，为 Atom 建立关联")
        if not atom.frontmatter.get('source'):
            suggestions.append("创建 Source 笔记，记录原始来源")

    # 深度建议
    if scores['depth'] < 12:
        suggestions.append("添加具体示例（代码、案例）")
        suggestions.append("补充关键结论小节")

    # 准确性建议
    if scores['accuracy'] < 10:
        if not atom.frontmatter.get('paradigm'):
            suggestions.append("明确 Paradigm，提升跨域价值")

    # 网络价值建议
    if scores['network_value'] < 5:
        suggestions.append("建立跨域关联，连接不同领域的 Atoms")

    return suggestions
```

---

## 单个 Atom 评分展示

```
评估 Atom: ai-hbm-bandwidth-attention-io-cost.md

综合评分: 85/100

维度得分:
- 完整性: 28/30 ✓
- 关联性: 20/25 ✓
- 深度: 18/20 ✓
- 准确性: 15/15 ✓
- 网络价值: 4/10 ⚠️

改进建议:
1. 建立跨域关联: 当前仅在 AI 领域，可关联到分布式系统的 IO 优化
2. 补充具体示例: 可添加 Flash Attention 的代码示例

是否查看详细评分? (是/否)
```
（Auto-Mode：默认"否"）

---

## 批量质量报告

```
知识库质量报告

总计: 25 个 Atoms
平均分: 72.3/100

质量分布:
- 高质量（≥80）: 8 个（32%）
- 中等（60-79）: 12 个（48%）
- 低质量（<60）: 5 个（20%）

主要问题:
1. 40% 的 Atoms 缺少 Paradigm 字段
2. 28% 的 Atoms 没有关联其他笔记（孤立节点）
3. 20% 的 Atoms 正文长度不足 200 字

改进建议:
1. 优先补充 Paradigm 字段，建立跨域连接
2. 使用自然语言搜索功能，为孤立 Atoms 建立关联
3. 扩充低质量 Atoms 的内容深度

是否保存报告到 _reports/quality-report-2026-02-26.md? (是/否)
```
（Auto-Mode：默认"否"）

---

## 质量报告格式

```markdown
---
date: 2026-02-26
type: quality-report
total_atoms: 25
average_score: 72.3
---

# 知识库质量报告

**生成时间**: 2026-02-26 15:30:00

## 统计摘要

- 总计: 25 个 Atoms
- 平均分: 72.3/100
- 高质量（≥80）: 8 个（32%）
- 中等（60-79）: 12 个（48%）
- 低质量（<60）: 5 个（20%）

## 详细评分

| Atom | 综合得分 | 完整性 | 关联性 | 深度 | 准确性 | 网络价值 |
|------|---------|--------|--------|------|--------|----------|
| ai-hbm-bandwidth-attention-io-cost.md | 85 | 28 | 20 | 18 | 15 | 4 |
| frontend-single-thread-sync-render-jank.md | 82 | 26 | 22 | 16 | 15 | 3 |
| ... | ... | ... | ... | ... | ... | ... |

## 主要问题

1. **Paradigm 缺失**: 10 个 Atoms（40%）缺少 Paradigm 字段
2. **孤立节点**: 7 个 Atoms（28%）没有关联其他笔记
3. **内容不足**: 5 个 Atoms（20%）正文长度不足 200 字

## 改进建议

### 优先级 1（高）
- 补充 Paradigm 字段，建立跨域连接
- 为孤立 Atoms 建立关联

### 优先级 2（中）
- 扩充低质量 Atoms 的内容深度
- 添加具体示例和关键结论

### 优先级 3（低）
- 创建 Source 笔记，记录原始来源
- 优化文件名，符合命名规范
```

---

## 注意事项

1. **评分标准主观性**: 评分标准可能不符合所有用户的期望，可根据实际情况调整权重
2. **批量评分性能**: 大型知识库（>500 Atoms）建议分批评分
3. **改进建议优先级**: 优先解决完整性和关联性问题，再优化深度和网络价值

---

## 未来优化方向

1. **自定义评分权重**: 支持用户自定义各维度的权重
2. **历史趋势分析**: 记录历史评分，展示质量变化趋势
3. **自动修复**: 对于简单问题（如缺失字段），提供自动修复功能
