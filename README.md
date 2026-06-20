# Mobile Game A/B Testing & User Retention Analysis

This project helps mobile game studios **stop guessing what feature changes work** by using data and statistics to prove whether moving an in-game block feature helps or hurts player loyalty.

---

## 🔄 The Simple 3-Step Workflow

1. **Split the Traffic:** We analyzed a real-world dataset of **90,189 active players** split evenly into two balanced groups:
   * **Gate 30 (Control Group):** Players who hit the game block at level 30.
   * **Gate 40 (Treatment Group):** Players who hit the game block later at level 40.
2. **Run the Statistical Test:** We ran a scientific calculation (*Chi-Square Test*) to see if players kept coming back to the app. While short-term engagement (1-day) remained similar, long-term engagement (7-day retention) dropped significantly for the Gate 40 group with a definitive mathematical probability score (**p-value of 0.0016**).
3. **Take Action:** Because our rule threshold is set to a strict 0.05 margin to avoid random luck, the system automatically flagged this drop as a major risk and delivered the final business strategy decision.

---

## 📊 Strategic Experimentation & Launch Actions

The system automatically converts complex statistical metrics directly into safe, data-backed product choices to protect revenue:

| Experiment Outcome | Math Finding | System Decision | Business Execution Strategy |
| :--- | :--- | :---: | :--- |
| **Significant Improvement** | Probability score < 0.05 & New Design Wins | 🟢 **Launch Globally** | Permanently deploy the update across the entire app to capture extra revenue. |
| **No Meaningful Shift** | Probability score ≥ 0.05 (Random Noise) | 🔵 **Maintain Original** | Keep the current system. Save engineer hours by avoiding unnecessary codebase changes. |
| **Significant Drop-Off** | Probability score < 0.05 & New Design Loses | 🔴 **Reject Change** | **REJECT LEVEL 40 GATE!** Revert the app back to Level 30 immediately to protect user retention. |

> **Final Project Verdict:** **🔴 REJECT CHANGE!** Moving the in-game blocker to level 40 caused a mathematically proven drop in long-term customer loyalty.

---

## 💼 Why This Matters
Instead of launching a major product update based on a manager's personal preference or hunch, this project gives a company undeniable mathematical proof. It successfully **saved the application from a design update that would have permanently damaged user retention and lowered long-term profit margins.**
