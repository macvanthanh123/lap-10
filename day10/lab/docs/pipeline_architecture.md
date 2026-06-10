# Kiến trúc pipeline — Lab Day 10

**Nhóm:** AI in Action (Day 10)  
**Cập nhật:** 2026-06-10

---

## 1. Sơ đồ luồng

```
5 hệ thống nguồn → policy_export_dirty.csv (247 records)
                          ↓
                    [INGEST] load_raw_csv()
                          ↓
                    [CLEAN] clean_rows()
           - Rule 1-6: baseline (doc_id allowlist, date norm, HR stale, duplicates, refund fix)
           - Rule 7-9: NEW (remove unclear markers, error markers, HR 10d→12d)
                    ↓
           38 cleaned records | 209 quarantined
                    ↓
                  [VALIDATE] run_expectations()
           - 6 baseline expectations + 2 NEW (no_unclear_markers, no_error_markers)
           - All 8 expectations PASS
                    ↓
                  [EMBED] cmd_embed_internal()
           - SentenceTransformer: all-MiniLM-L6-v2
           - Chroma collection: day10_kb
           - Idempotent upsert by chunk_id; prune stale vectors
                    ↓
                  [MANIFEST] write manifest with run_id, timestamps
                    ↓
                  [FRESHNESS] check_manifest_freshness() - SLA 24h
```

---

## 2. Ranh giới trách nhiệm

| Thành phần | Input | Output | Owner |
|------------|-------|--------|-------|
| Ingest | policy_export_dirty.csv (247 rows) | Loaded dict[] | Ingestion Owner |
| Transform | raw rows + ALLOWED_DOC_IDS | cleaned_38.csv, quarantine_209.csv | Cleaning Owner |
| Quality | cleaned rows | 8 expectations (all PASS) | Quality Owner |
| Embed | cleaned_38.csv | Chroma collection (day10_kb) | Embed Owner |
| Monitor | manifest.json | Freshness status (PASS/WARN/FAIL) | Monitoring Owner |

---

## 3. Idempotency & rerun

**Upsert Strategy**: `chunk_id` (hash of `doc_id | chunk_text | seq`)
- Rerun pipeline twice: same `chunk_id` → upsert (no duplicate vectors)
- Prune: vectors with ids not in current cleaned set are deleted before upsert
- Result: index = snapshot of latest successful run

**Manifest**: each run has unique `run_id` (timestamp-based ISO 8601)
- Enables: lineage tracking, rollback decision, audit trail

---

## 4. Liên hệ Day 09

Day 10 pipeline refreshes the knowledge base for Day 09's RAG + multi-agent:
- **Cùng corpus**: `data/docs/` (5 reference documents)
- **Cùng vector store**: Chroma `day10_kb` collection
- **Kích hoạt refresh**: Run pipeline → upsert → Day 09 agent queries latest vectors

---

## 5. Rủi ro đã biết

- **Risk**: Stale 14-day refund window → fixed by Rule 6
- **Risk**: Old HR 2025 policy (10 days) mixed with 2026 (12 days) → fixed by Rule 9
- **Risk**: Low-quality content with "Nội dung không rõ ràng:" marker → detected + cleaned by Rule 7
- **Risk**: Error markers "!!!" in data → detected by E8, cleaned by Rule 8
- **Risk**: Unknown doc_ids in export → quarantined by baseline rule; doc_id allowlist kept in sync with data_contract.yaml
