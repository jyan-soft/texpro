# Git for LaTeX

## Review the source diff

Keep edits focused so coauthors can see changes to the writing,
mathematics, and layout. Wrap new or substantively revised source at
80 columns where practical. Preserve wrapping in unchanged material.
If you generate figures, keep the scripts and inputs needed to
rebuild them under version control where the project permits it.
Follow the project's policy for generated figures and PDFs. Ignore
local build byproducts such as TeX logs and auxiliary files.
[*Statistical Writing* on Git][git-notes]

- Follow the project’s file naming convention. Where it leaves a
  choice, use lowercase names without spaces for new files.
- When asked to commit, group related changes into small commits
  and use commit messages that describe the change.

From the manuscript repository, inspect both unstaged and staged
changes for the file being revised.

```sh
git status --short
git diff -- main.tex
git diff --word-diff -- main.tex
git diff --cached -- main.tex
```

The word diff helps when reviewing prose. Use the regular diff to
check macros, equations, and changes in surrounding context.
[`git diff` documentation][git-diff]

## Mark a submission or prepare a redline

An annotated tag records the exact commit used for a submission.
After checking that the chosen commit contains the intended source,
tag it locally if the author requests a submission tag.

```sh
git tag -a submission-v1 -m "Initial submission" HEAD
```

From the manuscript repository, compare the tagged source with the
working copy of a standalone `main.tex` and compile the marked-up PDF.
The tag name must match the submission you intend to compare.

```sh
latexdiff-vc --git --pdf -r submission-v1 main.tex
```

For a reviewer-facing PDF, `latexdiff` can mark changes between two
TeX files. For a standalone document, run the following in a scratch
directory with the two revisions and any required inputs. Compile
with the project's engine and inspect the PDF before sharing it.

```sh
latexdiff old.tex revised.tex > redline.tex
latexmk -pdf redline.tex
```

Check that the markings show the intended insertions and deletions and
that equations, references, and captions still render correctly. Share
the checked redline alongside the clean manuscript and response letter
when the venue asks for a marked copy.

[`git tag` documentation][git-tag] · [`latexdiff` documentation][diff]

[git-notes]: https://statds.github.io/stat-writing/ch-tools.html#git-for-version-control
[git-diff]: https://git-scm.com/docs/git-diff
[git-tag]: https://git-scm.com/docs/git-tag
[diff]: https://ctan.org/pkg/latexdiff
