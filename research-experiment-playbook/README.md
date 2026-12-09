# Research Experiment Playbook

**Version 1.1.0** · A practical, reusable AI skill for evidence-driven research and rigorous empirical experimentation.

Research is more than finding a high-scoring model or collecting a long list of references. This playbook helps researchers turn an application idea into a testable research question, choose appropriate evidence and methods, conduct fair experiments, diagnose failures, and communicate defensible conclusions.

Developed through human-led collaboration with ChatGPT and Gemini, the playbook distills transferable research practices into reusable instructions, experimental patterns, and evidence templates. It contains no underlying project data, results, or project-specific implementation details.

## Core principles

- **Question before method:** Define the problem, hypotheses, proof-of-concept boundaries, and domain constraints before selecting a model.
- **Relevance before quantity:** Critically assess literature for methodological quality, applicability, comparability, and contribution. Do not accumulate citations merely to increase their number.
- **Integrity before performance:** Audit data provenance and sample independence; prevent leakage and preserve an independent evaluation boundary.
- **Fair comparisons before rankings:** Use meaningful baselines, cross-paradigm comparisons, controlled experiments, and reproducible settings.
- **Diagnosis before attribution:** Trace errors back to raw observations, labels, preprocessing, representations, and physical or domain mechanisms; test competing explanations.
- **Evidence before claims:** Distinguish measured results, controlled experimental support, plausible explanations, and proposed work.
- **Actionable limitations:** Identify real constraints and design concrete follow-up experiments rather than inventing explanations or reporting unverified results.

## Research workflow

1. Frame the research question and define success criteria.
2. Survey, screen, and critically appraise relevant literature.
3. Audit data, labels, independent samples, and potential leakage.
4. Use exploratory data analysis to guide design decisions.
5. Establish baselines and select candidate methods.
6. Plan controlled comparisons, ablations, and perturbation tests.
7. Evaluate internal and external generalization, subgroup performance, and deployment trade-offs.
8. Diagnose errors, test competing hypotheses, and audit reproducibility.
9. Report evidence, limitations, and next actions.

The workflow is iterative. A new failure or contradictory result may justify revisiting the research question, data assumptions, or experimental design.

## What's new in v1.1.0

This release extends the original research workflow with **critical literature appraisal**:

- Define the information need and inclusion/exclusion criteria before searching.
- Distinguish topical relevance from applicability to the actual research question.
- Verify primary sources and examine methodology, assumptions, limitations, and evidence quality.
- Classify references by their role: core evidence, background, transferable candidate, or excluded/deferred.
- Document decisions, consider contradictory evidence, and stop when further searching adds little substantive value.

A dedicated screening guide and reusable literature-evidence matrix are included. See the [changelog](CHANGELOG.md) for the complete version history.

## Repository structure

| File | Purpose |
| --- | --- |
| [SKILL.md](SKILL.md) | Core AI skill instructions and workflow. |
| [CHANGELOG.md](CHANGELOG.md) | Version history and versioning policy. |
| [references/literature-screening.md](references/literature-screening.md) | Literature search, critical appraisal, applicability screening, and stopping criteria. |
| [references/experiment-patterns.md](references/experiment-patterns.md) | Experimental patterns, data audits, metrics, diagnostic methods, and engineering evaluation. |
| [references/research-evidence-template.md](references/research-evidence-template.md) | Reusable research planning, literature screening, experiment logs, evidence matrices, and review checklists. |
| [agents/openai.yaml](agents/openai.yaml) | Optional agent interface configuration. |
| [assets/icon.svg](assets/icon.svg) | Skill icon. |

The README is in English. The original skill and its methodological references are primarily written in Traditional Chinese, with English technical terminology.

## How to use

### As an AI skill

Keep the full folder structure intact. Import the skill folder using your AI environment's supported skill installation mechanism, or make the Markdown instructions and references available to an assistant if native skill support is unavailable. Availability and import procedures vary by environment.

Example prompt:

> Use the research-experiment-playbook to review my research plan. Define falsifiable hypotheses, evaluate the suitability of the literature, audit data leakage risks, and propose a minimal controlled experiment matrix. Distinguish verified evidence from assumptions and unexecuted work.

### As a standalone research guide

Read [SKILL.md](SKILL.md) for the overall method, then use the relevant reference file for the current stage of research. Copy the blank tables from the [research evidence templates](references/research-evidence-template.md) into your project notes and populate them with actual evidence. Record missing information explicitly.

Example tasks:

- Evaluate whether a published technique is transferable to a new data domain.
- Compare rule-based, traditional ML, and learned-representation baselines fairly.
- Separate the influence of an input transformation from the effect of a model architecture.
- Assess whether improvements generalize across independent groups and conditions.
- Investigate whether an apparent performance gain hides regressions in a critical subgroup.
- Review whether a report's claims are supported by its experiment records.

## Scope and limitations

The playbook supports empirical research in machine learning, computer vision, data science, engineering, and experimental science. It is a general workflow, not a domain-specific implementation, an exhaustive systematic-review protocol, a guarantee of reproducibility, or a substitute for expert judgment.

Choose methods and metrics appropriate to the actual task, resources, and data structure. Do not infer causal mechanisms from correlations or a single diagnostic visualization. Never fabricate missing measurements or claim that proposed experiments have been performed.

## Versioning

Version history is recorded in [CHANGELOG.md](CHANGELOG.md). The project uses a MAJOR.MINOR.PATCH versioning convention. The intended release tag for this snapshot is `v1.1.0`.

## License

No license is included in this package. The repository owner should select and add an appropriate license before distributing it as open source.

## Acknowledgments

The playbook was developed through iterative human-led research discussions, with contributions from ChatGPT and Gemini. The human researcher defines research goals, challenges assumptions, reviews evidence, and retains responsibility for methodological decisions and conclusions.
