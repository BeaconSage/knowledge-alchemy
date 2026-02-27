# Flash Attention

Flash Attention 是一种 IO 感知的精确注意力算法，通过分块计算（tiling）将注意力矩阵的读写操作从 HBM（高带宽内存）转移到 SRAM（片上缓存），从而大幅减少内存访问次数。传统 Transformer 的注意力计算需要将 N×N 的注意力矩阵写入 HBM，而 Flash Attention 通过在线 softmax 技巧，在不存储完整注意力矩阵的情况下完成计算，内存复杂度从 O(N²) 降至 O(N)。

## 核心原理

### 内存层次结构
- HBM（High Bandwidth Memory）：GPU 主内存，容量大但带宽有限
- SRAM：片上缓存，容量小但速度极快
- 传统注意力算法的瓶颈在于频繁的 HBM 读写

### 分块计算策略
Flash Attention 将 Q、K、V 矩阵分成小块，每次只加载一个块到 SRAM 中进行计算：
1. 将输入序列分成多个块
2. 在 SRAM 中完成块内的注意力计算
3. 使用在线 softmax 算法增量更新结果
4. 避免存储完整的 N×N 注意力矩阵

### 性能提升
- 内存访问次数从 O(N²) 降至 O(N)
- 训练速度提升 2-4 倍
- 支持更长的序列长度（可达 64K tokens）
- 保持数值精度，与标准注意力结果完全一致

## 应用场景
- 大语言模型训练（GPT、LLaMA 等）
- 长文本处理
- 多模态模型（图像+文本）
- 任何需要处理长序列的 Transformer 架构

## 技术细节
- 论文：FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness
- 作者：Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré
- 发表：NeurIPS 2022
- 实现：CUDA kernel 优化，充分利用 GPU 硬件特性
