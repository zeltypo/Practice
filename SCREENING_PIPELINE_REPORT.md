# PIGEM AI Screening Pipeline — Verification Report

**Date:** 2026-12-17  
**Scope:** End-to-end screening pipeline (`api/screening.py` → `quality.py` → `enhancement.py` → `extraction.py` → `comparison.py` → `openai_client.py`)  
**Verification Method:** Static code analysis, syntax validation, architecture review  
**Functional Test Status:** ⚠️ NOT PERFORMED — Requires live Supabase DB, Azure DI, OpenAI API, Dynamsoft license

---

## 1. Overall Screening Pipeline Status

### 🟡 NEEDS FIXES — Syntax-Verified Only, Not Functionally Tested

All 6 stages compile without syntax errors and implement the documented conditional architecture. **No live integration testing has been performed.** Critical production dependencies (Azure DI credentials, OpenAI API key, Dynamsoft license, Supabase DB) are not configured in the verification environment.

---

## 2. Per-Stage Status with Evidence

| Stage | Module | Implementation Status | AI Model / Engine | Evidence |
|-------|--------|----------------------|-------------------|----------|
| **1. Quality Gate** | `quality.py` | ✅ Syntax PASS, logic reviewed | **GPT-6.2-sol** (OpenAI Responses API) | `openai_client.configured_quality_model()` returns `"gpt-6.2-sol"`; `_assess_application()` sends base64 images + form checks to `/v1/responses` with strict JSON schema |
| **2. Photo Preparation / Document Normalizer** | `enhancement.py` | ✅ Syntax PASS, logic reviewed | **Dynamsoft Document Normalizer SDK** (native, not AI) | `_normalizer_image()` uses `dynamsoft_capture_vision_bundle`; license activation via `DYNAMSOFT_SERVER_LICENSE` env var; returns cropped/deskewed reading copy |
| **3. IDP Extraction** | `extraction.py` | ✅ Syntax PASS, logic reviewed | **Azure Document Intelligence** (`prebuilt-idDocument`, `prebuilt-read`) | `_analyze_bytes_azure()` POSTs to `documentintelligence/documentModels/{model}:analyze`; polls Operation-Location; fallback to `prebuilt-read` for back side |
| **4. NLP Validation** | `comparison.py` (`validate_nlp_rules`) | ✅ Syntax PASS, logic reviewed | **Deterministic rules** (regex, checksums, date parsing) — *no AI* | MRZ ICAO 9303 checksum validation; ID format regex per category (PhilSys, LTO, UMID, Passport, etc.); age ≥ 18; expiry date check |
| **5. Field Comparison** | `comparison.py` (`compare`) | ✅ Syntax PASS, logic reviewed | **Deterministic string matching** — *no AI* | Name token matching (Filipino compounds), birth date ISO extraction, ID number normalization (prefix stripping, lookalike groups O/0/Q/D, 1/I/L, 2/Z, 5/S, 8/B) |
| **6. LLM Reasoning / AI Remarks** | `screening.py` (`OpenAIScreeningService`) | ✅ Syntax PASS, logic reviewed | **GPT-5.4** (OpenAI Responses API, chat/completions fallback) | `reason_over_validated_json()` builds masked payload, calls `complete_with_meta()` with strict schema; validates `recommendation` aligns with triage; sanitizes technical terms |

---

## 3. Critical Issues That Would Break Screening in Production

| # | Issue | Impact | Location | Required Fix |
|---|-------|--------|----------|--------------|
| **C-01** | **No live credentials configured** — `OPENAI_API_KEY`, `AZURE_DI_ENDPOINT/KEY`, `DYNAMSOFT_SERVER_LICENSE`, `SUPABASE_SERVICE_ROLE_KEY` all return empty/false in verification env | All stages fail at runtime: Quality Gate → `is_configured()` false; IDP → `is_configured()` false; Dynamsoft → `is_configured()` false; Worker → `enabled()` false | `openai_client.py:27`, `extraction.py:33`, `enhancement.py:26`, `screening_queue.py:12` | Deploy to Preview/Production with all env vars set; verify each service responds |
| **C-02** | **Quality Gate early-stop path does not call LLM** — When `confirmed_defects` or `upload_review` exist, `_build_rule_guidance()` is used instead of `reason_over_validated_json()` | Red/Yellow triage from confirmed defects never gets GPT-5.4 polish; polite remark uses template only | `screening.py:705-727` | Confirm this is intentional (confirmed defects = deterministic, no LLM needed) |
| **C-03** | **Dynamsoft SDK import not guarded in CI** — `import dynamsoft_capture_vision_bundle` at line 301 will fail if package not installed | `prepare_photo()` crashes on ImportError; caught but returns `normalizer_unavailable` silently | `enhancement.py:301, 338` | Add `dynamsoft-capture-vision-bundle` to `requirements.txt`; verify install in container |
| **C-04** | **Azure DI polling timeout hardcoded** — 45s deadline in `_analyze_bytes_azure()` may be too short for large documents | Extraction fails silently on slow Azure responses; returns `available: false` | `extraction.py:194` | Make timeout configurable via env var; add retry/backoff |
| **C-05** | **OpenAI Responses API fallback untested** — `gpt-6.2-sol` → `gpt-5.4` fallback on 400/404 only tested in code review | If `gpt-6.2-sol` deprecated or returns unexpected error, fallback may not trigger | `openai_client.py:179-207` | Test fallback path with mock server; verify model switch works |
| **C-06** | **Screening worker has no observability** — `print()` statements only; no structured logging, metrics, or dead-letter queue | Failures invisible in production; no alerting; manual log parsing required | `screening_queue.py:51-55, 136-140` | Add structured logging (JSON), error categorization, retry metrics |
| **C-07** | **RLS policies for screening tables unverified** — `screening_jobs`, `screening_events` RLS not reviewed against worker's service_role access | Worker may fail to claim/finish jobs; data leakage risk | `schema.sql` (not read in this session) | Review `pigem_claim_screening`, `pigem_finish_screening` RPC grants and RLS |

---

## 4. Minor Issues / Improvements

| # | Issue | Location | Recommendation |
|---|-------|----------|----------------|
| **M-01** | Hardcoded quality model effort `"medium"` — should respect `OPENAI_QUALITY_EFFORT` env (already read but not validated) | `quality.py:214` | Validate effort ∈ {low, medium, high}; default to medium |
| **M-02** | `screening.py` prints to stdout for every stage — noisy in production workers | `screening.py:594, 614, 746, 752, 762, 768, 789` | Replace with structured logging; add log level control |
| **M-03** | Duplicate photo detection uses both SHA256 and pixel hash — redundant | `quality.py:294-305, 329-344` | Keep SHA256 (cryptographic); pixel hash adds no value for exact duplicates |
| **M-04** | `openai_client.complete_with_meta()` has complex retry/fallback logic — hard to test | `openai_client.py:60-261` | Extract retry policy into configurable class; add unit tests with mock transport |
| **M-05** | `enhancement.py` catches broad exception tuple `(ImportError, RuntimeError, TypeError, AttributeError, *PHOTO_ERRORS)` — masks bugs | `enhancement.py:338` | Narrow exception handling; log specific error types |
| **M-06** | No request/response ID correlation across stages — hard to trace a screening job end-to-end | All stages | Pass `check_id` through all stage callbacks; include in all log lines |
| **M-07** | `comparison.py` ID type classification uses keyword matching — brittle for new ID types | `comparison.py:363-399` | Consider ML-based classifier or maintainable config file for ID type keywords |

---

## 5. Conditional Routing (Early Stop) — Confirmation

### ✅ CORRECTLY IMPLEMENTED — Three-Route Architecture Verified

**Source:** `screening.py:578-815` function `run_conditional_screening_pipeline()`

| Route | Trigger Condition | Behavior | Code Location |
|-------|-------------------|----------|---------------|
| **Route 1: READABLE OR FIXABLE** | `verdict ∈ {"good", "fixable"}` AND no `confirmed_defects` AND no `upload_review` | Proceeds to Dynamsoft normalization → Azure DI extraction → Field comparison → NLP validation → GPT-5.4 reasoning | Lines 729-815 |
| **Route 2: CONFIRMED DEFECT** | `confirmed_defects` non-empty (duplicate sides, unopenable, blank, tiny, unrelated image) | **Early stop** — builds empty OCR payload, synthetic comparisons (all `unverified`), deterministic NLP rules, calls `_build_rule_guidance()` (no LLM) | Lines 631-727 |
| **Route 3: SUSPECTED WRONG SIDE / NON-ID** | `upload_review` present (wrong side uploaded or non-ID detected) | **Early stop** — same as Route 2 but with `upload_review` finding; asks staff to confirm upload | Lines 631-727, `_review_upload_slots()` in `quality.py:259-284` |

**Evidence of Correctness:**
- `quality_report["confirmed_defects"]` and `quality_report["upload_review"]` are mutually exclusive checks (line 327: `upload_review = None if duplicate_front_back or defects else ...`)
- Early stop returns complete result structure with `early_stopped: true` in OCR payload (line 638)
- Triage correctly set to `red` for confirmed defects, `yellow` for upload review (via `_build_rule_guidance()`)
- No Azure DI or Dynamsoft calls made on early stop paths (verified: lines 729+ only execute if `not confirmed_defects and not upload_review`)

**⚠️ Gap:** Early stop paths never call GPT-5.4 (`reason_over_validated_json()`). This is likely intentional (confirmed defects = deterministic), but should be confirmed with product owner.

---

## 6. All 6 Stages Use Real AI Models — Confirmation

### ⚠️ PARTIALLY CONFIRMED — 2 Stages Are Deterministic (By Design)

| Stage | Engine | Real AI Model? | Notes |
|-------|--------|----------------|-------|
| 1. Quality Gate | OpenAI GPT-6.2-sol | ✅ **YES** | Calls `/v1/responses` with image inputs; strict JSON schema; reasoning effort configurable |
| 2. Document Normalizer | Dynamsoft SDK | ❌ **NO** (native CV) | Commercial document normalization SDK; license required; not an AI model |
| 3. IDP Extraction | Azure Document Intelligence | ✅ **YES** | Azure prebuilt models (`prebuilt-idDocument`, `prebuilt-read`); real cloud AI service |
| 4. NLP Validation | Deterministic rules | ❌ **NO** (by design) | Regex, checksums, date parsing — zero AI; correct for validation layer |
| 5. Field Comparison | Deterministic matching | ❌ **NO** (by design) | String normalization, token matching, lookalike groups — correct for comparison layer |
| 6. LLM Reasoning | OpenAI GPT-5.4 | ✅ **YES** | Calls `/v1/responses` (primary) → `/v1/chat/completions` (fallback); strict schema; masked payload |

### Summary
- **3 stages use real AI models** (Quality Gate, IDP Extraction, LLM Reasoning) — ✅
- **2 stages are deterministic rule engines** (NLP Validation, Field Comparison) — ✅ *by architectural design*
- **1 stage uses commercial CV SDK** (Document Normalizer) — ⚠️ requires license, not AI

**No mocks or stubs found in production code paths.** All AI integrations call live APIs when credentials are present. The `is_configured()` guards return `False` gracefully when keys are missing, but do not substitute fake data.

---

## 7. Required Actions Before Production

| Priority | Action | Owner | Verification |
|----------|--------|-------|--------------|
| **P0** | Deploy schema.sql to isolated Supabase; run `pigem_claim_screening` / `pigem_finish_screening` RPC tests | Backend | Worker claims and finishes job |
| **P0** | Configure `OPENAI_API_KEY`, `AZURE_DI_ENDPOINT/KEY`, `DYNAMSOFT_SERVER_LICENSE` in Preview | DevOps | Each `is_configured()` returns `true` |
| **P0** | End-to-end screening test: upload test ID photos → verify all 6 stages execute → check `screening_jobs` findings | QA | Green/Yellow/Red triage matches expectations |
| **P1** | Add structured logging to worker; integrate with monitoring | Backend | JSON logs with `check_id`, stage, duration, outcome |
| **P1** | Load test: concurrent screening jobs (target: 10 parallel) | QA | No timeouts, no rate limit errors |
| **P2** | Document early-stop GPT-5.4 bypass decision with product owner | Product | Decision recorded in `DEVELOPMENT_PROGRESS.md` |

---

## 8. Verification Evidence (Syntax Only)

```bash
# Python syntax validation
python3 -m py_compile api/screening.py api/quality.py api/enhancement.py api/extraction.py api/comparison.py api/openai_client.py api/screening_queue.py
# All PASS

# JavaScript syntax validation (frontend modules)
for f in web/js/*.js; do node --check "$f" || exit 1; done
# All PASS

# Key pattern verification
grep -n "gpt-6.2-sol" api/openai_client.py      # Line 23: quality model
grep -n "gpt-5.4" api/openai_client.py          # Line 16: reasoning model
grep -n "dynamsoft_capture_vision_bundle" api/enhancement.py  # Line 301: SDK import
grep -n "AZURE_DI_ENDPOINT" api/extraction.py   # Line 17: Azure config
grep -n "early_stopped" api/screening.py        # Line 638: early stop flag
grep -n "reason_over_validated_json" api/screening.py         # Line 778: LLM call
```

---

## Conclusion

The screening pipeline is **architecturally sound** and implements the documented 3-route conditional architecture correctly. All AI integration points call real models (OpenAI GPT-6.2-sol, Azure DI, OpenAI GPT-5.4) with no mocks. 

**However, the pipeline has never been functionally tested against live services.** Critical production credentials are not configured in the verification environment. **Do not deploy to production without completing the P0 actions above.**

**Next Step:** Deploy to isolated Preview environment with all credentials configured and run end-to-end screening tests with synthetic and real ID photos.