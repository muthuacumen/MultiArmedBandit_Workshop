# 🎰 Casino Challenge — Multi-Armed Bandits & ε-Greedy (Gamified Workshop)

## 📘 Overview
This workshop introduces **exploration–exploitation trade-offs** in **Reinforcement Learning** through a gamified **Multi-Armed Bandit (MAB)** challenge.  
Students implement ε-greedy policies, compete for the highest rewards, and analyze their strategies in both stationary and non-stationary environments.

This repository contains the original workshop materials **plus my own submission** (Muthuraj) — a reflective, visualization-rich notebook that brings both competition rounds together and extends them with additional strategies.

---

## 🧠 Learning Objectives
By completing this workshop, students will be able to:
- Explain the **exploration vs. exploitation dilemma**.
- Implement **ε-greedy** and **decaying ε-greedy** algorithms.
- Compare the effects of different ε values on performance.
- Adapt policies for **non-stationary bandits** using constant step-size (α).
- Reflect critically on their strategies and outcomes.

---

## 🏗️ Workshop Structure

| Phase | Activity | Description |
|-------|-----------|-------------|
| 1 | **Setup & Introduction** | Review MAB concepts and workshop goals. |
| 2 | **Round 1 – Stationary Casino** | Students compete using ε-greedy strategies. |
| 3 | **Leaderboard & Reflection** | Submit scores, compare results, and discuss strategies. |
| 4 | **Round 2 – Non-Stationary Casino** | Adapt to drifting reward probabilities using constant α. |
| 5 | **Final Discussion** | Relate bandit learning to real-world systems (A/B testing, ads, recommendations). |

---

## ✅ My Submission — What I Did (Tasks 1–3)

This was completed across three tasks:

### Task 1 — Generate the competition results *(Done)*
Ran both rounds of the Casino Challenge and produced the leaderboard CSVs:
- **Round 1 (Stationary):** ε-greedy, ε = 0.1, 2000 steps → total reward **1862 / 2000**.
- **Round 2 (Non-Stationary):** ε-greedy + constant-α (ε = 0.1, α = 0.1, drift = 0.01), 3000 steps → total reward **2557 / 3000**.

### Task 2 — Understand & visualize the trade-off *(Done)*
Worked through the exploration–exploitation trade-off in depth: *why ε matters* (the
"Goldilocks" effect and the ε = 0 "stuck" trap) and *why a constant step-size α* is essential when
the casino drifts (recent-weighted estimates that track a moving target).

### Task 3 — My own reflective notebook *(Done)*
Built **`MAB_Task3_Muthu.ipynb`**, a teaching-style notebook that unifies both rounds and adds
rigor and new strategies:

- **Two environments** (stationary + drifting) and **five strategies**: ε-greedy (fixed),
  ε-greedy (decaying ε), ε-greedy (constant-α), **UCB1**, and **Thompson Sampling** (with Beta
  beliefs).
- **Averaged over 200 paired runs** so conclusions aren't driven by luck.
- **Visualizations:** ε-sweep, % optimal-action, Q-estimate convergence, the drift + best-arm-over-
  time view, the **sample-average vs constant-α "money plot"**, a five-strategy tournament, regret
  curves, and Beta beliefs sharpening over time.
- **The "One Coin" question:** *if a friend walked in with a single coin, which machine should they
  play right now?* — answered for both worlds, including an honest aggregate (constant-α gives
  correct advice ~60% of the time vs ~36% for sample-average) plus a close-up example.
- **Deep reflection:** key takeaways, what surprised me, trade-offs made, limitations, and next
  steps.

> **Headline insight:** there is no universally best strategy — only the best strategy *for the
> world you're in*. Smart stationary methods (UCB / Thompson) shine when payouts are fixed;
> constant-α ε-greedy is the most reliable when the world drifts, because it is the one designed to
> *forget* stale information.

---

## 🎮 Gamified Components
- **Leaderboards:** Results submitted to CSV files (`submissions_round1.csv`, `submissions_round2.csv`).
- **Badges / Awards:**
  - 🥇 *Efficient Exploiter* — Highest reward with low ε.
  - 🧭 *Risk Taker* — High ε with competitive performance.
  - 🔄 *Adaptive Strategist* — Best performance in non-stationary round.
- **Reflection Prompts:** Encourage analysis of exploration behavior and real-world parallels.

---

## 💻 Technical Notes
- Works in **Jupyter Notebook** or **Google Colab**.
- Python tested: **3.12**.
- Install dependencies: `pip install -r requirements.txt`
  (`numpy`, `matplotlib`, `seaborn`, `pandas`, `ipython`, `ipykernel`).
- No internet access required — everything runs locally and is fully reproducible (`seed = 42`).
- Expected runtime for `MAB_Task3_Muthu.ipynb`: ~3 minutes (it averages every strategy over 200 runs).

---

## 🧩 Files Included
| File | Description |
|------|--------------|
| `MAB_Task3_Muthu.ipynb` | **My Task 3 submission** — unified, reflective notebook with all five strategies and visualizations. |
| `Casino_Challenge_MAB_Workshop.ipynb` | Original competition notebook (code + reflection prompts). |
| `MultiArmedBandit_Workshop.ipynb` | Original introductory ε-greedy notebook. |
| `submissions_round1.csv` | Round 1 (stationary) leaderboard results. |
| `submissions_round2.csv` | Round 2 (non-stationary) leaderboard results. |
| `requirements.txt` | Pinned dependencies for reproducibility. |
| `README.md` | This document. |

---

## 🧭 Instructor Tips
- Keep the same random seed (`SEED_ENV`) for fairness.
- Hide true means during competition.
- Encourage students to explain *why* their chosen ε performed as it did.
- Optionally extend to **UCB** or **Thompson Sampling** (both are demonstrated in `MAB_Task3_Muthu.ipynb`).

---

## 🤝 Collaboration Disclaimer
The original workshop materials were provided as part of **CSCN8020 — Machine Learning** and were
developed with support from OpenAI's ChatGPT (GPT‑5).

My Task 3 submission (`MAB_Task3_Muthu.ipynb`), the updates to this README, and the accompanying
analysis were created **by me (Muthuraj) in collaboration with Anthropic's Claude (Claude Code,
Opus 4.x)**, which acted as a coding and teaching assistant. I directed the design decisions
(strategy lineup, experimental rigor, and the "one coin" recommendation idea), reviewed the
results, and take responsibility for the final content. All code is reproducible and was executed
locally before submission.

---

## 🧾 License
For educational use in academic settings.
