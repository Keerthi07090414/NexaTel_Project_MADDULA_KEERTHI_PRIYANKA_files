
# NexaTel Data Quality Report

**Prepared by:** Maddula Keerthi Priyanka  |  **Snapshot date:** 31 Mar 2026  |  **Scope:** all 24 source tables, 756,952 raw rows

## 1. Summary
5 of the 23 data tables had quality problems (billing, customers, payments, subscriptions, usage_data); the other 18 passed every check. Of the 20 issues in the provider's log, our independent checks matched 11 exactly and 8 to within 3%, and one needs a judgement call (see Limitations). Row counts of all tables match the brief.

## 2. What we found and what we did
| Table | Issue | Rows | Treatment |
|---|---|---:|---|
| customers | duplicate customers | 76 | dropped (exact copies) |
| customers | impossible age | 38 | recomputed from date of birth |
| customers | misspelled / wrongly capitalised city | 941 | replaced by official name |
| customers | mixed date format | 383 | converted to real dates |
| customers | invalid phone / email / PIN | 228 / 286 / 191 | nulled and flagged |
| customers | missing income / email / address | 954 / 745 / 380 | left blank, income flagged |
| billing | duplicate invoices | 344 | dropped |
| billing | incorrect GST | 1150 | recomputed from total |
| billing | negative invoice totals (Rs.335,191 in total) | 229 | sign corrected |
| billing | future billing dates | 232 | rebuilt from due date |
| payments | duplicate payments | 276 | dropped |
| payments | payments for non-existent invoices (Rs.254,139) | 184 | quarantined |
| subscriptions | invalid status | 102 | derived from end date |
| subscriptions | null plan_id | 41 | recovered where safe |
| usage_data | data usage above 1,000 GB/month | 149 | nulled, original kept |

## 3. Why it matters for the churn analysis
- **Customer count and churn rate.** After removing duplicates there are 19,000 customers. Churned share is 18.45% (it would have read 18.43% on the raw file).
- **Revenue.** Negative invoices would have understated billed revenue by roughly Rs.670,381; wrong GST and duplicates would have distorted totals further.
- **Usage.** Average monthly data use is 27.1 GB after cleaning, against 40.2 GB with the extreme values, so unfixed outliers would have inflated it by about 48%.
- **Service quality.** 44.3% of complaints are Unresolved and 42.4% of support tickets are not resolved. These are real findings, not data errors, and feed directly into Phase 2.

## 4. Limitations
- **Usage outliers:** the 1,000 GB rule catches 149 of the 171 outliers in the provider's log. The other 22 sit in a believable range, cannot be told apart from genuine heavy users, and are kept.
- **Short window:** usage, voice, SMS and network data cover only 3 months (Jan 2026 to Mar 2026).
- **Blank fields:** 950 customers (after removing duplicates) have no income recorded, and 3 subscriptions still have no plan_id.
- **Assumptions:** 17 documented assumptions are in `cleaned/assumptions_log.csv`.

## 5. Result
All 17 automated validation tests pass. Cleaned data (756,052 rows) is saved in `cleaned/`, ready for Phase 2.
