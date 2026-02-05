# 生物医学文献阅读技能 V2 (Biomedical Literature Reader V2)

一个经过模块化重构和内容优化的生物医学文献阅读 AI 技能（中文版）。旨在帮助研究人员更系统、更深入、更批判性地分析科学论文。

## 功能特点

- **高度模块化**: 将复杂的分析任务拆分为独立的、可复用的模块，便于维护和扩展。
- **论文类型识别**: 支持研究型、综述型、算法/方法型三大核心论文类型。
- **双层分析框架**: 提供"初步总结"和"深度解析"两种分析深度。
- **批判性分析工具**: 深度解析模块包含证据链审计、"杀手级实验"评估、知识图景绘制等高级分析框架。
- **标准化输出**: 提供统一的输出模板，确保报告的一致性和可读性。
- **辅助工具**: 包含关键术语表、翻译指南等实用工具。

## 安装

```bash
git clone https://github.com/YOUR_USERNAME/biomed-literature-reader-v2.git
cp -r biomed-literature-reader-v2 /home/ubuntu/skills/
```

## 目录结构

```
biomed-literature-reader-v2/
├── SKILL.md                              # 主技能文件：核心工作流程
├── README.md                             # 仓库说明
└── references/
    ├── system-persona.md                 # AI 角色设定
    ├── paper-types/                      # 论文类型定义 + 初步总结框架
    │   ├── research-paper.md
    │   ├── review-paper.md
    │   └── algorithm-paper.md
    ├── deep-analysis/                    # 深度解析模块
    │   ├── deep-dive-research.md
    │   ├── deep-dive-review.md
    │   └── deep-dive-algorithm.md
    └── utilities/                        # 辅助工具
        ├── task-selection.md             # 任务选择指南
        ├── translation-guide.md          # 翻译指南
        ├── glossary.md                   # 关键术语表
        ├── output-template-summary.md    # 初步总结输出模板
        └── output-template-deep-dive.md  # 深度解析输出模板
```

## 与 V1 版本的主要改进

| 改进点 | V1 | V2 |
|---|---|---|
| **架构** | 扁平结构 | 多层级模块化结构 |
| **论文类型** | 定义与框架混合 | 定义与框架分离，更清晰 |
| **深度解析** | 单一文件 | 拆分为独立任务模块（如原理、操作、结果解读） |
| **辅助工具** | 仅翻译指南 | 新增术语表、任务选择指南、输出模板 |
| **可扩展性** | 较低 | 高，易于添加新论文类型或分析模块 |

## 使用方法

1. 向 AI 代理提供一篇论文（PDF 或文本）
2. AI 会首先识别论文类型
3. 根据您的需求（初步总结/深度解析/翻译），AI 会调用相应模块进行分析
4. 最终输出一份结构化的 Markdown 报告

## 许可证

MIT License
