# ✈️ Aircraft Engine RUL Prediction (NASA C-MAPSS)

**Predicting when turbofan engines fail—before they actually do.**  
Every code block inside the notebook is heavily commented and written in plain English so anyone can follow along effortlessly. *(In fact, if you find the intuition hard to grasp, I’ll personally refund 100% of the time you spent reading it.)*

---

### 🎯 What We Built & Achieved
Instead of just chasing average accuracy (**RMSE**), this project optimizes **operational aviation safety** using the asymmetric **PHM08 Risk Score** (where predicting failure *too late* is penalized exponentially harder than pulling an engine in *slightly early*).

* **Best `FD001` Hybrid Model (80% Quantile Tree + 20% 12D Trajectory Matcher):**
  * **Test RMSE:** **`16.10` cycles** *(down from `19.50` baseline)*
  * **PHM08 Risk Score:** **`407.37`** *(a **69.9% risk reduction** from `1352.79`)*
* **Full Fleet Benchmark (`FD001` – `FD004`, 707 Total Test Engines):**
  * Scaled across single- and 6-regime flight conditions via `KMeans` regime normalization, achieving a **fleet-average PHM08 penalty of `7.34` per engine** and sharpening precision to **`13.29–17.74` cycles** inside the actionable **Critical Zone (`RUL ≤ 80`)**.

---

### 📊 Key Visuals

| Hybrid Evaluation (`FD001`) | 2D Live Fleet Health State Map |
| :---: | :---: |
| ![Hybrid Evaluation](images/hybrid_fd001_evaluation.png) | ![Live 2D Health Map](images/live_2d_health_map.png) |

---

### 🚀 What Can Be Improved Next (v2.0)
* **Bias–Variance & Hyperparameter Tuning:** Nested `GroupKFold` tuning of tree depth, leaf regularization, and subset-specific `quantile` dials (`FD001–FD004`).
* **Deep Sequence Models:** Benchmarking 1D-CNNs or LSTMs on full variable-length trajectories against our hybrid tree-geometry baseline.
* **Uncertainty Bands:** Pairing lower/upper quantile models (`10th` & `90th` percentiles) to give maintenance crews confidence intervals alongside point RUL estimates.

---

### ⚡ Quickstart
```bash
git clone https://github.com
cd nasa-cmapss-rul-prognostics
pip install -r requirements.txt
```
Drop the NASA C-MAPSS `.txt` files into `data/` and run `notebooks/cmapss_rul_v1.ipynb`.
