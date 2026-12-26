# vigorous-activity-paper

Adapting a published mathematics paper from radiotherapy to physical activity.

## The source paper

**"Why FLASH Radiotherapy Is Efficient: A Possible Explanation"**
Julio C. Urenda, Olga Kosheleva, Vladik Kreinovich, Nguyen Hoang Phuong
University of Texas at El Paso — technical report tr22-68

A radiotherapy session must deliver a fixed total dose `D_0`. A schedule is a
non-decreasing function `D(t)`: how much has been delivered by time `t`. The paper
assumes only that "best" is a consistent criterion with a single winner, plus one
physical requirement — the answer must not depend on whether time is measured in
seconds or in minutes. That invariance alone forces the optimum to be `D(t) = D_0`
for every `t > 0`: deliver the whole dose at once. Which is what FLASH radiotherapy
does, and why it works.

## What changes here

Per Prof. Kreinovich: use the overall *amount* of exercise accumulated by time `t`,
not its intensity.

| Source paper | This paper |
|---|---|
| `D(t)` — dose delivered by time `t` | `E(t)` — exercise accumulated by time `t` |
| `D_0` — total dose | `E_0` — total activity |
| `D_0`-alternative | `E_0`-alternative |

The mathematics is unchanged. The conclusion becomes: concentrate the activity
rather than spreading it evenly — which matches the finding that a few minutes of
daily vigorous activity lowered the risk of dementia by 63%, type 2 diabetes by 60%,
and early death by 46%, across nearly 100,000 people over seven years.

## Contents

| Path | |
|---|---|
| `tr22-68.tex` | paper source, as received |
| `tr22-68.pdf` | compiled original |
| `Project8VigorousPhysicalActivity.pdf` | the source study |
| `Project8VigorousPhysicalActivityShort.pdf` | news summary of that study |
| `transcripts/` | meeting transcripts |


## Setup

See [SETUP.md](SETUP.md) for installing TeX and building the paper.

## Conventions

- Don't commit to `main` — always work on a branch
- One branch per section: `sec1-formulation`, `sec2-definitions`, `sec2-invariance`, `sec2-proof`, `frontmatter`
- Push the branch, open a PR, have someone read it before merging
- Merge one branch at a time

## Authors and Acknowledgements

Anali Bailey, Noah Ortega, Andre Salamanca, Joseth Valdez

CS 4365/5354 Deep Learning Demystified 
