# IB-Math-AA-MasterSystem

<p align="center">
  <a href="https://github.com/xdfkenny/IB-Math-AA-MasterSystem/actions/workflows/ci.yml"><img src="https://github.com/xdfkenny/IB-Math-AA-MasterSystem/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="https://xdfkenny.github.io/IB-Math-AA-MasterSystem/"><img src="https://img.shields.io/badge/Live-GitHub%20Pages-38bdf8.svg" alt="Live Site" /></a>
  <a href="https://katex.org/"><img src="https://img.shields.io/badge/Math-KaTeX%200.16-34d399.svg" alt="KaTeX" /></a>
  <a href="https://www.latex-project.org/"><img src="https://img.shields.io/badge/Guides-LaTeX%20%2B%20PDF-008080.svg" alt="LaTeX + PDF" /></a>
</p>

> Interactive IB Mathematics: Analysis & Approaches (SL & HL) 7/7 study engine, LaTeX/PDF master guides, and rapid pre-exam cram sheet.

**IB-Math-AA-MasterSystem** pairs a single-file, zero-build KaTeX web application (`index.html`) with compiled LaTeX master guides for both SL and HL tracks. Open it locally in any browser or use the live [GitHub Pages deployment](https://xdfkenny.github.io/IB-Math-AA-MasterSystem/).

---

## Features

- **Zero-build interactive study engine (`index.html`)** — standalone dark-theme HTML/CSS/JS app with KaTeX math rendering, topic navigation, interactive drills, and exam strategy cards.
- **Separate SL, HL, and combined LaTeX guides** — reproducible `.tex` sources and compiled `.pdf` master guides covering core concepts, mark-scheme patterns, and common traps.
- **Full Master Playbook (`01_IB_Math_AA_7of7_Master_Playbook.md`)** — structured Markdown reference designed for fast review and formula-booklet cross-referencing.
- **60-Second Pre-Exam Cram Sheet (`02_60_Second_PreExam_Cram_Sheet.md`)** — condensed high-yield checklist for final review before Paper 1, Paper 2, and Paper 3.

---

## Architecture

```mermaid
graph LR
  WEB["index.html · Interactive KaTeX Engine"] -->|"GitHub Pages"| LIVE["xdfkenny.github.io/IB-Math-AA-MasterSystem"]
  TEX["IB_Math_AA_*_Master_Guide.tex"] -->|"pdflatex / xelatex"| PDF["Compiled SL / HL / Combined PDFs"]
  MD["Playbook + 60s Cram Sheet .md"] --> STUDY["Offline / Markdown Review"]
```

---

## Repository layout

```text
index.html                              standalone interactive KaTeX study engine (GitHub Pages entry)
01_IB_Math_AA_7of7_Master_Playbook.md   complete IB Math AA 7/7 strategy playbook
02_60_Second_PreExam_Cram_Sheet.md      condensed pre-exam checklist
IB_Math_AA_7of7_Master_Guide.tex/.pdf   combined SL + HL LaTeX source and compiled PDF
IB_Math_AA_HL_7of7_Master_Guide.tex/.pdf  HL-focused LaTeX source and compiled PDF
IB_Math_AA_SL_7of7_Master_Guide.tex/.pdf  SL-focused LaTeX source and compiled PDF
.github/workflows/ci.yml                validates inline JavaScript syntax in index.html on push/PR
```

> [!NOTE]
> Third-party official IB Formula Booklets and commercial question banks are excluded via `.gitignore` and are not redistributed in this repository.

---

## Getting started

### Use online

Open **[https://xdfkenny.github.io/IB-Math-AA-MasterSystem/](https://xdfkenny.github.io/IB-Math-AA-MasterSystem/)** directly in your browser.

### Run locally

```bash
git clone https://github.com/xdfkenny/IB-Math-AA-MasterSystem.git && cd IB-Math-AA-MasterSystem
# Open index.html directly in any modern browser — no build step or server required.
```

### Rebuild PDFs from LaTeX (optional)

```bash
pdflatex IB_Math_AA_7of7_Master_Guide.tex
pdflatex IB_Math_AA_HL_7of7_Master_Guide.tex
pdflatex IB_Math_AA_SL_7of7_Master_Guide.tex
```

---

## Development

| Area | Command |
|---|---|
| Validate inline JS in `index.html` | `node -e 'const fs=require("fs"),vm=require("vm");const h=fs.readFileSync("index.html","utf8");[...h.matchAll(/<script(?![^>]*\bsrc=)[^>]*>([\s\S]*?)<\/script>/gi)].forEach((m,i)=>new vm.Script(m[1],{filename:"inline-"+i+".js"}));console.log("OK")'` |

---

<p align="center">
  <sub>IB-Math-AA-MasterSystem · Interactive study engine and LaTeX guides for IB Math AA SL/HL.</sub>
</p>
