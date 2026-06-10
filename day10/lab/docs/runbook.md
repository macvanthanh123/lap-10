# Runbook — Lab Day 10 (incident tối giản)

---

## Symptom

Agent / user sees outdated information:
- Refund window shows “14 ngày làm việc” instead of current “7 ngày”
- HR leave policy shows “10 ngày phép” (2025) instead of “12 ngày phép” (2026)
- Unclear or corrupted content (“Nội dung không rõ ràng:” prefix or “!!!” markers) appears in retrieval results
- Vector search returns no results or wrong doc source

---

## Detection

| Metric | Alert | Check |
|--------|-------|-------|
| freshness_check | FAIL if `latest_exported_at` older than SLA (24h) | `artifacts/manifests/manifest_{run_id}.json` |
| expectation_fail | HALT at pipeline run; `hit_forbidden` in eval | `artifacts/logs/run_{run_id}.log` |
| eval score drops | Compare `artifacts/eval/before_fix.csv` vs `after_fix.csv` | `contains_expected` or `hits_forbidden` columns |
| incorrect top-1 doc | `gq_d10_XX` questions return wrong doc_id | `artifacts/eval/grading_run.jsonl` |

---

## Diagnosis

| Bước | Việc làm | Kết quả mong đợi |
|------|----------|------------------|
| 1 | Kiểm tra `artifacts/manifests/manifest_latest.json` | `run_id`, `raw_records`, `cleaned_records`, `latest_exported_at` |
| 2 | Mở `artifacts/quarantine/quarantine_{run_id}.csv` | See which doc_ids or dates failed; `reason` column shows failure mode |
| 3 | Chạy `python eval_retrieval.py --out test_eval.csv` | Compare `contains_expected` (must be true) and `hits_forbidden` (must be false) |
| 4 | Chạy `python grading_run.py --out test_grading.jsonl` | All `gq_d10_01` to `gq_d10_10` must have `contains_expected=true`, `hits_forbidden=false` |
| 5 | Kiểm tra raw CSV vs ALLOWED_DOC_IDS | New doc_id added? Update `transform/cleaning_rules.py` |
| 6 | Kiểm tra refund/HR content | Stale markers? Run with `--no-refund-fix` then look at quarantine to confirm issue |

---

## Mitigation

1. **If stale refund/HR policy detected**:
   - Rule 6 / Rule 9 should auto-fix in next pipeline run
   - Manual: Edit `policy_export_dirty.csv` or source system → export fresh → rerun pipeline
   - Verify: Check `artifacts/eval/after_fix_eval.csv` → `contains_expected` improves

2. **If unknown doc_id in CSV**:
   - Add to `ALLOWED_DOC_IDS` in `transform/cleaning_rules.py` if valid source
   - Rerun pipeline
   - Or quarantine + manual review if legacy/invalid source

3. **If low-quality markers detected**:
   - Expectation E7/E8 warn (not halt) but Rule 7/8 clean automatically
   - Verify cleaning by checking `artifacts/cleaned/cleaned_{run_id}.csv` for no markers

4. **If freshness FAIL**:
   - Check if source system exports are delayed
   - Update SLA in `.env` (`FRESHNESS_SLA_HOURS`) if needed
   - Or manually update `exported_at` if backfill needed

5. **Rollback vector index** (if needed):
   - Delete `chroma_db/` directory (or backup to date-stamped folder)
   - Rerun `python etl_pipeline.py run` with older cleaned CSV
   - Vector collection auto-recreates with previous run's data

---

## Prevention

1. **Add / update expectations** if new failure mode detected (Rule/Expectation sprint velocity review)
2. **Sync data_contract.yaml** whenever new doc_id or source system added
3. **Monitor eval scores** before/after pushes to track regression
4. **Set up alert**: If `freshness_check WARN` for 2 consecutive runs → escalate to data owner
5. **Document source system mapping** in data_contract.md when onboarding new export

---

## Escalation

- **Data quality issue**: → Cleaning Owner (update rules)
- **Source system delay**: → Ingestion Owner (check export frequency)
- **Schema/contract mismatch**: → Monitoring Owner (sync YAML and allowlist)
- **Agent still returns wrong answer**: → Day 09 team (check retrieval context / prompt tuning)
