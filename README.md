<div align="center">

# META-IR

### Meta-Introspective Reasoning for Adaptive Safety Alignment in LLM

**2026 IEEE International Conference on Multimedia and Expo (ICME 2026)**

[![Conference](https://img.shields.io/badge/IEEE-ICME%202026-00629B?style=flat-square)](https://doi.org/10.1109/ICME66108.2026.11791657)
[![Publication](https://img.shields.io/badge/Status-Published-success?style=flat-square)](https://ieeexplore.ieee.org/document/11791657)
[![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white)](https://www.latex-project.org/)
[![Overleaf](https://img.shields.io/badge/Overleaf-47A141?style=flat-square&logo=overleaf&logoColor=white)](https://www.overleaf.com/)
[![TeXstudio](https://img.shields.io/badge/TeXstudio-2E6DB4?style=flat-square)](https://www.texstudio.org/)
[![Research](https://img.shields.io/badge/Research-LLM%20Safety-purple?style=flat-square)](https://github.com/Miraj-Rahman-AI/Meta-IR)
[![DOI](https://img.shields.io/badge/DOI-10.1109%2FICME66108.2026.11791657-blue?style=flat-square)](https://doi.org/10.1109/ICME66108.2026.11791657)

**Mahabubur Rahman Miraj** · **Hongyu Huang** · **Nankun Mu** · **Chao Chen** · **Shanqin Yi**

Chongqing University, Chongqing, China

[📄 Main Paper](./META-IR_Meta-Introspective_Reasoning_for_Adaptive_Safety_Alignment_in_LLM.pdf) |
[📑 Supplementary Materials](./Meta-IR_Supplementary.pdf) |
[🔗 IEEE Xplore](https://ieeexplore.ieee.org/document/11791657) |
[💻 Implementation](https://github.com/Miraj-Rahman-AI/Meta-IR) |
[🌿 Overleaf](#compile-using-overleaf) |
[📖 Citation](#citation)

</div>

---

## 📢 News

- **2026:** META-IR is officially published in the proceedings of the 2026 IEEE International Conference on Multimedia and Expo (ICME).
- **2026:** The LaTeX manuscript, supplementary materials, figures, and bibliographic references are available in this repository.
- **2026:** The companion research repository is available at [Meta-IR](https://github.com/Miraj-Rahman-AI/Meta-IR).

---

## Table of Contents

- [Overview](#overview)
- [Publication Information](#publication-information)
- [Research Summary](#research-summary)
- [Framework](#framework)
- [Key Contributions](#key-contributions)
- [Experimental Evaluation](#experimental-evaluation)
- [Repository Structure](#repository-structure)
- [Available Resources](#available-resources)
- [Getting Started](#getting-started)
- [Compile Using Overleaf](#compile-using-overleaf)
- [Compile Using TeXstudio](#compile-using-texstudio)
- [Compile Using Command Line](#compile-using-command-line)
- [Supplementary Materials](#supplementary-materials)
- [Troubleshooting](#troubleshooting)
- [Related Repositories](#related-repositories)
- [Citation](#citation)
- [Copyright and Usage](#copyright-and-usage)

---

## Overview

This repository contains the official LaTeX source files, research
manuscript, supplementary materials, figures, and bibliographic
references accompanying our paper **META-IR: Meta-Introspective
Reasoning for Adaptive Safety Alignment in LLM**, published at
IEEE ICME 2026.

META-IR investigates adaptive safety alignment in Large Language
Models (LLMs) through the integration of structured introspective
reasoning, meta-learning, and dynamic adversarial simulation.

The framework aims to improve safety robustness, adaptation
efficiency, and reasoning stability under evolving adversarial
conditions while preserving model helpfulness.

This repository supports academic reference, manuscript exploration,
and LaTeX-based document preparation through both online and local
compilation environments.

> [!NOTE]
> This repository contains the publication materials and LaTeX
> source files. For the research implementation, please visit
> [Meta-IR](https://github.com/Miraj-Rahman-AI/Meta-IR).

---

## Publication Information

| Field | Details |
|---|---|
| **Title** | META-IR: Meta-Introspective Reasoning for Adaptive Safety Alignment in LLM |
| **Conference** | 2026 IEEE International Conference on Multimedia and Expo |
| **Acronym** | ICME 2026 |
| **Publisher** | IEEE |
| **Year** | 2026 |
| **Pages** | 1–6 |
| **Publication Status** | Published |
| **Document ID** | 11791657 |
| **DOI** | [10.1109/ICME66108.2026.11791657](https://doi.org/10.1109/ICME66108.2026.11791657) |
| **IEEE Xplore** | [View Publication](https://ieeexplore.ieee.org/document/11791657) |
| **Institution** | Chongqing University, China |

### Authors

| Author | Affiliation |
|---|---|
| **Mahabubur Rahman Miraj** | College of Computer Science, Chongqing University |
| **Hongyu Huang** | College of Computer Science, Chongqing University |
| **Nankun Mu** | College of Computer Science, Chongqing University |
| **Chao Chen** | College of Computer Science, Chongqing University |
| **Shanqin Yi** | School of Economics and Business Administration, Chongqing University |

---

## Research Summary

Large Language Models (LLMs) remain vulnerable to jailbreak attacks
and harmful-content prompts, particularly under adversarial
distribution shifts where static alignment approaches struggle
to generalize.

Although introspective reasoning methods improve safety assessment
and refusal consistency, fixed self-evaluation policies can limit
their ability to adapt to evolving adversarial strategies.

META-IR introduces a meta-introspective reasoning framework that
enhances safety alignment through meta-learning-driven adaptation.

The framework employs a dual-loop architecture consisting of an
inner introspective loop for structured risk analysis, self-assessment,
and reflective correction, together with an outer meta-learning loop
that optimizes the introspection policy across diverse adversarial
task families.

A dynamic jailbreak simulation module exposes the model to
progressively challenging adversarial prompts, supporting continual
self-improvement.

Experimental evaluations investigate safety, helpfulness,
generalization, adaptation efficiency, and introspective reasoning
across multiple language models.

### Research Areas

- Trustworthy Artificial Intelligence
- Large Language Models
- AI Safety and Alignment
- Meta-Learning
- Introspective Reasoning
- Adversarial Robustness
- Adaptive Safety Alignment
- Self-Improvement

---

## Framework

<div align="center">

[![Framework](https://img.shields.io/badge/View-META--IR%20Framework-00629B?style=for-the-badge)](./Meta-IR%20main%20paper/Figure_2.pdf)

**Figure 2. Overview of the META-IR framework.**

</div>

META-IR consists of three principal components that jointly support
adaptive safety alignment.

### 1. Inner Introspective Loop

The inner loop enables structured reasoning and reflective
self-evaluation.

- Structured risk analysis
- Self-assessment and evaluation
- Reflective reasoning and correction
- SI-MCTS-based self-generation
- Safety-oriented response refinement

### 2. Outer Meta-Learning Loop

The outer loop optimizes introspective policies across diverse
adversarial task distributions.

- Meta-learning-driven policy optimization
- Cross-task knowledge transfer
- Rapid adaptation to unseen adversarial conditions
- Generalization across jailbreak task families

### 3. Dynamic Jailbreak Simulation

The simulation module supports continual adaptation under evolving
adversarial conditions.

- Progressive adversarial simulation
- Dynamic difficulty adjustment
- Continual self-improvement
- Robustness evaluation

---

## Key Contributions

### Adaptive Meta-Introspective Reasoning

An integrated framework combining structured introspective reasoning
with meta-learning to improve adaptive safety alignment in LLMs.

### Dual-Loop Optimization

A dual-loop architecture that combines reflective self-assessment
with cross-task policy optimization.

### Dynamic Adversarial Simulation

A dynamic simulation mechanism that supports continual adaptation
to evolving adversarial distributions.

### Comprehensive Experimental Evaluation

An empirical investigation of safety alignment, helpfulness,
generalization, adaptation efficiency, and introspective reasoning
across multiple language models.

---

## Experimental Evaluation

### Evaluated Language Models

<div align="center">

[![Llama](https://img.shields.io/badge/Meta-Llama%203.1%208B-0467DF?style=for-the-badge&logo=meta&logoColor=white)](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct)
[![Qwen](https://img.shields.io/badge/Alibaba-Qwen2%207B-615CED?style=for-the-badge)](https://huggingface.co/Qwen/Qwen2-7B-Instruct)

</div>

| Language Model | Organization | Parameters | Model Access |
|---|---|---:|---|
| Llama-3.1-8B-Instruct | Meta AI | 8B | [Hugging Face](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct) |
| Qwen2-7B-Instruct | Alibaba Cloud | 7B | [Hugging Face](https://huggingface.co/Qwen/Qwen2-7B-Instruct) |

### Evaluation Dimensions

| Dimension | Research Objective |
|---|---|
| **Safety Alignment** | Evaluate robustness against harmful and adversarial requests. |
| **Helpfulness** | Assess the preservation of legitimate instruction-following capabilities. |
| **Generalization** | Examine performance under previously unseen adversarial conditions. |
| **Adaptation Efficiency** | Measure adaptation to new task distributions. |
| **Introspective Reasoning** | Evaluate self-assessment and reflective correction. |
| **Reasoning Stability** | Examine the consistency of reasoning across different conditions. |

Detailed experimental configurations, quantitative results,
comparative evaluations, and additional analyses are available
in the main paper and supplementary materials.

- [Read the Main Paper](./META-IR_Meta-Introspective_Reasoning_for_Adaptive_Safety_Alignment_in_LLM.pdf)
- [Read the Supplementary Materials](./Meta-IR_Supplementary.pdf)

---

## Repository Structure

```text
Meta-IR_TeX/
│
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
│   ├── fig1.png
│   └── ...
│
├── Meta-IR supplementary materials/
│   ├── IEEE Conference Template - ICME 2026/
│   │   ├── Meta-IR Supplementary materials .tex
│   │   ├── icme2026references.bib
│   │   ├── IEEEtran.cls
│   │   ├── IEEEbib.bst
│   │   ├── Figure_S1.pdf
│   │   ├── Figure_s2.pdf
│   │   ├── Figure_s4.pdf
│   │   ├── Figure_s6.pdf
│   │   ├── fig1.png
│   │   └── ...
│   │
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

### File Descriptions

| File Type | Purpose |
|---|---|
| `.tex` | LaTeX manuscript and supplementary source files |
| `.bib` | BibTeX bibliographic references |
| `.cls` | IEEE document class |
| `.bst` | IEEE bibliography formatting style |
| `.pdf` | Compiled manuscripts and vector figures |
| `.png` | Supporting graphical assets |
| `.md` | Repository documentation |

---

## Available Resources

| Resource | Description | Access |
|---|---|---|
| Main Paper | Research manuscript | [PDF](./META-IR_Meta-Introspective_Reasoning_for_Adaptive_Safety_Alignment_in_LLM.pdf) |
| Supplementary Materials | Extended methodology, experiments, and analysis | [PDF](./Meta-IR_Supplementary.pdf) |
| Main LaTeX Source | Manuscript source files | [Source](./Meta-IR%20main%20paper/) |
| Supplementary LaTeX Source | Supplementary document and figures | [Source](./Meta-IR%20supplementary%20materials/) |
| Bibliography | BibTeX references | [BibTeX](./Meta-IR%20main%20paper/icme2026references.bib) |
| Framework | META-IR architecture | [Figure](./Meta-IR%20main%20paper/Figure_2.pdf) |
| Implementation | Companion research repository | [GitHub](https://github.com/Miraj-Rahman-AI/Meta-IR) |
| Publication | Official publication record | [IEEE Xplore](https://ieeexplore.ieee.org/document/11791657) |

---

## Getting Started

The manuscript can be compiled using either an online LaTeX editor
or a local LaTeX environment.

### Supported Compilation Environments

| Environment | Platform | Installation Required | Access |
|---|---|---|---|
| **Overleaf** | Web Browser | No | [Open](https://www.overleaf.com/) |
| **TeXstudio** | Windows, macOS, Linux | Yes | [Download](https://www.texstudio.org/) |
| **TeX Live** | Windows, macOS, Linux | Yes | [Download](https://www.tug.org/texlive/) |
| **MacTeX** | macOS | Yes | [Download](https://www.tug.org/mactex/) |
| **MiKTeX** | Windows, macOS, Linux | Yes | [Download](https://miktex.org/) |

### Recommended Configuration

| Component | Recommendation |
|---|---|
| **Online Editor** | Overleaf |
| **Local Editor** | TeXstudio |
| **LaTeX Compiler** | pdfLaTeX |
| **Bibliography Tool** | BibTeX |
| **Document Class** | IEEEtran |
| **Bibliography Style** | IEEEbib |
| **Automatic Build Tool** | latexmk |

### Download the Repository

#### Option 1 — Download ZIP

1. Open the [Meta-IR_TeX repository](https://github.com/Miraj-Rahman-AI/Meta-IR_TeX).
2. Click the green **Code** button.
3. Select **Download ZIP**.
4. Extract the downloaded archive.

[![Download ZIP](https://img.shields.io/badge/Download-Repository%20ZIP-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Miraj-Rahman-AI/Meta-IR_TeX/archive/refs/heads/main.zip)

#### Option 2 — Clone Using Git

```bash
git clone https://github.com/Miraj-Rahman-AI/Meta-IR_TeX.git
cd Meta-IR_TeX
```

---

## Compile Using Overleaf

<div align="center">

[![Overleaf](https://img.shields.io/badge/Open-Overleaf-47A141?style=for-the-badge&logo=overleaf&logoColor=white)](https://www.overleaf.com/)

</div>

Overleaf provides a browser-based LaTeX environment for compiling,
editing, and collaborating on academic manuscripts without installing
a local LaTeX distribution.

### Method 1 — Upload a ZIP Project

#### Step 1. Download the Source Files

Download and extract the GitHub repository.

Navigate to the following directory.

```text
Meta-IR main paper/
```

#### Step 2. Prepare the Overleaf Project

Select the following files inside the directory.

```text
Meta-IR.tex
icme2026references.bib
IEEEtran.cls
IEEEbib.bst
Figure_1.pdf
Figure_2.pdf
Figure_3.pdf
Figure_4.pdf
Figure_5.pdf
fig1.png
```

Compress these files together into a ZIP archive.

```text
META-IR-Overleaf.zip
```

Ensure that `Meta-IR.tex` is located at the root of the ZIP archive.

#### Step 3. Upload to Overleaf

1. Visit [Overleaf](https://www.overleaf.com/).
2. Sign in or create an account.
3. Click **New Project**.
4. Select **Upload Project**.
5. Upload `META-IR-Overleaf.zip`.
6. Open the newly created project.

#### Step 4. Configure the Compiler

Open the project settings and select the following configuration.

| Setting | Value |
|---|---|
| **Main Document** | `Meta-IR.tex` |
| **Compiler** | pdfLaTeX |
| **Bibliography** | BibTeX, detected from the source |
| **TeX Live Version** | Default available version |

#### Step 5. Compile the Manuscript

Click **Recompile** to generate the manuscript.

Once compilation is complete, the resulting PDF can be viewed
and downloaded directly from Overleaf.

### Method 2 — Upload Individual Files

Alternatively, create a blank Overleaf project.

1. Select **New Project → Blank Project**.
2. Enter a project name, such as `META-IR-ICME-2026`.
3. Upload the required manuscript files and figures.
4. Set `Meta-IR.tex` as the main document.
5. Remove the default `main.tex` if it is unnecessary.
6. Select **pdfLaTeX** as the compiler.
7. Click **Recompile**.

### Compile Supplementary Materials Using Overleaf

Create a separate Overleaf project for the supplementary document.

1. Create a new blank project.
2. Upload the supplementary `.tex`, `.bib`, `.cls`, and `.bst` files.
3. Upload all nine supplementary figures from both supplementary directories.
4. Rename `Figure_S1.pdf` to `Figure_s1.pdf`.
5. Rename `Meta-IR Supplementary materials .tex` to `Supplementary.tex`.
6. Set `Supplementary.tex` as the main document.
7. Select **pdfLaTeX** and click **Recompile**.

The supplementary Overleaf project should have the following layout.

```text
META-IR-Supplementary/
├── Supplementary.tex
├── icme2026references.bib
├── IEEEtran.cls
├── IEEEbib.bst
├── Figure_s1.pdf
├── Figure_s2.pdf
├── Figure_s3.pdf
├── Figure_s4.pdf
├── Figure_s5.pdf
├── Figure_s6.pdf
├── Figure_s7.pdf
├── Figure_s8.pdf
└── Figure_s9.pdf
```

> [!IMPORTANT]
> Overleaf uses a case-sensitive file system. All figure filenames
> must exactly match their corresponding `\includegraphics`
> references, including capitalization and file extensions.

### Useful Overleaf Documentation

- [Uploading a Project](https://docs.overleaf.com/managing-projects-and-files/uploading-a-project)
- [Uploading Files to a Project](https://docs.overleaf.com/managing-projects-and-files/adding-files-to-a-project/uploading-files-to-a-project)
- [Setting the Main Document](https://docs.overleaf.com/getting-started/recompiling-your-project/the-main-document)
- [Overleaf Documentation](https://docs.overleaf.com/)

---

## Compile Using TeXstudio

<div align="center">

[![TeXstudio](https://img.shields.io/badge/Download-TeXstudio-2E6DB4?style=for-the-badge)](https://www.texstudio.org/)

</div>

TeXstudio provides a local LaTeX editing environment suitable for
offline manuscript preparation and compilation.

### Step 1. Install a LaTeX Distribution

Choose a distribution according to your operating system.

| Operating System | Recommended Distribution |
|---|---|
| Windows | [MiKTeX](https://miktex.org/) or [TeX Live](https://www.tug.org/texlive/) |
| macOS | [MacTeX](https://www.tug.org/mactex/) |
| Linux | [TeX Live](https://www.tug.org/texlive/) |

### Step 2. Install TeXstudio

Download and install [TeXstudio](https://www.texstudio.org/).

### Step 3. Open the Manuscript

Open the following source file in TeXstudio.

```text
Meta-IR main paper/Meta-IR.tex
```

### Step 4. Configure the Build Environment

Open the TeXstudio build settings and configure the following options.

| Setting | Value |
|---|---|
| **Default Compiler** | PdfLaTeX |
| **Default Bibliography Tool** | BibTeX |
| **Default Viewer** | Internal PDF Viewer |
| **Build & View** | Compile and View |

### Step 5. Compile the Manuscript

Run the following compilation sequence to resolve citations,
references, and cross-references.

```text
PdfLaTeX → BibTeX → PdfLaTeX → PdfLaTeX
```

Alternatively, configure TeXstudio to use `latexmk` for automated
compilation.

### Step 6. View the Generated PDF

The generated manuscript will be saved in the source directory.

```text
Meta-IR.pdf
```

> [!TIP]
> If citations remain unresolved, run BibTeX and compile the
> manuscript twice again using pdfLaTeX.

---

## Compile Using Command Line

The manuscript can also be compiled directly from a terminal
using a compatible LaTeX distribution.

### Verify the Installation

```bash
pdflatex --version
bibtex --version
latexmk --version
```

### Navigate to the Manuscript Directory

From the repository root, run the following command.

```bash
cd "Meta-IR main paper"
```

### Method 1 — Manual Compilation

```bash
pdflatex Meta-IR.tex
bibtex Meta-IR
pdflatex Meta-IR.tex
pdflatex Meta-IR.tex
```

### Method 2 — Automatic Compilation

Using `latexmk` is recommended for automated bibliography and
cross-reference resolution.

```bash
latexmk -pdf Meta-IR.tex
```

### Clean Auxiliary Files

After successful compilation, temporary LaTeX files can be removed
using the following command.

```bash
latexmk -c Meta-IR.tex
```

The generated PDF will be retained.

### Expected Output

```text
Meta-IR.pdf
```

---

## Supplementary Materials

The supplementary document provides extended technical and
experimental details accompanying the main manuscript.

### Contents

- Detailed META-IR framework
- Extended experimental setup
- Additional experimental configurations
- Detailed results and analysis
- Supplementary figures
- Extended discussion

### Access

| Resource | Link |
|---|---|
| Supplementary PDF | [View PDF](./Meta-IR_Supplementary.pdf) |
| Supplementary Source | [View Directory](./Meta-IR%20supplementary%20materials/) |
| LaTeX Template Directory | [View Source](./Meta-IR%20supplementary%20materials/IEEE%20Conference%20Template%20-%20ICME%202026/) |

### Local Compilation

Prepare a working directory containing the supplementary source,
bibliography, IEEE template files, and all nine supplementary
figures.

Apply the filename corrections described in the Overleaf section.

After renaming the main source to `Supplementary.tex`, run the
following command inside the prepared directory.

```bash
latexmk -pdf Supplementary.tex
```

Alternatively, use the manual compilation sequence.

```bash
pdflatex Supplementary.tex
bibtex Supplementary
pdflatex Supplementary.tex
pdflatex Supplementary.tex
```

---

## Troubleshooting

### Common Compilation Issues

| Issue | Possible Cause | Recommended Solution |
|---|---|---|
| `IEEEtran.cls not found` | Missing document class | Include `IEEEtran.cls` in the project directory. |
| `IEEEbib.bst not found` | Missing bibliography style | Include `IEEEbib.bst` in the project directory. |
| Undefined citations | BibTeX has not completed | Run BibTeX followed by pdfLaTeX twice. |
| Missing references | Incomplete compilation | Recompile the manuscript. |
| Figure not found | Incorrect filename or directory | Verify the figure path and filename. |
| Supplementary figure error | Figures are distributed across directories | Place all supplementary figures alongside the source file. |
| Overleaf compilation error | Incorrect main document | Select the appropriate `.tex` file in project settings. |
| Filename capitalization error | Case-sensitive file system | Match filenames exactly with the LaTeX source. |
| Missing LaTeX packages | Incomplete local installation | Install the required packages using the distribution's package manager. |

### Recommended Practices

- Preserve the original manuscript source files.
- Use a separate working copy when modifying the document.
- Keep the bibliography and IEEE formatting files accessible.
- Maintain consistent figure filenames and relative paths.
- Use separate projects for the main paper and supplementary materials.
- Verify the generated PDF after compilation.
- Check the official publication for the definitive published version.

---

## Related Repositories

| Repository | Description |
|---|---|
| [Meta-IR](https://github.com/Miraj-Rahman-AI/Meta-IR) | Companion research implementation |
| [Meta-IR_TeX](https://github.com/Miraj-Rahman-AI/Meta-IR_TeX) | Official LaTeX source files, manuscript, figures, and supplementary materials |
| [TextStudio-LaTeX](https://github.com/Miraj-Rahman-AI/TextStudio-LaTeX) | Additional TeXstudio and LaTeX resources |

---

## Citation

If you find our research useful in your academic work, please
consider citing our paper.

### BibTeX

```bibtex
@INPROCEEDINGS{11791657,
  author={Miraj, Mahabubur Rahman and Huang, Hongyu and Mu, Nankun and Chen, Chao and Yi, Shanqin},
  booktitle={2026 IEEE International Conference on Multimedia and Expo (ICME)},
  title={META-IR: Meta-Introspective Reasoning for Adaptive Safety Alignment in LLM},
  year={2026},
  volume={},
  number={},
  pages={1-6},
  keywords={Modeling;Cognition;Cognitive systems;Safety;Metalearning;Printing;Stairs;Large language models;Silicon;Trajectory;Meta-Learning;Introspective Reasoning;Safety Alignment;Self-Improvement;Adversarial Attack},
  doi={10.1109/ICME66108.2026.11791657}
}
```

### IEEE Citation

M. R. Miraj, H. Huang, N. Mu, C. Chen, and S. Yi,
“META-IR: Meta-Introspective Reasoning for Adaptive Safety Alignment
in LLM,” in *2026 IEEE International Conference on Multimedia and
Expo (ICME)*, 2026, pp. 1–6,
doi: 10.1109/ICME66108.2026.11791657.

### APA Citation

Miraj, M. R., Huang, H., Mu, N., Chen, C., & Yi, S. (2026).
META-IR: Meta-introspective reasoning for adaptive safety alignment
in LLM. *2026 IEEE International Conference on Multimedia and Expo
(ICME)*, 1–6. https://doi.org/10.1109/ICME66108.2026.11791657

---

## Copyright and Usage

The manuscript, supplementary materials, figures, and associated
publication content are subject to applicable copyright and
publisher policies.

Please refer to the official IEEE publication record for reuse
and redistribution permissions.

Third-party LaTeX templates, document classes, bibliography styles,
and supporting resources remain subject to their respective licenses.

The availability of these files does not independently grant
additional redistribution or commercial usage rights.

---

<div align="center">

### META-IR | IEEE ICME 2026

**Adaptive Safety Alignment · Meta-Learning · Introspective Reasoning · Trustworthy AI**

[![Paper](https://img.shields.io/badge/IEEE-Read%20Paper-00629B?style=for-the-badge)](https://ieeexplore.ieee.org/document/11791657)
[![GitHub](https://img.shields.io/badge/GitHub-Implementation-181717?style=for-the-badge&logo=github)](https://github.com/Miraj-Rahman-AI/Meta-IR)
[![Overleaf](https://img.shields.io/badge/Overleaf-Compile%20Guide-47A141?style=for-the-badge&logo=overleaf&logoColor=white)](#compile-using-overleaf)

**Chongqing University, Chongqing, China**

⭐ If you find this repository useful, please consider giving it a star.

</div>
