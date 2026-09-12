# Setup

What you need to build `tr22-68.tex`.

## 1. Install TeX

| OS | Command |
|---|---|
| macOS | `brew install --cask basictex` |
| Linux | `sudo apt install texlive-latex-base texlive-latex-recommended` |
| Windows | Install [MiKTeX](https://miktex.org) — it fetches missing packages on its own |

macOS: open a **new terminal tab** afterwards so `/Library/TeX/texbin` lands on your PATH.

## 2. Install the packages

These are not in a minimal TeX install:

```
latexmk
type1cm
footmisc
psnfss
rsfs
```

macOS / Linux:

```bash
sudo tlmgr update --self
sudo tlmgr install latexmk type1cm footmisc psnfss rsfs
```

If `sudo tlmgr` says "command not found" on macOS, use the full path:
`sudo /Library/TeX/texbin/tlmgr install ...`

Windows/MiKTeX: skip this, it installs them automatically on first build.

## 3. Build

```bash
pdflatex tr22-68.tex
```

## 4. VS Code (optional)

Install the **LaTeX Workshop** extension, open this folder (not just the file),
and press `⌘⌥V` / `Ctrl+Alt+V` to preview. It rebuilds on save.

## Notes

- The preamble was switched from Springer's `svmult` class to `article` plus a
  compatibility shim. `svmult.cls` ships only in Springer's author package and is
  in no TeX distribution. The shim is at the top of `tr22-68.tex`; nothing below
  `\begin{document}` had to change.
- `\usepackage{courier}` is commented out — those fonts aren't in BasicTeX and are
  only used for email addresses.
