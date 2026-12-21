# Utopia-1.0-Base Model Card

**Author:** [Theylor Machado](https://theylor.dev) (Brazil)  
**Model Family:** Utopia (`1.0` Generation)  
**Model Type:** Strict Zero-Shot Probabilistic Forecaster  
**Training Data Provenance:** `pure_synthetic` (0 real-world time series)  
**Test Data Leakage:** `No`  
**Weights & Training Code:** Closed (`replication_code_available: "No"`); verification-only weights (`CC-BY-NC-ND-4.0`: no commercial use, no fine-tuning, no derivatives, no distillation) planned for release following the technical report (January 2027).

---

## Overview

`Utopia-1.0-Base` is the flagship efficiency-focused release of the **Utopia** family of pure-synthetic Time Series Foundation Models. It produces single-pass, calibrated multi-quantile forecasts across arbitrary domains, frequencies (seconds to yearly), and horizons without ever observing a single real-world time series during pretraining or validation.

---

## Official Benchmark Results

### GIFT-Eval (97/97 Configurations, Zero-Shot)
* **Normalized CRPS (gmean):** `0.4729` (**`52.71%` Skill Score**)
* **Normalized MASE (gmean):** `0.6915` (**`30.85%` Skill Score**)
* **Ranks:** **#1 / 5** Pure-Synthetic · **#20 / 65** Zero-Shot (**#12** by unique model family) · **#84 / 185** No-Leakage Overall (**#87 / 204** All Models)
* **Category nCRPS Skill:** Sales **`59.5%`** · Energy (32 tasks) **`42.8%`** · Long Horizon (21 tasks) **`55.9%`**
* **Raw artifacts:** [`benchmarks/gift-eval/Utopia-1.0-Base/all_results.csv`](../../benchmarks/gift-eval/Utopia-1.0-Base/all_results.csv) · [`config.json`](../../benchmarks/gift-eval/Utopia-1.0-Base/config.json)

### fev-bench (100/100 Tasks, Univariate Zero-Shot)
* **Overall (100 tasks, SQL):** **`45.08%`** Pairwise Win Rate (**#45 / 73**), **`43.87%`** Skill Score (**#1 Pure-Synthetic**)
* **Retail & Demand (20 tasks):** **`55.97%`** Pairwise Win Rate (**#32 / 73**), ahead of `Chronos-2` (`55.76%`) and `TimesFM-2.5` (`45.56%`)
* **Pure Univariate (28 target-only tasks):** **`51.84%`** Pairwise Win Rate (**#38 / 73**), **`37.34%`** Skill Score
* **Evaluation runtime:** 33 minutes total for all 100 tasks on 1x NVIDIA A100-40GB (`bfloat16`)
* **Raw artifacts:** [`benchmarks/fev-bench/Utopia-1.0-Base/fev_results.csv`](../../benchmarks/fev-bench/Utopia-1.0-Base/fev_results.csv)

---

## Core Strengths

* **100% Pure-Synthetic Generalization:** Zero real-world training series, eliminating benchmark leakage by construction.
* **Single-Pass Non-Autoregressive Inference:** Generates full multi-step probabilistic horizons in parallel without autoregressive rollouts.
* **Single-GPU Research Efficiency:** Independently trained on a single-GPU research budget while outperforming much larger industry foundation models trained on massive real-world corpora.
* **Strict Zero-Shot:** Applied directly to unseen datasets without fine-tuning, retraining, or dataset-specific rules.

---

## Technical Details & Paper

Detailed architectural design, synthetic prior methodology, efficiency analysis, and controlled ablations will be published in the upcoming **Utopia Technical Report** *(expected January 2027)*, followed by the verification-only weights release.

---

## Evaluation Protocol

* **GIFT-Eval:** Official Salesforce GIFT-Eval harness using GluonTS `evaluate_model` (`axis=None`, `mask_invalid_label=True`, `allow_nan_forecast=False`) with strict temporal window isolation across all 97 configurations.
* **fev-bench:** Official `fev` benchmark (`v0.11.1`, 100 tasks, SQL primary metric), evaluated strictly univariate (zero covariates) and aggregated against all 72 official leaderboard CSVs aligned strictly by `task_name` with Seasonal Naive timeout imputation.
