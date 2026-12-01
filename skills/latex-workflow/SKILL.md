---
name: latex-workflow
description: Create, edit, compile, troubleshoot, and visually inspect LaTeX reports on this Windows/TeX Live environment. Use for homework reports, experiment reports, course design documents, engineering or algorithm reports, technical notes, Markdown-to-LaTeX/PDF conversion, bibliography fixes, figure/table/equation layout, page styles, and reliable PDF generation.
---

# LaTeX Workflow

## Local Environment

Assume the current machine is Windows with PowerShell and these verified tools:

- TeX Live 2026 installed at `D:\texlive\2026`.
- `latexmk` 4.88, `xelatex`, `lualatex`, `pdflatex`, `biber`, `bibtex`, `kpsewhich`, and `tlmgr`.
- `pandoc` 3.9.0.2 at `D:\pandoc-3.9.0.2\pandoc.exe`.
- PDF inspection helpers from TeX Live: `pdfinfo`, `pdftoppm`, and `pdftocairo`.
- VS Code command `code`.

Do not assume these are installed unless later verified: `tectonic`, ImageMagick `magick`, Ghostscript `gswin64c`, `mutool`, or `qpdf`.

When a tool behavior seems surprising, re-check with `Get-Command <tool>` before changing the workflow.

## First Pass

1. Inspect the project before editing.
2. Identify the root `.tex` file, document class, compiler, bibliography backend, image directories, custom commands, and any `.latexmkrc` or VS Code LaTeX Workshop settings.
3. Preserve the existing class, compiler, package choices, directory structure, labels, and user-defined commands unless a change is necessary.
4. Prefer small localized edits over replacing the template.
5. Follow any school, teacher, course, company, journal, or thesis template over this skill's defaults.
6. Do not create a cover page or title page by default. Preserve an existing cover/title page, or create one only when the user explicitly requests it or a required template includes it.

Use `rg --files` and `rg` first when searching. Useful searches:

```powershell
rg --files -g "*.tex" -g "*.bib" -g ".latexmkrc" -g "settings.json"
rg "\\documentclass|\\begin\\{document\\}|\\bibliography|\\addbibresource|\\includegraphics|\\input|\\include" .
```

## Compiler Selection

- Use the compiler already configured by the project.
- Use XeLaTeX or LuaLaTeX for Chinese documents using `ctex`, `xeCJK`, `fontspec`, or system fonts.
- Use pdfLaTeX only when the project is already pdfLaTeX-compatible.
- Preserve BibTeX vs. Biber according to the project.
- Prefer `latexmk`; do not switch compilers only for convenience.
- Clean auxiliary files only when stale intermediates are likely causing the failure.

## Build with VS Code LaTeX Workshop

Use LaTeX Workshop to build when working in VS Code. Preserve the project's configured compiler and recipe. If the project has no output-directory convention, put the PDF, SyncTeX data, and auxiliary files in `out/` next to the root `.tex` file. Merge this setting into the project's `.vscode/settings.json`:

```json
{
  "latex-workshop.latex.outDir": "%DIR%/out"
}
```

Open the root `.tex` file and run **LaTeX Workshop: Build with recipe** from the Command Palette. Select the project's recipe or the built-in `latexmk (xelatex)` for an unconfigured Chinese document. The built-in `latexmk` recipes pass `-outdir=%OUTDIR%` and use the output directory for auxiliary files by default. For a custom `latexmk` recipe, check that its output argument and any auxiliary-directory override match the intended layout. Verify the PDF in `out/` or the project's configured output directory.

For terminal builds, run the matching command from the root `.tex` file's directory. Adjust `out` to match an existing project convention.

```powershell
latexmk -xelatex -synctex=1 -interaction=nonstopmode -file-line-error -outdir=out main.tex
latexmk -lualatex -synctex=1 -interaction=nonstopmode -file-line-error -outdir=out main.tex
latexmk -pdf -synctex=1 -interaction=nonstopmode -file-line-error -outdir=out main.tex
latexmk -c -outdir=out main.tex
```

For bibliography-heavy documents, run `latexmk` rather than manually sequencing LaTeX/Biber unless debugging a specific backend error.

## Compilation Debugging

After a failed build:

1. Read the first meaningful error, not only the final summary.
2. Check for missing files, undefined control sequences, package conflicts, Unicode/font errors, bibliography backend errors, duplicate labels, undefined references, and undefined citations.
3. Fix errors caused by the current edit before broad refactors.
4. Recompile until references and citations stabilize when practical.
5. Do not report success until the PDF exists.

Use `kpsewhich <package>.sty` to confirm package availability before assuming a package is missing.

## Visual PDF Inspection

Compilation success does not prove the layout is good. Render representative pages and inspect images when formatting matters.

Use `pdfinfo` to check page count. Use the actual PDF path if the project uses a different output directory.

```powershell
pdfinfo out/main.pdf
```

Render selected pages with the available TeX Live tools:

```powershell
pdftoppm -png -r 150 -f 1 -l 1 out/main.pdf out/preview-page
pdftocairo -png -r 150 -f 3 -l 3 out/main.pdf out/preview-page
```

Then inspect the generated PNGs with the available image viewing tool. Check title pages, first normal content page, pages with headers/footers, large figures, multiple floats, wide tables, long equations, section transitions, and the final page.

Look for misplaced page numbers, inconsistent page styles, oversized figures, clipped content, excessive whitespace, captions separated from figures, tables beyond margins, stranded headings, unreadable image text, and font inconsistencies.

## Page Style Defaults

When no template or explicit instruction exists:

- Use A4 paper and moderate margins.
- Start with the main content rather than generating a separate cover or title page.
- Center page numbers in the footer.
- Add centered header text only when a header is needed.
- Avoid upper-left default headers and upper-right page numbers unless requested.
- Avoid decorative header/footer lines unless the existing template uses them.
- Redefine `plain` if chapter-opening or title pages revert to an unwanted page-number position.

Use `fancyhdr` only when needed:

```latex
\usepackage{fancyhdr}

\pagestyle{fancy}
\fancyhf{}
\fancyhead[C]{Report Title or Section Name}
\fancyfoot[C]{\thepage}
\renewcommand{\headrulewidth}{0pt}
\renewcommand{\footrulewidth}{0pt}

\fancypagestyle{plain}{
  \fancyhf{}
  \fancyfoot[C]{\thepage}
  \renewcommand{\headrulewidth}{0pt}
  \renewcommand{\footrulewidth}{0pt}
}
```

Only add or modify `geometry` when the project does not already define page dimensions:

```latex
\usepackage[
  a4paper,
  left=2.5cm,
  right=2.5cm,
  top=2.5cm,
  bottom=2.5cm,
  headheight=15pt
]{geometry}
```

Resolve `\headheight` warnings instead of ignoring them.

## Figures

- Do not make every image `\textwidth`.
- Use `[htbp]` by default; use `[H]` only for a local, justified need.
- Preserve aspect ratio with `keepaspectratio`.
- Place `\label` immediately after `\caption`.
- Explain important figures in nearby text.
- Prefer vector PDF for plots and diagrams, PNG for screenshots, JPEG for photos.

Default sizing guide:

- ordinary screenshot or diagram: `0.70\textwidth` to `0.80\textwidth`;
- detailed system diagram: `0.80\textwidth` to `0.90\textwidth`;
- wide waveform or plot: up to `0.95\textwidth`;
- small schematic: `0.40\textwidth` to `0.65\textwidth`;
- two side-by-side images: each `0.45\textwidth` to `0.48\textwidth`;
- tall image: add `height=0.68\textheight`.

Example:

```latex
\begin{figure}[htbp]
  \centering
  \includegraphics[
    width=0.78\textwidth,
    height=0.68\textheight,
    keepaspectratio
  ]{figures/system_architecture}
  \caption{Overall system architecture}
  \label{fig:system-architecture}
\end{figure}
```

When a figure creates blank areas, first reduce size, remove unnecessary `[H]`, inspect built-in image margins, move the float slightly, shorten captions, or use `\FloatBarrier` at logical section boundaries. Avoid negative `\vspace` as a first response.

Crop built-in whitespace only after visual checking:

```latex
\includegraphics[
  width=0.80\textwidth,
  trim=10mm 8mm 10mm 8mm,
  clip
]{figures/example}
```

Trim order is left, bottom, right, top.

## Tables

- Prefer `booktabs` when compatible.
- Avoid unnecessary vertical lines.
- Put units in headings.
- Keep numerical precision consistent.
- Use `tabularx`, `p{...}`, or `array` for text-heavy tables.
- Use `siunitx` for aligned numerical data when appropriate.
- Use `\resizebox{\textwidth}{!}{...}` only as a last resort.
- Split large tables or use landscape orientation when readability would otherwise suffer.
- Place table captions above tables unless the template uses another convention.

## Equations

- Use `align`, `aligned`, `gather`, `cases`, or `split` appropriately.
- Use numbered equations only when referenced or important.
- Use `\eqref` for equation references.
- Break long equations at meaningful operators.
- Do not shrink all equation text simply to force one line.
- Keep notation, units, vectors, matrices, and scalars consistent.

## Code Listings

- Preserve the project's existing listing package.
- Prefer `listings` for portable reports.
- Use `minted` only when shell escape and Python/Pygments dependencies are acceptable.
- Enable line breaking for long lines where appropriate.
- Put long source listings in an appendix when they would overwhelm the main body.

## Cross-References

Use consistent label prefixes:

- `fig:` for figures
- `tab:` for tables
- `eq:` for equations
- `sec:` for sections
- `subsec:` for subsections
- `alg:` for algorithms
- `lst:` for code listings

Do not manually type figure, table, or equation numbers. Check duplicate labels and undefined references after compilation.

## Packages

- Reuse packages already loaded by the project.
- Do not add a package when standard LaTeX or an existing package can solve the problem.
- Avoid duplicate packages with overlapping roles.
- Check package conflicts before changing layout packages.
- Add `fancyhdr`, `geometry`, `caption`, `subcaption`, `float`, or `placeins` only when they solve a concrete issue.

Common package roles:

```latex
\usepackage{graphicx}   % images
\usepackage{float}      % [H], use sparingly
\usepackage{placeins}   % \FloatBarrier
\usepackage{booktabs}   % professional tables
\usepackage{tabularx}   % adjustable-width tables
\usepackage{amsmath}    % equations
\usepackage{fancyhdr}   % headers and footers
\usepackage{geometry}   % page margins
\usepackage{caption}    % caption formatting
\usepackage{subcaption} % subfigures
```

Do not load the whole list automatically.

## Markdown or DOCX to PDF

When converting Markdown or DOCX-style drafts to PDF, prefer Pandoc only if the user requests conversion or the source is not already a LaTeX project.

Use XeLaTeX for Chinese content:

```powershell
pandoc input.md -o output.pdf --pdf-engine=xelatex
```

For reusable report templates, inspect existing `.tex`, `.cls`, `.sty`, `.csl`, and bibliography files before inventing a new Pandoc template.

## Final Report

After completing a LaTeX task, report:

- files changed;
- main layout/content changes;
- compiler command used;
- whether PDF generation succeeded;
- whether representative pages were visually inspected;
- remaining warnings separated from errors;
- any decision that still needs user judgment.

Do not claim formatting is correct merely because the source compiles.
