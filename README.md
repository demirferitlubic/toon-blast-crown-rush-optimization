# Toon Blast — Crown Rush Optimization Case Study

**Independent Product Management Case Study | October 2026**

An independent product analysis exploring player engagement, monetization trade-offs, and experimentation opportunities within Toon Blast's Crown Rush mechanic.

## Project Overview

Crown Rush rewards consecutive level victories with increasingly powerful starting boosters. However, losing a level resets the accumulated advantages, potentially discouraging players from continuing.

This case study investigates whether a limited post-failure recovery feature, **Comeback Assist**, could improve retry behavior without negatively affecting monetization or gameplay balance.

## What This Project Covers

- **Gameplay Analysis:** Evaluation of Crown Rush mechanics, player motivation, and loss aversion.
- **Product Design:** Proposal of Comeback Assist and comparison with alternative solutions.
- **Opportunity Sizing:** Estimation of potential player reach and game-wide impact using hypothetical scenarios.
- **Monetization Analysis:** Assessment of booster consumption, extra-move purchases, and possible revenue cannibalization.
- **A/B Testing:** Triggered-randomization experiment design, KPI selection, and statistical power analysis.
- **Product Prioritization:** Definition of rollout criteria and conditions under which the feature should be deprioritized.

## Key Recommendation

The illustrative opportunity-sizing analysis suggests that Comeback Assist may have limited game-wide impact under the assumed eligibility and behavioral improvement rates.

Therefore, the feature should not be prioritized without first validating the affected player population and expected business value.

The goal of this project is to demonstrate a data-informed product decision-making process, rather than recommend a feature regardless of its economic value.

**Key numbers (hypothetical assumptions, not Toon Blast data):**

- With 5% of weekly players eligible and a +5 pp retry improvement, Comeback Assist adds about 0.025 pp of Day-7 returns across weekly players, half of the illustrative 0.05 pp prioritization threshold.
- It would meet the threshold only with about 10% of weekly players eligible at +5 pp, or with a +10 pp improvement at 5% eligibility.
- The A/B test needs about 3,100 (+5 pp) to 8,500 (+3 pp) randomized players.

## Methodology

Independent gameplay observation, product hypothesis development, hypothetical scenario modeling, experiment design, and statistical power analysis.

All sizing, revenue and sample-size numbers in the case study are reproduced in `Crown_Rush_Sizing_and_Power.ipynb`.

## Repository Contents

- `Toon_Blast_Crown_Rush_Case_Study.pdf` — Full case study
- `Crown_Rush_Sizing_and_Power.ipynb` — Python notebook that reproduces the opportunity sizing, revenue sensitivity, sample sizes and prioritization screen
- `requirements.txt` — Python packages used by the notebook

**Disclaimer:** This project is independent and is not affiliated with or endorsed by Peak. No internal company data was used, and no live experiment was conducted.
