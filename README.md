# Executive Analytics Capstone — Customer Churn Prioritization (Task 05)

## Capstone Deliverables
- **Executive PDF:** `Customer_Churn_Executive_Capstone_Task05.pdf` (uploaded in this repository)
- **Dashboard Link:** https://colab.research.google.com/drive/1CnygBhIYq4eBVOm_ncdLujcXwM6RsUcF?usp=sharing
- **Presentation Recording:** https://drive.google.com/file/d/1XGT1tuhD_tBN9aAz_d4byzuImmiamueh/view?usp=drivesdk

## 1. Problem & Decision Context
Move from descriptive churn reporting to a transparent, explainable `0–100` churn-risk score and risk tiers (`Low Risk`, `Medium Risk`, `High Risk`) on a `15`-customer, `11`-column dataset so retention actions are prioritized without overstating certainty.

## 2. Five Decision-Material Insights
- **New & High-Friction (4 customers):** Average churn-risk score of `82.50` (max `90`), average tenure of `3.75` months, and average monthly charges of `$49.99`—early onboarding friction drives immediate churn exposure.
- **Support-Struggling (3 customers):** Average churn-risk score of `61.67` (max `75`), average tenure of `11.33` months, and average monthly charges of `$69.99`, alongside `5` sample customers with `4+` support tickets.
- **Loyal High-Value (5 customers):** Average churn-risk score of `18.00` (max `30`), average tenure of `35.60` months, and average monthly charges of `$135.99`—high-value, long-tenured accounts that should be protected rather than discounted heavily.
- **Risk Tier Prioritization (15 customers):** `6` High Risk, `5` Medium Risk, and `4` Low Risk customers, with `0` non-positive tenure/total-charge rows and `0` out-of-range scores, allowing focused outreach on the `6` highest-risk accounts.
- **Steady Core (3 customers):** Average churn-risk score of `36.67` (max `40`), average tenure of `18.33` months, and average monthly charges of `$59.99`—well-suited for longer contract terms and feature adoption.

## 3. Impact Ranges, Assumptions & Limitations
- **Directional Impact Ranges:** Early-tenure onboarding support could plausibly reduce near-term churn risk in **New & High-Friction** accounts by an estimated **15%–30%**, while priority ticket resolution could reduce friction-driven churn risk in **Support-Struggling** accounts by an estimated **10%–25%**. These figures are directional ranges, not guarantees.
- **Assumptions & Limitations:** Based on a small sample (`n = 15`) and a transparent rule-based score (tenure, support tickets, contract type, and top-quartile monthly charges) rather than a fitted machine-learning model or full production behavioral/billing logs. Small sample sizes mean percentages can shift noticeably with new records.

## 4. Problem-to-Action Recommendations
1. **New & High-Friction:** Launch structured `30/60/90`-day onboarding check-ins and proactive setup help.
2. **Support-Struggling:** Route accounts with repeated or `4+` support tickets to priority resolution and root-cause reviews.
3. **Steady Core:** Encourage longer contract commitments and targeted feature adoption.
4. **Loyal High-Value:** Deliver proactive account management and renewal touchpoints to safeguard high-revenue accounts.
5.
