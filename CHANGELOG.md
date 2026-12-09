# Changelog

All notable changes to the Research Experiment Playbook are tracked here. This log records the playbook itself, not any underlying research project's data, configurations, results, or unpublished findings.

## [Unreleased]

- No pending changes.

## [1.1.0] — 2026-12-09

### Added

- Literature survey and critical appraisal: question-driven search, explicit inclusion/exclusion criteria, source verification, methodological quality and research fit, evidence roles, contradictory findings, and stopping rules.
- A dedicated literature-screening reference and reusable screening/evidence matrix for research planning and report review.

### Rationale

Prioritize appropriate, credible, decision-relevant literature over citation volume. Distinguish directly applicable methods from contextual background and hypotheses; preserve uncertainty and contrary evidence. This is a backward-compatible extension of the research workflow.

## [1.0.0] — 2026-12-09

First versioned baseline, prepared for future public release.

### Added and consolidated

- Research problem framing, falsifiable hypotheses, PoC boundaries, and physical/domain constraints.
- Data integrity auditing, independent sample definition, group-aware splitting, external holdouts, and EDA-driven decisions.
- Cross-paradigm benchmarking, fair baselines, feature engineering, and controlled augmentation and ablation experiments.
- Paired error analysis, subgroup regressions, distribution shifts, and evidence-based root-cause diagnosis.
- Training convergence, inference benchmarking, reproducibility, multi-seed reporting, and prevention of cherry-picking.
- Evidence grading, honest reporting, actionable limitations, and research/report review templates.
- Complementary methodology developed through human-led collaboration with ChatGPT and Gemini.
- Privacy safeguards: retain transferable methods and generic examples only.

### Version scope

This version establishes a reusable methodological baseline; it does not claim validation across all domains or benchmark superiority. No original project artifacts or results are included. Public GitHub publication is a separate step.

## Versioning policy

Use `MAJOR.MINOR.PATCH` (and a matching `vMAJOR.MINOR.PATCH` GitHub release tag when publicly released):

| Change | Example | Version |
|---|---|---|
| Breaking change to the playbook's core workflow, required evidence, or compatible interfaces | Restructure the required research workflow incompatibly | `2.0.0` |
| Backward-compatible addition of a research method, checklist, or template | Add uncertainty estimation or a new domain-general experiment pattern | `1.1.0` |
| Corrections and clarifications without a substantive method change | Fix wording, links, or an ambiguous instruction | `1.0.1` |

For each update:
1. Document candidate changes under **Unreleased**; distinguish proposed and completed changes.
2. Review methodological accuracy, compatibility, evidence boundaries, and privacy; check internal references and skill metadata.
3. When finalizing a version, update `metadata.version` in `SKILL.md`, move completed items into a dated version section (newest first), and commit the matching files together.
4. For public distribution, publish that exact reviewed snapshot with a matching version tag and concise release notes; do not include private history or source artifacts. Do not overwrite a published version to hide substantive changes; issue a new version.
5. Track what changed, why when relevant, and any impact on users. Never treat a proposed research experiment as completed.
