# HK Shell Screening Agent — Delivery Report

_Generated: 2026-05-06 15:44 local time_

## 1. What Is Now Runnable

The project now has a reproducible local pipeline for the current DD refresh layer:

```bash
python3 scripts/run_delivery_pipeline.py
```

The pipeline runs the deterministic shortlist refresh, HKEX listing-status verification, priority HKEX document parsing, DD evidence backfill, top-3 body-level DD assessment, and this delivery report generation.

## 2. Current Data Coverage

- Initial screening rows: **3146**
- Candidate DD scaffold rows: **1063**
- Top15 DD queue rows: **15**
- Top10 DD shortlist rows: **10**
- Reserve pool rows: **5**
- HKEX listing-status verification rows: **3146**; counts: `{'active': 3038, 'not_found': 20, 'inactive_or_delisted': 88}`
- Source evidence rows: **479**
- Body-level HKEX evidence rows: **91**

## 3. Current Top10 DD Shortlist

1. **00831.HK 利亚零售** — score `100.0`, listing `active`, body docs `5`, body evidence rows `16`.
2. **00573.HK 稻香控股** — score `94.36`, listing `active`, body docs `3`, body evidence rows `11`.
3. **00518.HK 同得仕（集团）** — score `90.86`, listing `active`, body docs `3`, body evidence rows `11`.
4. **01749.HK 杉杉品牌** — score `80.92`, listing `active`, body docs `4`, body evidence rows `16`.
5. **00256.HK 冠城钟表珠宝** — score `77.79`, listing `active`, body docs `3`, body evidence rows `10`.
6. **02619.HK 香江电器** — score `77.05`, listing `active`, body docs `3`, body evidence rows `8`.
7. **00759.HK CEC INT'L HOLD** — score `76.64`, listing `active`, body docs `3`, body evidence rows `12`.
8. **00125.HK 新兴光学** — score `76.56`, listing `active`, body docs `5`, body evidence rows `15`.
9. **08136.HK 英马斯集团** — score `75.55`, listing `active`, body docs `2`, body evidence rows `8`.
10. **00919.HK 现代健康科技** — score `74.34`, listing `active`, body docs `2`, body evidence rows `6`.

## 4. Top3 Practical Recommendation

- **00831.HK 利亚零售**: `keep_first_line` — supported `3`, risk/gating `2`, pending `1`.
- **00573.HK 稻香控股**: `second_line_operating_platform_review` — supported `2`, risk/gating `3`, pending `1`.
- **00518.HK 同得仕（集团）**: `third_line_or_reserve_due_to_operating/debt_perimeter` — supported `2`, risk/gating `4`, pending `0`.

Practical readout: **00831.HK remains the first-line candidate**. 00573.HK and 00518.HK remain useful comparables / backups, but they are more operating-heavy and require more carve-out/perimeter work.

## 5. Files That Matter

Core outputs:
- `outputs/reports/tuntun_hk_delivery_report.md` — this file
- `outputs/reports/tuntun_hk_restructuring_screening_report.md` — integrated report
- `outputs/reports/tuntun_hk_top3_dd_assessment.md` — top3 body-level DD readout
- `data/processed/dd_shortlist_top10.csv` — current top10
- `data/processed/dd_body_evidence_summary_top10.csv` — top10 body evidence summary
- `data/processed/top3_dd_assessment_summary.csv` and `top3_dd_assessment_details.csv` — top3 assessment tables
- `data/evidence/source_evidence_table.csv` — source evidence table

Core scripts:
- `scripts/run_delivery_pipeline.py` — one-command pipeline
- `scripts/build_dd_shortlists.py`
- `scripts/verify_hkex_listing_status.py`
- `scripts/fetch_priority_documents.py`
- `scripts/update_dd_with_body_evidence.py`
- `scripts/build_top3_dd_assessment.py`
- `scripts/generate_delivery_report.py`

## 6. Boundary / Do Not Overstate

This is now a runnable DD-priority workflow and a usable report pack. It is **not** a final legal, accounting, or investment recommendation. The next valuable human-review step is narrow: manually verify 00831.HK franchise/licence continuity, shareholder/control path, and connected-transaction perimeter in the original PDFs.
