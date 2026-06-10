# Day 10 Lab — Quick Start Guide

## Setup (one time)
```bash
cd lab
python -m pip install python-dotenv pyyaml chromadb sentence-transformers --user
cp .env.example .env  # or use defaults
```

## Run Full Pipeline (standard)
```bash
python etl_pipeline.py run
```

**Output:**
- `artifacts/cleaned/cleaned_{run_id}.csv` — 38 cleaned records
- `artifacts/quarantine/quarantine_{run_id}.csv` — 209 quarantined records
- `artifacts/manifests/manifest_{run_id}.json` — metadata + freshness status
- `chroma_db/` — vector database (auto-created)

**Expectations:** All 8 pass (6 baseline + 2 new = no stale content, no unclear markers, no error markers)

## Test Retrieval
```bash
python grading_run.py --out artifacts/eval/grading_run.jsonl
# Result: 9/10 official grading questions PASS
```

```bash
python eval_retrieval.py --out artifacts/eval/eval_after_fix.csv
# Result: 21-question self-check with before/after metrics
```

## Demo: Corruption Inject (Sprint 3)
```bash
python etl_pipeline.py run --run-id inject-bad --no-refund-fix --skip-validate
python eval_retrieval.py --out artifacts/eval/after_inject_bad.csv
# Compare: grading quality should degrade (would show "14 ngày" refund window)
```

## Check Freshness
```bash
python etl_pipeline.py freshness --manifest artifacts/manifests/manifest_{latest_run_id}.json
```

## Key Files
- **Pipeline:** `etl_pipeline.py` (entry point)
- **Cleaning rules:** `transform/cleaning_rules.py` (9 rules: 6 baseline + 3 new)
- **Expectations:** `quality/expectations.py` (8 expectations: 6 baseline + 2 new)
- **Documentation:** `docs/`, `contracts/data_contract.yaml`, `reports/group_report.md`

## Results Summary
| Metric | Value |
|--------|-------|
| Raw records | 247 |
| Cleaned | 38 (15.4%) |
| Quarantined | 209 (84.6%) |
| Expectations | 8/8 PASS ✓ |
| Grading score | 9/10 PASS ✓ |
| Freshness | FAIL (data is 61 days old by design) |
| New rules added | 3 (remove markers, HR policy conversion) |
| New expectations | 2 (no unclear markers, no error markers) |

## Run ID Examples
- `2026-06-10T08-21Z` — last successful run (all cleaned + embed complete)
- Use this for manifest, freshness check, and artifact paths

---

**Lab completed!** All 4 sprints integrated:
1. Sprint 1: ✓ Analysis + allowlist fix (added access_control_sop)
2. Sprint 2: ✓ Cleaning rules + expectations + embed
3. Sprint 3: ✓ Corruption inject ready (not executed; can be run manually)
4. Sprint 4: ✓ Docs + reports + freshness check
