# goodnote-templates
Simple Tex templates to be used for importing in e.g. goodnotes

## mm_paper — millimeter-paper PDF template

This repository includes `mm_paper.tex`, a vector-based millimeter-paper template (TikZ + LaTeX) that generates a crisp PDF you can import into note-taking apps like GoodNotes. Because the template draws the grid with vector commands (not an image), zooming while taking notes keeps the grid sharp and properly scaled.

Quick usage

```bash
pdflatex mm_paper.tex
```

## Important — build note (please read before trying)

- When you compile this template you may see the LaTeX warning: "Label(s) may have changed. Rerun to get cross-references right." This repository's template uses TikZ overlays and position anchors that are resolved across runs. The first run writes auxiliary position data; a second run uses that data to place overlayed gridlines correctly.

- If you want the PDF to be correct on first open without manual double-runs, use `latexmk` which runs the required passes automatically:

```bash
latexmk -pdf examples/mm_paper_white_red.tex
```

- Manual alternative: run pdflatex twice:

```bash
pdflatex -interaction=nonstopmode mm_paper.tex
pdflatex -interaction=nonstopmode mm_paper.tex
```

## Examples

In the `examples` directory are a few color combination examples.

## Configurable parameters

Configurable parameters are found near the top of `mm_paper.tex`:

### Margins (in mm)

These control the printable/usable area inside the page edges.

- `\newcommand{\MarginLeft}{20}`
- `\newcommand{\MarginRight}{20}`
- `\newcommand{\MarginTop}{22}`
- `\newcommand{\MarginBottom}{25}`

The page margins and page size affect which grid lines end up at the top/right edges. Because the template draws lines using modulo checks, if the usable area (after margins) doesn't align exactly to line boundaries you may see inconsistencies at the top and right
edges. Adjust the margin values or `\PageW`/`\PageH` if you need exact alignment.

### Line widths (in pt)

These control the line widths of the grid lines

- `\newcommand{\LineWidthOne}{0.2}`  — 1 mm minor grid lines
- `\newcommand{\LineWidthFive}{0.4}` — 5 mm intermediate lines
- `\newcommand{\LineWidthTen}{0.6}`  — 10 mm major lines

### Colors and background

- Background color is set with `\pagecolor{...}` (default in the file is `black`).
- `\newcommand{\BaseColor}{yellow}` chooses the base tint used for grid colors.
- Grid color mixes are defined like `\colorlet{Grid1mm}{\BaseColor!50}` (you can change the mix percentage or the base color name to get lighter/darker grid lines).
- To get a white paper with gray lines, for example, set `\pagecolor{white}` and `\newcommand{\BaseColor}{gray}` and tweak the `!50`/`!75` percentages.

### Page size / units

The document is built for A4. There are hard coded variables that reflect that outside 
the definition of the document class.

- The document uses `\documentclass[a4paper]{article}`
- `\PageW` and `\PageH` are defined as `210` and `297` (mm) inside the file and are used to calculate the placement of the gridlines. 
- The TikZ picture uses `x=1mm,y=1mm`, so positions are in millimeters.



