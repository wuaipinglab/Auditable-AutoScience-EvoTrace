# EvoTrace preprint v1 plotting data

This repository contains only the final per-panel plotting data for the preprint:

**Ma et al. _Auditable AI agents for verifiable end-to-end scientific analysis_. bioRxiv 2026.11.25.769078v1, posted 26 November 2026.**  
https://doi.org/10.64898/2026.11.25.769078

## Release scope

The data correspond to the v1 preprint with six main figures and seven Extended Data figures. In particular, Figure 6 is the three-way comparison of EvoTrace, Biomni and unguided Kimi-K3; Extended Data Figs. 6 and 7 contain the CCHFV evolutionary analysis and its independent audit.

| Preprint figure | Panels | Source Data directory |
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

Files under `source_data/**/plotting/` are TSV or JSON tables. Conceptual panels and schematic artwork do not have invented numerical tables. `DATA_INDEX.tsv` maps every released file to its preprint figure and panel and records its byte count and SHA-256 hash.

## Verify file integrity

```bash
sha256sum -c MANIFEST.sha256
```

Source code, EvoTrace skills, manuscripts, figure images, raw-run archives, model outputs, logs and review records are not included. This release supports numerical inspection and replotting from final plotting tables; it is not a complete upstream reproduction package.

Following completion of peer review, the complete EvoTrace codebase and the code for its constituent agents will be made publicly available.
