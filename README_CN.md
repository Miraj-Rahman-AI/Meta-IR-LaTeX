<div align="center">

# META-IR | LaTeX 源文件

### IEEE 国际多媒体与博览会（ICME 2026）

[![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white)](https://www.latex-project.org/)
[![Overleaf](https://img.shields.io/badge/Overleaf-47A141?style=flat-square&logo=overleaf&logoColor=white)](https://www.overleaf.com/)
[![TeXstudio](https://img.shields.io/badge/TeXstudio-2E6DB4?style=flat-square)](https://www.texstudio.org/)
[![pdfLaTeX](https://img.shields.io/badge/Compiler-pdfLaTeX-blue?style=flat-square)](https://www.latex-project.org/)
[![IEEE](https://img.shields.io/badge/IEEE-ICME%202026-00629B?style=flat-square)](https://ieeexplore.ieee.org/document/11791657)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](./LICENSE)

[![DOI](https://img.shields.io/badge/DOI-10.1109%2FICME66108.2026.11791657-blue?style=flat-square)](https://doi.org/10.1109/ICME66108.2026.11791657)

[English](./README.md) | **简体中文**

[📄 论文正文](./META-IR_Meta-Introspective_Reasoning_for_Adaptive_Safety_Alignment_in_LLM.pdf) |
[📑 补充材料](./Meta-IR_Supplementary.pdf) |
[💻 研究项目](https://github.com/Miraj-Rahman-AI/Meta-IR) |
[📥 下载源码](https://github.com/Miraj-Rahman-AI/Meta-IR-LaTeX/archive/refs/heads/main.zip)

</div>

---

## 项目简介

本仓库提供发表于 IEEE ICME 2026 的论文
**META-IR: Meta-Introspective Reasoning for Adaptive Safety Alignment in LLM**
的 LaTeX 源文件。

项目包含论文正文、补充材料、科研插图、BibTeX 参考文献数据库
以及 IEEE 排版文件，支持在线及本地 LaTeX 编译。

有关研究方法、技术框架及代码实现，请访问
[META-IR 研究项目](https://github.com/Miraj-Rahman-AI/Meta-IR)。

## 项目内容

| 文件或文件夹 | 功能说明 |
|---|---|
| [论文正文](./Meta-IR%20main%20paper/) | 论文源文件及插图 |
| [补充材料](./Meta-IR%20supplementary%20materials/) | 补充材料源文件及插图 |
| [Meta-IR.tex](./Meta-IR%20main%20paper/Meta-IR.tex) | LaTeX 主文档 |
| [icme2026references.bib](./Meta-IR%20main%20paper/icme2026references.bib) | BibTeX 参考文献数据库 |
| [IEEEtran.cls](./Meta-IR%20main%20paper/IEEEtran.cls) | IEEE 文档类 |
| [IEEEbib.bst](./Meta-IR%20main%20paper/IEEEbib.bst) | IEEE 参考文献样式 |

## 项目特点

- IEEE 会议论文排版格式。
- 双栏学术论文布局。
- 数学公式及算法排版。
- 科研插图及实验表格。
- BibTeX 参考文献管理。
- 独立的补充材料文档。
- 支持在线及本地 LaTeX 编译。

## 快速开始

下载 [ZIP 压缩包](https://github.com/Miraj-Rahman-AI/Meta-IR-LaTeX/archive/refs/heads/main.zip)，
或通过 Git 克隆本项目。

```bash
git clone https://github.com/Miraj-Rahman-AI/Meta-IR-LaTeX.git
cd Meta-IR-LaTeX
```

## 在线编译 — Overleaf

[![打开Overleaf](https://img.shields.io/badge/打开-Overleaf-47A141?style=for-the-badge&logo=overleaf&logoColor=white)](https://www.overleaf.com/)

1. 下载并解压本项目。
2. 打开 `Meta-IR main paper` 文件夹。
3. 将该文件夹中的所有文件压缩为 ZIP 文件。
4. 打开 [Overleaf](https://www.overleaf.com/)。
5. 选择 **New Project → Upload Project**。
6. 上传准备好的 ZIP 压缩包。
7. 将 `Meta-IR.tex` 设置为主文档。
8. 将编译器设置为 **pdfLaTeX**。
9. 点击 **Recompile** 进行编译。

> [!TIP]
> 建议将论文正文和补充材料分别作为两个独立的 Overleaf 项目进行编译。

## 本地编译 — TeXstudio

### 环境要求

请安装 TeXstudio 编辑器及一种兼容的 LaTeX 发行版。

| 软件 | 支持平台 | 下载地址 |
|---|---|---|
| TeXstudio | Windows、macOS、Linux | [下载](https://www.texstudio.org/) |
| TeX Live | Windows、macOS、Linux | [下载](https://www.tug.org/texlive/) |
| MacTeX | macOS | [下载](https://www.tug.org/mactex/) |
| MiKTeX | Windows、macOS、Linux | [下载](https://miktex.org/) |

### 编译步骤

1. 使用 TeXstudio 打开 `Meta-IR.tex`。
2. 将默认编译器设置为 **pdfLaTeX**。
3. 将参考文献处理工具设置为 **BibTeX**。
4. 按照以下顺序进行编译。

```text
pdfLaTeX → BibTeX → pdfLaTeX → pdfLaTeX
```

## 命令行编译

进入论文正文所在目录。

```bash
cd "Meta-IR main paper"
```

### 自动编译

```bash
latexmk -pdf Meta-IR.tex
```

### 手动编译

```bash
pdflatex Meta-IR.tex
bibtex Meta-IR
pdflatex Meta-IR.tex
pdflatex Meta-IR.tex
```

### 清理临时文件

```bash
latexmk -c Meta-IR.tex
```

## 补充材料

补充材料需要作为独立的 LaTeX 文档进行编译。

1. 打开[补充材料文件夹](./Meta-IR%20supplementary%20materials/)。
2. 打开其中的 `IEEE Conference Template - ICME 2026` 子文件夹。
3. 将上一级目录中的补充材料图片复制至该子文件夹。
4. 将 `Figure_S1.pdf` 重命名为 `Figure_s1.pdf`。
5. 将 `Meta-IR Supplementary materials .tex` 重命名为 `Supplementary.tex`。
6. 使用 pdfLaTeX 和 BibTeX 进行编译。

整理后的文件夹应包含以下文件。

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

使用以下命令进行本地编译。

```bash
latexmk -pdf Supplementary.tex
```

也可以将整理后的文件夹压缩为 ZIP 文件，
并作为独立项目上传至 Overleaf。

## 参考文献管理

本项目使用 BibTeX 管理参考文献。

```latex
\bibliographystyle{IEEEbib}
\bibliography{icme2026references}
```

如需添加新的参考文献，请将相应的 BibTeX 条目添加至
`icme2026references.bib`，并使用以下命令进行引用。

```latex
\cite{reference_key}
```

## 常见问题

| 问题 | 解决方法 |
|---|---|
| 图片无法显示 | 检查文件名、扩展名及图片路径。 |
| 参考文献引用未定义 | 运行 BibTeX 后再使用 pdfLaTeX 编译两次。 |
| 交叉引用未定义 | 检查标签名称并重新编译。 |
| 缺少 `IEEEtran.cls` | 添加项目提供的 IEEE 文档类文件。 |
| 缺少 `IEEEbib.bst` | 添加项目提供的参考文献样式文件。 |
| Overleaf 编译失败 | 检查主文档及编译器设置。 |
| 缺少 LaTeX 宏包 | 安装或更新所需宏包。 |

> [!IMPORTANT]
> Overleaf 和 Linux 区分文件名大小写。
> 请确保所有图片文件名与 LaTeX 源代码中的引用完全一致。

## 相关资源

- [正式发表论文 — IEEE Xplore](https://ieeexplore.ieee.org/document/11791657)
- [META-IR 研究项目](https://github.com/Miraj-Rahman-AI/Meta-IR)
- [IEEE 作者中心](https://conferences.ieeeauthorcenter.ieee.org/)
- [LaTeX 官方文档](https://www.latex-project.org/help/documentation/)
- [Overleaf 官方文档](https://docs.overleaf.com/)

## 开源许可

本项目的原创贡献采用 [MIT License](./LICENSE) 开源许可证。

IEEE 排版文件、已发表论文及第三方资源遵循其各自的版权及授权许可条款。

---

<div align="center">

**LaTeX · pdfLaTeX · BibTeX · IEEEtran · Overleaf · TeXstudio**

⭐ 如果本项目对您有所帮助，欢迎为本项目点亮一颗 Star！

</div>
