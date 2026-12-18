<div align="center">

# META-IR | LaTeX Source Files

**IEEE International Conference on Multimedia and Expo (ICME 2026)**

[![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white)](https://www.latex-project.org/)
[![Overleaf](https://img.shields.io/badge/Overleaf-47A141?style=flat-square&logo=overleaf&logoColor=white)](https://www.overleaf.com/)
[![TeXstudio](https://img.shields.io/badge/TeXstudio-2E6DB4?style=flat-square)](https://www.texstudio.org/)
[![IEEE](https://img.shields.io/badge/IEEE-ICME%202026-00629B?style=flat-square)](https://ieeexplore.ieee.org/document/11791657)
[![DOI](https://img.shields.io/badge/DOI-10.1109%2FICME66108.2026.11791657-blue?style=flat-square)](https://doi.org/10.1109/ICME66108.2026.11791657)

[📄 Main Paper](./META-IR_Meta-Introspective_Reasoning_for_Adaptive_Safety_Alignment_in_LLM.pdf) |
[📑 Supplementary Materials](./Meta-IR_Supplementary.pdf) |
[💻 Research Repository](https://github.com/Miraj-Rahman-AI/Meta-IR) |
[📥 Download ZIP](https://github.com/Miraj-Rahman-AI/Meta-IR_TeX/archive/refs/heads/main.zip)

</div>

---

## Overview

This repository contains the LaTeX source files for **META-IR:
Meta-Introspective Reasoning for Adaptive Safety Alignment in LLM**,
published at IEEE ICME 2026.

It includes the main manuscript, supplementary materials, figures,
BibTeX references, and IEEE formatting files for online and local
LaTeX compilation.

For research details and implementation, visit the
[Meta-IR repository](https://github.com/Miraj-Rahman-AI/Meta-IR).

## Repository Contents

| Resource | Description |
|---|---|
| [Main Paper](./Meta-IR%20main%20paper/) | Manuscript source files and figures |
| [Supplementary Materials](./Meta-IR%20supplementary%20materials/) | Supplementary LaTeX source and figures |
| [Bibliography](./Meta-IR%20main%20paper/icme2026references.bib) | BibTeX references |
| [IEEEtran.cls](./Meta-IR%20main%20paper/IEEEtran.cls) | IEEE document class |
| [IEEEbib.bst](./Meta-IR%20main%20paper/IEEEbib.bst) | IEEE bibliography style |

## Getting Started

Download the repository as a [ZIP archive](https://github.com/Miraj-Rahman-AI/Meta-IR_TeX/archive/refs/heads/main.zip)
or clone it using Git.

```bash
git clone https://github.com/Miraj-Rahman-AI/Meta-IR_TeX.git
cd Meta-IR_TeX
```

## Online Compilation — Overleaf

[![Open Overleaf](https://img.shields.io/badge/Open-Overleaf-47A141?style=for-the-badge&logo=overleaf&logoColor=white)](https://www.overleaf.com/)

1. Download and extract the repository.
2. Compress the contents of `Meta-IR main paper` into a ZIP file.
3. Open [Overleaf](https://www.overleaf.com/).
4. Select **New Project → Upload Project**.
5. Upload the ZIP file.
6. Set `Meta-IR.tex` as the main document.
7. Select **pdfLaTeX** and click **Recompile**.

## Local Compilation — TeXstudio

### Requirements

| Software | Platform | Download |
|---|---|---|
| TeXstudio | Windows, macOS, Linux | [Download](https://www.texstudio.org/) |
| TeX Live | Windows, macOS, Linux | [Download](https://www.tug.org/texlive/) |
| MacTeX | macOS | [Download](https://www.tug.org/mactex/) |
| MiKTeX | Windows, macOS, Linux | [Download](https://miktex.org/) |

Install TeXstudio and one compatible LaTeX distribution.

### Compilation

1. Open `Meta-IR.tex` in TeXstudio.
2. Set **PdfLaTeX** as the default compiler.
3. Set **BibTeX** as the bibliography tool.
4. Run the following compilation sequence.

```text
PdfLaTeX → BibTeX → PdfLaTeX → PdfLaTeX
```

## Command-Line Compilation

Navigate to the manuscript directory.

```bash
cd "Meta-IR main paper"
```

Compile automatically using `latexmk`.

```bash
latexmk -pdf Meta-IR.tex
```

Alternatively, compile manually.

```bash
pdflatex Meta-IR.tex
bibtex Meta-IR
pdflatex Meta-IR.tex
pdflatex Meta-IR.tex
```

Remove temporary compilation files.

```bash
latexmk -c Meta-IR.tex
```

## Supplementary Materials

Compile the supplementary document as a separate LaTeX project.

- Collect all supplementary figures and source files into one directory.
- Rename `Figure_S1.pdf` to `Figure_s1.pdf`.
- Rename `Meta-IR Supplementary materials .tex` to `Supplementary.tex`.
- Follow the same compilation procedure as the main manuscript.

```bash
latexmk -pdf Supplementary.tex
```

## Troubleshooting

| Issue | Solution |
|---|---|
| Missing figures | Verify file paths and capitalization. |
| Undefined citations | Run BibTeX and compile twice again. |
| Missing `.cls` or `.bst` files | Include the IEEE formatting files. |
| Overleaf compilation failure | Verify the main document and compiler settings. |
| Missing LaTeX packages | Update your LaTeX distribution. |

> [!IMPORTANT]
> Overleaf and Linux use case-sensitive filenames. Ensure that all
> figure names match their corresponding LaTeX references exactly.

## Useful Resources

- [LaTeX Documentation](https://www.latex-project.org/help/documentation/)
- [Overleaf Documentation](https://docs.overleaf.com/)
- [TeXstudio](https://www.texstudio.org/)
- [IEEE Author Center](https://conferences.ieeeauthorcenter.ieee.org/)
- [META-IR Research Repository](https://github.com/Miraj-Rahman-AI/Meta-IR)

---

<div align="center">

**LaTeX · Overleaf · TeXstudio · BibTeX · IEEEtran**

</div>
