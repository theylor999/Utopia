<p align="center">
  <img src="assets/utopia-logo.png" alt="Utopia Logo" width="180" />
</p>

<h1 align="center">Utopia</h1>

<p align="center">
  <strong>Pure-Synthetic Zero-Shot Time Series Foundation Models</strong><br/>
  Zero real-world training data. Built from scratch in Brazil by <a href="https://theylor.dev"><strong>Theylor Machado</strong></a>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Training%20Data-100%25%20Synthetic-0ea5e9?style=flat-square" alt="100% Synthetic Training Data" />
  <img src="https://img.shields.io/badge/GIFT--Eval%20(97%2F97)-%231%20Pure--Synthetic-7c3aed?style=flat-square" alt="GIFT-Eval #1 Pure-Synthetic" />
  <img src="https://img.shields.io/badge/fev--bench%20(100%2F100)-%231%20Pure--Synthetic-2563eb?style=flat-square" alt="fev-bench #1 Pure-Synthetic" />
  <img src="https://img.shields.io/badge/Origin-Brazil%20%F0%9F%87%A7%F0%9F%87%B7-16a34a?style=flat-square" alt="Origin Brazil" />
</p>

---

## Overview

**Utopia** is the **first Brazilian Time Series Foundation Model (TSFM) evaluated across both GIFT-Eval (97/97) and fev-bench (100/100)**, built from scratch by [**Theylor Machado**](https://theylor.dev) and trained **exclusively on procedurally generated synthetic data** (zero real-world time series, zero benchmark pretraining splits, zero dataset-specific rules).

Our flagship release, **`Utopia-1.0-Base`**, demonstrates that a pure-synthetic model trained independently on a single-GPU research budget can rank **#1 among pure-synthetic models** on both GIFT-Eval and `fev-bench`, outperforming widely adopted real-world foundation models including **Chronos-2**, **TimesFM-2.5**, **Timestral-5M**, **FlowState**, **Toto-1.0**, and **Moirai-2.0** across major zero-shot benchmarks.

> **Technical Report & Model Weights:** Architectural design, synthetic prior methodology, and ablation studies are reserved for the upcoming technical report *(expected January 2027)*. Verification-only model weights (`CC-BY-NC-ND-4.0`) will be released following the technical report.

---

## Benchmarks

### 1. Official GIFT-Eval (97/97 Configurations, Strict Zero-Shot)

Evaluated under the official Salesforce GIFT-Eval protocol (`GluonTS evaluate_model`, `axis=None`, `mask_invalid_label=True`, `allow_nan_forecast=False`, strict test-window isolation). Skill scores are defined as `(1 - gmean normalized error) * 100%` relative to Seasonal Naive (higher is better).

* **#1 / 5 Pure-Synthetic** (`0.4729` nCRPS / `52.71%` Skill, `0.6915` nMASE / `30.85%` Skill)
* **#20 / 65 Zero-Shot** (**#12** by unique zero-shot model family) · **#84 / 185** No-Leakage Overall (**#87 / 204** All Models)
* **Head-to-head nCRPS wins:** `50/97` vs Timestral-5M · `55/97` vs Chronos-2 · `64/97` vs Chronos-2-Synth · `65/97` vs TimesFM-2.5 · `73/97` vs Tafsut-Synth · `75/97` vs Toto-1.0 · `80/97` vs Chronos-Bolt

<p align="center">
  <img src="assets/utopia-gift-eval-categories.png" alt="Utopia-1.0-Base GIFT-Eval Category Skill Scores" width="100%" />
</p>

<p align="center">
  <img src="assets/utopia-gift-eval-frontier.png" alt="Utopia-1.0-Base GIFT-Eval Point vs Probabilistic Accuracy Frontier" width="100%" />
</p>

| Model | Organization | Category | Training Data | nCRPS (↓) | nCRPS Skill (↑) | nMASE (↓) | Sales (↑) | Energy (↑) | Long Horizon (↑) | Utopia H2H |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`Utopia-1.0-Base`** | **Theylor Machado** | **Zero-Shot** | **100% Synthetic** | **`0.4729`** | **`52.71%`** | **`0.6915`** | **`59.5%`** | **`42.8%`** | **`55.9%`** | — |
| `Timestral-5M` | Mistral AI | Zero-Shot | Real + Synth | `0.4789` | `52.11%` | `0.7049` | `58.5%` | `42.1%` | `54.1%` | `50/97` |
| `Chronos-2` | Amazon | Pretrained | Real + Synth | `0.4854` | `51.46%` | `0.6978` | `58.8%` | `41.5%` | `52.8%` | `55/97` |
| `TimesFM-2.5` | Google | Zero-Shot | Real + Synth | `0.4903` | `50.97%` | `0.7050` | `58.9%` | `39.9%` | `52.5%` | `65/97` |
| `Tafsut-Synth` | Huawei / EURECOM | Zero-Shot | 100% Synthetic | `0.4913` | `50.87%` | `0.7104` | `57.0%` | `39.2%` | `52.7%` | `73/97` |
| `Chronos-2-Synth` | Amazon | Zero-Shot | 100% Synthetic | `0.4958` | `50.42%` | `0.7203` | `58.8%` | `37.9%` | `50.8%` | `64/97` |
| `FlowState-9.1M` | IBM | Zero-Shot | Real + Synth | `0.5019` | `49.81%` | `0.7262` | `58.3%` | `40.6%` | `52.3%` | `74/97` |
| `Toto-1.0` | Datadog | Zero-Shot | Real + Synth | `0.5173` | `48.27%` | `0.7501` | `57.6%` | `37.2%` | `50.4%` | `75/97` |
| `Chronos-Bolt-Base` | Amazon | Pretrained | Real + Synth | `0.5743` | `42.57%` | `0.8076` | `57.8%` | `36.0%` | `39.4%` | `80/97` |

Full 97-configuration results and metadata: [`benchmarks/gift-eval/Utopia-1.0-Base/all_results.csv`](benchmarks/gift-eval/Utopia-1.0-Base/all_results.csv) · [`config.json`](benchmarks/gift-eval/Utopia-1.0-Base/config.json).

---

### 2. Official fev-bench (100/100 Tasks, Univariate Zero-Shot)

Evaluated across all 100 official `fev-bench` tasks (SQL primary metric) and compared against all 72 published leaderboard models (73 total) aligned strictly by `task_name` with official Seasonal Naive timeout imputation. `Utopia-1.0-Base` runs purely univariate (zero covariates) and completes all 100 tasks in 33 minutes on a single A100-40GB GPU.

* **#1 Pure-Synthetic** (`45.08%` Pairwise Win Rate, `43.87%` Skill Score, **#45 / 73** Overall across all covariate-aware, pretrained, and zero-shot models)
* **Retail & Demand (20 tasks):** **`55.97%` Win Rate (#32 / 73)**, edging out `Chronos-2` (`55.76%`) despite using zero covariates and beating `TimesFM-2.5` by `+10.4 pp`
* **Pure Univariate (28 target-only tasks):** **`51.84%` Win Rate (#38 / 73)** and `37.34%` Skill Score (above `Chronos-2`'s `37.18%`)
* **Head-to-head task wins:** `58/100` vs TimesFM-2.5 · `68/100` vs Toto-1.0 · `69/100` vs TabPFN-TS-3 · `76/100` vs Moirai-2.0 · `77/100` vs FlowState · `88/100` vs Chronos-Bolt

<p align="center">
  <img src="assets/utopia-fev-bench-categories.png" alt="Utopia-1.0-Base fev-bench Category Win Rates" width="100%" />
</p>

<p align="center">
  <img src="assets/utopia-fev-bench-frontier.png" alt="Utopia-1.0-Base fev-bench Skill Score vs Pairwise Win Rate" width="100%" />
</p>

| Model | Organization | Overall Rank | Win Rate (↑) | Skill Score (↑) | Retail & Demand WR (↑) | Pure Univariate WR (↑) | Utopia H2H |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `Chronos-2` | Amazon | `#35 / 73` | `51.62%` | `47.28%` | `55.76%` | `55.65%` | `35/100` |
| **`Utopia-1.0-Base`** | **Theylor Machado** | **`#45 / 73`** | **`45.08%`** | **`43.87%`** | **`55.97%`** | **`51.84%`** | — |
| `TimesFM-2.5` | Google | `#46 / 73` | `43.61%` | `46.68%` | `45.56%` | `41.27%` | `58/100` |
| `TiRex` | NXAI | `#49 / 73` | `40.64%` | `42.68%` | `41.11%` | `42.51%` | `55/100` |
| `TabPFN-TS-3` | Prior Labs | `#50 / 73` | `36.51%` | `43.15%` | `40.00%` | `38.64%` | `69/100` |
| `FlowState` | IBM | `#52 / 73` | `35.56%` | `41.63%` | `36.39%` | `37.05%` | `77/100` |
| `Toto-1.0` | Datadog | `#53 / 73` | `35.08%` | `41.11%` | `24.93%` | `26.74%` | `68/100` |
| `Moirai-2.0` | Salesforce | `#59 / 73` | `29.38%` | `40.25%` | `28.40%` | `27.13%` | `76/100` |
| `Chronos-Bolt` | Amazon | `#60 / 73` | `27.26%` | `38.89%` | `27.29%` | `29.02%` | `88/100` |

Full 100-task results and notes: [`benchmarks/fev-bench/Utopia-1.0-Base/fev_results.csv`](benchmarks/fev-bench/Utopia-1.0-Base/fev_results.csv) · [`benchmarks/fev-bench/README.md`](benchmarks/fev-bench/README.md).

---

## The Utopia Model Family

Models follow decimal generation versioning (`1.0`, `1.1`, `1.5`, `2.0`, ...) across three capability tiers (**Flash**, **Base**, **Max**), all trained on 100% synthetic data:

| Model | Tier | Focus | Training Data | Status | Model Card |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **`Utopia-1.0-Flash`** | Ultra-Fast / Edge | Lightweight CPU & edge zero-shot forecasting at minimal compute cost | 100% Synthetic | Planned | [Roadmap](models/ROADMAP.md) |
| **`Utopia-1.0-Base`** | Flagship Efficiency | Single-pass probabilistic zero-shot forecasting across all domains | 100% Synthetic | **Active Release** | [Utopia-1.0-Base Card](models/utopia-1.0-base/MODEL_CARD.md) |
| **`Utopia-1.0-Max`** | Frontier Scale | Extended-context frontier accuracy while preserving fast non-autoregressive inference | 100% Synthetic | Planned | [Roadmap](models/ROADMAP.md) |

---

## Zero-Leakage & Scientific Integrity Statement

Every **Utopia** release obeys three non-negotiable rules:

* **100% Synthetic Training Data:** Zero real-world time series from GIFT-Eval, fev-bench, Chronos, Monash, or any public/private archive are used at any stage of pretraining or validation.
* **No Benchmark-Specific Engineering:** No hardcoded holidays, no per-dataset tuning, and no calendar biases.
* **Strict Causal Evaluation:** All benchmark scores are computed strictly out-of-sample with zero cross-window leakage.

---

## Repository Structure

```text
Utopia/
├── assets/
│   ├── utopia-logo.png                     # Official Utopia brand mark
│   ├── utopia-gift-eval-categories.png     # GIFT-Eval 97/97 category skill scores
│   ├── utopia-gift-eval-frontier.png       # GIFT-Eval 97/97 point vs. probabilistic frontier
│   ├── utopia-fev-bench-categories.png     # fev-bench 100/100 category win rates
│   └── utopia-fev-bench-frontier.png       # fev-bench 100/100 skill vs. win rate frontier
├── models/
│   ├── ROADMAP.md                          # Versioned family roadmap (Flash, Base, Max)
│   └── utopia-1.0-base/
│       └── MODEL_CARD.md                   # Utopia-1.0-Base overview & benchmark card
└── benchmarks/
    ├── gift-eval/
    │   └── Utopia-1.0-Base/
    │       ├── all_results.csv             # Official GIFT-Eval 97/97 raw results
    │       └── config.json                 # Official GIFT-Eval submission metadata
    └── fev-bench/
        ├── README.md                       # fev-bench protocol & summary
        └── Utopia-1.0-Base/
            └── fev_results.csv             # Official fev-bench 100/100 raw results
```

---

## Citation

```bibtex
@misc{machado2026utopia,
  title  = {Utopia: Pure-Synthetic Zero-Shot Time Series Foundation Models},
  author = {Machado, Theylor},
  year   = {2026},
  url    = {https://github.com/theylor999/Utopia}
}
```

---

## Availability, Licensing & Contact

* Benchmark results and documentation in this repository are published for open verification and community inspection.
* Model weights, synthetic data generators, and training code are currently **closed** (`replication_code_available: "No"`).
* **Planned Research Release (January 2027):** Following publication of the upcoming technical report, model weights for `Utopia-1.0-Base` will be shared on Hugging Face strictly for **academic verification and non-commercial evaluation** under a **Non-Commercial, No-Derivatives (`CC-BY-NC-ND-4.0`)** research license that explicitly prohibits commercial use, fine-tuning, distillation, and derivative models. See [LICENSE.md](LICENSE.md).
* For commercial licensing or research inquiries, visit [**theylor.dev**](https://theylor.dev) or contact [@theylor999](https://github.com/theylor999).
