# 自然语言搜索流程

本文档定义自然语言搜索的完整流程，用于从用户的自然语言问题中提取关键信息，并在知识库中进行多维度搜索。

---

## Auto-Mode 说明

在 Auto-Mode 下：
- 仅展示 Top 5 结果，不等待用户输入。
- 不进入"查看详情/更多/筛选"交互。
- 若无结果，直接返回"未找到"提示并结束。

---

## 触发条件

用户使用以下任一表述时触发搜索流程：
- "找一下" / "搜索" / "有哪些" / "search"
- "帮我找" / "查一下" / "查找"
- "知识库里有没有" / "搜一下"

---

## 核心流程

```
用户输入问题 → 问题预处理（分词/去停用词）→
维度识别（R/P/T/Domain）→ 同义词扩展 →
多维度搜索（复用 Stage 3）→ 结果去重 + 相关度排序 →
生成片段预览 → 展示结果（Top 5）→ 用户交互
```

---

## 问题预处理

### 1. 分词与清理

对用户输入的问题进行预处理：

```python
def preprocess_query(query):
    # 1. 统一小写（保留专有名词大写）
    # 2. 去除标点符号（保留连字符）
    # 3. 分词：
    #    - 中文：使用技术术语词典 + 最大匹配分词
    #    - 英文：按空格分词
    # 4. 去除停用词

    stopwords = {
        '的', '了', '是', '在', '有', '和', '就', '不', '人', '都',
        'a', 'the', 'is', 'are', 'was', 'were', 'of', 'for', 'to'
    }

    # 技术术语词典（优先匹配）
    tech_terms = {
        '内存优化', '显存带宽', '注意力机制', '最优化理论',
        '协作式调度', '快照隔离', '分布式一致性', '控制论',
        'Flash Attention', 'React Fiber', 'MVCC', 'Raft'
    }

    tokens = tokenize_with_dict(query, tech_terms)
    filtered_tokens = [t for t in tokens if t not in stopwords]
    return filtered_tokens

def tokenize_with_dict(text, tech_terms):
    """
    使用技术术语词典进行分词，避免将术语拆分成单字
    """
    # 预处理：统一小写，归一化空格和连字符
    text_normalized = text.lower().replace('-', ' ')

    # 构建归一化的术语词典
    normalized_terms = {}
    for term in tech_terms:
        normalized = term.lower().replace('-', ' ')
        normalized_terms[normalized] = term

    # 计算最大术语长度
    max_term_len = max(len(term) for term in normalized_terms.keys()) if normalized_terms else 10

    tokens = []
    i = 0
    while i < len(text_normalized):
        # 尝试匹配最长的技术术语
        matched = False
        for length in range(min(max_term_len, len(text_normalized) - i), 0, -1):
            candidate = text_normalized[i:i+length]
            if candidate in normalized_terms:
                tokens.append(normalized_terms[candidate])  # 保留原始术语
                i += length
                matched = True
                break

        if not matched:
            # 未匹配到术语，按字符或空格分词
            if text_normalized[i].isspace():
                i += 1
            elif text_normalized[i].isascii() and text_normalized[i].isalnum():
                # 英文单词（保留连字符）
                word = ''
                while i < len(text_normalized) and (text_normalized[i].isalnum() or text_normalized[i] in '-_'):
                    word += text_normalized[i]
                    i += 1
                if word:
                    tokens.append(word)
            else:
                # 中文字符（作为后备）
                tokens.append(text_normalized[i])
                i += 1

    return tokens
```

**示例**：
- 输入："帮我找一下知识库里关于内存优化的笔记"
- 分词：`['帮', '找', '知识库', '关于', '内存优化', '笔记']`（"内存优化"作为整体）
- 核心词：`['知识库', '内存优化', '笔记']`

### 2. 提取核心词

从分词结果中提取核心词（名词、动词、形容词）：

```python
def extract_keywords(tokens):
    # 使用词性标注或简单规则
    # 优先保留：技术术语、领域词汇、动作词
    keywords = []
    for token in tokens:
        if is_technical_term(token) or is_domain_word(token):
            keywords.append(token)
    return keywords
```

---

## 维度识别

从用户问题中识别 R-P-T-Domain 四个维度的候选词。

### 维度识别规则

**Paradigm（范式）关键词**：
```python
PARADIGM_KEYWORDS = {
    '范式', '理论', '模型', '方法论',
    '最优化', '优化理论', '控制论', '信息论', '博弈论',
    '图论', '概率论', '统计学', '热力学',
    'paradigm', 'theory', 'model', 'optimization', 'control theory'
}
```

**Resource（资源约束）关键词**：
```python
RESOURCE_KEYWORDS = {
    '内存', '显存', 'HBM', 'VRAM', '带宽', 'bandwidth',
    '延迟', 'latency', 'CPU', 'GPU', 'TPU',
    '网络', 'network', '磁盘', 'disk', 'I/O',
    '时间', 'time', '空间', 'space', '能耗', 'power'
}
```

**Problem（问题）关键词**：
```python
PROBLEM_KEYWORDS = {
    '瓶颈', '问题', '痛点', '困境', '挑战',
    '卡顿', '延迟', '不一致', '冲突', '失效',
    '抖动', '泄漏', '阻塞', '死锁',
    'bottleneck', 'issue', 'problem', 'challenge',
    'lag', 'jank', 'inconsistency', 'conflict'
}
```

**Domain（领域）关键词**：
```python
DOMAIN_KEYWORDS = {
    'ai': ['AI', '人工智能', '机器学习', 'LLM', '深度学习', 'neural network'],
    'frontend': ['前端', 'React', 'Vue', '浏览器', 'browser', 'UI', 'UX'],
    'database': ['数据库', 'DB', 'SQL', 'NoSQL', 'PostgreSQL', 'MySQL'],
    'distributed': ['分布式', 'distributed', '集群', 'cluster', '微服务'],
    'os': ['操作系统', 'OS', '内核', 'kernel', '进程', 'process', '线程'],
    'network': ['网络', 'network', 'TCP', 'UDP', 'HTTP', 'protocol'],
    'algorithm': ['算法', 'algorithm', '数据结构', 'data structure'],
    'security': ['安全', 'security', '加密', 'encryption', '认证'],
    'software-arch': ['架构', 'architecture', '设计模式', 'design pattern']
}
```

### 维度识别算法

```python
def identify_dimensions(keywords):
    dimensions = {
        'paradigm': [],
        'resource': [],
        'problem': [],
        'domain': []
    }

    for keyword in keywords:
        # 检查 Paradigm
        if keyword in PARADIGM_KEYWORDS:
            dimensions['paradigm'].append(keyword)

        # 检查 Resource
        if keyword in RESOURCE_KEYWORDS:
            dimensions['resource'].append(keyword)

        # 检查 Problem
        if keyword in PROBLEM_KEYWORDS:
            dimensions['problem'].append(keyword)

        # 检查 Domain
        for domain, domain_keywords in DOMAIN_KEYWORDS.items():
            if keyword in domain_keywords:
                dimensions['domain'].append(domain)

    return dimensions
```

**示例**：
- 输入："帮我找一下关于内存优化的笔记"
- 识别结果：
  ```python
  {
      'paradigm': ['优化'],
      'resource': ['内存'],
      'problem': [],
      'domain': []
  }
  ```

---

## 同义词扩展

对识别出的维度关键词进行同义词扩展，提高召回率。

### 同义词映射

读取 `references/search-synonyms.md` 中的同义词映射表：

**Resource 同义词示例**：
```
内存 → 显存, HBM, VRAM, memory, RAM
带宽 → bandwidth, throughput, 吞吐量
延迟 → latency, lag, 时延
```

**Problem 同义词示例**：
```
瓶颈 → bottleneck, 性能问题, 限制
卡顿 → jank, lag, 掉帧, 不流畅
不一致 → inconsistency, 冲突, conflict
```

**Paradigm 同义词示例**：
```
最优化 → optimization, 优化理论, 最优化理论
控制论 → control theory, 反馈控制, feedback
信息论 → information theory, 熵, entropy
```

### 扩展算法

```python
def expand_synonyms(dimensions, synonym_map):
    expanded = {}

    for dim, keywords in dimensions.items():
        expanded[dim] = set(keywords)
        for keyword in keywords:
            if keyword in synonym_map:
                expanded[dim].update(synonym_map[keyword])

    return expanded
```

**示例**：
- 输入：`{'resource': ['内存']}`
- 输出：`{'resource': ['内存', '显存', 'HBM', 'VRAM', 'memory', 'RAM']}`

---

## 多维度搜索

复用 Stage 3 的多维度搜索逻辑，按以下维度依次搜索：

### 1. Paradigm 搜索

**优先级最高**，因为 Paradigm 体现跨域连接价值。

```python
def search_paradigm(paradigm_keywords):
    results = []

    # 1. 搜索 frontmatter 中的 paradigm 字段
    for keyword in paradigm_keywords:
        matches = grep(
            pattern=f"paradigm:.*{keyword}",
            path="01-Atoms",
            output_mode="files_with_matches"
        )
        results.extend(matches)

    # 2. 搜索正文中的 Paradigm 小节
    for keyword in paradigm_keywords:
        matches = grep(
            pattern=f"# Tool·Paradigm.*{keyword}",
            path="01-Atoms",
            output_mode="content",
            context=3
        )
        results.extend(matches)

    return results
```

### 2. Resource 搜索

```python
def search_resource(resource_keywords):
    results = []

    # 1. 搜索 frontmatter 中的 resource 字段
    for keyword in resource_keywords:
        matches = grep(
            pattern=f"resource:.*{keyword}",
            path="01-Atoms",
            output_mode="files_with_matches"
        )
        results.extend(matches)

    # 2. 搜索正文中的 Resource 小节
    for keyword in resource_keywords:
        matches = grep(
            pattern=f"# Resource.*{keyword}",
            path="01-Atoms",
            output_mode="content",
            context=3
        )
        results.extend(matches)

    return results
```

### 3. Problem 搜索

```python
def search_problem(problem_keywords):
    results = []

    # 搜索 frontmatter 和正文
    for keyword in problem_keywords:
        matches = grep(
            pattern=keyword,
            path="01-Atoms",
            output_mode="content",
            context=2
        )
        results.extend(matches)

    return results
```

### 4. Domain 搜索

```python
def search_domain(domain_keywords):
    results = []

    # 搜索 frontmatter 中的 domain 字段
    for domain in domain_keywords:
        matches = grep(
            pattern=f"domain: {domain}",
            path="01-Atoms",
            output_mode="files_with_matches"
        )
        results.extend(matches)

    return results
```

---

## 结果去重与相关度排序

### 去重

合并所有维度的搜索结果，去除重复的 Atom：

```python
def deduplicate_results(results):
    seen = set()
    unique_results = []

    for result in results:
        atom_path = result['file']
        if atom_path not in seen:
            seen.add(atom_path)
            unique_results.append(result)

    return unique_results
```

### 相关度评分

根据匹配维度和匹配类型计算相关度得分：

```python
# 维度权重
DIMENSION_WEIGHTS = {
    'paradigm': 3.0,    # 最高权重
    'resource': 2.5,
    'problem': 2.0,
    'domain': 1.5
}

# 匹配类型加分
MATCH_TYPE_BONUS = {
    'exact_phrase': 1.5,     # 精确短语匹配
    'exact_word': 1.0,       # 精确单词匹配
    'synonym': 0.5,          # 同义词匹配
    'partial': 0.3           # 部分匹配
}

# 字段权重
FIELD_WEIGHTS = {
    'frontmatter': 1.2,      # frontmatter 匹配权重更高
    'body': 1.0
}

def calculate_relevance_score(result, matched_dimensions):
    score = 0

    # 1. 维度权重
    for dim in matched_dimensions:
        score += DIMENSION_WEIGHTS[dim]

    # 2. 匹配类型加分
    score += MATCH_TYPE_BONUS[result['match_type']]

    # 3. 字段权重
    score *= FIELD_WEIGHTS[result['field']]

    # 4. 多维度加成
    if len(matched_dimensions) >= 2:
        score += 1
    if len(matched_dimensions) >= 3:
        score += 2

    # 5. 跨域加成（不同 domain 但 Paradigm 相同）
    if result.get('cross_domain') and 'paradigm' in matched_dimensions:
        score += 1.5

    return score
```

### 排序

按相关度得分降序排序：

```python
def sort_by_relevance(results):
    return sorted(results, key=lambda r: r['score'], reverse=True)
```

---

## 片段预览生成

为每个搜索结果生成片段预览，展示匹配的上下文：

```python
def generate_snippet(result, max_length=150):
    # 提取匹配句子的上下文
    matched_line = result['matched_line']
    context_before = result.get('context_before', [])
    context_after = result.get('context_after', [])

    # 拼接上下文
    snippet = ' '.join(context_before[-1:] + [matched_line] + context_after[:1])

    # 截断过长的片段
    if len(snippet) > max_length:
        snippet = snippet[:max_length] + '...'

    # 标注匹配维度
    dimensions = result['matched_dimensions']
    dimension_tags = ' '.join([f"[{d.upper()}]" for d in dimensions])

    return {
        'snippet': snippet,
        'dimensions': dimension_tags
    }
```

---

## 结果展示

展示 Top 5 搜索结果，包含相关度得分、匹配维度、片段预览：

```
找到 3 个相关笔记：

1. AI HBM 带宽与注意力 IO 成本 (相关度: 8.5/10)
   匹配维度: [RESOURCE] [PROBLEM]
   片段: "...GPU HBM 带宽有限，导致注意力矩阵 IO 成本极高..."
   路径: 01-Atoms/ai-hbm-bandwidth-attention-io-cost.md

2. 分布式缓存一致性问题 (相关度: 6.2/10)
   匹配维度: [RESOURCE]
   片段: "...网络带宽受限，缓存同步延迟..."
   路径: 01-Atoms/distributed-cache-consistency.md

3. 前端单线程同步渲染卡顿 (相关度: 5.8/10)
   匹配维度: [PROBLEM]
   片段: "...主线程阻塞导致渲染卡顿..."
   路径: 01-Atoms/frontend-single-thread-sync-render-jank.md

选择操作：
- 输入编号查看详情
- 输入 "更多" 查看更多结果
- 输入 "筛选" 按维度筛选
```
（Auto-Mode：跳过选择步骤，仅展示 Top 5 后结束）

---

## 用户交互

### 查看详情

用户输入编号（如 `1`），展示完整的 Atom 内容：

```
# AI HBM 带宽与注意力 IO 成本

**Domain**: ai
**Resource**: GPU HBM 带宽
**Problem**: 注意力矩阵 IO 成本极高
**Paradigm**: 最优化理论

## Resource（物理约束）

GPU 的 HBM（High Bandwidth Memory）带宽有限，通常在 1-2 TB/s。

## Problem（痛点）

Transformer 的注意力机制需要计算 N×N 的注意力矩阵，当序列长度 N 很大时，矩阵的读写会导致大量的内存访问，成为性能瓶颈。

## Tool·Paradigm（范式）

Flash Attention 使用 IO 感知算法（IO-aware algorithm），通过分块计算和重计算策略，将内存访问量从 O(N²) 降低到 O(N)。

...

是否继续查看其他结果？(是/否)
```
（Auto-Mode：默认"否"）

### 查看更多结果

用户输入 `更多`，展示 Top 6-10 的结果：

```
更多相关笔记：

4. 数据库 MVCC 快照隔离 (相关度: 5.2/10)
   ...

5. 操作系统协作式调度 (相关度: 4.8/10)
   ...

是否继续查看？(是/否)
```
（Auto-Mode：默认"否"）

### 按维度筛选

用户输入 `筛选`，询问筛选条件：

```
请选择筛选维度：
1) Paradigm（范式）
2) Resource（资源约束）
3) Problem（问题）
4) Domain（领域）
5) 取消筛选

输入编号：
```

用户选择后，仅展示该维度匹配的结果。
（Auto-Mode：不进入筛选交互）

---

## 无结果处理

若搜索无结果，提供建议：

```
未找到相关笔记。

建议：
1. 尝试使用更通用的关键词（如 "内存" 而不是 "HBM"）
2. 检查拼写是否正确
3. 尝试从不同维度搜索（如从 Problem 而不是 Resource）
4. 使用批量炼金功能，将相关内容添加到知识库

是否尝试其他搜索？(是/否)
```
（Auto-Mode：默认"否"）

---

## 性能优化

### 缓存机制

对频繁搜索的关键词建立缓存：

```python
search_cache = {}

def search_with_cache(query):
    cache_key = hash(query)
    if cache_key in search_cache:
        return search_cache[cache_key]

    results = perform_search(query)
    search_cache[cache_key] = results
    return results
```

### 索引预构建

在知识库初始化时，预构建倒排索引：

```python
inverted_index = {
    'paradigm': {},  # keyword → [atom_paths]
    'resource': {},
    'problem': {},
    'domain': {}
}

def build_inverted_index():
    for atom in glob("01-Atoms/*.md"):
        content = read_file(atom)
        frontmatter = parse_frontmatter(content)

        # 索引 Paradigm
        if 'paradigm' in frontmatter:
            for keyword in extract_keywords(frontmatter['paradigm']):
                inverted_index['paradigm'].setdefault(keyword, []).append(atom)

        # 索引 Resource
        # ...
```

---

## 注意事项

1. **同义词覆盖**：初始同义词库可能不完整，需要根据实际使用情况扩充
2. **相关度阈值**：得分低于 3.0 的结果可能不相关，建议过滤
3. **跨域搜索**：Paradigm 搜索能发现跨域关联，应优先展示
4. **搜索性能**：大型知识库（>1000 Atoms）建议使用倒排索引

---

## 未来优化方向

1. **语义搜索**：使用 embedding 模型进行语义相似度计算
2. **搜索历史**：记录用户搜索历史，优化推荐
3. **自动补全**：根据已有 Atoms 提供搜索建议
4. **高级筛选**：支持布尔查询（AND/OR/NOT）
