# Advent of Code 2026 in BasedPL (SolveIt Dialogues)

A complete 12-day (24-star) interactive [SolveIt](https://solve.it.com/) solution series for **[Advent of Code 2026](https://adventofcode.com/2026)**, solved in native **[BasedPL (BPL)](https://answerdotai.github.io/basedpl/)** glyph syntax (`%%bpl`).

## About These Dialogues

Each `.ipynb` file in this repository is a self-contained **SolveIt** dialogue worked incrementally in small, readable steps:

- **Plain-English prose explanations** introducing the core idea before diving into array code.
- **Per-step glyph notes** right above each code cell explaining every BPL primitive used (glyph, name, monadic/dyadic/operator role, and keyboard shortcut).
- **End-of-day `# BPL Summary`** at the bottom of all 12 dialogues recapping the key primitives and array compositions.
- **Dynamic input loading via [`baocd`](https://github.com/AnswerDotAI/baocd) and [`nbaocd`](https://github.com/AnswerDotAI/nbaocd)** so each user fetches their own personal Advent of Code input at runtime (no puzzle input files are stored in this repository).

## Quick Start in SolveIt

Clone this repository directly into a folder inside your SolveIt instance:

```bash
git clone https://github.com/ExploringML/advent-of-code-2026.git
```

Open any dialogue (`AoC Day 1` through `AoC Day 12`) in SolveIt (recommended in **`learning`** mode), configure your Advent of Code session token for `baocd`, and run the cells from top to bottom.

## All 12 Dialogues

| Day | Dialogue Notebook | Puzzle Title | Key BasedPL Primitives & Techniques |
| --- | --- | --- | --- |
| 01 | [AoC Day 1.ipynb](AoC%20Day%201.ipynb) | Dusty Shed | Exact-integer parsing (`⍎ₓ`), ascending sort (`<`), run-length encoding (`#`), and grade-down (`⍒`) frequency ranking. |
| 02 | [AoC Day 2.ipynb](AoC%20Day%202.ipynb) | Fulminating Farmland | Overlapping adjacent pairs (`↕`), commuted pairwise subtraction (`-⍨/`), modular wrap-around (`|`), and custom-alphabet sorting (`⍋`). |
| 03 | [AoC Day 3.ipynb](AoC%20Day%203.ipynb) | Foggy Forest | Keyed multi-map test records, 2D character matrix mixing (`⊃`), and vectorized grid-aligned square corner counting. |
| 04 | [AoC Day 4.ipynb](AoC%20Day%204.ipynb) | Perilous Pier | Custom color indexing (`ι`), candidate range generation (`↦`), float division (`÷ₐ`), and ceiling (`⌈`) barcode period matching. |
| 05 | [AoC Day 5.ipynb](AoC%20Day%205.ipynb) | Rhythmic Factory | Whole-vector exact-integer arithmetic (`+`, `×`, `÷`) and string formatting (`⍕`) across digit operations. |
| 06 | [AoC Day 6.ipynb](AoC%20Day%206.ipynb) | Obscured Airfield | Iterative border peeling on adjacency degrees, corner-distance BFS unfolding, and 3-pin matrix division (`⌹`) alignment. |
| 07 | [AoC Day 7.ipynb](AoC%20Day%207.ipynb) | Lava Flows | Space/comma token partitioning (`⊆`), top-down recursive midpoint resolution (`∇`), and simultaneous linear system solving (`⌹`). |
| 08 | [AoC Day 8.ipynb](AoC%20Day%208.ipynb) | Word Pass | Multi-delimiter line partitioning (`⊆`), vectorized step mapping (`¨`), and backward jump traversal across word sequences. |
| 09 | [AoC Day 9.ipynb](AoC%20Day%209.ipynb) | Peaceful Parlor | `3 × 3` Stencil (`⌺`) bitmask pipe deduction, outer-product (`+⊗`) coordinate scoring, and pointer-doubling (`p.[p]`) subloop blocking. |
| 10 | [AoC Day 10.ipynb](AoC%20Day%2010.ipynb) | Icy Expanse | Parallel `3 × 3` Stencil flood-fill wave-history distance counting (`+⌿ ~ ⊃ f⍣[≡]`) and 3-bucket A* search with base-`N` (`⊥`) snapshot IDs. |
| 11 | [AoC Day 11.ipynb](AoC%20Day%2011.ipynb) | Sprawling Warehouse | Unified affine instruction tuples (`x + s × acc`), reversed right-reduction (`f / (⌽ rules) , ...`), and change-point paper-folding layer tracking (`#`, `≤`). |
| 12 | [AoC Day 12.ipynb](AoC%20Day%2012.ipynb) | Unfathomable Workshop | Hierarchical `4 × 4` doorway distance tables, 5D whole-catalog tensor relaxation (`⍣≡ˢ`), and 9-level fractal zoom-out (`⍣9`). |

## References

- **BasedPL Documentation:** https://answerdotai.github.io/basedpl/
- **SolveIt:** https://solve.it.com/
- **Advent of Code 2026:** https://adventofcode.com/2026
