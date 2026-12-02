---
license: cc-by-4.0
language:
  - en
pretty_name: Arrow Puzzle Verified Boards Complexity Dataset
size_categories:
  - n<1K
task_categories:
  - tabular-classification
  - tabular-regression
tags:
  - puzzle
  - logic-games
  - combinatorial-games
  - dag
  - benchmark
  - procedural-generation
---

# Arrow Puzzle Verified Boards Complexity Dataset (v1.0.0)

A clean, UTF-8, **CC BY 4.0** benchmark dataset of structural and topological complexity metrics for **140 verified 2D grid arrow-removal puzzle boards** from [Arrow Puzzle](https://arrowpuzzle.app/).

## Dataset Summary

Every board in this dataset was independently verified as deadlock-free using Kahn's topological sort via the open-source [`arrow-puzzle-solver`](https://github.com/hongcsd/arrow-puzzle-solver) package. The dataset covers two board families:

- **`journey-100` (100 boards)**: Progressive campaign boards spanning 18×18 to larger grids with varied mask shapes (`rectangle`, `rounded`, `diamond`, `blob`, and pattern silhouettes).
- **`dense-patterns-v2` (40 boards)**: 20 original 60×60 silhouette pattern boards (such as `leaf`, `heart`, `cat`, `rocket`, `elephant`), each with separate `journey` and `daily` layouts containing 91–165 arrows per board.

## Schema (`data/arrow-puzzle-boards-v1.csv`)

| Column | Type | Description |
|---|---|---|
| `board_id` | string | Stable board identifier |
| `catalog` | string | Board family (`journey-100` or `dense-patterns-v2`) |
| `mode` | string | Game mode (`journey` or `daily`) |
| `level_number` | integer / empty | Campaign level index (`1–100`) for Journey levels |
| `mask_shape` | string | Board silhouette mask (`rectangle`, `leaf`, `rocket`, `elephant`, etc.) |
| `difficulty` | string | Difficulty tier (`easy`, `hard`, `nightmare`) |
| `width` | integer | Grid width in cells |
| `height` | integer | Grid height in cells |
| `arrow_count` | integer | Total number of arrows on the board |
| `total_occupied_cells` | integer | Sum of cells occupied by all arrows |
| `board_density` | float | `total_occupied_cells / (width * height)` |
| `initial_safe_count` | integer | Number of arrows with zero initial blockers (valid opening moves) |
| `max_dependency_depth` | integer | Longest directed blocker chain in the board's dependency DAG |
| `avg_candidate_count` | float | Mean number of simultaneously valid moves across a deterministic topological clear |
| `par_moves` | integer | Exact moves required to clear the board (`= arrow_count`) |
| `solvable_verified` | boolean | Independently verified deadlock-free (`true` for all 140 boards) |

## Provenance & Related Links

- **Live Browser Game (100 Levels + Daily Challenge, Free, No Download)**: [https://arrowpuzzle.app/](https://arrowpuzzle.app/)
- **Daily Puzzle Mode**: [https://arrowpuzzle.app/daily](https://arrowpuzzle.app/daily)
- **Board Generation & Verification Methodology**: [https://arrowpuzzle.app/how-levels-are-made](https://arrowpuzzle.app/how-levels-are-made)
- **Open-Source Solver & Validator (MIT)**: [https://github.com/hongcsd/arrow-puzzle-solver](https://github.com/hongcsd/arrow-puzzle-solver)

## Citation & License

Licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**.

If you use this dataset in research, benchmarks, or procedural puzzle generation studies, please attribute:

> Hong Zhang (2026). *Arrow Puzzle Verified Boards Complexity Dataset (v1.0.0)*. Arrow Puzzle (`https://arrowpuzzle.app/`). CC BY 4.0.
