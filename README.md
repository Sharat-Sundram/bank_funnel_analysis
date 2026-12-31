# Marketing & Lead Funnel Analysis (`bank-full.csv`)

## Executive Summary
- **Dataset:** 45,211 records, 17 columns, 0 missing values, semicolon (`;`) delimiter.
- **Overall Conversion Rate:** **11.70%** (5,289 conversions / 45,211 leads).
- **Scope Note:** Tracks **Lead -> Outreach -> Conversion** (no raw website Visitor stage); `duration` is treated strictly as a post-call engagement proxy.

## Key Funnel, Channel & Timing Insights
1. **Channel Quality:** **Cellular** converts at **14.92%** (4,369 wins) and **Telephone** at **13.42%**, whereas **Unknown** contact drops to **4.07%**.
2. **Follow-Up Drop-Off:** Conversion falls from **14.60%** (1st attempt) to **8.63%** (4–5 attempts) and **5.81%** (6+ attempts).
3. **Warm Re-Engagement:** Prior `success` leads convert at **64.73%** vs **9.16%** for `unknown` history.
4. **Seasonality & Age:** **Mar (51.99%)**, **Dec (46.73%)**, and **Sep (46.46%)** lead conversion, while **May** has high volume (13,766) with low conversion (6.72%). **65+ (42.61%)** and **18–25 (23.95%)** outperform **36–55 (~9.4%)**.

## Charts
![Bank Funnel Overview](reports/figures/bank_funnel_overview.png)
![Seasonality & Age Profile](reports/figures/bank_seasonality_profile.png)

## Recommended Actions
1. **Enforce Contact Capture & Validation:** Flag/block leads missing valid `cellular`/`telephone` numbers at intake.
2. **Cap Outbound Attempts:** Limit cold call caps to **3–4 attempts**, then rotate to nurture/SMS/email.
3. **Rebalance Campaign Timing & Cohorts:** Test targeted outreach around **Sep/Dec/Mar** windows and tailor messaging for **65+** and **18–25** segments.
4. **Add True Visitor Attribution:** Connect CRM outcomes with UTM/landing-page events in the next iteration.