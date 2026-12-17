# LaTeX conventions

## Equations

Treat a display as part of its sentence so readers can see how the
prose introduces and interprets it. Use an equation label when the
text refers back to the display. In projects that use `amsmath`,
`\eqref{eq:sample-mean}` includes the parentheses automatically.
[Equations in *Statistical Writing*][equations]

## Floats and tables

In projects without a venue-specific placement rule, let the page
layout accommodate the float. For a table, `[tbp]` permits placement
at the top or bottom of a page or on a float page. Put the label after
the caption, then use a live reference such as
`Table~\ref{tab:summary}`. The tie keeps the number with the word
“Table.” [Tables][tables] · [Cross-references][cross-references]

Use `booktabs` rules to distinguish the heading from the body and
mark the table boundaries. Use `\cmidrule` for grouped headings when
needed. When editing an existing document, check whether it already
loads the package before changing the preamble.
[`booktabs` package documentation][booktabs]

## Citations and builds

With `natbib`, use `\citet{key}` when the author is part of the
sentence and `\citep{key}` when the citation is parenthetical. Respect
the citation commands provided by the project's class or bibliography
package. [`natbib` package documentation][natbib]

Use the project's build target when available. For a standalone
pdfLaTeX document, `latexmk -pdf main.tex` manages reruns for citations
and cross-references. Check the final log and review the affected PDF
pages to catch layout problems that compilation alone can miss.
[`latexmk` package documentation][latexmk]

[equations]: https://statds.github.io/stat-writing/ch-tools.html#math-equations
[tables]: https://statds.github.io/stat-writing/ch-tools.html#tables
[cross-references]: https://statds.github.io/stat-writing/ch-tools.html#cross-referencing
[booktabs]: https://ctan.org/pkg/booktabs
[natbib]: https://ctan.org/pkg/natbib
[latexmk]: https://ctan.org/pkg/latexmk
