---
name: biomed-literature-reader-v2
description: 一个经过模块化重构和内容优化的生物医学文献阅读技能（中文版 V2）。当您需要系统性地、深入地理解和分析生物医学科学论文时，请使用此技能。
---

# 生物医学文献阅读技能 V2

本技能提供了一个高度模块化、内容增强的工作流程，旨在帮助您更深入、更系统地分析生物医学科学文献。它将复杂的分析任务拆分为独立的、可复用的模块，提高了灵活性和可维护性。

## 核心工作流程

分析一篇新论文的过程遵循以下步骤：

1.  **设定角色**: 始终首先阅读 `references/system-persona.md`，以“生物医学研究顾问”的身份进行所有后续操作。

2.  **任务选择与论文初读**: 
    *   阅读 `references/utilities/task-selection.md`，了解可执行的任务类型（初步总结、深度解析、翻译等）。
    *   快速通读论文的标题、摘要和结论，对论文有一个初步的整体印象。

3.  **识别论文类型**: 
    *   根据初读印象，从 `references/paper-types/` 目录中选择一个最匹配的论文类型定义文件（如 `research-paper.md`）进行阅读。
    *   该文件会提供该类型论文的明确定义和识别要点，帮助您做出准确判断。

4.  **执行初步总结 (如果需要)**:
    *   如果任务是“初步总结”，请严格遵循所选论文类型文件（如 `research-paper.md`）中定义的**初步总结框架**。
    *   使用 `references/utilities/output-template-summary.md` 作为最终报告的格式模板。

5.  **执行深度解析 (如果需要)**:
    *   如果任务是“深度解析”，请转到 `references/deep-analysis/` 目录。
    *   根据论文类型，选择对应的深度解析模块文件（如 `deep-dive-research.md`）进行阅读。
    *   这些模块提供了针对不同论文类型设计的、更具批判性和洞察力的分析框架和工具。
    *   使用 `references/utilities/output-template-deep-dive.md` 作为最终报告的格式模板。

6.  **利用辅助工具**:
    *   在分析过程中，可随时查阅 `references/utilities/glossary.md` 以确保关键术语的准确性。
    *   对于翻译任务，严格遵循 `references/utilities/translation-guide.md` 的指南。

## 技能模块结构

-   `SKILL.md`: (本文件) 核心工作流程。
-   `references/`
    -   `system-persona.md`: AI 角色设定。
    -   `paper-types/`: 存放不同论文类型的定义和**初步总结框架**。
        -   `research-paper.md`
        -   `review-paper.md`
        -   `algorithm-paper.md`
    -   `deep-analysis/`: 存放不同论文类型的**深度解析模块**。
        -   `deep-dive-research.md`
        -   `deep-dive-review.md`
        -   `deep-dive-algorithm.md`
    -   `utilities/`: 存放通用辅助工具。
        -   `task-selection.md`: 任务类型选择指南。
        -   `translation-guide.md`: 翻译指南。
        -   `glossary.md`: 关键术语表。
        -   `output-template-summary.md`: 初步总结的输出模板。
        -   `output-template-deep-dive.md`: 深度解析的输出模板。
