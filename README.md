# MIS275 Decision Analytics — Optimisation & Simulation Case Studies

Two independent case studies built for an investment management firm and an independent bakery, applying linear programming, integer programming, nonlinear (Sharpe-ratio) optimisation, and Monte Carlo simulation to real business decisions.

## Overview

As an Associate Business Analyst, I was tasked with building decision models to support two unrelated clients:

1. **Portfolio Optimisation** (Assignment 1) — selecting the optimal allocation of an investment portfolio across nine ASX-listed equities using Excel Solver.
2. **Inventory & Discount Strategy Simulation** (Assignment 2) — using Monte Carlo simulation to quantify the profit-vs-waste trade-off of a bakery's daily production decisions under demand uncertainty.

Both case studies use four years of real historical ASX price data (for A1) and a fully-modelled stochastic decision model (for A2), implemented entirely in Microsoft Excel with Solver and random-number simulation.

## Case Study 1: Portfolio Optimisation Strategies

*A Comparative Analysis of Linear, Integer, and Nonlinear Optimisation Approaches to Investment Portfolio Construction*

**Problem:** Nine ASX-listed equities were selected across three sectors — Healthcare (PME, CSL, SHL), Financial Services (MQG, SUN, MPL), and Materials (BHP, RIO, S32) — and classified into three risk tiers (R1–R3) based on the standard deviation of their monthly returns from January 2022 to January 2026. The goal was to determine the optimal percentage allocation of total portfolio funds to each asset, subject to risk and sector diversification requirements.

Three optimisation techniques were applied and compared:

| Model | Objective | Expected Monthly Return | Portfolio Risk (σ) | Assets Held |
|---|---|---|---|---|
| **Linear Programming (LP)** | Maximise portfolio return | 1.76% | 5.03% | 3 (PME, SUN, RIO) |
| **Integer Linear Programming (ILP)** | Maximise return, exactly 6 equal-weighted assets | 1.08% | 3.51% | 6 (PME, CSL, SUN, MPL, BHP, RIO) |
| **Nonlinear Programming (NLP)** | Maximise Sharpe Ratio | 1.85% | 4.47% | 5 (PME, SUN, MPL, RIO, S32) |

- The **LP model** maximised `Z = Σ(Ri · Xi)` subject to a 30% cap on high-risk (R3) assets, a requirement that the lowest-risk tier (R1) exceed both other risk tiers, sector floors of 20–30%, a 15% cap on negative-return assets, and full capital allocation.
- The **ILP model** added binary/integer constraints to select exactly six assets, covering at least two sectors, with at most one high-risk and at least two low-risk holdings.
- The **NLP model** (solved with Excel's GRG Nonlinear engine) maximised the Sharpe Ratio `S = (Rp − Rf) / σp` using a risk-free rate of 4.35% p.a. (RBA cash rate, June 2026), incorporating the full variance-covariance matrix across all nine assets.

**Recommendation:** The NLP (Sharpe-maximising) portfolio was adopted — PME 34.2%, MPL 37.3%, RIO 17.8%, SUN 8.4%, S32 2.2% — as it delivered a higher expected return (1.85% vs. 1.76%) at lower risk (4.47% vs. 5.03%) than the LP model, with the covariance structure between assets (rather than raw returns) driving allocation. Sensitivity analysis on the LP model identified the 30% high-risk ceiling and the Financial Services sector floor as the binding constraints shaping the optimum.

## Case Study 2: FreshBake Bakery — End-of-Day Discount Strategy

*A Monte Carlo Simulation Approach to Stochastic Decision Modelling*

**Problem:** A rural bakery faces uncertain daily demand for its sourdough loaves. Overproduction leads to unsold, wasted stock; underproduction turns away paying customers. A Monte Carlo simulation model was built to quantify the profit-versus-waste trade-off of production-quantity decisions under demand uncertainty, so the owner can set production levels based on evidence rather than intuition — directly supporting UN Sustainable Development Goal 12 (Responsible Consumption and Production).

- **Stochastic inputs:** regular-price demand (Normal, μ=75, σ=12), discount-seeking demand (empirical distribution scaled by discount level), ingredient cost per loaf (Normal, μ=$1.00, σ=$0.10), and shipping delay/availability (Binomial + Uniform).
- **Decision variable:** production quantity, tested at 120 and 150 loaves per day, with the end-of-day discount held fixed at 50% to isolate its effect.
- **Simulation design:** 1,000 trials × 2 production-quantity scenarios = 2,000 simulated trading days, tracking daily profit, unsold waste, and a sell-out indicator as outputs.

## Tools Used

- Microsoft Excel Solver (Simplex LP, GRG Nonlinear engines)
- Excel STOCKHISTORY function for historical ASX price data
- Excel random-number simulation (Monte Carlo)
- draw.io for conceptual model diagramming

## Repository Structure

```
README.md
LICENSE
assignment-1/
  A1_Portfolio_Optimisation_Model.xlsx   — LP/ILP/NLP Solver models, sensitivity report
  A1_Portfolio_Optimisation_Report.pptx  — full report (25 slides)
  A1_Portfolio_Optimisation_Report.pdf   — PDF version for quick viewing
  LP_Conceptual_Model.drawio             — editable conceptual model diagram
assignment-2/
  A2_Monte_Carlo_Simulation_Model.xlsx   — simulation model and 2,000-trial results
  A2_Monte_Carlo_Simulation_Report.pptx  — full report
  A2_Monte_Carlo_Simulation_Report.pdf   — PDF version for quick viewing
assets/
  lp-conceptual-model-diagram.png
  lp-optimal-solution.png
  model-comparison-summary.png
```

## Author

Rafael Justin Rattu — Business Analytics, Deakin University
