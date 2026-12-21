<p align="center">
  <img src="assets/utopia-logo.png" alt="Utopia Logo" width="180" />
</p>

<h1 align="center">Utopia</h1>

<p align="center">
  <strong>Fast, High-Accuracy Pure-Synthetic Zero-Shot Time Series Foundation Models</strong><br/>
  Zero real-world training data. Built for speed, efficiency, and top zero-shot accuracy by <a href="https://theylor.dev"><strong>Theylor Machado</strong></a>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Training%20Data-100%25%20Synthetic-0ea5e9?style=flat-square" alt="100% Synthetic Training Data" />
  <img src="https://img.shields.io/badge/Origin-Brazil%20%F0%9F%87%A7%F0%9F%87%B7-16a34a?style=flat-square" alt="Origin Brazil" />
</p>

---

## Overview

**Utopia** is the **first Brazilian Time Series Foundation Model (TSFM) evaluated on the official GIFT-Eval benchmark**, built from scratch by [**Theylor Machado**](https://theylor.dev) and trained **exclusively on procedurally generated synthetic data** (zero real-world time series, zero benchmark pretraining splits, zero dataset-specific rules).

Our core focus is the **speed-to-accuracy frontier**: delivering fast, single-pass probabilistic zero-shot forecasts that rival or outperform much heavier industry models across arbitrary domains (energy, cloud telemetry, transport, weather, retail, healthcare, finance), frequencies (seconds to months), and horizons (short, medium, and long), trained independently on a single-GPU budget.

> **Technical Report & Model Weights:** Architectural innovations, synthetic prior design, and ablation studies are reserved for the upcoming technical report *(expected January 2027)*. Verification-only model weights will be released following the technical report.

---

## The Utopia Model Family

Models follow decimal generation versioning (`1.0`, `1.1`, `1.5`, `2.0`, ...) across three capability tiers (**Flash**, **Base**, **Max**), all engineered for high throughput and strong zero-shot accuracy:

| Model | Tier | Focus | Training Data | Status | Model Card |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **`Utopia-1.0-Flash`** | Ultra-Fast / Edge | Sub-second CPU & edge zero-shot forecasting at minimal compute cost | 100% Synthetic | Planned | [Roadmap](models/ROADMAP.md) |
| **`Utopia-1.0-Base`** | Flagship Efficiency | High-accuracy, fast single-pass probabilistic forecasting across all domains | 100% Synthetic | **Active Release** | [Utopia-1.0-Base Card](models/utopia-1.0-base/MODEL_CARD.md) |
| **`Utopia-1.0-Max`** | Frontier Scale | Extended-context frontier accuracy while preserving fast non-autoregressive inference | 100% Synthetic | Planned | [Roadmap](models/ROADMAP.md) |

---

## Benchmarks

### Official GIFT-Eval (97/97 Configurations, Strict Zero-Shot)

All evaluations follow the official GluonTS `evaluate_model` protocol (`axis=None`, `mask_invalid_label=True`, `allow_nan_forecast=False`) with strict test-window isolation.

> **Status:** Complete 97/97 GIFT-Eval results and the **Accuracy vs. Inference Speed Frontier** chart comparing **`Utopia-1.0-Base`** against leading industry models will be published under [`benchmarks/gift-eval/Utopia-1.0-Base/`](benchmarks/gift-eval/Utopia-1.0-Base/) upon completion of the official run.

| Model | Category | Training Data | 97/97 nCRPS (↓) | 97/97 nMASE (↓) | Zero-Shot Rank | Artifacts |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **`Utopia-1.0-Base`** | Zero-Shot | **100% Synthetic** | *Evaluating (97/97)* | *Evaluating* | *Evaluating* | [`config.json`](benchmarks/gift-eval/Utopia-1.0-Base/config.json) |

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
│   └── utopia-logo.png                 # Official Utopia brand mark
├── models/
│   ├── ROADMAP.md                      # Versioned family roadmap (Flash, Base, Max)
│   └── utopia-1.0-base/
│       └── MODEL_CARD.md               # Utopia-1.0-Base overview & compliance card
└── benchmarks/
    ├── gift-eval/
    │   └── Utopia-1.0-Base/            # Official GIFT-Eval 97/97 artifacts
    └── fev-bench/                      # Reserved for fev-bench artifacts
```

---

## Citation

```bibtex
@misc{machado2026utopia,
  title  = {Utopia: Fast, Pure-Synthetic Zero-Shot Time Series Foundation Models},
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
