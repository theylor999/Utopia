# Utopia Model Family Roadmap

The **Utopia** family uses decimal generation versioning (`1.0`, `1.1`, `1.5`, `2.0`, ...) across three capability tiers, all built around one core philosophy: **fast inference, high compute efficiency, and 100% synthetic pretraining with zero real-world data leakage**.

---

## 1. `Utopia-1.0-Flash` (Ultra-Fast / Edge Tier)
* **Goal:** Extremely fast, lightweight pure-synthetic zero-shot forecasting engineered to outperform fast TSFMs on CPU and edge GPUs.
* **Status:** Planned.

## 2. `Utopia-1.0-Base` (Flagship Efficiency Tier — Active)
* **Goal:** Best-in-class speed-to-accuracy trade-off across all 97 GIFT-Eval configurations within a single-GPU research budget, with incremental updates planned (`1.1`, `1.2`, ...).
* **Status:** Active release ([Model Card](utopia-1.0-base/MODEL_CARD.md)).

## 3. `Utopia-1.0-Max` / `Utopia-2.0` (Frontier Scale Tier)
* **Goal:** Extended-context pure-synthetic frontier accuracy targeting the very top of global zero-shot benchmarks (GIFT-Eval and fev-bench) while preserving fast non-autoregressive inference.
* **Status:** Planned.
