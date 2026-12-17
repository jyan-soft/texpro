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
  display for tall fractions. Preserve grouping, for example
  `$(a+b)/(c+d)$`, and move the entire inline expression to the next
  source line if needed for wrapping.
- Use named operators such as `\log`, `\min`, `\exp`, and `\Pr` for
  upright letters and operator spacing. Reuse established operator macros.
  [AMS-LaTeX Reference Card, p. 3][ams-card]
- Keep symbols such as `$n$` in math mode even in prose. Set abbreviations
  in upright text, for example `\text{TP}` in an `amsmath` equation. Keep
  descriptive subscripts upright when appropriate. Use a math minus in
  ordinary prose and table cells, for example `$-0.24$`, and follow the
  project's numeric-column syntax when it uses a package such as `siunitx`.
- For an en dash joining surnames in LaTeX prose, use
  `Kolmogorov--Smirnov`. Use upright differentials, as in
  `\frac{\mathrm{d}f}{\mathrm{d}x}`, where the venue leaves the choice open.

A `cases` display also completes its surrounding sentence. The conditions
can be written as inequalities, with or without “if.”

```latex
Define the indicator by
\[
  I(x) = \begin{cases}
    1, & x \ge 1, \\
    0, & x < 1.
  \end{cases}
\]
```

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

Count columns from 1, including the stub column. In a table with one stub
and two two-column groups, use `\cmidrule(lr){2-3}\cmidrule(lr){4-5}` below
the group headings. The `(lr)` trims both ends to keep adjacent rules apart.

- Use a caption that explains the table on its own. Place it above
  the table when the venue leaves placement open.
- Omit vertical rules. Align comparable numeric entries on their
  decimal points and report them at consistent precision.
- If a table is too wide, adjust its layout before reducing type size.
  When its source is generated, make layout changes in the generator
  so they persist on rebuild. [Tables][tables]

## Figures

- Export line art as vector graphics, such as PDF, directly from the
  plotting program. Putting a PNG in a PDF wrapper preserves its pixels.
  Keep raster images when they are appropriate, such as screenshots, and
  retain the generating code when the project manages the figure source.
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

- Use `\citet{key1} and \citet{key2}` when the sentence needs a
  conjunction. A single `\citet{key1,key2}` normally separates textual
  citations with punctuation in author–year mode. For one grouped
  parenthetical citation, use `\citep{key1,key2}`.
- When editing a bibliography, keep existing citation keys stable and
  avoid duplicate entries. Verify imported metadata and include the
  fields required by the entry type and bibliography style.
- Preserve capitalization that carries meaning, such as acronyms and
  proper nouns, with BibTeX braces, as in
  `title = {Comparing {MCMC} methods in {R}}`. Inspect the rendered
  bibliography after importing metadata. Use the project's conventions
  for title case and page ranges. [References][bibliography]
- Follow the project's label prefixes and check label uniqueness
  across the full document, including included files. Put a section
  label just after its numbered heading and a float label just after
  its caption. Use `\eqref`
  for equations when available and ties such as `Table~\ref{tab:id}`
  where the reference number should stay with its label.
  [Cross-references][cross-references]

### Check references in a PDF

Follow links to the referenced heading, caption, equation, or bibliography
entry. If you cannot click through in a viewer, inspect the PDF's link
annotations and destinations. For example, `qpdf --json demo.pdf` exposes
link annotations and `pdfinfo -dests demo.pdf` lists named destinations.
Check that the reference itself has a link and that the destination is the
intended object.

If other internal links work, flag an unlinked reference by page and quoted
text. Source inspection is needed to tell whether the number was typed by
hand or linking was disabled for that reference.

## Review drafts

Use bold sparingly to keep emphasis informative. If the venue permits or
requests line numbers, use the class option when available. Otherwise load
`lineno` and enable `\linenumbers` for the review draft. Check that the
numbers appear as intended in the PDF. [`lineno` documentation][lineno]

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
[lineno]: https://ctan.org/pkg/lineno
[ams-card]: https://www.math.brown.edu/johsilve/ReferenceCards/LaTeXRefCard.v2.0.pdf#page=3
