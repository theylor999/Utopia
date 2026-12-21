# Utopia-1.0-Base Model Card

**Author:** [Theylor Machado](https://theylor.dev) (Brazil)  
**Model Family:** Utopia (`1.0` Generation)  
**Model Type:** Strict Zero-Shot Probabilistic Forecaster  
**Training Data Provenance:** `pure_synthetic` (0 real-world time series)  
**Test Data Leakage:** `No`  
**Weights & Training Code:** Closed (`replication_code_available: "No"`); verification-only weights (`CC-BY-NC-ND-4.0`: no commercial use, no fine-tuning, no derivatives, no distillation) planned for release following the technical report (January 2027).

---

## Overview

`Utopia-1.0-Base` is the flagship efficiency-focused release of the **Utopia** family of pure-synthetic Time Series Foundation Models. It is designed to deliver fast, single-pass, calibrated probabilistic forecasts across univariate and multivariate series spanning high-frequency telemetry (seconds to hours) as well as daily, weekly, monthly, and yearly horizons.

---

## Core Strengths

* **Fast Non-Autoregressive Inference:** Generates full multi-step probabilistic horizons in a single parallel pass without slow step-by-step decoding loops.
* **High Accuracy per Compute Dollar:** Independently trained on a single-GPU research budget while competing directly against much heavier foundation models trained on massive real-world corpora.
* **Strict Zero-Shot:** Applied directly to unseen datasets without fine-tuning, retraining, or dataset-specific configuration.
* **Univariate & Multivariate Probabilistic Output:** Native multi-quantile distributional forecasting evaluated directly on CRPS / WQL and MASE.

---

## Technical Details & Paper

Detailed architectural design, synthetic prior methodology, efficiency benchmarks, and controlled ablations will be published in the upcoming **Utopia Technical Report** *(expected January 2027)*, followed by the verification-only weights release.

---

## Evaluation Protocol

All benchmark results reported in [`benchmarks/gift-eval/Utopia-1.0-Base/`](../../benchmarks/gift-eval/Utopia-1.0-Base/) follow the official Salesforce GIFT-Eval protocol using GluonTS `evaluate_model` (`axis=None`, `mask_invalid_label=True`, `allow_nan_forecast=False`) with strict temporal window isolation.
