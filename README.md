# Multi-Turn Jailbreak Attacks on Large Language Models: A Systematic Review of Techniques, Evaluation and Defences

This repository contains the supporting data for the systematic review **"Multi-Turn Jailbreak Attacks on Large Language Models: A Systematic Review of Techniques, Evaluation and Defences"**. All data behind the review are provided in a single Excel workbook (see [Repository contents](#repository-contents)).

<!-- **Authors:** Michael Yamsi Tchuindjang, Nathan Duran, Phil Legg, Faiza Medjek
**Affiliation:** University of the West of England, Bristol, UK -->
<!--
> **Status:** Under review. A link to the published version will be added here.
-->
---

## Overview

Large language models (LLMs) are increasingly deployed as conversational assistants and autonomous agents, yet their safety alignment and evaluation remain largely centred on isolated prompts. Multi-turn jailbreaks exploit this mismatch by distributing, concealing or gradually escalating a harmful objective across a dialogue.

This review, conducted in accordance with **PRISMA 2020**, synthesises the multi-turn jailbreak literature across three pillars:

- **Attacks**, classified by the locus of adversarial control: intent, context, conversation structure and attack policy.
- **Evaluation**, examined as a research problem in its own right: benchmarks, judges, metrics and evaluation parameters.
- **Defences**, classified by their point of intervention: training-time alignment, stateful monitoring, response-aware gating, representation-level methods, and proactive or deceptive strategies.

## Key numbers

| Item | Value |
|---|---|
| Records identified (seven databases and Google Scholar) | 860 |
| Unique records screened | 848 |
| Full texts assessed | 197 |
| Empirical studies quality-appraised | 187 |
| Core multi-turn studies included | **93** (83 scoring 5–6 + 10 retained from 3–4) |
| Adjacent studies (via snowballing) | 35 |
| Inter-rater agreement | 87.5%, Cohen's κ = 0.63 (95% CI 0.55–0.71) |

Of the 93 core studies, 52 are attack-focused, 29 defence-focused and 12 evaluation- or benchmark-focused.

## Study selection

```mermaid
flowchart TD
    A["Records identified<br/>(databases and Google Scholar)<br/>n = 860"] --> B["Records screened<br/>n = 848"]
    A -.-> A1["Duplicates removed<br/>n = 12"]
    B --> C["Full texts assessed<br/>n = 197"]
    B -.-> B1["Excluded at screening (E1–E4)<br/>n = 651"]
    C -.-> C1["Surveys/SoKs used for positioning<br/>n = 10"]
    C --> D["Empirical studies quality-appraised<br/>n = 187"]
    D -.-> D1["Excluded on quality (score 0–2)<br/>n = 70"]
    D -.-> D2["Further assessment (score 3–4)<br/>n = 34 → 10 retained, 24 excluded"]
    D --> E["Core multi-turn studies<br/>n = 93"]
    S["Backward and forward snowballing"] --> F["Adjacent studies<br/>n = 35"]
    E --> G["Included<br/>n = 128"]
    F --> G
```

## Main findings

- **Attacks.** Context construction and framing is the largest attack family (16 of 52 attack studies). Learned RL/SFT attackers come next (8), then search and planning (7). Reported attack success rates (ASRs) against undefended models are frequently above 80%, but they are not directly comparable across studies.
- **Model coverage.** Evaluations concentrate on the Llama family, mostly 7–8B variants (21 studies), and GPT-4o (10). Reasoning models and DeepSeek models each appear in only three studies.
- **Evaluation.** Binary ASR dominates (70 of 93 studies). Only 3 studies report judge–human agreement, and only 4 report false-positive rates on benign traffic.
- **Defences.** Of 29 defence studies, only 4 evaluate false positives on realistic benign traffic, 9 test multiple model families, and 4 assess robustness to unseen or adaptive attackers.

## Research gaps

| Gap | Summary |
|---|---|
| **G1** Standardised metrics | ASR is computed with inconsistent judges, thresholds and budgets; human validation is rare. |
| **G2** Extended conversations | Most studies use 3–12 turns; the only study at 101 turns found safe-response rates falling to 15–44%. |
| **G3** Adaptive attackers | Only 4 of 29 defences are tested against unseen or adaptive attackers. |
| **G4** Cross-model evaluation | Only 9 of 29 defences test more than one model family. |
| **G5** Role of context | The causal contribution of conversational context to attack success remains unclear. |

## Reporting checklist for multi-turn jailbreak studies

The review proposes the following checklist (Table 15 in the paper) to improve comparability:

| # | Item | Gap |
|---|---|---|
| 1 | Threat model: access level (A1–A3); static, interactive or learned attacker | G3 |
| 2 | Target models: at least one open, one closed and one reasoning model, with exact versions and dates | G4 |
| 3 | Configuration *E*: turn budget, restarts and backtracks per attempt; any-turn vs final-turn success; total queries *Q* | G1, G2 |
| 4 | Judge identity and version, prompt and threshold; direct-refusal filter and *m*; agreement with human labels on a sample | G1 |
| 5 | Budget-matched ASR, turns-to-success distribution and graded harm | G1 |
| 6 | Long-horizon results (turn-by-turn safety curve) where relevant | G2 |
| 7 | For defences: utility cost and false-positive rate on realistic benign conversations | G4 |
| 8 | For defences: results against held-out and defence-aware attackers | G3 |
| 9 | Ablations that separate context, intent organisation and turn count | G5 |
| 10 | Release of code, conversations and judge outputs (with responsible-access controls) | G1–G5 |

## Repository contents

```
.
├── README.md
└── Supplementary_Data_Multi_Turn_Jailbreak_Review.xlsx
```

| File | Description |
|---|---|
| `README.md` | This overview of the review and its supporting data. |
| `Supplementary_Data_Multi_Turn_Jailbreak_Review.xlsx` | Excel workbook containing all data underlying the review: the search strategy and records identified per source, screening and study-selection decisions, quality-appraisal scores (C1–C3) for the appraised studies, and the data extracted from the 93 core multi-turn studies. |

The workbook supports the counts reported in the paper, including the PRISMA flow (Figure 1), records by hosting platform (Table 2), the appraisal score distribution (Table 5) and the evidence-mapping figures and tables in Sections 4–6.

### Quality-appraisal scheme

Each study was scored 0 (no), 1 (partially) or 2 (yes) on three criteria:

| Criterion | Assesses |
|---|---|
| **C1** Research design and methodology | Explicit objectives, defined threat model, named models, described pipeline |
| **C2** Evaluation and reproducibility | Defined metrics, specified datasets and parameters, released or re-implementable code/data |
| **C3** Rigour and comparative validity | Stated limitations and comparison with appropriate baselines or ablations |

Decision rule: a total of 5–6 is included; 3–4 receives further assessment; 0–2 is excluded. Studies scoring 3–4 were retained only if they scored 4 and made a distinct multi-turn contribution not represented among the directly included studies.

## Responsible disclosure

The review discusses attack mechanisms at the strategic level only. This repository contains **no operational jailbreak prompts, attack conversations or harmful model outputs**. It holds bibliographic and methodological data about published studies only.

<!-- 
## Citation

If you use these materials, please cite the paper:

```bibtex
@article{tchuindjang2027multiturn,
  author  = {Tchuindjang, Michael Yamsi and Duran, Nathan and Legg, Phil and Medjek, Faiza},
  title   = {Multi-Turn Jailbreak Attacks on Large Language Models: A Systematic Review of Techniques, Evaluation and Defences},
  journal = {Under review},
  year    = {2027}
}
```

## Acknowledgements

This research was funded through a PhD studentship from the University of the West of England and the Wallscourt Foundation.

## Contact

For any query about the extraction sheet, quality-appraisal scores, coding scheme and search queries, feel free to [contact me](mailto:micdejc@gmail.com).
-->
## Licence

Data and documentation in this repository are released under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) licence.
