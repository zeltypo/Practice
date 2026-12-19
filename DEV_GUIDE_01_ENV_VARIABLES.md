# PIGEM Development Guide — Part 1: Complete Environment Variables Reference

> **Generated:** 2026-12-19 | **Branch:** `batch1-frontend` | **Status:** All backend B-01 through B-08 implemented (syntax-verified)

---

## 1.1 All Environment Variables Are Required (52 Total)

**There are no "optional" variables.** Every variable in `.env.example` is read by the codebase. Missing any critical variable causes the corresponding health check to return `false` and the API to return `503 Service Unavailable`.

| # | Variable | Source | Example | Health Check Key | If Missing |
|---|----------|--------|---------|------------------|------------|
| 1 | `SUPABASE_URL` | Supabase Dashboard → Settings → API | `https://abcdefghijklmnop.supabase.co` | `supabase_check` | All backend 503 |
| 2 | `SUPABASE_ANON_KEY` | Supabase Dashboard → Settings → API | `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...` | `idp` (indirect) | Frontend auth fails |
| 3 | `SUPABASE_SERVICE_ROLE_KEY` | Supabase Dashboard → Settings → API | `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...` | `supabase_check` | All RPCs 503 |
| 4 | `OPENAI_API_KEY` | platform.openai.com → API Keys | `sk-proj-...` | `openai` | Screening 503 |
| 5 | `OPENAI_MODEL` | **Set to:** `gpt-5.4` | `gpt-5.4` | `openai_model` | Stage 4 fails |
| 6 | `OPENAI_QUALITY_MODEL` | **Set to:** `gpt-6.2-sol` | `gpt-6.2-sol` | `openai_quality_model` | Stage 1 fails |
| 7 | `AZURE_DI_ENDPOINT` | Azure Portal → Document Intelligence | `https://pigem-di.cognitiveservices.azure.com/` | `idp` | OCR returns empty |
| 8 | `AZURE_DI_KEY` | Azure Portal → Keys | `a1b2c3d4e5f6...` | `idp` | OCR returns empty |
| 9 | `DYNAMSOFT_SERVER_LICENSE` | Dynamsoft License Portal | `DLS2eyJvcmdhbml6YXRpb25JZCI6...` | `dynamsoft_configured` | Enhancement falls back to PIL |
| 10 | `RECAPTCHA_SITE_KEY` | Google reCAPTCHA Admin → v2 Checkbox | `6LeOtSQuAAAAAKT1qnD6vPQkTvXC22Zg4XgUumnq` | `recaptcha` | Frontend captcha fails |
| 11 | `RECAPTCHA_SECRET_KEY` | Google reCAPTCHA Admin → v2 Checkbox | `6LeOtSQuAAAAAK...` | `recaptcha` | All forms 403 |
| 12 | `SMTP_HOST` | **Set to:** `smtp.gmail.com` | `smtp.gmail.com` | `smtp` | Email 503 |
| 13 | `SMTP_PORT` | **Set to:** `465` (SSL) or `587` (STARTTLS) | `465` | `smtp` | Email 503 |
| 14 | `SMTP_USER` | Your Gmail address | `pigem.notifications@gmail.com` | `smtp` | Email 503 |
| 15 | `SMTP_PASSWORD` | Gmail App Password (16 chars, no spaces) | `abcd efgh ijkl mnop` | `smtp` | Email 503 |
| 16 | `APP_BASE_URL` | Your Vercel production URL | `https://pigem-seven.vercel.app` | — | Links broken |
| 17 | `PIGEM_RECOVERY_CALLBACK` | `APP_BASE_URL` + `/login.html` | `https://pigem-seven.vercel.app/login.html` | — | Recovery fails |
| 18 | `SCREENING_WORKER_SECRET` | Generate: `openssl rand -hex 32` | `a1b2c3d4e5f6...` | `background_screening` | Workers 503 |
| 19 | `OPENAI_REASONING_EFFORT` | **Set to:** `medium` | `medium` | — | Defaults to medium |
| 20 | `OPENAI_TIMEOUT_SECONDS` | **Set to:** `45` | `45` | — | Defaults to 45 |
| 21 | `SMTP_FROM_NAME` | **Set to:** `PIGEM Combined Facilities Support Services` | `PIGEM Combined Facilities Support Services` | — | Defaults used |
| 22 | `TEXTBEE_API_KEY` | Textbee Dashboard → API Keys | `tb_live_...` | `textbee` | SMS unavailable |
| 23 | `TEXTBEE_DEVICE_ID` | Textbee Dashboard → Devices | `dev_abc123` | `textbee` | SMS unavailable |
| 24 | `TEXTBEE_BASE_URL` | **Set to:** `https://api.textbee.dev/api/v1` | `https://api.textbee.dev/api/v1` | `textbee` | Defaults used |
| 25 | `TEXTBEE_DAILY_LIMIT` | **Set to:** `50` (max 50) | `50` | `textbee` | Rate limit 50 |
| 26 | `TEXTBEE_MONTHLY_LIMIT` | **Set to:** `300` (max 300) | `300` | `textbee` | Rate limit 300 |
| 27 | `TEXTBEE_SIM_SLOT_INDEX` | **Set to:** `0` (0-7) | `0` | `textbee` | Defaults to slot 0 |
| 28 | `SUPABASE_SEND_SMS_HOOK_SECRET` | Generate: `openssl rand -hex 32` | `a1b2c3d4e5f6...` | `phone_enabled` | Phone auth disabled |
| 29 | `PIGEM_PHONE_AUTH_ENABLED` | **Set to:** `1` (enable) | `1` | `phone_enabled` | Phone recovery off |
| 30 | `PIGEM_SMS_MODE` | **Set to:** `textbee` | `textbee` | `sms` in config | SMS off |
| 31 | `PIGEM_GUEST_APPLICATIONS` | **Set to:** `1` (enable) | `1` | `GUEST_APPLICATION_ENABLED` | Guest flow off |
| 32 | `LOCATIONIQ_API_KEY` | LocationIQ Dashboard → API Keys | `pk.xxxxxxxxxxxxxxxx` | `locationiq_configured` | Map fallback only |
| 33 | `PIGEM_PAUSE_NOTIFICATION_API` | **Set to:** `0` (normal) | `0` | — | Pauses all emails if 1 |
| 34 | `VERCEL_PROJECT_PRODUCTION_URL` | Vercel Dashboard → Settings → Domains | `pigem-app.vercel.app` | — | Mailer fallback |
| 35 | `AZURE_DOCUMENT_INTELLIGENCE_ENDPOINT` | Alias for AZURE_DI_ENDPOINT | (same as #7) | `idp` | Fallback key |
| 36 | `AZURE_DOCUMENT_INTELLIGENCE_KEY` | Alias for AZURE_DI_KEY | (same as #8) | `idp` | Fallback key |
| 37 | `AZURE_FORM_RECOGNIZER_ENDPOINT` | Legacy alias | (same as #7) | `idp` | Fallback key |
| 38 | `AZURE_FORM_RECOGNIZER_KEY` | Legacy alias | (same as #8) | `idp` | Fallback key |
| 39 | `GMAIL_USER` | Alias for SMTP_USER | (same as #14) | `smtp` | Fallback key |
| 40 | `GMAIL_APP_PASSWORD` | Alias for SMTP_PASSWORD | (same as #15) | `smtp` | Fallback key |
| 41 | `EMAIL_USER` | Legacy alias | (same as #14) | `smtp` | Fallback key |
| 42 | `EMAIL_PASSWORD` | Legacy alias | (same as #15) | `smtp` | Fallback key |
| 43 | `SMTP_FROM_EMAIL` | Optional sender email override | `noreply@pigem.com` | — | Defaults to SMTP_USER |
| 44 | `OPENAI_DEMO_SCREENING_ENABLED` | **Set to:** `1` (enable) | `1` | `openai` | Screening disabled if 0/false |
| 45 | `DYNAMSOFT_SERVER_LICENSE` | (duplicate entry for clarity) | (same as #9) | `dynamsoft_configured` | — |
| 46 | `PIGEM_SMS_MODE` | (duplicate for emphasis) | (same as #30) | `sms` | — |
| 47 | `PIGEM_PHONE_AUTH_ENABLED` | (duplicate for emphasis) | (same as #29) | `phone_enabled` | — |
| 48 | `TEXTBEE_DAILY_LIMIT` | (duplicate for emphasis) | (same as #25) | `textbee` | — |
| 49 | `TEXTBEE_MONTHLY_LIMIT` | (duplicate for emphasis) | (same as #26) | `textbee` | — |
| 50 | `TEXTBEE_SIM_SLOT_INDEX` | (duplicate for emphasis) | (same as #27) | `textbee` | — |
| 51 | `SUPABASE_SEND_SMS_HOOK_SECRET` | (duplicate for emphasis) | (same as #28) | `phone_enabled` | — |
| 52 | `PIGEM_GUEST_APPLICATIONS` | (duplicate for emphasis) | (same as #31) | `GUEST_APPLICATION_ENABLED` | — |

> **Note:** Items 35-52 are aliases/duplicates that the code accepts for backward compatibility. Configure the primary keys (#1-34) and the aliases will work automatically.

---

## 1.2 Critical Variables That Must Be Exact Values

| Variable | Required Value | Why |
|----------|----------------|-----|
| `OPENAI_MODEL` | `gpt-5.4` | Stage 4 AI reasoning model |
| `OPENAI_QUALITY_MODEL` | `gpt-6.2-sol` | Stage 1 quality gate model |
| `OPENAI_REASONING_EFFORT` | `medium` | Balanced quality/speed |
| `SMTP_HOST` | `smtp.gmail.com` | Hardcoded Gmail-only in mailer.py |
| `SMTP_PORT` | `465` | SSL port (fallback 587 for STARTTLS) |
| `TEXTBEE_BASE_URL` | `https://api.textbee.dev/api/v1` | Hardcoded in textbee.py |
| `PIGEM_SMS_MODE` | `textbee` | `off` disables SMS entirely |
| `PIGEM_PHONE_AUTH_ENABLED` | `1` | Enables phone recovery flow |
| `PIGEM_GUEST_APPLICATIONS` | `1` | Enables guest application flow |
| `OPENAI_DEMO_SCREENING_ENABLED` | `1` | Enables AI screening |
| `PIGEM_PAUSE_NOTIFICATION_API` | `0` | `1` pauses all notifications |

---

## 1.3 Where Each Variable Is Used in Code

### Supabase Variables
- `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` → `api/access.py:21-26` (`service_settings()`), `api/auth.py:86-101` (`_supabase_settings()`, `_supabase_anon_headers()`), `api/index.py:807` (`health()` endpoint), `api/config.js` endpoint

### OpenAI Variables
- `OPENAI_API_KEY`, `OPENAI_MODEL`, `OPENAI_QUALITY_MODEL`, `OPENAI_REASONING_EFFORT`, `OPENAI_TIMEOUT_SECONDS`, `OPENAI_DEMO_SCREENING_ENABLED` → `api/openai_client.py:13-32` (`configured_model()`, `configured_quality_model()`, `is_configured()`, `complete_with_meta()`)

### Azure Document Intelligence
- `AZURE_DI_ENDPOINT`, `AZURE_DI_KEY` (and legacy aliases) → `api/extraction.py:15-30` (`_azure_endpoint()`, `_azure_key()`)

### Dynamsoft
- `DYNAMSOFT_SERVER_LICENSE` → `api/enhancement.py:25-26` (`is_configured()`)

### reCAPTCHA
- `RECAPTCHA_SITE_KEY` → `api/index.py:786` (browser config), `web/js/config.js:37` (frontend fallback)
- `RECAPTCHA_SECRET_KEY` → `api/access.py:321-323` (`is_recaptcha_configured()`), `api/auth.py:104-130` (`_verify_recaptcha_v2()`)

### Gmail SMTP
- `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM_NAME`, `SMTP_FROM_EMAIL` (and aliases `GMAIL_USER`, `GMAIL_APP_PASSWORD`, `EMAIL_USER`, `EMAIL_PASSWORD`) → `api/mailer.py:10-41` (`_get_smtp_*()` functions)

### Textbee SMS
- `TEXTBEE_API_KEY`, `TEXTBEE_DEVICE_ID`, `TEXTBEE_BASE_URL`, `TEXTBEE_DAILY_LIMIT`, `TEXTBEE_MONTHLY_LIMIT`, `TEXTBEE_SIM_SLOT_INDEX` → `api/textbee.py:24-37` (`settings()`)

### App URLs
- `APP_BASE_URL` → `api/communications.py:79-86` (`portal_url()`), `api/mailer.py:55-59` (`_get_app_base_url()`)
- `PIGEM_RECOVERY_CALLBACK` → `api/access.py:161-166` (`request_recovery()`), `api/auth.py:196-198` (`request_otp()`)
- `VERCEL_PROJECT_PRODUCTION_URL` → `api/mailer.py:56-58` (fallback base URL)

### Worker Secrets
- `SCREENING_WORKER_SECRET` → `api/index.py:863-868` (screening worker), `api/index.py:889-897` (notifications worker)

### Feature Flags
- `PIGEM_SMS_MODE`, `PIGEM_PHONE_AUTH_ENABLED`, `PIGEM_GUEST_APPLICATIONS`, `PIGEM_PAUSE_NOTIFICATION_API`, `OPENAI_DEMO_SCREENING_ENABLED` → Multiple files
- `LOCATIONIQ_API_KEY` → `api/index.py:823` (health check), `web/js/config.js` (map)
- `SUPABASE_SEND_SMS_HOOK_SECRET` → `api/communications.py:161` (`phone_enabled()`)

---

## 1.4 Environment Variable Validation

The system checks configuration at these entry points:

| Check | Location | Returns |
|-------|----------|---------|
| `access.is_configured()` | `api/access.py:356` | `True` if Supabase URL + anon key set |
| `access.is_recaptcha_configured()` | `api/access.py:360` | `True` if RECAPTCHA_SECRET_KEY set |
| `screening.is_available()` | `api/screening.py:570` | `True` if OpenAI configured |
| `extraction.is_configured()` | `api/extraction.py:33-34` | `True` if Azure DI configured |
| `enhancement.is_configured()` | `api/enhancement.py:25-26` | `True` if Dynamsoft configured |
| `mailer.is_configured()` | `api/mailer.py:75-77` | `True` if SMTP_USER + SMTP_PASSWORD set |
| `textbee.configured()` | `api/textbee.py:40-45` | `True` if Textbee credentials valid |
| `notifications_worker.enabled()` | `api/notifications_worker.py:10-14` | `True` if Supabase + worker secret set |
| `screening_queue.enabled()` | `api/screening_queue.py:12-15` | `True` if Supabase + worker secret set |

**Health Check Endpoint:** `GET /api/health` returns all configuration statuses:
```json
{
  "openai": true,
  "idp": true,
  "recaptcha": true,
  "smtp": true,
  "supabase_check": true,
  "auto_screening_ready": true,
  "dynamsoft_configured": true,
  "locationiq_configured": true,
  "textbee": true,
  "background_screening": true,
  "active_screenings": 0
}
```

**Config Endpoint:** `GET /api/config.js` returns frontend config (must not have empty strings):
```javascript
window.PIGEM_CONFIG = {
  "SUPABASE_URL": "https://xxx.supabase.co",
  "SUPABASE_ANON_KEY": "eyJ...",
  "RECAPTCHA_SITE_KEY": "6Le...",
  "LOCATIONIQ_API_KEY": "pk...",
  "DOCUMENT_LIMIT": 12000000,
  "IMAGE_MIME": {"JPEG":"image/jpeg","PNG":"image/png","WEBP":"image/webp"},
  "PHONE_TRANSFER_LIMIT": 5,
  "PHONE_AUTH_ENABLED": true,
  "SMS_UPDATES_ENABLED": true,
  "GUEST_APPLICATION_ENABLED": true
};
```

---

## 1.5 Generating Secrets

```bash
# SCREENING_WORKER_SECRET (32 bytes = 64 hex chars)
openssl rand -hex 32

# SUPABASE_SEND_SMS_HOOK_SECRET (32 bytes = 64 hex chars)
openssl rand -hex 32

# For local .env file (never commit!)
cp .env.example .env
# Edit .env with your actual values
```

---

## 1.6 Vercel Environment Variables Setup

**Go to:** Vercel Dashboard → Your Project → Settings → Environment Variables

Add **all 34 primary variables** for **all three environments**: Preview, Production, Development

| Variable | Preview | Production | Development |
|----------|---------|------------|-------------|
| `SUPABASE_URL` | ✅ | ✅ | ✅ |
| `SUPABASE_ANON_KEY` | ✅ | ✅ | ✅ |
| `SUPABASE_SERVICE_ROLE_KEY` | ✅ | ✅ | ✅ |
| `OPENAI_API_KEY` | ✅ | ✅ | ✅ |
| `OPENAI_MODEL` | ✅ | ✅ | ✅ |
| `OPENAI_QUALITY_MODEL` | ✅ | ✅ | ✅ |
| `AZURE_DI_ENDPOINT` | ✅ | ✅ | ✅ |
| `AZURE_DI_KEY` | ✅ | ✅ | ✅ |
| `DYNAMSOFT_SERVER_LICENSE` | ✅ | ✅ | ✅ |
| `RECAPTCHA_SITE_KEY` | ✅ | ✅ | ✅ |
| `RECAPTCHA_SECRET_KEY` | ✅ | ✅ | ✅ |
| `SMTP_HOST` | ✅ | ✅ | ✅ |
| `SMTP_PORT` | ✅ | ✅ | ✅ |
| `SMTP_USER` | ✅ | ✅ | ✅ |
| `SMTP_PASSWORD` | ✅ | ✅ | ✅ |
| `APP_BASE_URL` | Preview URL | Production URL | `http://localhost:3000` |
| `PIGEM_RECOVERY_CALLBACK` | Preview + `/login.html` | Production + `/login.html` | `http://localhost:3000/login.html` |
| `SCREENING_WORKER_SECRET` | ✅ | ✅ | ✅ |
| `TEXTBEE_API_KEY` | ✅ | ✅ | ✅ |
| `TEXTBEE_DEVICE_ID` | ✅ | ✅ | ✅ |
| `TEXTBEE_BASE_URL` | ✅ | ✅ | ✅ |
| `TEXTBEE_DAILY_LIMIT` | ✅ | ✅ | ✅ |
| `TEXTBEE_MONTHLY_LIMIT` | ✅ | ✅ | ✅ |
| `TEXTBEE_SIM_SLOT_INDEX` | ✅ | ✅ | ✅ |
| `SUPABASE_SEND_SMS_HOOK_SECRET` | ✅ | ✅ | ✅ |
| `PIGEM_PHONE_AUTH_ENABLED` | ✅ | ✅ | ✅ |
| `PIGEM_SMS_MODE` | ✅ | ✅ | ✅ |
| `PIGEM_GUEST_APPLICATIONS` | ✅ | ✅ | ✅ |
| `LOCATIONIQ_API_KEY` | ✅ | ✅ | ✅ |
| `PIGEM_PAUSE_NOTIFICATION_API` | ✅ | ✅ | ✅ |
| `VERCEL_PROJECT_PRODUCTION_URL` | ✅ | ✅ | ✅ |
| `OPENAI_REASONING_EFFORT` | ✅ | ✅ | ✅ |
| `OPENAI_TIMEOUT_SECONDS` | ✅ | ✅ | ✅ |
| `SMTP_FROM_NAME` | ✅ | ✅ | ✅ |

**Important:** After adding variables, **redeploy** (Vercel → Deployments → Redeploy) for changes to take effect. The `/api/health` and `/api/config.js` endpoints will only reflect new values after redeployment.