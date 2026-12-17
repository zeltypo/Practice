# PIGEM Development Guide — Complete Reference for Setup, Testing & Learning

> **Generated:** 2026-12-17 | **Branch:** `batch1-frontend` | **Status:** B-01 Workflow + B-05 Auth/Guest + B-06 Notifications/Offers implemented, ready for Supabase/Vercel deployment

---

## 1. Files Safe to Delete (Cleanup)

| File / Folder | Reason | Safe to Delete? |
|---------------|--------|-----------------|
| `duplicate/` | Old practice files, diagrams, manuscripts — not used in production | ✅ Yes |
| `tmp/` | Temporary reports from previous development phases | ✅ Yes |
| `migrations/` | Historical migration files — **schema.sql is the single source of truth** | ✅ Yes (after schema.sql deployed) |
| `reset_pigem.sql` | Old reset script — superseded by schema.sql | ✅ Yes |
| `debug.log` | Runtime debug output | ✅ Yes |
| `GIT_STATUS.txt` | Old git status snapshot | ✅ Yes |
| `B01_PATCH.md` | Reference doc — merged into codebase | ✅ Yes (after review) |
| `CODEX_B05_PROMPT.md` | Reference doc — merged into codebase | ✅ Yes (after review) |
| `practice/` (inside duplicate/) | Offline practice files | ✅ Yes |
| `source/` (inside duplicate/) | Offline practice files | ✅ Yes |

**Keep These (Required):**
- `schema.sql` — Single source of truth for database
- `api/` — All backend modules
- `web/` — All frontend (HTML/CSS/JS)
- `docs/` — DEVELOPMENT_PROGRESS.md, KNOWN_ISSUES.md, API_CONTRACTS.md
- `CLAUDE.md` — Project instructions
- `vercel.json` — Vercel deployment config
- `.env.example` — Environment variable template
- `README.md` — Project overview
- `RESET_AND_INSTALL.md` — Fresh install guide
- `OWNER_ACCEPTANCE_CHECKLIST.md` — Acceptance criteria

---

## 2. New Important Methods / Functions (Backend)

### 2.1 Application Workflow RPCs (B-01) — `schema.sql`

| Function | Purpose | Called From |
|----------|---------|-------------|
| `pigem_start_encoding(auth_user, application_key)` | Move app: Under Agent Review → Encoding | `POST /api/applications/{id}/status` (manager/admin) |
| `pigem_approve_application(auth_user, application_key, provider_ref, provider_remarks)` | Move app: Encoding → Approved | `POST /api/applications/{id}/status` (manager/admin) |
| `pigem_reject_application(auth_user, application_key, agent_remarks)` | Move app: Encoding → Rejected | `POST /api/applications/{id}/status` (manager/admin) |
| `pigem_request_correction(auth_user, application_key, correction_note, correction_fields)` | Move app: Under Agent Review/Encoding → Needs Correction | `POST /api/applications/{id}/status` (manager/agent) |
| `pigem_resubmit(application_key, changes, expected_update)` | Customer resubmits after correction | `POST /api/applications/{id}/resubmit` (customer) |
| `pigem_decline_correction(application_key, explanation)` | Customer declines correction → Rejected | `POST /api/applications/{id}/decline-correction` (customer) |
| `pigem_get_application_workflow(auth_user, application_key)` | Returns valid transitions for current status/role | `GET /api/applications/{id}/workflow` |
| `pigem_claim_application(application_key)` | Agent claims Pending Review application | `POST /api/applications/{id}/claim` (agent) |
| `pigem_release_claim(app_id)` | Agent releases claimed application | `POST /api/applications/{id}/release` (agent) |

### 2.2 Agent Referral & Invitation RPCs (B-02/B-03) — `schema.sql`

| Function | Purpose |
|----------|---------|
| `pigem_request_referral()` | Agent creates REF- link |
| `pigem_approve_referral(referral_code)` | Manager approves REF- link |
| `pigem_create_invitation(invited_email, invited_name)` | Manager creates INV- link |
| `pigem_resend_invitation(invitation_code)` | Resend INV- link (extends expiry 7 days) |
| `pigem_revoke_invitation(invitation_code)` | Revoke pending INV- link |
| `pigem_bind_invitation(auth_user, invitation_id, staff_username, staff_name)` | **service_role only** — Complete invitation after Supabase Auth signup |

### 2.3 CMS RPCs (B-04) — `schema.sql`

| Function | Purpose |
|----------|---------|
| `pigem_edit_website_draft(auth_user, patch)` | Deep-merge partial edits into draft |
| `pigem_lock_website(auth_user, lock)` | Lock/unlock with ownership enforcement |
| `pigem_publish_website(auth_user)` | Atomic publish: draft → live, clears lock, audit log |
| `pigem_discard_website_draft(auth_user)` | Revert draft, release lock if owner |
| `jsonb_deep_merge(target, source)` | Immutable recursive JSON merge helper |

### 2.4 Screening Pipeline Functions — `api/screening.py`

| Function | Stage | Purpose |
|----------|-------|---------|
| `assess_document_uploads(front, back, id_type, form_quality)` | 1. Quality Gate | GPT-6.2-sol evaluates photo quality + form completeness → verdict: good/fixable/unfixable |
| `prepare_photo(data, rotation, side)` | 2. Enhancement | Dynamsoft Document Normalizer (deskew/crop) + PIL fallback (brightness/contrast) |
| `extract_id_document(front, back, declared_id_type)` | 3. OCR | Azure Document Intelligence (prebuilt-idDocument + prebuilt-read) + labeled fallback |
| `FieldComparisonEngine.compare(entered, ocr_payload)` | 4. Comparison | Fuzzy name matching, date normalization, ID number pattern validation |
| `FieldComparisonEngine.validate_nlp_rules(entered, ocr_payload)` | 5. NLP Rules | PhilSys/UMID/SSS/DL/Passport format checks, age 18+, expiry, MRZ ICAO 9303 checksum |
| `OpenAIScreeningService.reason_over_validated_json(...)` | 6. AI Reasoning | GPT-5.4 produces triage (GREEN/YELLOW/RED), recommendation, findings, customer remark |
| `run_conditional_screening_pipeline(...)` | Orchestrator | Runs all stages with conditional routing (early stop on confirmed defects) |

### 2.5 Screening Worker — `api/screening_queue.py`

| Method | Purpose |
|--------|---------|
| `ScreeningWorker.run()` | Claim job → run pipeline → finish |
| `ScreeningWorker.findings(job)` | Download photos, run pipeline, upload enhanced previews |
| `ScreeningWorker.prepare_preview(...)` | Store enhanced reading copies to Supabase Storage |
| `run_one()` | Single worker iteration (for cron/scheduler) |

### 2.6 Authentication & Guest Application RPCs (B-05) — `schema.sql`

| Function | Purpose |
|----------|---------|
| `pigem_register_guest(guest_data, captcha_token)` | Creates guest application after CAPTCHA verification |
| `pigem_verify_captcha(token, action, client_ip)` | Verifies reCAPTCHA v2 token, records result |
| `pigem_create_customer_account(auth_user_id, guest_id, username)` | Converts guest → registered customer |
| `pigem_request_otp(email, purpose)` | Requests OTP (signup/login/recovery) |
| `pigem_verify_otp(email, code, purpose)` | Verifies OTP |
| `pigem_refresh_session(session_id)` | Extends session expiry |
| `pigem_revoke_session(session_id)` | Logout / revokes session |
| `pigem_get_session_user(session_id)` | Resolves session → user profile (for middleware) |

### 2.7 Notification & Offers RPCs (B-06) — `schema.sql`

| Function | Purpose |
|----------|---------|
| `pigem_create_offer(headline, target, body, test_recipient, status)` | Creates offer draft |
| `pigem_update_offer(id, headline, target, body, test_recipient, status)` | Updates offer fields, auto-manages published_at |
| `pigem_list_offers(status, search, page, limit)` | Paginated, filtered list for Manager/Admin |
| `pigem_delete_offer(id)` | Deletes offer |
| `pigem_publish_offer(id)` | Publishes draft offer (queues notifications) |
| `pigem_claim_notification_outbox()` | Claims next pending notification job (advisory lock) |
| `pigem_finish_notification_outbox(note_id, attempt)` | Finishes job, records completion |
| `pigem_get_notification_content(note_id)` | Fetches notification content for delivery |
| `pigem_delivery_record(note_id, medium, outcome)` | Records delivery attempt result |
| `pigem_customer_channels(auth_user, prefs)` | Gets/sets customer email/SMS preferences |
| `pigem_notification_recipient(app_id)` | Gets recipient info for application notifications |

---

## 3. Import Lists with Simple Explanations

### 3.1 Python Standard Library (No Install Needed)

```python
# Core
import json, re, os, sys, time, hashlib, hmac, secrets, base64
from datetime import datetime, date, timezone
from typing import Any, Dict, List, Optional, Tuple
from dataclasses import dataclass
from urllib.parse import quote, unquote, urlsplit
from uuid import uuid4
from io import BytesIO
from threading import Lock
```

### 3.2 External Python Packages (Install via `pip install -r requirements.txt`)

| Package | Purpose | Used In |
|---------|---------|---------|
| `fastapi` | Web framework | `api/index.py` |
| `pydantic` | Request/response validation | All API modules |
| `httpx` | Async HTTP client (Supabase, OpenAI, Azure, Google) | All API modules |
| `pillow` (PIL) | Image processing, validation | `access.py`, `enhancement.py`, `quality.py` |
| `dynamsoft-capture-vision-bundle` | Document normalization (deskew/crop) | `enhancement.py` |
| `unicodedata` | Filipino name normalization | `comparison.py` |

### 3.3 Frontend JS Modules (Vanilla ES6, No Build Step)

| File | Purpose | Key Exports |
|------|---------|-------------|
| `web/js/config.js` | Runtime config from `/api/config.js` | `CONFIG`, `PIGEM_CONFIG` |
| `web/js/portal-shell.js` | Shared header, sidebar, search, notifications | `PortalShell.init()` |
| `web/js/secure-access.js` | Document upload, CAPTCHA, phone transfer | `secureDocumentUpload()`, `renderCaptchaBox()` |
| `web/js/agent.js` | Agent workspace, encoding prep, reports | `AgentWorkspace` |
| `web/js/manager.js` | Manager workspace, CMS, offers, referrals | `ManagerWorkspace` |
| `web/js/admin.js` | Admin: accounts, audit, screening, APIs, reports | `AdminWorkspace` |
| `web/js/customer.js` | Customer portal, applications, settings | `CustomerWorkspace` |
| `web/js/application-workspace.js` | Shared application detail logic | `ApplicationWorkspace` |
| `web/js/dash-ui.js` | ISO week validation, report utilities | `validateIsoWeek()`, `getIsoWeekRange()` |
| `web/js/site-content.js` | CMS draft persistence (localStorage) | `saveSiteContent()`, `getSiteContent()` |
| `web/js/apply.js` | Public application form (6 panels) | `ApplicationForm` |
| `web/js/guest-application.js` | Guest flow (no account) | `GuestApplication` |
| `web/js/phone-transfer.js` | Phone QR transfer for ID photos | `PhoneTransfer` |
| `web/js/home.js` | Public website: slider, FAQ, plans | `HomePage` |

---

## 4. YouTube Learning References (By Topic)

### 4.1 Backend Architecture

| Topic | Search Query | Key Concepts |
|-------|--------------|--------------|
| FastAPI + Supabase | "FastAPI Supabase tutorial" | JWT auth, service_role, PostgREST, RLS |
| PostgreSQL RPCs | "PostgreSQL SECURITY DEFINER functions" | `auth.uid()`, row-level security, grants |
| Background Workers | "Python background worker Supabase pg_cron" | Advisory locks, job queues, idempotency |

### 4.2 AI Screening Pipeline

| Stage | Search Query | Key Concepts |
|-------|--------------|--------------|
| OpenAI Responses API | "OpenAI Responses API structured outputs" | `response_format: json_schema`, `strict: true` |
| GPT-4o Vision / Image Analysis | "OpenAI vision API document analysis" | Base64 images, `detail: high`, prompt engineering |
| Azure Document Intelligence | "Azure Document Intelligence prebuilt-idDocument" | REST API, polling, field confidence scores |
| Dynamsoft Document Normalizer | "Dynamsoft Capture Vision document normalization" | License, quadrilateral detection, normalization |

### 4.3 Frontend (Vanilla JS)

| Topic | Search Query | Key Concepts |
|-------|--------------|--------------|
| ES6 Modules | "JavaScript ES6 modules import export" | `type="module"`, dynamic imports |
| Supabase JS Client | "Supabase JavaScript client auth storage" | `supabase.auth`, `supabase.storage`, `supabase.rpc` |
| reCAPTCHA v2 | "Google reCAPTCHA v2 checkbox integration" | Site key, token, `grecaptcha.render()` |

### 4.4 Database & Security

| Topic | Search Query | Key Concepts |
|-------|--------------|--------------|
| Row Level Security | "Supabase RLS policies tutorial" | `USING`, `WITH CHECK`, `auth.uid()` |
| Column-Level Grants | "PostgreSQL column level GRANT SELECT" | `GRANT SELECT (col) ON table TO role` |
| Audit Logging | "PostgreSQL trigger audit log" | `TG_OP`, `OLD/NEW`, `system_logs` |

---

## 4.5 Key API Endpoints (B-01, B-05 & B-06)

### 4.5.1 Application Workflow (`api/index.py`)

| Endpoint | Method | Purpose | Auth |
|----------|--------|---------|------|
| `/api/applications` | POST | Submit new application (guest or customer) | Public / Bearer (customer) |
| `/api/applications` | GET | List applications (role-filtered) | Bearer |
| `/api/applications/{id}` | GET | Get application detail | Bearer |
| `/api/applications/{id}/claim` | POST | Agent claims Pending Review application | Bearer (agent) |
| `/api/applications/{id}/release` | POST | Agent releases claimed application | Bearer (agent) |
| `/api/applications/{id}/status` | POST | Update status (manager/admin transitions) | Bearer (manager/admin) |
| `/api/applications/{id}/resubmit` | POST | Customer resubmits after correction | Bearer (customer) |
| `/api/applications/{id}/decline-correction` | POST | Customer declines correction | Bearer (customer) |
| `/api/applications/{id}/workflow` | GET | Get valid status transitions for UI | Bearer |
| `/api/applications/{id}/history` | GET | Get application history timeline | Bearer |
| `/api/applications/{id}/customer-association` | GET | Check customer account linkage | Bearer (agent/manager) |

### 4.5.2 Authentication & Guest Application (`api/auth.py`)

| Endpoint | Method | Purpose | Auth |
|----------|--------|---------|------|
| `/api/auth/guest-start` | POST | Start guest application with CAPTCHA | Public |
| `/api/auth/verify-captcha` | POST | Verify reCAPTCHA v2 token | Public |
| `/api/auth/request-otp` | POST | Request OTP (signup/login/recovery) | Public |
| `/api/auth/verify-otp` | POST | Verify OTP, return tokens + create session | Public |
| `/api/auth/complete-guest` | POST | Convert guest → customer account | Bearer (customer) |
| `/api/auth/session` | GET | Validate session, return profile | Bearer |
| `/api/auth/logout` | POST | Revoke Supabase Auth + server session | Bearer |

### 4.5.3 Notifications & Offers (`api/communications.py`, `api/offers.py`, `api/notifications_worker.py`)

| Endpoint | Method | Purpose | Auth |
|----------|--------|---------|------|
| `/api/offers` | POST | Create offer (Manager/Admin) | Bearer (manager/admin) |
| `/api/offers` | GET | List offers with filters (Manager/Admin) | Bearer (manager/admin) |
| `/api/offers/{id}` | PATCH | Update offer (Manager/Admin) | Bearer (manager/admin) |
| `/api/offers/{id}` | DELETE | Delete offer (Manager/Admin) | Bearer (manager/admin) |
| `/api/offers/{id}/publish` | POST | Publish offer, queue notifications | Bearer (manager/admin) |
| `/api/notifications/worker` | POST | Worker entry point (claims + processes jobs) | `SCREENING_WORKER_SECRET` |

---

## 5. External Manual Setup & Configuration

### 5.1 Supabase Project Setup (One-Time)

```bash
# 1. Create new Supabase project at supabase.com
# 2. Go to SQL Editor → New Query
# 3. Copy-paste ENTIRE schema.sql → Run
# 4. Verify: Tables created, RLS enabled, RPCs exist
```

**Required Supabase Config:**
- **Auth → Settings**: Enable Email confirmations, disable phone auth
- **Storage**: Create bucket `documents` (private, 12MB, JPEG/PNG/WebP)
- **Storage Policies**: Run policies from schema.sql (original/, correction/, provider-evidence/ paths)
- **Edge Functions**: Not used (all logic in Vercel Functions)

### 5.2 Vercel Deployment

```bash
# 1. Connect GitHub repo to Vercel
# 2. Framework Preset: Other
# 3. Build Command: (empty — no build step)
# 4. Output Directory: web
# 5. Add Environment Variables (see 5.3)
# 6. Deploy → Note the *.vercel.app URL
# 7. Add URL to Google reCAPTCHA admin console (authorized domains)
```

### 5.3 Required Environment Variables (Vercel Dashboard → Settings → Environment Variables)

| Variable | Source | Required For |
|----------|--------|--------------|
| `SUPABASE_URL` | Supabase Project → Settings → API | All backend |
| `SUPABASE_ANON_KEY` | Supabase Project → Settings → API | Frontend config, auth |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase Project → Settings → API | Backend RPCs, worker |
| `OPENAI_API_KEY` | platform.openai.com → API Keys | Screening (GPT-5.4, GPT-6.2-sol) |
| `OPENAI_MODEL` | Set to `gpt-5.4` | Stage 4 reasoning |
| `OPENAI_QUALITY_MODEL` | Set to `gpt-6.2-sol` | Stage 1 quality gate |
| `AZURE_DI_ENDPOINT` | Azure Portal → Document Intelligence | OCR extraction |
| `AZURE_DI_KEY` | Azure Portal → Keys | OCR extraction |
| `DYNAMSOFT_SERVER_LICENSE` | Dynamsoft License Portal | Document normalization |
| `RECAPTCHA_SECRET_KEY` | Google reCAPTCHA Admin → v2 Checkbox | CAPTCHA verification |
| `RECAPTCHA_SITE_KEY` | Google reCAPTCHA Admin → v2 Checkbox | Frontend widget |
| `SMTP_USER` / `SMTP_PASSWORD` | Gmail App Password / SMTP provider | Email notifications |
| `TEXTBEE_API_KEY` | Textbee Dashboard | SMS notifications |
| `LOCATIONIQ_API_KEY` | LocationIQ Dashboard | Address autocomplete |
| `SCREENING_WORKER_SECRET` | Generate: `openssl rand -hex 32` | Worker authentication |
| `PIGEM_RECOVERY_CALLBACK` | Your Vercel URL + `/activate.html` | Password recovery |

### 5.4 Google reCAPTCHA Setup

1. Go to https://www.google.com/recaptcha/admin
2. Create new site → **reCAPTCHA v2** → **"Checkbox"**
3. Add domains: `localhost`, `your-preview.vercel.app`, `your-production.vercel.app`
4. Copy **Site Key** → `RECAPTCHA_SITE_KEY`
5. Copy **Secret Key** → `RECAPTCHA_SECRET_KEY`

### 5.5 OpenAI Models

- **GPT-5.4** (`OPENAI_MODEL`): Stage 4 reasoning — structured output, medium effort
- **GPT-6.2-sol** (`OPENAI_QUALITY_MODEL`): Stage 1 quality gate — vision + reasoning, medium effort
- Both use `/v1/responses` API with `json_schema` strict format

### 5.6 Azure Document Intelligence

1. Create "Document Intelligence" resource in Azure Portal
2. Use **prebuilt-idDocument** model for front, **prebuilt-read** for back
3. Endpoint format: `https://<name>.cognitiveservices.azure.com/`
4. API version: `2024-11-30`

### 5.7 Dynamsoft License

1. Get trial license from https://www.dynamsoft.com/capture-vision/
2. Set `DYNAMSOFT_SERVER_LICENSE` in Vercel
3. Fallback: PIL brightness/contrast if license unavailable

---

## 6. Testing Procedures

### 6.1 Local Syntax Verification (Run Before Every Deploy)

```bash
# Python
cd /mnt/c/pigem-system
python3 -m py_compile api/*.py

# JavaScript
for f in web/js/*.js; do node --check "$f" || exit 1; done
echo "All checks passed"
```

### 6.2 Supabase Local Testing (Optional)

```bash
# Install Supabase CLI
npm install -g supabase

# Start local stack
supabase start

# Apply schema
supabase db reset --linked

# Run worker locally
cd api
python3 -c "import screening_queue; screening_queue.run_one()"
```

### 6.3 Manual Acceptance Test Checklist

| # | Test | Expected Result |
|---|------|-----------------|
| 1 | Open `https://your-preview.vercel.app/apply.html` | Form loads, reCAPTCHA renders |
| 2 | Submit application with valid Gmail + ID photos | Creates application, queues screening |
| 3 | Wait 30-60s, check Admin → Screening UI | Shows triage (GREEN/YELLOW/RED), AI remark |
| 4 | Agent opens application → Review | Sees comparisons, can approve/reject/correct |
| 5 | Manager approves → Encoding → Approve | Status: Approved, provider_ref saved |
| 6 | Customer logs in → My Account | Sees application history, correction if needed |
| 7 | Admin → CMS → Edit Home banner → Save Draft → Publish | Banner updates on public website |
| 8 | Manager → Offers → Create → Publish | Offer created (localStorage demo mode) |
| 9 | Agent → Encoding Prep → Upload proof | File uploaded to `provider-evidence/` |
| 10 | Manager → Referral Links → Create REF- → Approve | Agent sees approved REF- link |

### 6.4 Screening Pipeline Debug Logs

Watch Vercel Function logs for these markers:

```
screening check=<id> stage=quality_gate verdict=fixable score=72
screening check=<id> stage=photo_preparation front=cropped back=cropped
screening check=<id> stage=idp available=True confidence=high
screening check=<id> stage=validation complete
screening check=<id> stage=llm completed=True triage=green
```

### 6.5 Common Issues & Fixes

| Issue | Cause | Fix |
|-------|-------|-----|
| reCAPTCHA "security check could not load" | Preview domain not authorized | Add domain to Google reCAPTCHA admin console, wait 30 min |
| Screening stuck "queued" | Worker not running / env vars missing | Verify `SCREENING_WORKER_SECRET`, `SUPABASE_SERVICE_ROLE_KEY` |
| Azure DI 401/403 | Wrong endpoint/key | Check `AZURE_DI_ENDPOINT` format, regenerate key |
| Dynamsoft license error | Invalid/expired license | Update `DYNAMSOFT_SERVER_LICENSE`, fallback works |
| Email not sending | SMTP creds wrong | Test with `python -c "import mailer; mailer.send_test()"` |
| Notifications not delivering | Worker not running / cron not configured | Add cron to `vercel.json` for `/api/notifications/worker` |
| SMS not sending | Textbee not configured | Verify `TEXTBEE_API_KEY`, `TEXTBEE_DEVICE_ID`, `TEXTBEE_SIM_SLOT_INDEX` |

---

## 7. Key File Locations Quick Reference

```
pigem-system/
├── schema.sql                    ← SINGLE SOURCE OF TRUTH (run in Supabase)
├── api/
│   ├── index.py                  ← Main FastAPI app, all endpoints
│   ├── screening.py              ← 6-stage pipeline orchestrator
│   ├── quality.py                ← Stage 1: GPT-6.2-sol quality gate
│   ├── enhancement.py            ← Stage 2: Dynamsoft + PIL
│   ├── extraction.py             ← Stage 3: Azure DI + fallback
│   ├── comparison.py             ← Stage 4: Field comparison + NLP
│   ├── openai_client.py          ← OpenAI Responses API client
│   ├── screening_queue.py        ← Screening background worker
│   ├── notifications_worker.py   ← Notifications background worker
│   ├── access.py                 ← Auth, docs, RLS helpers
│   ├── site_content.py           ← CMS, forms, announcements API
│   ├── communications.py         ← Email/SMS delivery, templates
│   ├── mailer.py                 ← Gmail SMTP sender
│   ├── textbee.py                ← Textbee SMS gateway
│   └── ... (other modules)
├── web/
│   ├── html/                     ← Portal HTML (admin.html, agent.html, etc.)
│   ├── js/                       ← 14 ES6 modules
│   └── css/                      ← components.css, layout.css
├── docs/
│   ├── DEVELOPMENT_PROGRESS.md   ← Checkpoint history
│   ├── KNOWN_ISSUES.md           ← KI-001 through KI-016
│   └── API_CONTRACTS.md          ← Shared frontend/backend contracts
└── vercel.json                   ← Vercel rewrite rules
```

---

## 8. Next Development Phases (After Manual Testing)

| Phase | Work | Dependencies | Status |
|-------|------|--------------|--------|
| **B-05** | Authentication & Guest Application | Supabase Auth configured | ✅ Syntax-verified |
| **B-06** | Notifications (Gmail + Textbee SMS) + Offers Management | SMTP + Textbee keys | ✅ Syntax-verified |
| **B-07** | AI Screening, Image Enhancement, OCR & Comparison | OpenAI, Azure DI, Dynamsoft | ✅ Syntax-verified |
| **B-08** | Database hardening, RLS audit, cleanup | All tables live | ✅ Syntax-verified |

---

> **Tip:** Bookmark this file. Every setup step, test command, and learning link is here. When something breaks, check the logs against Section 6.4 markers first.