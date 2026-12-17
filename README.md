<div align="center">

# META-IR

### Meta-Introspective Reasoning for Adaptive Safety Alignment in LLM

**2026 IEEE International Conference on Multimedia and Expo (ICME 2026)**

[![Conference](https://img.shields.io/badge/IEEE-ICME%202026-00629B?style=flat-square)](https://doi.org/10.1109/ICME66108.2026.11791657)
[![Publication](https://img.shields.io/badge/Status-Published-success?style=flat-square)](https://ieeexplore.ieee.org/document/11791657)
[![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white)](https://www.latex-project.org/)
[![Research](https://img.shields.io/badge/Research-LLM%20Safety-purple?style=flat-square)](https://github.com/Miraj-Rahman-AI/Meta-IR)
[![DOI](https://img.shields.io/badge/DOI-10.1109%2FICME66108.2026.11791657-blue?style=flat-square)](https://doi.org/10.1109/ICME66108.2026.11791657)

**Mahabubur Rahman Miraj** · **Hongyu Huang** · **Nankun Mu** · **Chao Chen** · **Shanqin Yi**

Chongqing University, Chongqing, China

[📄 Main Paper](./META-IR_Meta-Introspective_Reasoning_for_Adaptive_Safety_Alignment_in_LLM.pdf) |
[📑 Supplementary Materials](./Meta-IR_Supplementary.pdf) |
[🔗 IEEE Xplore](https://ieeexplore.ieee.org/document/11791657) |
[💻 Implementation](https://github.com/Miraj-Rahman-AI/Meta-IR) |
[📖 Citation](#citation)

</div>

---

## Overview

This repository contains the official LaTeX source files, figures,
bibliographic references, and supplementary materials accompanying
our paper **META-IR: Meta-Introspective Reasoning for Adaptive Safety
Alignment in LLM**, published at IEEE ICME 2026.

META-IR investigates adaptive safety alignment in Large Language
Models (LLMs) by integrating structured introspective reasoning,
meta-learning, and dynamic adversarial simulation.

The framework aims to improve safety robustness, adaptation efficiency,
and reasoning stability under evolving adversarial conditions while
maintaining model helpfulness.

## Publication Information

| Field | Details |
|---|---|
| **Title** | META-IR: Meta-Introspective Reasoning for Adaptive Safety Alignment in LLM |
| **Conference** | 2026 IEEE International Conference on Multimedia and Expo |
| **Acronym** | ICME 2026 |
| **Publisher** | IEEE |
| **Year** | 2026 |
| **Pages** | 1–6 |
| **Status** | Published |
| **DOI** | [10.1109/ICME66108.2026.11791657](https://doi.org/10.1109/ICME66108.2026.11791657) |
| **IEEE Xplore** | [Document 11791657](https://ieeexplore.ieee.org/document/11791657) |

## Abstract

Large Language Models (LLMs) remain vulnerable to jailbreak attacks
and harmful-content prompts, particularly under adversarial distribution
shifts where static alignment approaches struggle to generalize.

META-IR introduces a meta-introspective reasoning framework that
enhances safety alignment through meta-learning-driven adaptation.
The framework employs a dual-loop architecture consisting of an inner
introspective loop for structured risk analysis, self-assessment, and
reflective correction, and an outer meta-learning loop that optimizes
the introspection policy across diverse adversarial task families.

A dynamic jailbreak simulation module exposes the model to progressively
challenging adversarial prompts, supporting continual self-improvement.

Experimental evaluations investigate safety, helpfulness,
generalization, adaptation efficiency, and introspective reasoning
across multiple language models.

## Framework

[![META-IR Framework](https://img.shields.io/badge/View-META--IR%20Framework-00629B?style=for-the-badge)](./Meta-IR%20main%20paper/Figure_2.pdf)

META-IR consists of three principal components.

### 1. Inner Introspective Loop

- Structured risk analysis
- Self-assessment and evaluation
- Reflective reasoning and correction
- SI-MCTS-based self-generation

### 2. Outer Meta-Learning Loop

- Meta-learning-driven policy optimization
- Cross-task knowledge transfer
- Rapid adaptation to unseen adversarial conditions
- Generalization across jailbreak task families

### 3. Dynamic Jailbreak Simulation

- Progressive adversarial simulation
- Adaptive difficulty adjustment
- Continual self-improvement
- Evaluation under evolving adversarial conditions

## Experimental Evaluation

### Evaluated Language Models

| Model | Organization | Parameters |
|---|---|---:|
| Llama-3.1-8B-Instruct | Meta AI | 8B |
| Qwen2-7B-Instruct | Alibaba Cloud | 7B |

### Evaluation Dimensions

- **Safety Alignment** — Robustness against harmful and adversarial requests.
- **Helpfulness** — Preservation of legitimate instruction-following capabilities.
- **Generalization** — Performance under previously unseen adversarial conditions.
- **Adaptation Efficiency** — Ability to adapt to new task distributions.
- **Introspective Reasoning** — Quality and consistency of self-evaluation and correction.

Detailed experimental configurations, results, and additional analyses
are available in the main paper and supplementary materials.

## Repository Structure

```text
Meta-IR_TeX/
├── Meta-IR main paper/
│   ├── Meta-IR.tex
│   ├── icme2026references.bib
│   ├── IEEEtran.cls
│   ├── IEEEbib.bst
│   ├── Figure_1.pdf
│   ├── Figure_2.pdf
│   ├── Figure_3.pdf
│   ├── Figure_4.pdf
│   ├── Figure_5.pdf
│   └── ...
│
├── Meta-IR supplementary materials/
│   ├── IEEE Conference Template - ICME 2026/
│   │   ├── Meta-IR Supplementary materials .tex
│   │   ├── icme2026references.bib
│   │   ├── IEEEtran.cls
│   │   └── ...
│   ├── Figure_s3.pdf
│   ├── Figure_s5.pdf
│   ├── Figure_s7.pdf
│   ├── Figure_s8.pdf
│   └── Figure_s9.pdf
│
├── META-IR_Meta-Introspective_Reasoning_for_Adaptive_Safety_Alignment_in_LLM.pdf
├── Meta-IR_Supplementary.pdf
└── README.md
```

## Available Resources

| Resource | Description | Access |
|---|---|---|
| Main Paper | Research manuscript in PDF format | [PDF](./META-IR_Meta-Introspective_Reasoning_for_Adaptive_Safety_Alignment_in_LLM.pdf) |
| Supplementary Materials | Extended methodology, experiments, and analysis | [PDF](./Meta-IR_Supplementary.pdf) |
| Main LaTeX Source | Manuscript source files and figures | [Source](./Meta-IR%20main%20paper/) |
| Supplementary LaTeX Source | Supplementary document and supporting figures | [Source](./Meta-IR%20supplementary%20materials/) |
| Bibliography | BibTeX references used in the manuscript | [BibTeX](./Meta-IR%20main%20paper/icme2026references.bib) |
| Framework | Overview of the META-IR architecture | [Figure](./Meta-IR%20main%20paper/Figure_2.pdf) |
| Implementation | Companion research repository | [GitHub](https://github.com/Miraj-Rahman-AI/Meta-IR) |
| Publication | Official IEEE publication record | [IEEE Xplore](https://ieeexplore.ieee.org/document/11791657) |

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/Miraj-Rahman-AI/Meta-IR_TeX.git
cd Meta-IR_TeX
```

### Requirements

A LaTeX distribution with PDFLaTeX and BibTeX support is required
to compile the manuscript.

| Software | Platform | Link |
|---|---|---|
| TeX Live | Linux, Windows, macOS | [Download](https://www.tug.org/texlive/) |
| MacTeX | macOS | [Download](https://www.tug.org/mactex/) |
| MiKTeX | Windows, Linux, macOS | [Download](https://miktex.org/) |
| TeXstudio | Cross-platform editor | [Download](https://www.texstudio.org/) |
| Overleaf | Online editor | [Website](https://www.overleaf.com/) |

### Compile the Main Manuscript

Navigate to the main paper directory.

```bash
cd "Meta-IR main paper"
```

Compile using PDFLaTeX and BibTeX.

```bash
pdflatex Meta-IR.tex
bibtex Meta-IR
pdflatex Meta-IR.tex
pdflatex Meta-IR.tex
```

Alternatively, use `latexmk` if installed.

```bash
latexmk -pdf Meta-IR.tex
```

### Compile Using TeXstudio

1. Install a compatible LaTeX distribution.
2. Open `Meta-IR.tex` in TeXstudio.
3. Select PDFLaTeX as the default compiler.
4. Select BibTeX as the default bibliography tool.
5. Run Build & View.

### Supplementary Materials

The supplementary document provides additional methodological
details, experimental configurations, extended results, and discussion.

Before compiling the supplementary source, ensure that all referenced
figures are accessible from the source directory and that filename
capitalization matches the LaTeX references.

The compiled supplementary PDF is also available directly.

[View Supplementary Materials](./Meta-IR_Supplementary.pdf)

## Related Repository

The companion repository for META-IR is available below.

| Repository | Purpose |
|---|---|
| [Meta-IR](https://github.com/Miraj-Rahman-AI/Meta-IR) | Research implementation |
| [Meta-IR_TeX](https://github.com/Miraj-Rahman-AI/Meta-IR_TeX) | LaTeX sources, manuscript, figures, and supplementary materials |

## Citation

If you find our research useful, please consider citing our paper.

```bibtex
@INPROCEEDINGS{11791657,
  author={Miraj, Mahabubur Rahman and Huang, Hongyu and Mu, Nankun and Chen, Chao and Yi, Shanqin},
  booktitle={2026 IEEE International Conference on Multimedia and Expo (ICME)},
  title={META-IR: Meta-Introspective Reasoning for Adaptive Safety Alignment in LLM},
  year={2026},
  pages={1-6},
  doi={10.1109/ICME66108.2026.11791657}
}
```

### IEEE Citation

M. R. Miraj, H. Huang, N. Mu, C. Chen, and S. Yi,
“META-IR: Meta-Introspective Reasoning for Adaptive Safety Alignment
in LLM,” in *2026 IEEE International Conference on Multimedia and
Expo (ICME)*, 2026, pp. 1–6,
doi: 10.1109/ICME66108.2026.11791657.

## Authors

| Author | Affiliation |
|---|---|
| **Mahabubur Rahman Miraj** | College of Computer Science, Chongqing University |
| **Hongyu Huang** | College of Computer Science, Chongqing University |
| **Nankun Mu** | College of Computer Science, Chongqing University |
| **Chao Chen** | College of Computer Science, Chongqing University |
| **Shanqin Yi** | School of Economics and Business Administration, Chongqing University |

## Contact

For research inquiries, academic discussions, or questions regarding
the manuscript, please contact:

**Mahabubur Rahman Miraj**  
College of Computer Science  
Chongqing University, Chongqing, China

- **Email:** [miraj@stu.cqu.edu.cn](mailto:miraj@stu.cqu.edu.cn)
- **GitHub:** [Miraj-Rahman-AI](https://github.com/Miraj-Rahman-AI)
- **Publication:** [IEEE Xplore](https://ieeexplore.ieee.org/document/11791657)

## Copyright and Usage

The manuscript, supplementary materials, and associated publication
content are subject to applicable copyright and publisher policies.

Please refer to the official IEEE publication record for reuse and
redistribution permissions. Third-party LaTeX templates and supporting
files remain subject to their respective licenses.

---

<div align="center">

**META-IR | IEEE ICME 2026**

Adaptive Safety Alignment · Meta-Learning · Introspective Reasoning · Trustworthy AI

⭐ If you find this research helpful, please consider starring this repository.

</div>
