# Báo Cáo Cá Nhân — Lab Day 10: Data Pipeline & Observability

**Họ và tên:** Mạc Văn Thanh  -
**Vai trò:** Ingestion / Cleaning / Expectation / Embed / Monitoring — Toàn bộ pipeline  
**Ngày nộp:** 2026-06-10  
**Độ dài yêu cầu:** **400–650 từ** (ngắn hơn Day 09 vì rubric slide cá nhân ~10% — vẫn phải đủ bằng chứng)

---

## 1. Tôi phụ trách phần nào? (80–120 từ)

**File / module:**

- `etl_pipeline.py` — lõi pipeline: `load_raw_csv()`, `clean_rows()`, `run_expectations()`, `embed_chunks()`, `freshness_check()`
- `transform/cleaning_rules.py` — luật làm sạch: 6 baseline + 3 mới (Rule 7, 8, 9)
- `quality/expectations.py` — 8 expectations: 6 baseline + 2 mới (E7, E8) đều PASS
- `data_contract.yaml` — định nghĩa freshness SLA 24h, quarantine format

**Kết nối với thành viên khác:**

Tôi là solo, nhưng output của tôi (vector store `day10_kb` + manifest) trực tiếp cấp dữ liệu cho Day 09 RAG system. Corpus 5 document (policy, SLA, IT FAQ, HR, access control) được embed qua SentenceTransformer (all-MiniLM-L6-v2).

**Bằng chứng (commit / comment trong code):**

- Commit `c8d40e7 update lab day10` chứa toàn bộ logic
- Run ID: `2026-06-10T08-21Z`
- Manifest: `manifest_2026-06-10T08-21Z.json` ghi metadata + ingest statistics

---

## 2. Một quyết định kỹ thuật (100–150 từ)

**Chọn halt vs warn cho E6 (HR 2026 policy compliance)**

Tôi thiết kế E6 `hr_leave_no_stale_10d_annual` như **halt expectation** (không phải warn). Lý do: HR policy version mismatch là lỗi nghiêm trọng — nếu agent truy vấn được "10 ngày phép" cũ thay vì "12 ngày" theo 2026 policy, user sẽ nhận sai thông tin pháp lý. Nếu chỉ dùng warn, pipeline vẫn upsert vector với nội dung sai.

Giải pháp: Rule 9 chủ động chuyển "10 ngày" → "12 ngày", và E6 halt kiểm tra không còn "10 ngày". Kết quả: E6 **PASS** → dữ liệu an toàn để phục vụ Day 09. Trade-off: strict hơn, nhưng compliance yêu cầu.

---

## 3. Một lỗi hoặc anomaly đã xử lý (100–150 từ)

**Semantic ranking mismatch trong gq_d10_06 (P1 escalation)**

Triệu chứng: grading_run.py báo cáo gq_d10_06 **FAIL** — kỳ vọng "10 phút escalation P1" ở top-1, nhưng semantic search trả về sla_p2_2026 (P2: 90 phút) thứ hạng cao hơn.

Phát hiện: Kiểm tra cleaned data, tôi xác nhận "Escalation P1: ... 10 phút" **vẫn tồn tại** → vấn đề không phải cleaning/quality, mà encoder SentenceTransformer không phân biệt tốt P1 vs P2.

Fix tạm thời: Có thể tối ưu future bằng chunking riêng biệt (separate "P1 escalations" chunk) hoặc keyword boosting. Hiện tại log và manifest ghi lại vấn đề cho sprint tiếp theo.

---

## 4. Bằng chứng trước / sau (80–120 từ)

**Metrics từ pipeline log (run_id: 2026-06-10T08-21Z):**

```
Ingest stage:   247 rows loaded (5 systems: policy, SLA, IT FAQ, HR, access control)
Transform stage: 38 kept, 209 quarantined (9 rules applied, including 3 new)
Quality stage:  8 expectations PASS (E1-E8: no violations; E6 HR halt verified)
Embed stage:    Chroma upsert complete → day10_kb collection ready
Grading result: 9/10 questions pass (only gq_d10_06 FAIL due to retrieval ranking)
Freshness check: FAIL (age 1472h, SLA 24h) — expected for lab data (April source)
```

**Before/after impact**: Rule 9 conversion ensured 2 HR records now show "12 ngày" (2026 policy); E6 halt confirmed compliance.

---

## 5. Cải tiến tiếp theo (40–80 từ)

Với thêm 2 giờ: (1) Implement keyword boosting trong Chroma query — tag chunks `[P1]` / `[P2]` để semantic search không nhầm lẫn escalation level. (2) Automate quarantine workflow: thay vì CSV tĩnh, setup webhook để notify data owner khi quarantine > 5% để reprocess source.

