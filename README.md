# Project Overview

This project analyzes 1,500 digital transactions for Zephyr Bank, a UK-based fintech neobank serving over 20,000 active customers entirely through mobile app, web, and automated payment rails. The dataset spans the H1 2026 review window (January–May 2026) and covers three interlinked dimensions - customers, transaction types, and merchant categories, feeding a single fact table of transaction-level detail.

The brief was written from the perspective of a data analyst embedded in the Risk and Product team, tasked with monitoring transaction health: friction, fraud exposure, and revenue leakage. Stakeholders across Risk, Product, Finance, and Compliance each needed a different lens on the same underlying data.

The final deliverable is a five-page interactive Power BI report; an executive summary page followed by four analytical deep-dives built to surface patterns that a simple summary table would never reveal.

---

# Why This Project Matters
Of £1.90M attempted in transaction value, only a fraction reaches completed status. Four customer accounts account for every single fraud flag in the dataset. And one channel is behaving in a way no legitimate payment system should.

This is not a report about declining numbers on a chart. It is a diagnostic that sits at the intersection of three teams who each see only part of the problem:

- 🚨 Risk sees fraud flags but not which four accounts are driving all of them
- 💰 Finance sees fee revenue but not where it is leaking through silent waivers
- 📲 Product sees failed transactions but not that an entire channel is mathematically incapable of producing a normal outcome

Because in digital banking, a 35% decline rate isn't a metric. It's a customer experience failure happening in real time, five months in a row.

---

## Business Questions
1. How has total transaction value trended month-on-month through H1 2026?
2. Are Declined or fraud-flagged transactions clustering in specific weeks, months, or times of day?
3. Which customer segments drive the highest transaction volumes and values?
4. Do unverified (non-KYC) customers show disproportionate Declined or fraud rates?
5. Which UK regions generate the most activity, and where is fraud concentrated?
6. Which individual customers are generating outsized risk or fee revenue?
7. Which transaction types have the highest failure (Declined + Reversed) rates?
8. Which merchant categories attract the most fraud flags, and does the assigned risk rating match actual outcomes?
9. How do international transactions compare to domestic in value, fees, and risk?
10. Which device type is associated with the most failed or fraudulent transactions?
11. What is total fee revenue for H1 2026, and are international fees being consistently applied?
12. Which channel has the worst Declined rate, and is there a systemic pattern behind it?

---

## Dataset Summary
- Source: Onyx Data Challenge June 2026
- Organisation: Zephyr Bank - UK Digital Neobank
- Role Context: Data Analyst, Risk & Product team
- Year covered: January 2026 - May 2026 (H1 2026)
  
---

## Tools and Technologies

| **Tool/Technique** | **Usage** |
|---------------|-------------|
| **PowerBI desktop** | Dashboard design|
| **DAX - Data analysis expression** |Fraud rate, decline rate, fee revenue, risk alignment flagging, disproportionality scoring, H2 fee projection, Date table |
| **Power Query** | Data cleaning, Data transformation |
| **Data Modelling** | Star schema connecting customers, transaction types, and merchant categories to a central transaction fact table |

---

## Key Insights
- Of £1.90M attempted, only a small fraction reaches completed status; 35% Declined, 25% Reversed, and 25% Pending. This pattern holds steady across all five months of H1 2026, with no single month standing out as an anomaly. That consistency is the most important fact in the entire report: this is not a one-off spike, it is the system's baseline behavior.
- Four customer accounts: Rajan Mehta, Charlotte Lewis, Daniel Okafor, and Mohammed Al-Hassan generated every single fraud flag in the dataset. Rajan Mehta alone accounts for £1,124,545 across 71 transactions with a 100% fraud flag rate, despite being a KYC-verified Premium customer. KYC verification is clearly not functioning as the risk control it is assumed to be.
- Device type and transaction status are perfectly correlated in a way no real payment system produces. IOS transactions resolve only as Completed or Declined. Android transactions are 100% Pending. Web transactions are 100% Reversed. This is not customer behavior, it is the signature of a routing bug or data pipeline defect, and it needs to be treated as a Product engineering incident, not a fraud or risk finding.
- Fuel (31%) and Online Retail (31%) carry the highest actual fraud rates but are both flagged Low and Medium risk in the bank's existing taxonomy. Meanwhile, Crypto Exchange flagged High risk has only a 10% fraud rate. The bank's risk categorization is actively misdirecting monitoring resources toward the wrong merchant categories.
- Premium customers hold 63% of total value share, yet the KYC fraud paradox shows verified customers at a higher fraud association than unverified ones (25% vs 0%). This inverts the standard assumption that KYC verification reduces risk exposure, and it specifically traces back to the same four flagged accounts.
-No fee waivers were detected across 150 international transactions, with 100% fee consistency meaning the international fee revenue stream is clean. The leakage risk in this dataset is not coming from missed fees; it is coming entirely from the completion failure and fraud concentration described above.

---

## Key takeaways
- This is a systemic pipeline failure, not a fraud story with side issues. A 35% decline rate sustained across five consecutive months points to infrastructure or process failure, not customer behavior.
- Fraud exposure is not distributed. It is concentrated in four named accounts, reframing it as a "monitor everyone more closely" problem into a "investigate these four people immediately" problem.
- The device-status correlation is the most urgent finding in the entire report. A perfect 100% pattern by device type is not a risk signal but an evidence that the data itself may be malformed at the point of capture or routing, which puts every other finding in this report at risk of being built on flawed inputs.
- The existing risk taxonomy is misaligned with reality. Categories flagged High risk are underperforming on actual fraud, while Low-risk categories like Fuel are the biggest contributors. Continuing to monitor by the current taxonomy means watching the wrong things.
- KYC verification status is not currently predicting fraud outcomes the way it is designed to. The paradox where verified customers show higher fraud association than unverified ones suggests either a process gap in how verification is applied, or that the four flagged accounts passed KYC despite being fraudulent.
Fee revenue itself is healthy and consistent; the H1 finding is not about lost income, it's about lost trust in transaction completion. That distinction matters for how Finance should prioritize this report's findings relative to Risk and Product's.

---

## Strategic Recommendations
- Freeze the four flagged accounts immediately. Rajan Mehta, Charlotte Lewis, Daniel Okafor, and Mohammed Al-Hassan represent a combined £1.19M in fraud-associated exposure. All four are KYC-verified, which means reinstatement should require formal re-verification, not automatic restoration.
- Escalate the device-status correlation as a Product engineering incident. A 100% Pending rate on Android and 100% Reversed rate on Web is not a pattern that should exist in any functioning payment system. This needs root-cause investigation into routing logic before any further risk or fraud conclusions are drawn from device-level data.
- Recalibrate the merchant risk taxonomy using observed fraud data, not assumed category risk. Elevate Fuel and Online Retail to High risk. Reassess Crypto Exchange downward. Realign monitoring thresholds and staff attention to match where fraud is actually occurring.
- Audit the KYC verification process for the four flagged accounts specifically. If verified customers can reach 100% fraud flag rates, either the verification standard needs strengthening or there is a process failure allowing fraudulent actors to pass through it.
- Investigate the £1.90M-to-completed-value gap as a customer experience priority, not solely a risk one. A 35% decline rate sustained for five months is actively damaging customer trust and retention, independent of any fraud findings.
- Maintain the current international fee structure. It is functioning correctly with no waivers detected. Resources should be redirected toward the completion failure and fraud concentration rather than the fee pipeline, which this analysis confirms is healthy.

---

## Documentation  

[**View pbix, pdf snapshot excel and docs file**](https://drive.google.com/drive/folders/1YrClNDBD5KaY-baX-HrTeIA9ZY0ukKuA?usp=drive_link)

---

## Dashboard Visualization

[**View the dashboard screenshot here**](https://drive.google.com/file/d/1sXDNBpWGt_Y0U7k8cpQ7tmK5wLMPOxHq/view?usp=drive_link)

---
## 🤝 Connect & Feedback
If you found this project useful or have suggestions, feel free to:

- ⭐ Star this repository
- 🐛 Open an issue for feedback or questions
- 🔗 Connect on LinkedIn — [Opeyemi Ayodeji](https://www.linkedin.com/in/opeyemi-ayodeji-86a696b0/)
