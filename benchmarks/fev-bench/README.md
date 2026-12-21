# fev-bench Evaluations (100/100 Tasks)

This directory hosts official zero-shot `fev-bench` evaluation results for the **Utopia** model family.

## Protocol

* **Benchmark:** Official `autogluon/fev` `fev-bench` (100 tasks, `fev==0.11.1`, SQL primary evaluation metric, 9 decile quantiles `0.1..0.9`).
* **Leaderboard Alignment:** Aggregated against all 72 published official `fev-bench` leaderboard CSVs (73 models total), aligned strictly by `task_name` with official Seasonal Naive imputation for timed-out entries in classical baselines.
* **Covariates:** `Utopia-1.0-Base` was evaluated strictly univariate (target history only; no known dynamic, past dynamic, or static covariates).
* **Hardware Note:** Full 100-task inference completed in 33 minutes (`1,978.1 s`) on a single NVIDIA A100-40GB GPU (`bfloat16`). Reported leaderboard comparisons use purely hardware-independent accuracy metrics (Pairwise Win Rate and Skill Score).

## `Utopia-1.0-Base` Summary

| Split | Tasks | Pairwise Win Rate (↑) | Overall Rank (of 73) | Skill Score (↑) | Pure-Synthetic Rank |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Overall (`fev-bench`)** | 100 | **`45.08%`** | `#45 / 73` | **`43.87%`** | **#1** |
| **Retail & Demand** | 20 | **`55.97%`** | `#32 / 73` | **`40.27%`** | **#1** |
| **Pure Univariate (target-only)** | 28 | **`51.84%`** | `#38 / 73` | **`37.34%`** | **#1** |

* **Raw CSV:** [`Utopia-1.0-Base/fev_results.csv`](Utopia-1.0-Base/fev_results.csv)
