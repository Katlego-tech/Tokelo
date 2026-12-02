# Delivery and maintenance metrics

Written by `scripts/realm/realm dora --write`, which the realm-scheduled workflow runs on the first
of each month. DORA's four keys come from the release records and the incidents; churn and the
kinds of work from git. A rising share of corrective work is the early warning.

## 2026-11

| Measure | Value | How |
|---|---|---|
| Deployment frequency | 0 promotion(s) | promotions in the release records |
| Lead time for changes | no changes shipped | each shipped commit's time to its promotion |
| Change failure rate | no promotions | promotions rolled back, or named by an incident |
| Time to restore | no incidents closed | incidents' Opened to Closed |
| 14-day churn | 1.7% (47 of 2818 lines) | lines deleted within 14 days of being added |
| Maintenance | other 3 · corrective 1 | commit types (DESIGN.md §7.8) |
