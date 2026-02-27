# Knowledge Alchemy Skill - 开发说明

这是 Knowledge Alchemy Skill 的开发项目。

## 项目结构

- `SKILL.md` - Skill 主文件
- `assets/templates/` - Obsidian 笔记模板
- `references/` - 详细流程文档
- `evals/` - 测试用例
- `examples/` - 使用示例和文档
- `.agents/skills/skill-creator/` - Skill 开发工具

## 开发工作流

### 运行测试

使用 skill-creator 运行评估：

```bash
claude
# 然后在 Claude 中
/skill-creator
```

### 修改 Skill

1. 编辑 `SKILL.md` 或 `references/` 中的文档
2. 更新 `evals/` 中的测试用例
3. 运行测试验证更改
4. 更新 `README.md` 和 `ROADMAP.md`

## 打包分发

使用 skill-creator 的打包功能：

```bash
python .agents/skills/skill-creator/scripts/package_skill.py .
```

这将生成 `.skill` 文件用于分发。

## 贡献指南

详见 [README.md](./README.md#贡献指南)
