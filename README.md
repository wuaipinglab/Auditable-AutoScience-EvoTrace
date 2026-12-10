# EvoTrace

## Auditable AI agents for verifiable end-to-end scientific analysis

**Preprint v1 · Panel-level Source Data**

**预印本 v1 · 分面板源数据**

**Ma et al. _Auditable AI agents for verifiable end-to-end scientific analysis_. bioRxiv 2026.11.25.769078v1, posted 26 November 2026.**  
https://doi.org/10.64898/2026.11.25.769078

---

## English

This repository is the version-matched public Source Data release accompanying the v1 preprint. It provides **92 final plotting and display tables** covering **six main figures and seven Extended Data figures**, with every released file mapped to its corresponding figure and panel.

The release follows the v1 figure organization: Figure 6 presents the three-way benchmark of EvoTrace, Biomni and unguided Kimi-K3, while Extended Data Figs. 6 and 7 present the CCHFV evolutionary analysis and its independent audit.

## 中文说明

本仓库是与预印本 **v1 版本对应**的公开源数据仓库，提供 **92 个最终绘图与展示数据表**，覆盖 **6 个主图和 7 个 Extended Data 图**。所有公开文件均可通过索引追溯至相应的预印本图件及面板。

本发布严格沿用 v1 的图件结构：Figure 6 为 EvoTrace、Biomni 与无规程 Kimi-K3 的三方基准比较；Extended Data Figs. 6–7 分别为 CCHFV 进化分析及其独立审核。

## Figure correspondence | 图件对应关系

| Preprint figure / 预印本图件 | Panels / 面板 | Source Data directory / 源数据目录 |
| --- | --- | --- |
| Figure 1 | a–c | `source_data/auditable_agent_architecture/main/` |
| Figure 2 | a–f | `source_data/knowledge_induction_and_evaluation/main/` |
| Extended Data Fig. 1 | a–c | `source_data/knowledge_induction_and_evaluation/supplement/` |
| Figure 3 | a–h, j–k | `source_data/composable_analysis_validation/main/` |
| Extended Data Fig. 2 | a–f | `source_data/composable_analysis_validation/supplementary_real/` |
| Extended Data Fig. 3 | a–h | `source_data/composable_analysis_validation/supplementary_simulation/` |
| Figure 4 | a–d | `source_data/evidence_binding_validation/main/` |
| Extended Data Fig. 4 | a–d | `source_data/evidence_binding_validation/supplementary_controlled/` |
| Figure 5 | a–f | `source_data/independent_audit/main/` |
| Extended Data Fig. 5 | a–c | `source_data/independent_audit/supplement/` |
| Figure 6 | a–f | `source_data/three_way_model_comparison/main/` |
| Extended Data Fig. 6 | a–f | `source_data/cchfv_evolutionary_analysis/supplementary_analysis/` |
| Extended Data Fig. 7 | a–c | `source_data/cchfv_evolutionary_analysis/supplementary_audit/` |

## Data access and integrity | 数据使用与完整性校验

**English**

- Final plotting and display tables are stored under `source_data/**/plotting/` in TSV or JSON format.
- `DATA_INDEX.tsv` maps each file to its preprint figure and panel and records its byte count and SHA-256 hash.
- `MANIFEST.sha256` provides integrity checksums for the complete release.
- Conceptual panels and schematic artwork are intentionally not accompanied by synthetic numerical tables.

**中文**

- 最终绘图与展示数据以 TSV 或 JSON 格式保存于 `source_data/**/plotting/`。
- `DATA_INDEX.tsv` 记录每个文件对应的预印本图件、面板、文件字节数及 SHA-256 哈希。
- `MANIFEST.sha256` 提供完整发布包的完整性校验值。
- 对于概念性面板和示意图，不人为构造数值数据表。

From the repository root, verify all released files with:

在仓库根目录运行以下命令，可校验全部公开文件：

```bash
sha256sum -c MANIFEST.sha256
```

## Release boundaries | 发布边界

**English**

The current release is intended for numerical inspection, independent analysis and replotting from the published panel-level tables. It is not a complete upstream reproduction package. Source code, EvoTrace skills, manuscripts, figure images, raw-run archives, model outputs, logs and review records are not included.

**中文**

当前发布用于公开数据核查、独立分析及基于分面板数据表的重新绘图，不构成覆盖完整上游流程的复现包。仓库目前不包含源代码、EvoTrace skills、论文稿件、图件图片、原始运行档案、模型输出、运行日志或审核记录。

## Code availability after peer review | 同行评审后的代码开放

**English**

Following completion of peer review, the complete EvoTrace codebase, including the implementations of its constituent agents, will be made publicly available.

**中文**

同行评审结束后，我们将公开完整的 EvoTrace 代码，包括各组成 Agent 的实现代码。
