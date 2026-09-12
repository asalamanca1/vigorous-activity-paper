# vigorous-activity-paper

Adapting Urenda, Kosheleva, Kreinovich & Phuong, *"Why FLASH Radiotherapy Is
Efficient: A Possible Explanation"* (UTEP tech report tr22-68) from radiotherapy
to physical activity.

The mathematical argument is unchanged. Only the interpretation changes:

| Original | Ours |
|---|---|
| `D(t)` — radiation dose delivered by time `t` | `E(t)` — **exercise accumulated by time `t`** |
| `D_0` — total dose | `E_0` — total activity |
| "`D_0`-alternative" | "`E_0`-alternative" |

The conclusion carries over: under scale-invariance, the optimum is to
concentrate the whole amount as early as possible — matching the finding that
short bursts of vigorous activity outperform the same amount spread evenly.

## Files
- `tr22-68.tex` — paper source, as received from Prof. Kreinovich
- `tr22-68.pdf` — compiled original
- `Project8VigorousPhysicalActivity.pdf` — the source study (*European Heart Journal*)
- `Project8VigorousPhysicalActivityShort.pdf` — news summary of that study
- `transcripts/` — meeting transcripts

## Building
`tr22-68.tex` uses `\documentclass[graybox]{svmult}`. **`svmult.cls` ships only in
Springer's author package** — it is in no TeX distribution and is not on Overleaf.
To compile you need either that class file, or to swap the preamble to the
standard `article` class.

```
pdflatex tr22-68.tex
```

## Conventions
- Don't commit build artifacts — `.gitignore` covers them
- Work on a branch, not `main`, so four people don't collide in one 250-line file
