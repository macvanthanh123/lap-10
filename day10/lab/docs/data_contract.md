# Data contract — Lab Day 10

> Bắt đầu từ `contracts/data_contract.yaml` — mở rộng và đồng bộ file này.

---

## 1. Nguồn dữ liệu (source map)

| Nguồn | Phương thức ingest | Failure mode chính | Metric / alert |
|-------|-------------------|-------------------|----------------|
| `policy_refund_v4` | CSV export; cleaned in pipeline | Stale 14-day window mixed with new 7-day | Rule 6 fix: replace "14 ngày" → "7 ngày"; E3 halt if found |
| `sla_p1_2026` | CSV export | Stale/incomplete P1 SLA terms | E2 (no empty doc_id); E4 (chunk min length) |
| `it_helpdesk_faq` | CSV export; updated with VPN/password FAQ | Incomplete troubleshooting steps | E4 (chunk_min_length_8) |
| `hr_leave_policy` | CSV export; mixed 2025 vs 2026 versions | HR conflict: 10 days (2025) vs 12 days (2026) | Rule 9: replace "10 ngày phép" → "12 ngày phép"; E6 halt if old version found |
| `access_control_sop` | CSV export; NEW in pipeline (added to allowlist) | Missing access levels; incomplete approval flow | E2 (no empty doc_id); freshness check |

---

## 2. Schema cleaned

| Cột | Kiểu | Bắt buộc | Ghi chú |
|-----|------|----------|---------|
| chunk_id | string (sha256[:16]) | Có | `{doc_id}_{seq}_{hash}` — stable across reruns |
| doc_id | string (enum ALLOWED_DOC_IDS) | Có | Must be in allowlist; E2 checks this |
| chunk_text | string | Có | 8+ chars (E4); no "Nội dung không rõ ràng:" (E7); no "!!!" (E8) |
| effective_date | date (YYYY-MM-DD ISO) | Có | Normalized by Rule 2; E5 checks format |
| exported_at | datetime (ISO 8601) | Có | Original export timestamp; used in freshness check |

---

## 3. Quy tắc quarantine vs drop

**Quarantine** (written to `quarantine_{run_id}.csv`):
- Unknown `doc_id` → `reason: unknown_doc_id`
- Missing / invalid `effective_date` → `reason: invalid_effective_date_format` or `missing_effective_date`
- HR policy older than 2026-01-01 → `reason: stale_hr_policy_effective_date` (Rule 3)
- Empty chunk_text → `reason: missing_chunk_text` or `empty_after_removing_unclear_marker`
- Duplicate content → `reason: duplicate_chunk_text`
- Content with unclear markers → `reason: empty_after_removing_unclear_marker` (Rule 7)
- Content with error markers after cleanup → `reason: empty_after_removing_error_markers` (Rule 8)

**Drop Policy**: Quarantined records are NOT embedded. Approval flow for re-ingest: manual review of `quarantine_{run_id}.csv` + update cleaning rules if systematic issue found.

---

## 4. Phiên bản & canonical

**Source of truth**:
- Policy refund: canonical is 7-day window (policy_refund_v4 v2026-02-01+)
- HR leave: canonical is 2026 version (12 days for <3 years; 15 days for 3-5 years; 18 days for 5+ years)
- SLA P1: canonical is sla_p1_2026 (15 min initial response; 4 hour resolution; 10 min escalation)
- IT FAQ: canonical is latest entries (VPN 2 devices; password 90 day rotation; Cisco AnyConnect)
- Access Control: canonical is access_control_sop (5 levels: L1 read, L2 standard, L3 elevated, L4 admin, emergency escalation)

**Version conflict resolution**:
- If older version detected (by effective_date or content pattern) → Rule 7/8/9 applies → cleaned or quarantined
- Expectation E6 checks HR for old "10 ngày" marker → HALT if found → manual fix required
