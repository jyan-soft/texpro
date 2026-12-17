---
name: texpro
description: >-
  Audit LaTeX manuscripts, make technically grounded revisions, and verify
  PDFs. Use for math typography, tables, figures, citations,
  cross-references, and manuscript integrity. Not for general copyediting
  or standalone typo checks.
license: GPL-3.0-only
metadata:
  author: Jun Yan
---

# LaTeX Editing

TexPro focuses on LaTeX and manuscript integrity: mathematical typesetting,
tables, figures, citations, references, builds, and technically grounded
revisions. It is not a general copyeditor or standalone typo checker.

Follow the project's style, template, and build configuration. Use the
conventions below where the project leaves a choice open. Preserve the
meaning of the mathematics and reuse established notation, macros, and
labels. Preserve definitions, claims, reported values, and citation
targets during typesetting edits.

## Inspect the manuscript

- Read the main TeX file, its preamble, and the relevant included files.
  Identify the document class, citation backend, figure sources, and build
  target when they affect the task.
- In an audit, leave the source untouched unless asked to edit. For each
  finding, report the file and line, the issue, a minimal replacement, and
  its expected effect on the PDF. Prioritize wrong references and ambiguous
  notation. Flag anything that needs a build, PDF inspection, or the
  author's judgment, such as an uncertain reference target or a proposed
  change to a definition or claim.
- If only a PDF is available, cite the page and nearby text. Inspect
  internal links and their targets when possible, and flag unlinked
  references for source review. Report what passed, what needs fixing,
  and what remains unverified.

For task-specific checks, see
[LaTeX conventions](references/latex-conventions.md).

## Equations

- Every displayed equation must be part of a complete sentence in the
  surrounding prose. Never leave a display to stand on its own. Put
  the comma or period inside the display when the sentence calls for
  one there. Put an explanatory “where” clause immediately after
  the equation.
- Use `$...$` for inline mathematics and define symbols at first use.
  Keep variables in math mode, use named operators such as `\log` and
  `\min`, and keep abbreviations upright, such as `\text{RMSE}` in math.
  Use math minus signs for negative numbers in prose and ordinary table cells.
- Space mathematical operators for readability and break long
  derivations at mathematical boundaries using aligned lines.

## Text spacing

- Check spaces after periods in abbreviations. After a lowercase
  abbreviation before a number, use `\@` or a control space (`\ `), as in
  `sec.\@ 3.7`. Before a period that ends a sentence after an uppercase
  acronym, use `\@`, as in `U.S.A\@.`

## Tables and figures

- Let LaTeX place tables and figures as floats. Avoid pinning them
  with the `H` placement specifier or adding the `float` package for
  that purpose.
- Use the `booktabs` rules `\toprule`, `\midrule`, and `\bottomrule`
  in place of spreadsheet-style grids. Export line art in a vector
  format directly from the plotting program when the source is available.

## Citations and cross-references

- Follow the project's citation package and bibliography conventions.
  In a `natbib` project, use `\citep{key}` for parenthetical citations
  and `\citet{key}` when the author's name is part of the sentence.
- Use descriptive labels and live cross-references for sections,
  chapters, equations, tables, and figures. Follow the project's
  label prefixes and reference commands.

## Manuscript revisions

- When asked to revise the writing as well as the source, lead with the
  finding and identify the comparison and its setting before pointing to
  a figure. Keep the claim within what the analysis supports.
- For keywords or point-by-point replies tied to manuscript edits, see
  [Manuscript revisions](references/manuscript-revisions.md).

## Build verification

- Compile the smallest project target that covers the changes. Use the
  existing build command and TeX engine. Check the final log for
  undefined citations, undefined or duplicate labels, and overfull
  boxes. Inspect the affected PDF pages for equation breaks, misplaced
  floats, and page breaks. Verify that revised references point to the
  intended captions or headings and report checks run and checks pending.

## Git

- Wrap new or substantively revised source at 80 columns where
  practical. Preserve existing line breaks in unchanged text and
  equations. When the project has no paragraph-spacing convention,
  leave two blank lines between paragraphs in the TeX source.
- Review the Git diff for unrelated edits or reflow. If asked to
  commit, stage only the files that belong to the revision and follow
  the repository's commit conventions.
- For comparing manuscript revisions or marking a submission, see
  [Git for LaTeX](references/git-for-latex.md).
