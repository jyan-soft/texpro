# TexPro

TexPro is an agent skill for editing LaTeX source and reviewing the resulting
PDF. It covers equations, floats, tables, citations, cross-references, and
focused Git diffs.

## Install for Codex

```sh
git clone https://github.com/jyan-soft/texpro.git
cd texpro
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills/latex-editing"
cp skills/latex-editing/SKILL.md "${CODEX_HOME:-$HOME/.codex}/skills/latex-editing/"
```

To update, pull the latest changes and repeat the copy command. Ask Codex to
use `$latex-editing` when revising a `.tex` file or reviewing a LaTeX build.

## References

- [Statistical Writing: LaTeX for Typesetting](https://statds.github.io/stat-writing/ch-tools.html#latex-for-typesetting)
- [LaTeX Skill](https://github.com/indigoHatter/claude-latex-skill/blob/main/SKILL.md)
- [LaTeX Mathematics Writing](https://github.com/amelieloher/math-paper-skills/blob/main/skills/latex-math-writing/SKILL.md)
