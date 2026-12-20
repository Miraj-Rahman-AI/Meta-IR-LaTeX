<div align="center">

# META-IR | LaTeX Source Files

### IEEE International Conference on Multimedia and Expo (ICME 2026)

[![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white)](https://www.latex-project.org/)
[![Overleaf](https://img.shields.io/badge/Overleaf-47A141?style=flat-square&logo=overleaf&logoColor=white)](https://www.overleaf.com/)
[![TeXstudio](https://img.shields.io/badge/TeXstudio-2E6DB4?style=flat-square)](https://www.texstudio.org/)
[![pdfLaTeX](https://img.shields.io/badge/Compiler-pdfLaTeX-blue?style=flat-square)](https://www.latex-project.org/)
[![IEEE](https://img.shields.io/badge/IEEE-ICME%202026-00629B?style=flat-square)](https://ieeexplore.ieee.org/document/11791657)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](./LICENSE)

[![DOI](https://img.shields.io/badge/DOI-10.1109%2FICME66108.2026.11791657-blue?style=flat-square)](https://doi.org/10.1109/ICME66108.2026.11791657)

**English** | [简体中文](./README_CN.md)

[📄 Main Paper](./META-IR_Meta-Introspective_Reasoning_for_Adaptive_Safety_Alignment_in_LLM.pdf) |
[📑 Supplementary Materials](./Meta-IR_Supplementary.pdf) |
[💻 Research Repository](https://github.com/Miraj-Rahman-AI/Meta-IR) |
[📥 Download ZIP](https://github.com/Miraj-Rahman-AI/Meta-IR-LaTeX/archive/refs/heads/main.zip)

</div>

---

## Overview

This repository contains the LaTeX source files for
**META-IR: Meta-Introspective Reasoning for Adaptive Safety Alignment in LLM**,
published at IEEE ICME 2026.

It provides the complete manuscript, supplementary materials, figures,
BibTeX references, and IEEE formatting files for online and local compilation.

For research details, methodology, and implementation, visit the
[META-IR research repository](https://github.com/Miraj-Rahman-AI/Meta-IR).

## Repository Contents

| Resource | Description |
|---|---|
| [Main Paper](./Meta-IR%20main%20paper/) | Main manuscript and figures |
| [Supplementary Materials](./Meta-IR%20supplementary%20materials/) | Supplementary source files and figures |
| [Meta-IR.tex](./Meta-IR%20main%20paper/Meta-IR.tex) | Main LaTeX document |
| [icme2026references.bib](./Meta-IR%20main%20paper/icme2026references.bib) | BibTeX reference database |
| [IEEEtran.cls](./Meta-IR%20main%20paper/IEEEtran.cls) | IEEE document class |
| [IEEEbib.bst](./Meta-IR%20main%20paper/IEEEbib.bst) | IEEE bibliography style |

## Features

- IEEE conference paper formatting.
- Two-column academic manuscript layout.
- Mathematical equations and algorithms.
- Scientific figures and experimental tables.
- BibTeX bibliography management.
- Separate supplementary materials.
- Online and local LaTeX compilation.

## Getting Started

Download the [ZIP archive](https://github.com/Miraj-Rahman-AI/Meta-IR-LaTeX/archive/refs/heads/main.zip)
or clone the repository.

```bash
git clone https://github.com/Miraj-Rahman-AI/Meta-IR-LaTeX.git
cd Meta-IR-LaTeX
```

## Online Compilation — Overleaf

[![Open Overleaf](https://img.shields.io/badge/Open_in-Overleaf-47A141?style=for-the-badge&logo=overleaf&logoColor=white)](https://www.overleaf.com/)

1. Download and extract the repository.
2. Open the `Meta-IR main paper` folder.
3. Compress its contents into a ZIP archive.
4. Open [Overleaf](https://www.overleaf.com/).
5. Select **New Project → Upload Project**.
6. Upload the ZIP archive.
7. Set `Meta-IR.tex` as the main document.
8. Select **pdfLaTeX** as the compiler.
9. Click **Recompile**.

> [!TIP]
> Compile the main manuscript and supplementary materials
> as two separate Overleaf projects.

## Local Compilation — TeXstudio

### Requirements

Install TeXstudio and one compatible LaTeX distribution.

| Software | Platform | Download |
|---|---|---|
| TeXstudio | Windows, macOS, Linux | [Download](https://www.texstudio.org/) |
| TeX Live | Windows, macOS, Linux | [Download](https://www.tug.org/texlive/) |
| MacTeX | macOS | [Download](https://www.tug.org/mactex/) |
| MiKTeX | Windows, macOS, Linux | [Download](https://miktex.org/) |

### Compilation Steps

1. Open `Meta-IR.tex` in TeXstudio.
2. Set **pdfLaTeX** as the default compiler.
3. Set **BibTeX** as the bibliography processor.
4. Compile using the following sequence.

```text
pdfLaTeX → BibTeX → pdfLaTeX → pdfLaTeX
```

## Command-Line Compilation

Navigate to the manuscript directory.

```bash
cd "Meta-IR main paper"
```

### Automatic Compilation

```bash
latexmk -pdf Meta-IR.tex
```

### Manual Compilation

```bash
pdflatex Meta-IR.tex
bibtex Meta-IR
pdflatex Meta-IR.tex
pdflatex Meta-IR.tex
```

### Clean Temporary Files

```bash
latexmk -c Meta-IR.tex
```

## Supplementary Materials

The supplementary document should be compiled independently.

1. Open the [supplementary materials folder](./Meta-IR%20supplementary%20materials/).
2. Open its `IEEE Conference Template - ICME 2026` subfolder.
3. Copy the supplementary figures from the parent folder into this subfolder.
4. Rename `Figure_S1.pdf` to `Figure_s1.pdf`.
5. Rename `Meta-IR Supplementary materials .tex` to `Supplementary.tex`.
6. Compile using pdfLaTeX and BibTeX.

The prepared directory should contain the following files.

```text
Supplementary/
├── Supplementary.tex
├── IEEEtran.cls
├── IEEEbib.bst
├── icme2026references.bib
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

Compile locally using:

```bash
latexmk -pdf Supplementary.tex
```

Alternatively, upload the prepared directory to Overleaf as a separate ZIP archive.

## Bibliography

All references are managed using BibTeX.

```latex
\bibliographystyle{IEEEbib}
\bibliography{icme2026references}
```

To add a new reference, insert its BibTeX entry into
`icme2026references.bib` and cite it using:

```latex
\cite{reference_key}
```

## Troubleshooting

| Problem | Solution |
|---|---|
| Missing figures | Check filenames, extensions, and file paths. |
| Undefined citations | Run BibTeX and recompile twice with pdfLaTeX. |
| Undefined cross-references | Check labels and recompile the document. |
| Missing `IEEEtran.cls` | Include the provided IEEE document class. |
| Missing `IEEEbib.bst` | Include the provided bibliography style. |
| Overleaf compilation errors | Verify the main document and compiler settings. |
| Missing LaTeX packages | Install or update the required packages. |

> [!IMPORTANT]
> Overleaf and Linux use case-sensitive filenames.
> Ensure all figure filenames match their LaTeX references exactly.

## Related Resources

- [Published Paper — IEEE Xplore](https://ieeexplore.ieee.org/document/11791657)
- [META-IR Research Repository](https://github.com/Miraj-Rahman-AI/Meta-IR)
- [IEEE Author Center](https://conferences.ieeeauthorcenter.ieee.org/)
- [LaTeX Documentation](https://www.latex-project.org/help/documentation/)
- [Overleaf Documentation](https://docs.overleaf.com/)

## License

Original contributions to this repository are distributed under
the [MIT License](./LICENSE).

IEEE formatting files, published materials, and third-party resources
remain subject to their respective copyright and licensing terms.

---

<div align="center">

**LaTeX · pdfLaTeX · BibTeX · IEEEtran · Overleaf · TeXstudio**

⭐ If you find this repository helpful, please consider giving it a star.

</div>
