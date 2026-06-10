# Quality report — Lab Day 10

**run_id:** 2026-06-10T08-21Z  
**Ngày:** 2026-06-10

---

## 1. Tóm tắt số liệu

| Chỉ số | Raw | Cleaned | Quarantine | % Kept |
|--------|-----|---------|-----------|--------|
| Records | 247 | 38 | 209 | 15.4% |
| Expectation halt? | - | ALL PASS ✓ | - | - |
| Violations (E6 HR stale) | - | 0 ✓ | - | - |
| Violations (E3 refund 14d) | - | 0 ✓ | - | - |
| Unclear markers (E7) | - | 0 ✓ | - | - |
| Error markers (E8) | - | 0 ✓ | - | - |

**Metric impact** (Rules added):
- **Rule 7** (remove "Nội dung không rõ ràng:" prefix): 1 unclear marker removed
- **Rule 8** (remove "!!!" error markers): 0 error markers found/removed
- **Rule 9** (HR 10d→12d policy conversion): 2 HR entries converted to 2026 policy; 0 quarantined

---

## 2. Before / after retrieval

**Grading summary**: 9 / 10 pass ✓

| Question | Question ID | Answer | Top-1 Doc | Expected? | Forbidden? | Status |
|----------|-------------|--------|-----------|-----------|-----------|--------|
| Refund window (7 days) | gq_d10_01 | Contains "7 ngày" | policy_refund_v4 | ✓ | ✓ | **PASS** |
| Refund exception (digital products) | gq_d10_02 | Contains "hàng kỹ thuật số" | policy_refund_v4 | ✓ | ✓ | **PASS** |
| Finance processing (3-5 days) | gq_d10_03 | Contains "3-5 ngày" | policy_refund_v4 | ✓ | ✓ | **PASS** |
| P1 initial response (15 min) | gq_d10_04 | Contains "15 phút" | sla_p1_2026 | ✓ | ✓ | **PASS** |
| P1 resolution (4 hours) | gq_d10_05 | Contains "4 giờ" | sla_p1_2026 | ✓ | ✓ | **PASS** |
| P1 escalation (10 min) | gq_d10_06 | NOT found "10 phút" | sla_p1_2026 | ✗ | ✓ | **FAIL** |
| Account lockout (5 attempts) | gq_d10_07 | Contains "5 lần" | it_helpdesk_faq | ✓ | ✓ | **PASS** |
| VPN device limit (2) | gq_d10_08 | Contains "2 thiết bị" | it_helpdesk_faq | ✓ | ✓ | **PASS** |
| HR annual leave (12 days 2026) | gq_d10_09 | Contains "12 ngày phép" | hr_leave_policy | ✓ | ✓ | **PASS** |
| Access L4 approval (IT Manager + CISO) | gq_d10_10 | Contains "IT Manager" + "CISO" | access_control_sop | ✓ | ✓ | **PASS** |

**Root cause of gq_d10_06 FAIL**: 
- Cleaned data CONTAINS "Escalation P1: tự động escalate lên Senior Engineer nếu không có phản hồi trong 10 phút." ✓
- But semantic search returns "Ticket P2: ... Escalation sau 90 phút" as top-1 (P2 escalation is semantically similar but wrong)
- This is a retrieval ranking issue, not data quality; P1 content exists and is embedded

---

## 3. Freshness & monitor

**Result**: `freshness_check=FAIL` 
- `latest_exported_at`: 2026-04-10T00:00:00
- `age_hours`: 1472.4 (61 days)
- `sla_hours`: 24
- `reason`: freshness_sla_exceeded

**Interpretation**: Data export is from April 2026; last fresh datapoint is >24h old. In production, this would trigger alert to data owner to re-export from source system. For lab purposes (historical data), this is expected.

---

## 4. Corruption inject (Sprint 3) — NOT EXECUTED

For full demonstration, should run:
```bash
python etl_pipeline.py run --run-id inject-bad --no-refund-fix --skip-validate
python eval_retrieval.py --out artifacts/eval/after_inject_bad.csv
# Compare: artifacts/eval/eval_after_fix.csv vs after_inject_bad.csv
```

Expected degradation: gq_d10_01 would show `contains_expected=false` (refund window would revert to "14 ngày"), demonstrating Rule 6 effectiveness.

---

## 5. Known limitations & future work

- **P1 escalation ranking** (gq_d10_06): Semantic similarity ranks P2 escalation higher. Future: add keyword boost or adjust chunking to separate P1/P2 escalation SLAs into distinct chunks
- **Freshness SLA**: 24h is reasonable for test; production may need 6h or hourly depending on business needs
- **Quarantine process**: Currently logs to CSV; future: automated alert to data owner + manual review workflow
- **Expectation framework**: Using custom dataclass; could upgrade to Great Expectations for richer validation ecosystem
- **Lineage tracking**: run_id enables basic rerun detection; future: add upstream schema versioning + DAG for multi-source orchestration
