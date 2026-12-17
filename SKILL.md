---
name: texpro
description: >-
  Edit LaTeX source and verify the PDF. Use for equations, figures,
  tables, citations, cross-references, or focused Git diffs in TeX
  projects.
---

# LaTeX Editing

Follow the project's style, template, and build configuration. Use the
conventions below where the project leaves a choice open. Preserve the
meaning of the mathematics and reuse established notation, macros, and
labels.

## Equations

- Use `$...$` for inline mathematics. Define symbols at first use and
  integrate displayed equations into complete sentences, with
  punctuation inside the display. Put an explanatory “where” clause
  immediately after the equation.
- Space mathematical operators for readability and break long
  derivations at mathematical boundaries using aligned lines.

## Tables and figures

- For examples and package guidance, see
  [LaTeX conventions](references/latex-conventions.md).
- Let LaTeX place tables and figures as floats. Avoid pinning them
  with the `H` placement specifier or adding the `float` package for
  that purpose.
- Use the `booktabs` rules `\toprule`, `\midrule`, and `\bottomrule`
  in place of `\hline`.

## Citations and cross-references

- Follow the project's citation package and bibliography conventions.
  In a `natbib` project, use `\citep{key}` for parenthetical citations
  and `\citet{key}` when the author's name is part of the sentence.
- Use descriptive labels and live cross-references for sections,
  chapters, equations, tables, and figures. Follow the project's
  label prefixes and reference commands.

## Build verification

- Compile the smallest project target that covers the changes. Use the
  existing build command and TeX engine. Check for new undefined
  citations or references and overfull boxes. Inspect the affected PDF
  pages for equation breaks, misplaced floats, and page breaks.

## Git

- Wrap new or substantively revised source at 80 columns where
  practical. Preserve existing line breaks in unchanged text and
  equations. When the project has no paragraph-spacing convention,
  leave two blank lines between paragraphs in the TeX source.
- Review the Git diff for unrelated edits or reflow. If asked to
  commit, stage only the files that belong to the revision.
- For comparing manuscript revisions or marking a submission, see
  [Git for LaTeX](references/git-for-latex.md).
