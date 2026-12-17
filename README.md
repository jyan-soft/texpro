# TexPro

TexPro helps an agent edit LaTeX source while preserving the project's
style and keeping the revision easy to review. It covers equations,
figures, tables, citations, cross-references, and build checks.

## Project information

- Author: Jun Yan
- Date: 2026-12-17
- Version: 0.1.0 (preliminary)
- License: [GNU General Public License v3.0](LICENSE)

## Install for Codex

From the TexPro checkout, run the following in a Bash-compatible
shell. Codex shares this installation across your projects.

```sh
mkdir -p "$HOME/.agents/skills/texpro"
cp -R SKILL.md LICENSE references "$HOME/.agents/skills/texpro/"
```

Repeat the copy command after updating the checkout. If the skill
doesn't appear in Codex, restart Codex.
[Codex skill documentation][codex]

## Try it on a small LaTeX document

Open Codex in the checkout and try this prompt:

> Use `$texpro` to audit `examples/revision.tex`. Give file and line
> numbers, minimal replacements, and their expected effect on the PDF.
> Leave the files untouched. Flag anything that needs a build or author
> confirmation.

Then ask it to apply the edits:

> Use `$texpro` to update the table in `examples/revision.tex` to use
> `booktabs` and replace the typed table number with a live reference.
> Preserve the numbers and the surrounding text. Build with
> `latexmk -pdf -outdir=build examples/revision.tex` and summarize the
> checks you ran.

The build requires a TeX distribution with `latexmk` and `booktabs`.
After the edit, review the source diff and check that the table
reference resolves in `build/revision.pdf`.

## Try a full manuscript audit

For a broader exercise, see [`examples/pi-audit/`](examples/pi-audit/).
It includes the webinar's intentionally rough Monte Carlo tutorial, its
R script, bibliography, generated table and figures, and a compiled PDF.
The folder README gives an audit prompt and build steps; `audit.md` contains
reference findings to consult after your review.

## Background

The conventions draw on [*Statistical Writing*][notes] by Elizabeth
Schifano and Jun Yan. The [LaTeX conventions][latex] and
[Git workflow][git] explain the choices and link to the relevant
documentation.

[codex]: https://learn.chatgpt.com/docs/build-skills
[notes]: https://statds.github.io/stat-writing/ch-tools.html
[latex]: references/latex-conventions.md
[git]: references/git-for-latex.md
