# Manuscript source

Source of the [released preprint](https://arxiv.org/abs/2611.03930), including the supplement. [Download the PDF](../website/paper.pdf).

## Build

```bash
latexmk -pdf -interaction=nonstopmode main.tex
```

`main.tex` is the paper with the supplement included after the references. `seperate_supplement.tex`
(the spelling is the project's) builds the supplement alone. The document class `aamas.cls` and
`ACM-Reference-Format.bst` are the conference's files. The build needs a TeX Live installation with the
Libertine and newtx fonts, which Overleaf has by default; a minimal LaTeX install fails with a
font-expansion error.

## Layout

| Path | Contents |
|---|---|
| `main.tex` | Paper |
| `sections/` | One file per section (`00_abstract` … `07_ai_disclosure`) and the supplement (`supp_*`) |
| `figures/` | Figure PDFs and the two TikZ figures |
| `macros/` | Generated number macros. Every measured number in the text comes from here. **Do not edit by hand** |
| `xref/` | Static label tables, so the paper and the supplement each compile alone |
| `p1refs.bib` | References |

## Verify the results

The number macros are included in the source. See the [reproduction guide](../docs/REPRODUCIBILITY.md) for offline checks and the [release coverage table](../docs/RELEASE_COVERAGE.md) for figure-specific inputs and limitations.
