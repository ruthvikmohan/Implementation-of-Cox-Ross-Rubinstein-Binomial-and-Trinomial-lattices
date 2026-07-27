# Implementation-of-Cox-Ross-Rubinstein-Binomial-and-Trinomial-lattices
A production-grade options pricing, hedging, and risk-analytics framework engineered for the WorldQuant University (WQU) MScFE 620 curriculum. This repository implements discrete-time numerical lattices (Binomial and Trinomial trees) to accurately value multi-style derivatives, verify boundary conditions, calculate Greek sensitivities, and simulate multi-period delta-neutral portfolios.

---

## 🔬 Core Quantitative Modules

### 1. Arbitrage Boundary Analytics & Put-Call Parity (`Step 1`)
* **European Parity System:** Proves and evaluates the standard zero-arbitrage forward replication link:
  $\[C_0 + K e^{-rT} = P_0 + S_0\]$
* **Algebraic Re-Formulations:** Implements exact solver functions mapping target legs against market parameters:
  * Call Isolation: $\(C_0 = P_0 + S_0 - K e^{-rT}\)$
  * Put Isolation: $\(P_0 = C_0 + K e^{-rT} - S_0\)$
* **American Early-Exercise Boundaries:** Deconstructs mathematically why standard Put-Call Parity fails as an equality for American-style options due to early exercise optionality, translating it into strict inequality bounds

### 2. Multi-Period Cox-Ross-Rubinstein Lattice Architectures (`Team A & B`)
* **Binomial Calibration:** Implements the standard Cox-Ross-Rubinstein (CRR) volatility mapping over discrete time-steps (Δ t)
* **Trinomial Expansion:** Builds high-convergence trinomial trees mapping up, down, and flat probability distributions to reduce step-size oscillation errors.
* **Style Optimization:** Implements backward induction scripts comparing European intrinsic values against American optimal early-exercise stopping rules at every node.

### 3. Numerical Sensitivity Engines (`Greeks & Volatility`)
* **Lattice Delta (Δ):** Approximates instantaneous directional spot sensitivity directly from early tree layers.
* **Volatility Sensitivity (Vega):** Evaluates portfolio risk profiles under discrete volatility shifts (σ → σ + 5%), measuring structural changes across directional Call and Put contracts.

### 4. Dynamic Delta Hedging & Portfolio Simulation (`Step 3`)
* **Replication Portfolio:** Simulates short option positions maintained by a market-making desk.
* **Risk Adjustments:** Automatically calculates fractional underlying asset units required to immunize the book against localized spot shifts at every node.
* **Cash Account Tracking:** Tracks borrowing costs, transaction steps, and compounding ledger balances over specified trading paths
* **Exotic Extension:** Implements path-dependent pricing routines for an Asian ATM Put option using running average spot histories to contrast volatility mitigation profiles against vanilla American benchmarks.

---

## 🛠️ Quantitative Tech Stack

* **Language Platform:** Python 3.10+
* **Numerical Core & Arrays:** `numpy`, `pandas`
* **Visualization Matrix:** `matplotlib`, `seaborn`
* **Interface Platform:** Jupyter Notebooks (`.ipynb`) / Google Colab

---

## ⚙️ Running the Pipeline Locally

1. Clone this repository:
   ```bash
   git clone https://github.com
   cd WQU-MScFE620-GWP1
   ```

2. Establish an isolated virtual environment and install system dependencies:
   ```bash
   python -m venv venv
   source venv/bin/activate  # For Windows use: venv\Scripts\activate
   pip install numpy pandas matplotlib seaborn jupyter
   ```

3. Launch the computational workspace:
   ```bash
   jupyter notebook
   ```

---

## ⚖️ Academic Integrity & AI Policy
This implementation adheres strictly to the **WorldQuant University Academic Policy Standards**. It is hosted openly purely as a peer-to-peer verification reference template for the MScFE curriculum. Hard copying or turning in sections of this framework directly will violate university honor codes and flag plagiarism filters in Turnitin.

