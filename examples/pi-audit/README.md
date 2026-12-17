# Monte Carlo tutorial audit

This is a full audit exercise based on the webinar's intentionally rough
LaTeX tutorial for estimating $\pi$ by simulation. It covers mathematical
typesetting, technical claims, prose, citations, references, a generated
table, figures, and the R script that produces the results.

## Audit the sources

From the TexPro checkout, ask:

> Use `$texpro` to audit `examples/pi-audit/demo.tex` and its supporting
> files. Review the mathematics, claims, prose, citations, references,
> table, figures, and R script. Give file and line numbers with minimal
> suggested edits and reasons. Flag any change to statistical meaning for
> author review. Do not edit the files.

The included `demo.pdf` is the supplied rendering for PDF review.
After completing your audit, compare your findings with [`audit.md`](audit.md).

## Rebuild

Run these commands from this directory to regenerate the table and figures,
then compile the document:

```sh
Rscript sim.R
latexmk -pdf demo.tex
```

This requires R, `latexmk`, and a TeX distribution with the packages used
by `demo.tex`.
