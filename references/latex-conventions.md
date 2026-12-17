# LaTeX conventions

## Equations

Every display belongs to a complete sentence. In this example the
sentence continues after the equation, so the comma goes inside the
display and the period ends the “where” clause.

```latex
The sample mean is
\[
  \bar{x} = \frac{1}{n} \sum_{i=1}^{n} x_i,
\]
where $x_i$ is observation $i$ and $n$ is the sample size.
```

Use an equation label when the text refers back to the display. In
projects that use `amsmath`, `\eqref{eq:sample-mean}` includes the
parentheses automatically.
[Equations in *Statistical Writing*][equations]

- Keep inline math on one source line and use slash notation or a
  display for fractions that would interrupt the line height.
- Use standard math operators such as `\exp` and `\Pr`, and keep
  symbols in the correct mode throughout.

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

- Use a caption that explains the table on its own. Place it above
  the table when the venue leaves placement open.
- Omit vertical rules. Align comparable numeric entries on their
  decimal points and report them at consistent precision.
- If a table is too wide, adjust its layout before reducing type size.
  When its source is generated, make layout changes in the generator
  so they persist on rebuild. [Tables][tables]

## Figures

- Prefer vector output for plots and diagrams. Retain the generating
  code when the project manages the figure source.
- Use `graphicx` where the project follows standard LaTeX figure
  inclusion. Trim excess margins and preserve the aspect ratio
  when resizing.
- Make captions self-contained and place them below figures unless
  the venue sets a different convention. Cite the figure from the text
  using its label.
- Use line styles or marker shapes alongside color so groups remain
  distinguishable in grayscale. Choose colors that are distinguishable
  for readers with color vision deficiencies. [Figures][figures]

## Citations and cross-references

With `natbib`, use `\citet{key}` when the author is part of the
sentence and `\citep{key}` when the citation is parenthetical. Respect
the citation commands provided by the project's class or bibliography
package. [`natbib` package documentation][natbib]

- When editing a bibliography, keep existing citation keys stable and
  avoid duplicate entries. Verify imported metadata and include the
  fields required by the entry type and bibliography style.
- Preserve capitalization that carries meaning, such as acronyms and
  proper nouns, with BibTeX braces. Use the project's conventions for
  title case and page ranges. [References][bibliography]
- Follow the project's label prefixes and check label uniqueness
  across the full document, including included files. Use `\eqref`
  for equations when available and ties such as `Table~\ref{tab:id}`
  where the reference number should stay with its label.
  [Cross-references][cross-references]

## Builds

Use the project's build target when available. For a standalone
pdfLaTeX document, `latexmk -pdf main.tex` manages reruns for citations
and cross-references. Check the final log and review the affected PDF
pages to catch layout problems that compilation alone can miss.
[`latexmk` package documentation][latexmk]

[equations]: https://statds.github.io/stat-writing/ch-tools.html#math-equations
[tables]: https://statds.github.io/stat-writing/ch-tools.html#tables
[figures]: https://statds.github.io/stat-writing/ch-tools.html#figures
[bibliography]: https://statds.github.io/stat-writing/ch-tools.html#references
[cross-references]: https://statds.github.io/stat-writing/ch-tools.html#cross-referencing
[booktabs]: https://ctan.org/pkg/booktabs
[natbib]: https://ctan.org/pkg/natbib
[latexmk]: https://ctan.org/pkg/latexmk
