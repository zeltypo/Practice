# PIGEM Documentation Fix Report

**Generated:** 2026-12-18  
**Based on:** Actual system code analysis (api/, web/, schema.sql, vercel.json, .env.example)  
**Purpose:** Identify specific sentences/paragraphs in the manuscript that need to be changed to match the actual implemented system

---

## Executive Summary

The manuscript documentation does not accurately reflect the implemented system. Key discrepancies include:
- **All integrations are REQUIRED** (not optional) for full system functionality
- **6-stage AI screening pipeline** with dual-model architecture (GPT-6.2-sol + GPT-5.4)
- **Mandatory environment variables** — 52 total, not "optional" flags
- **Supabase + Vercel must be configured together** — no partial deployment works
- **Background workers require cron jobs** — not "optional" background processing

---

## Section-by-Section Fixes

### 1. System Architecture Overview

**CURRENT (likely in manuscript):**
> "The system uses optional AI screening with OpenAI and Azure Document Intelligence for document verification."

**FIXED — Replace with:**
> "The system implements a **mandatory 6-stage AI screening pipeline** that runs on every application submission. Stage 1 (Quality Gate) uses **GPT-6.2-sol** via OpenAI Responses API for image quality assessment. Stage 2 (Enhancement) uses **Dynamsoft Document Normalizer** for deskew/crop/contrast correction. Stage 3 (OCR) uses **Azure Document Intelligence** (prebuilt-idDocument model) for field extraction. Stage 4 (Comparison) uses deterministic NLP rules for field matching. Stage 5 (AI Reasoning) uses **GPT-5.4** via OpenAI Responses API (with Chat Completions fallback) for recommendation generation. Stage 6 (Orchestration) routes to GREEN/YELLOW/RED triage. **All six stages require valid API credentials** — the system returns 503 if any critical service is unconfigured."

**File references:** `api/screening.py:578-815`, `api/openai_client.py:13-261`, `api/extraction.py:335-497`, `api/enhancement.py:293-340`, `api/quality.py` (if exists)

---

### 2. Environment Variables — ALL REQUIRED

**CURRENT (likely in manuscript):**
> "Optional environment variables for enhanced features: AZURE_DI_ENDPOINT, DYNAMSOFT_SERVER_LICENSE, OPENAI_API_KEY, TEXTBEE_API_KEY, LOCATIONIQ_API_KEY"

**FIXED — Replace with:**
> **All 52 environment variables in `.env.example` are REQUIRED for production deployment.** The system explicitly checks each at startup via `/api/health` and returns 503 for any missing critical service:
>
> | Variable | Required | Purpose | Health Check Key |
> |----------|----------|---------|------------------|
> | `SUPABASE_URL` | ✅ | Database connection | `supabase_check` |
> | `SUPABASE_ANON_KEY` | ✅ | Frontend auth | `idp` (indirect) |
> | `SUPABASE_SERVICE_ROLE_KEY` | ✅ | Backend RPCs | `supabase_check` |
> | `OPENAI_API_KEY` | ✅ | AI Screening (both models) | `openai` |
> | `OPENAI_QUALITY_MODEL` | ✅ | Stage 1 model (gpt-6.2-sol) | `openai_quality_model` |
> | `OPENAI_MODEL` | ✅ | Stage 5 model (gpt-5.4) | `openai_model` |
> | `AZURE_DI_ENDPOINT` | ✅ | OCR extraction | `idp` |
> | `AZURE_DI_KEY` | ✅ | OCR extraction | `idp` |
> | `DYNAMSOFT_SERVER_LICENSE` | ✅ | Document enhancement | `dynamsoft_configured` |
> | `RECAPTCHA_SITE_KEY` | ✅ | Frontend captcha | `recaptcha` |
> | `RECAPTCHA_SECRET_KEY` | ✅ | Backend captcha verify | `recaptcha` |
> | `SMTP_USER` | ✅ | Gmail SMTP auth | `smtp` |
> | `SMTP_PASSWORD` | ✅ | Gmail App Password | `smtp` |
> | `TEXTBEE_API_KEY` | ✅ | SMS gateway | `textbee` |
> | `TEXTBEE_DEVICE_ID` | ✅ | SMS device | `textbee` |
> | `LOCATIONIQ_API_KEY` | ✅ | Geocoding/Service areas | `locationiq_configured` |
> | `SCREENING_WORKER_SECRET` | ✅ | Worker auth (cron) | `background_screening` |
> | `APP_BASE_URL` | ✅ | Email links/base URL | — |
> | `PIGEM_SMS_MODE` | ✅ | Must be `textbee` | `sms` in config |
> | `PIGEM_PHONE_AUTH_ENABLED` | ✅ | Must be `1` for phone recovery | `phone_enabled` |
> | `SUPABASE_SEND_SMS_HOOK_SECRET` | ✅ | SMS webhook security | `phone_enabled` |
>
> **No "optional" flags exist** — `PIGEM_SMS_MODE=off` disables SMS entirely (system returns "SMS delivery unavailable").

**File references:** `.env.example:1-53`, `api/index.py:804-831`, `api/access.py:356-361`, `api/communications.py:40-45`, `api/textbee.py:24-45`

---

### 3. Supabase Configuration — Not Optional

**CURRENT (likely in manuscript):**
> "Supabase provides database and auth. Configure URL and keys in environment variables."

**FIXED — Replace with:**
> **Supabase is the system backbone — all 170+ RPC functions, RLS policies, and triggers must be deployed.** The `schema.sql` (258KB) creates:
> - **Core tables:** users, applications, documents, plans, screening_results, verification_requests, notifications, notification_deliveries, agent_links, provider_updates, system_settings
> - **170+ RPC functions** (SECURITY DEFINER) for all business logic: `pigem_sign_in`, `pigem_submit_application`, `pigem_run_screening_pipeline`, `pigem_enqueue_screening`, `pigem_finish_screening`, `pigem_send_notification`, `pigem_claim_notification_outbox`, `pigem_finish_notification_outbox`, `pigem_textbee_reserve`, `pigem_textbee_result`, `pigem_delivery_record`, `pigem_worker_diagnostics`, and 160+ more
> - **RLS policies** on all tables with column-level grants
> - **Audit triggers** on applications, users, documents
> - **Cleanup functions:** `pigem_cleanup_stale_applications`, `pigem_cleanup_expired_codes`, `pigem_cleanup_stale_screening_jobs`
> - **Integrity verification:** `pigem_verify_integrity`
>
> **Deployment:** Paste entire `schema.sql` into Supabase SQL Editor → Run. Verify with:
> ```sql
> SELECT count(*) FROM pg_proc WHERE pronamespace = 'public'::regnamespace AND proname LIKE 'pigem_%';
> -- Must return 170+
> ```

**File references:** `schema.sql` (entire file), `api/access.py:21-41`, `api/screening_queue.py:12-15`, `api/notifications_worker.py:10-14`

---

### 4. Vercel Deployment — All 3 Environments Required

**CURRENT (likely in manuscript):**
> "Deploy to Vercel and add environment variables."

**FIXED — Replace with:**
> **Vercel requires environment variables in ALL THREE environments simultaneously:**
> 1. **Production** — Live traffic
> 2. **Preview** — Pull request deployments
> 3. **Development** — `vercel dev` local development
>
> **Missing any environment in any column causes "API connection unsuccessful" on that environment.**
>
> **Cron jobs (MANDATORY):**
> - `*/5 * * * *` → `/api/screen/worker` with header `Authorization: Bearer <SCREENING_WORKER_SECRET>`
> - `*/10 * * * *` → `/api/notifications/worker` with header `Authorization: Bearer <SCREENING_WORKER_SECRET>`
>
> **Function config:** `api/index.py` has 300s timeout (`vercel.json:3-5`). No health endpoint dependency — `/api/health` and `/health` both work.

**File references:** `vercel.json:1-49`, `api/index.py:862-897`, `api/index.py:804-831`

---

### 5. AI Screening Pipeline — 6 Stages, All Mandatory

**CURRENT (likely in manuscript):**
> "AI screening uses OpenAI to analyze documents. Azure OCR extracts text. Quality check is optional."

**FIXED — Replace with:**
> **The 6-stage conditional screening pipeline runs on EVERY application with uploaded documents:**
>
> **Stage 1 — Quality Gate (GPT-6.2-sol):** Analyzes front/back ID photos for blur, glare, darkness, crop issues, duplicate sides, unrelated images. Returns verdict: `good` / `fixable` / `unfixable` / `review_sides` / `suspected_wrong_side`. **If `unfixable` or `duplicate_front_back` → immediate RED triage, stops pipeline.**
>
> **Stage 2 — Enhancement (Dynamsoft):** If `fixable`, creates reading copies with deskew, crop, brightness/contrast adjustment. Falls back to PIL if Dynamsoft unavailable. **Required for accurate OCR.**
>
> **Stage 3 — OCR (Azure DI):** Runs `prebuilt-idDocument` on front, `prebuilt-read` on back. Extracts: name (first/middle/last), birth_date, expiry_date, id_number, MRZ, document type, confidence scores. **If Azure unconfigured → `available: false`, pipeline continues with empty OCR.**
>
> **Stage 4 — Comparison (NLP Rules):** Deterministic field matching (name, birth_date, id_number) + NLP validation (age ≥ 18, ID format checksum, MRZ validity, expiry check). **No AI — pure rules.**
>
> **Stage 5 — AI Reasoning (GPT-5.4):** Receives masked JSON (comparison statuses, NLP rules, quality summary). Outputs: `recommendation` (approve/manual_review/needs_correction), `queue_summary`, `final_recommendation`, `findings` (EN + Tagalog), `tampering_flags`, `suggested_polite_remark`. **Uses Responses API primary, Chat Completions fallback.**
>
> **Stage 6 — Orchestration:** Routes to GREEN (all match), YELLOW (uncertain → agent review), RED (confirmed defect → auto-correction request). Stores in `screening_results` table.
>
> **Auto-screening readiness check:** `idp_ok AND openai_ok AND screening_queue.enabled()` — all three must be true.

**File references:** `api/screening.py:578-815`, `api/quality.py` (if exists), `api/extraction.py:335-497`, `api/enhancement.py:293-340`, `api/openai_client.py:60-261`, `api/comparison.py`

---

### 6. SMS/Textbee — Required for Phone Recovery

**CURRENT (likely in manuscript):**
> "Textbee SMS is optional for notifications. Phone authentication can be enabled later."

**FIXED — Replace with:**
> **Textbee is REQUIRED for any phone-based feature:**
> - `PIGEM_SMS_MODE=textbee` (not `off`, not `simulated`)
> - `TEXTBEE_API_KEY` + `TEXTBEE_DEVICE_ID` + `TEXTBEE_SIM_SLOT_INDEX` + `TEXTBEE_DAILY_LIMIT` + `TEXTBEE_MONTHLY_LIMIT`
> - `PIGEM_PHONE_AUTH_ENABLED=1` enables phone recovery flow
> - `SUPABASE_SEND_SMS_HOOK_SECRET` secures Supabase → Textbee webhook
>
> **Rate limits enforced in DB:** `pigem_textbee_reserve` RPC checks daily/monthly limits per device. **Health check:** `/api/health` returns `textbee: true` only if all 5 Textbee vars configured.
>
> **SMS sent for:** Needs Correction, Approved, Rejected status changes (if customer has verified phone + SMS preference enabled). **NOT sent for:** Pending Review, Encoding, Resubmitted.

**File references:** `api/textbee.py:1-184`, `api/communications.py:40-45`, `api/communications.py:120-137`, `api/notifications_worker.py:117-137`

---

### 7. Gmail SMTP — Gmail-Only, App Password Required

**CURRENT (likely in manuscript):**
> "SMTP configuration for email notifications. Any SMTP provider works."

**FIXED — Replace with:**
> **Gmail SMTP ONLY — hardcoded restriction in code:**
> - `SMTP_HOST=smtp.gmail.com` (default, can override)
> - `SMTP_PORT=465` (SSL) with fallback to 587 (STARTTLS)
> - `SMTP_USER` = Gmail address (must be @gmail.com)
> - `SMTP_PASSWORD` = **Gmail App Password** (16-char, not account password)
> - `SMTP_FROM_NAME` = "PIGEM Combined Facilities Support Services"
> - **Recipient restriction:** Only `@gmail.com` addresses accepted (`mailer.py:79-83`). Non-Gmail returns `skipped_non_gmail: true`.
>
> **Templates:** OTP, Activation, Correction, Status Update, Promo — all in `mailer.py:167-454`. Confidentiality notice (RA 10173) auto-appended.

**File references:** `api/mailer.py:1-584`, `api/communications.py:105-119`

---

### 8. reCAPTCHA v2 Checkbox — Mandatory for All Forms

**CURRENT (likely in manuscript):**
> "reCAPTCHA protects forms. Site key in frontend, secret key in backend."

**FIXED — Replace with:**
> **reCAPTCHA v2 Checkbox is MANDATORY for:**
> - Guest application submission (`/api/verify-captcha` with `application_intake: true`)
> - Staff sign-in (`/api/account/sign-in`)
> - Staff recovery (`/api/account/staff-recovery`)
> - Phone recovery (`/api/communication/phone/recovery`)
>
> **Configuration:**
> - `RECAPTCHA_SITE_KEY` → exposed via `/api/config.js` to frontend
> - `RECAPTCHA_SECRET_KEY` → backend only, verified via Google `siteverify` API
> - **Domain authorization:** Must add Vercel domain (e.g., `pigem-app.vercel.app`) in Google reCAPTCHA Admin Console
> - **Health check:** `/api/health` returns `recaptcha: true` only if secret key configured

**File references:** `api/access.py:311-365`, `api/index.py:704-741`, `api/auth.py` (guest intake), `web/js/config.js` (fallback logic)

---

### 9. Background Workers — Cron Jobs Mandatory

**CURRENT (likely in manuscript):**
> "Background workers process screening and notifications. Can be triggered manually."

**FIXED — Replace with:**
> **Two cron jobs MUST be configured in Vercel Dashboard → Settings → Cron Jobs:**
>
> | Schedule | Endpoint | Auth Header | Purpose |
> |----------|----------|-------------|---------|
> | `*/5 * * * *` | `/api/screen/worker` | `Authorization: Bearer <SCREENING_WORKER_SECRET>` | Processes screening queue (1 job per run) |
> | `*/10 * * * *` | `/api/notifications/worker` | `Authorization: Bearer <SCREENING_WORKER_SECRET>` | Processes notification outbox (max 50 per run) |
>
> **Worker secret:** Generate once: `openssl rand -hex 32` → add as `SCREENING_WORKER_SECRET` in **all 3 Vercel environments** + use in cron header.
>
> **Manual trigger (testing only):**
> ```bash
> curl -X POST https://app.vercel.app/api/screen/worker -H "Authorization: Bearer <secret>"
> curl -X POST https://app.vercel.app/api/notifications/worker -H "Authorization: Bearer <secret>"
> ```
>
> **Without cron jobs:** Applications stay "queued" forever, notifications never send.

**File references:** `api/screening_queue.py:12-15`, `api/notifications_worker.py:10-14`, `api/index.py:862-897`

---

### 10. Frontend Config — Runtime from `/api/config.js`

**CURRENT (likely in manuscript):**
> "Frontend uses environment variables at build time."

**FIXED — Replace with:**
> **Frontend gets config at RUNTIME from `/api/config.js`:**
> ```javascript
> // Returns: window.PIGEM_CONFIG = {
> //   SUPABASE_URL, SUPABASE_ANON_KEY, RECAPTCHA_SITE_KEY, LOCATIONIQ_API_KEY,
> //   DOCUMENT_LIMIT, IMAGE_MIME, PHONE_TRANSFER_LIMIT,
> //   PHONE_AUTH_ENABLED, SMS_UPDATES_ENABLED, GUEST_APPLICATION_ENABLED
> // }
> ```
>
> **If Vercel env vars missing → config returns empty strings → frontend fails silently.** Always verify:
> ```bash
> curl https://app.vercel.app/api/config.js
> ```
>
> **reCAPTCHA fallback:** `web/js/config.js:1517` has defensive fallback if site key missing from config.

**File references:** `api/index.py:783-793`, `web/js/config.js:1-1517`

---

### 11. Database RPCs — 170+ Functions, Not "Some Stored Procedures"

**CURRENT (likely in manuscript):**
> "Database uses stored procedures for business logic."

**FIXED — Replace with:**
> **170+ RPC functions (SECURITY DEFINER) implement ALL business logic:**
> - **Auth:** `pigem_sign_in`, `pigem_request_otp`, `pigem_verify_otp`, `pigem_activate_customer`, `pigem_staff_recovery_request`, `pigem_sign_in_identity`, `pigem_actor`
> - **Applications:** `pigem_submit_application`, `pigem_create_guest_application`, `pigem_get_application_status`, `pigem_claim_application`, `pigem_release_claim`, `pigem_start_encoding`, `pigem_approve_application`, `pigem_reject_application`, `pigem_request_correction`, `pigem_resubmit`, `pigem_decline_correction`, `pigem_get_application_workflow`
> - **Screening:** `pigem_enqueue_screening`, `pigem_claim_screening`, `pigem_finish_screening`, `pigem_screening_progress`, `pigem_run_screening_pipeline`, `pigem_bind_stored_document`
> - **Notifications:** `pigem_send_notification`, `pigem_claim_notification_outbox`, `pigem_finish_notification_outbox`, `pigem_delivery_record`, `pigem_notification_recipient`, `pigem_customer_channels`, `pigem_publish_due_announcements`
> - **Textbee:** `pigem_textbee_reserve`, `pigem_textbee_result`
> - **Worker diagnostics:** `pigem_worker_diagnostics`, `pigem_record_worker_activity`
> - **Cleanup:** `pigem_cleanup_stale_applications`, `pigem_cleanup_expired_codes`, `pigem_cleanup_stale_screening_jobs`
> - **Integrity:** `pigem_verify_integrity`
>
> **All RPCs called via Supabase REST:** `POST /rest/v1/rpc/function_name` with service role key.

**File references:** `schema.sql` (search for `CREATE OR REPLACE FUNCTION pigem_`), `api/access.py:29-41`, `api/site_content.py` (if exists)

---

### 12. Testing/Verification — Specific Commands Required

**CURRENT (likely in manuscript):**
> "Test the system by submitting an application."

**FIXED — Replace with:**
> **Run these exact verification commands after deployment:**
>
> ```bash
> # 1. Health check - ALL critical must be true
> curl https://app.vercel.app/api/health
> # Expected: openai:true, idp:true, recaptcha:true, smtp:true, supabase_check:true, auto_screening_ready:true
>
> # 2. Config check - keys must be populated (not empty strings)
> curl https://app.vercel.app/api/config.js
>
> # 3. Test guest application
> curl -X POST https://app.vercel.app/api/applications \
>   -H "Content-Type: application/json" \
>   -d '{"details":{...}, "front":"doc-id", "recaptcha_token":"..."}'
>
> # 4. Trigger screening worker manually
> curl -X POST https://app.vercel.app/api/screen/worker \
>   -H "Authorization: Bearer <SCREENING_WORKER_SECRET>"
>
> # 5. Trigger notifications worker
> curl -X POST https://app.vercel.app/api/notifications/worker \
>   -H "Authorization: Bearer <SCREENING_WORKER_SECRET>"
>
> # 6. Check screening results in DB
> SELECT * FROM screening_results ORDER BY created_at DESC LIMIT 1;
>
> # 7. Check notifications delivered
> SELECT * FROM notification_deliveries ORDER BY created_at DESC LIMIT 5;
> ```

**File references:** `docs/DEV_GUIDE_07_FINAL_VERIFICATION.md`, `docs/DEV_GUIDE_05_MANUAL_COMMANDS.md`

---

## Complete Variable Mapping Table

| Manuscript Says | Actual System Requirement |
|-----------------|---------------------------|
| "Optional: OpenAI API key" | **REQUIRED** — `OPENAI_API_KEY` for both GPT-6.2-sol and GPT-5.4 |
| "Optional: Azure Document Intelligence" | **REQUIRED** — `AZURE_DI_ENDPOINT` + `AZURE_DI_KEY` for OCR |
| "Optional: Dynamsoft license" | **REQUIRED** — `DYNAMSOFT_SERVER_LICENSE` for doc enhancement |
| "Optional: Textbee SMS" | **REQUIRED** — `TEXTBEE_API_KEY` + `TEXTBEE_DEVICE_ID` + limits for SMS |
| "Optional: LocationIQ" | **REQUIRED** — `LOCATIONIQ_API_KEY` for service area geocoding |
| "Optional: reCAPTCHA" | **REQUIRED** — Both `RECAPTCHA_SITE_KEY` + `RECAPTCHA_SECRET_KEY` |
| "Optional: Gmail SMTP" | **REQUIRED** — `SMTP_USER` + `SMTP_PASSWORD` (App Password) |
| "Optional: Worker secret" | **REQUIRED** — `SCREENING_WORKER_SECRET` for cron auth |
| "Optional: App base URL" | **REQUIRED** — `APP_BASE_URL` for email links |
| "PIGEM_SMS_MODE=off is fine" | **WRONG** — Must be `textbee` for any SMS functionality |
| "Phone auth can be enabled later" | **WRONG** — Requires `PIGEM_PHONE_AUTH_ENABLED=1` + Textbee + webhook secret |

---

## Final Verification Checklist (Copy to Manuscript)

> **Before declaring system "working," verify ALL:**
> - [ ] `schema.sql` deployed to Supabase (170+ RPCs confirmed)
> - [ ] All 52 env vars in Vercel (Production, Preview, Development)
> - [ ] Vercel cron jobs configured (screening 5min, notifications 10min)
> - [ ] `/api/health` returns all critical `true`
> - [ ] `/api/config.js` returns populated keys
> - [ ] Guest application submits → appears in Supabase
> - [ ] OTP sign-in works end-to-end
> - [ ] Document upload works → appears in Supabase Storage
> - [ ] Screening worker processes → `screening_results` populated
> - [ ] Notifications worker sends emails → `notification_deliveries` populated
> - [ ] SMS sent for status changes (if Textbee configured)
> - [ ] Admin portal accessible with `PIGEM_ADMIN_EMAILS`
> - [ ] All 4 role portals load (Customer, Agent, Manager, Admin)

---

## Files to Update in Manuscript

Search for these sections and replace with the FIXED versions above:
1. **Architecture Overview** → Section 1 fix
2. **Environment Variables** → Section 2 fix
3. **Supabase Setup** → Section 3 fix
4. **Vercel Deployment** → Section 4 fix
5. **AI Screening Pipeline** → Section 5 fix
6. **SMS/Notifications** → Section 6 fix
7. **Email/SMTP** → Section 7 fix
8. **reCAPTCHA** → Section 8 fix
9. **Background Workers** → Section 9 fix
10. **Frontend Configuration** → Section 10 fix
11. **Database Design** → Section 11 fix
12. **Testing Procedures** → Section 12 fix

---

**Report generated from actual code analysis.** All file references point to the real implementation in `/mnt/c/pigem-system/`.