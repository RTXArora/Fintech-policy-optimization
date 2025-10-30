# Policy Optimization for Financial Decision-Making

This repository contains the code and analysis for the project, which aims to build an intelligent system for loan approval to maximize financial return.

---

## Business Problem

The goal is to move beyond simple default *prediction* and develop a loan approval *policy* that maximizes profit. This project compares a traditional supervised learning model (which optimizes for risk) against an offline reinforcement learning agent (which optimizes for financial return).

---

## 🔑 Key Findings

The final analysis showed that the profit-driven Reinforcement Learning (CQL) agent was a vastly superior business policy, capturing **$4.34B** in profit. The risk-averse Supervised (XGBoost) model was overly conservative, approving only 34% of loans and capturing just **$1.95B**.

| Policy / Model | Loans Approved | **Total Financial Return (Policy Value)** |
| :--- | :---: | :---: |
| **Historical (Approve All)** | 35,217 (100.0%) | **$4.59B** |
| **Offline RL (CQL)** | 33,462 (95.0%) | **$4.34B** |
| **Supervised (XGBoost)** | 12,010 (34.1%) | **$1.95B** |

The supervised model failed by optimizing for a *proxy* (F1-score), while the RL model succeeded by optimizing for the *true business goal* (net profit).

---

## 🚀 How to Run

Follow these steps to reproduce the findings:

**1. Set up the Environment**

Clone the repository and create a virtual environment:
```bash
git clone https://github.com/RTXArora/Fintech-policy-optimization.git
cd fintech-policy-optimization
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

**2. Install Dependencies**

Install all required libraries using the requirements.txt file:

```bash
pip install -r requirements.txt
```

**3. Run the Notebook**

Launch Jupyter and run the notebook from top to bottom.
```bash

jupyter notebook fintech-policy-optimization.ipynb
The notebook contains all steps:

Task 1: EDA and Preprocessing

Task 2: Model 1 (MLP and XGBoost)

Task 3: Model 2 (Offline RL - CQL)

Task 4: Policy Evaluation and Final Comparison
```

### 3. ✍️ Final Report (PDF)

This is the detailed 2-3 page document that answers **Task 4**.

1.  **Open** Google Docs or Microsoft Word.
2.  **Copy and paste** the full analysis I helped you write (the one from **11:06 AM**).
3.  **Structure it** using the four headings from the prompt:
    * **1. Present Your Results** (Include the final table)
    * **2. Explain the Difference in Metrics** (Explain AUC/F1 vs. Policy Value)
    * **3. Compare the Policies** (Explain *why* XGBoost was too conservative and *why* CQL approved risky-but-profitable loans. Include the `disagreements` analysis).
    * **4. Propose Future Steps** (Talk about the "Accepted" data bias, refining the reward model, and the idea of an A/B test/RCT).
4.  **Review** it to make sure it's clear and concise (2-3 pages is the goal).
5.  **Export** it as a **PDF**.

That's it. You have all three deliverables ready to go. This is a very strong and comp
