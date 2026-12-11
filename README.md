# Predictive Maintenance: Aircraft Engine Remaining Useful Life (NASA C-MAPSS) — v1.0

An end-to-end Prognostics and Health Management (PHM) study predicting turbofan engine **Remaining Useful Life (RUL)** across all four NASA C-MAPSS benchmark datasets (`FD001`–`FD004`, **707 total test engines**). This repository balances standard regression accuracy (**RMSE**) with operational aviation safety using the asymmetric **PHM08 scoring function** and a custom **Safe-Zone Risk Metric**.

---

## 1. Engineering Problem & Asymmetric Risk Metrics

In aviation maintenance, predicting engine failure **too late** ($\hat{y} > y$) risks unexpected in-flight failure, whereas predicting slightly **early** ($\hat{y} < y$) only incurs minor scheduled maintenance cost. Alongside **RMSE**, this study evaluates models using the official **PHM08 Asymmetric Score** (lower is better):

$$s = \sum_{i=1}^{N} s_i, \quad s_i = \begin{cases} e^{-d_i / 13} - 1 & \text{if } d_i < 0 \text{ (Early / Safe)} \\ e^{d_i / 10} - 1 & \text{if } d_i \ge 0 \text{ (Late / Risky)} \end{cases}$$

where $d_i = \hat{y}_i - y_i$.

To prevent healthy early-life engines ($\text{RUL} > 80$ cycles) from distorting maintenance thresholds, this study also introduces a **Safe-Zone Risk Score** that discounts healthy-region errors by 90% while enforcing full exponential penalties during active fault degradation ($\text{RUL} \le 80$).

![PHM08 Asymmetric Penalty Curve](images/phm08_penalty_curve.png)

---

## 2. Methodology & Technical Highlights

* **Leak-Free Fleet Validation:** Implemented `5-Fold GroupKFold` grouped by engine `unit` so flight cycles from the same engine never leak across training and validation folds.
* **Regime-Aware Normalization (`FD002` & `FD004`):** Clustered the 3 operational settings (altitude, Mach number, throttle angle) into **6 flight regimes** via `K-Means` and applied per-regime `StandardScaler` to isolate physical degradation from flight-condition shifts.
* **Monotonicity Sensor Selection & 12D Trajectory Matching:** Ranked sensors via Spearman rank correlation ($|\rho|$) against RUL, isolated the 12 strictly monotonic degradation sensors, and built a **12D Trajectory Curve Matcher** that estimates RUL via 20-cycle geometric path similarity—eliminating the need for hardcoded RUL clipping.
* **Cross-Validated Safety Buffer Tuning:** Optimized post-processing safety offsets strictly on Out-Of-Fold (OOF) validation predictions to shift borderline calls early and slash high-risk late failure predictions.

---

## 3. Experimental Progression (`FD001` Ablation Study)

| Model Iteration | Feature Set | CV RMSE | Test RMSE | PHM08 Score | Engineering Takeaway |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **1. Ridge Regression** | 14 Active Sensors | 21.66 | — | — | Confirmed non-linear degradation physics |
| **2. Random Forest Baseline** | 14 Active Sensors | 18.74 | 17.21 | 939.13 | Strong non-linear tree baseline; zero overfitting |
| **3. RF + Rolling Window Stats** | 98 Rolling Mean/Std/Delta | 18.69 | 18.80 | 1232.15 | Feature dilution; noisy rolling stds degraded tree splits |
| **4. 12D Trajectory Matcher** | 12 Monotonic Sensors (20-cyc patch) | — | 18.54 | 817.02 | Pure geometric curve matching without hardcoded RUL clipping |
| **5. Hybrid Ensemble (Tree + Traj)** | 28 Phys + 12D Trajectory | — | 17.36 | 584.19 | Combining global trees + local geometry cut risk by 37.8% |
| **6. Regime-Aware HistGB + Buffer** | 15 Sensors + 15 EMAs (`-5.5` buffer) | — | **16.64** | **405.60** | **Best overall FD001 performance** (56.8% lower PHM08 vs. baseline) |

![Hybrid Evaluation](images/hybrid_fd001_evaluation.png)

---

## 4. Full Fleet Benchmark (`FD001` – `FD004`, 707 Total Test Engines)

Because `FD002` (`259` engines) and `FD004` (`248` engines) contain ~2.5× as many test units as `FD001` (`100` engines), scores below are reported both in **Balanced Maintenance Mode** and standardized **Per-Engine High-Safety Mode**:

| Dataset | Regimes | Fault Modes | Test Engines | Balanced RMSE | Safe-Zone Buffer | Mean Official PHM08 / Engine | Mean Safe-Zone Penalty / Engine |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **FD001** | 1 (Sea Level) | 1 (HPC) | 100 | **16.64** | `-14.0` cyc | 5.74 (`4.06` balanced) | **1.87** |
| **FD002** | 6 (Multi-Altitude) | 1 (HPC) | 259 | **19.13** | `-18.5` cyc | 7.69 (`5.33` balanced) | **2.78** |
| **FD003** | 1 (Sea Level) | 2 (HPC + Fan) | 100 | **18.78** | `-14.0` cyc | **8.73** | **4.58** |
| **FD004** | 6 (Multi-Altitude) | 2 (HPC + Fan) | 248 | **19.69** | `-16.5` cyc | 11.57 (`10.59` balanced) | **3.89** |
| **Fleet Total / Avg** | **1–6** | **1–2** | **707** | **18.88** | — | **8.92** | **3.29** |

---

## 5. Live 2D Equipment Health State Map

Projecting the 12 monotonic sensors onto a 2D PCA health manifold illustrates how an active engine drifts from the healthy operating cluster through fault development toward the terminal failure region ($\text{RUL} = 0$):

![2D Live Health State Map](images/live_2d_health_map.png)

---

## 6. Roadmap for Version 2.0
* **Interactive Live State Dashboard:** Build a real-time 2D/3D health trajectory viewer showing live engine drift and remaining safety margin.
* **Sequence Deep Learning Benchmark:** Compare 1D-CNN / LSTM sequence models against the hybrid tree-trajectory baseline on multi-fault `FD003` and `FD004`.

---

## Quickstart
```bash
git clone https://github.com
cd nasa-cmapss-rul-prognostics
pip install -r requirements.txt
```
Place the NASA C-MAPSS `.txt` files inside a local `data/` directory and run `notebooks/cmapss_rul_v1.ipynb`.

