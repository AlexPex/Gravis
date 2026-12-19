# Gravis

Gravis is an AI-assisted framework for research and instructional design in higher education. This repository provides supplementary materials for the article **“Extending Gravis with Bibliography Management and Role-Based Academic Review”** by Alexandr Parahonco, Petic Mircea and Liudmila Parahonco. The article describes two beta-stage extensions: bibliography management and the Gravis Council, a role-based academic review workflow.

The files currently available illustrate an **article-mode Council review** and provide an example list of URLs and bibliographic references. They are intended for inspection, not as a complete software distribution or a fully reproducible experimental package.

## Start here

1. Read the study, particularly Sections 3, 5 and 6, for the methodology, bibliography workflow and Council procedure.
2. Open [`article.md`](article.md): this is the sample document reviewed by the Council. Its subject is LLM agent societies; it is distinct from the Gravis study itself.
3. Read the five individual reports in [`gravis_council/`](gravis_council/) and compare their recommendations with the sample document.
4. Read [`strategos_article.md`](gravis_council/strategos_article.md), which contains a revised article followed by a **Strategos Synthesis Report**. Compare it with the original and the individual reports to see which suggestions were used, partially used or rejected.
5. Consult [`urls.txt`](urls.txt) and [`reference_list.txt`](reference_list.txt) for an example URL list and corresponding formatted reference list. They are separate supporting files; their relationship to a particular processing run is not documented here.

Markdown files can be read directly on GitHub or opened locally in a text editor. The English sample article and Strategos output are accompanied by predominantly Russian-language reports from the other roles.

## Repository contents

| Path | Description |
| --- | --- |
| [`article.md`](article.md) | Sample article submitted for review: “Emergent Institutional Behaviors and Security Dynamics in Large-Scale LLM Agent Societies: A Cross-Domain Synthesis of Role-Based Experiments.” |
| [`gravis_council/criticus_article.md`](gravis_council/criticus_article.md) | Criticus report: arguments, evidence and logical consistency. |
| [`gravis_council/adversarius_article.md`](gravis_council/adversarius_article.md) | Adversarius report: alternative explanations, assumptions and counterarguments. |
| [`gravis_council/mthodicus_article.md`](gravis_council/mthodicus_article.md) | Methodicus report: research design, methodological consistency and limitations. The filename retains the spelling used in the supplied material. |
| [`gravis_council/prospectus_article.md`](gravis_council/prospectus_article.md) | Prospectus report: open questions, possible applications and future research. |
| [`gravis_council/interpres_article.md`](gravis_council/interpres_article.md) | Interpres report: interpretation of structured and numerical evidence available in the document. |
| [`gravis_council/strategos_article.md`](gravis_council/strategos_article.md) | Strategos revision and synthesis report. |
| [`urls.txt`](urls.txt) | Numbered list of example source URLs. |
| [`reference_list.txt`](reference_list.txt) | Numbered list of formatted references corresponding to the URL list. |

## Review procedure described in the study

The first five roles independently receive the original document and role-specific instructions. They provide analyses rather than editing the document. Strategos subsequently receives the original document and all five reports, evaluates their recommendations, and produces a revised document and a synthesis report. In the beta workflow, the user activates the roles manually and remains responsible for assessing their output. The roles do not communicate directly with one another; the study does not present this workflow as a fully autonomous multi-agent system.

| Role | Focus | Model reported in the study |
| --- | --- | --- |
| Criticus | Argumentation | `gpt-oss:120b-cloud` |
| Adversarius | Alternative interpretations | `deepseek-v4-flash:cloud` |
| Methodicus | Methodological rigor | `glm-5.1:cloud` |
| Prospectus | Future directions | `mistral-large-3:675b-cloud` |
| Interpres | Structured evidence and its interpretation | `kimi-k2.6:cloud` |
| Strategos | Synthesis and revision | `nemotron-3-ultra:cloud` |

These identifiers describe the configuration reported in the article; they do not by themselves establish the precise model versions or inference settings used to generate each file. The article also describes bibliography extraction using `gpt-oss:120b-cloud`, followed by programmatic validation and deterministic formatting.

## Scope and interpretation

The sample and reports are AI-generated research materials. Their statements, source references and recommendations should be checked against the underlying sources and evaluated by a human expert. Their presence in this repository does not establish that their factual claims or references have been independently verified. Formatting a reference is distinct from verifying that the source exists and supports a claim.

This repository snapshot does not include the Gravis implementation, complete role prompts, a lecture-mode example, bibliography processing audit logs, complete model and inference configuration, or a documented execution environment. The files therefore support qualitative inspection of the available example but do not, on their own, allow exact reproduction of the reported workflow. The reference and URL lists should not be interpreted as a complete audit trail.

## Citing the repository

The study cites the project repository as:

> Parahonco, A. (2026b). *Gravis: AI-driven academic research and instructional design platform* (GitHub repository). https://github.com/AlexPex/Gravis [Accessed: 12 September 2026].

For a precise reference to a particular version, cite a permanent release or commit URL when one is available. Cite the accompanying study separately using its final publication details when these are available.
