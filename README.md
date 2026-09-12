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
- `tr22-68.tex` — the working file (compiles with the standard `article` class)
- `tr22-68.tex.bak` — pristine original, Springer `svmult` class
- `tr22-68.pdf` — compiled original

## Building
```
pdflatex tr22-68.tex
```

## Conventions
- Don't commit build artifacts — `.gitignore` covers them
- Work on a branch, not `main`, so four people don't collide in one 250-line file
