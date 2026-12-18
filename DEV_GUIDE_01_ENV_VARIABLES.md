# PIGEM Development Guide — Part 1: Complete Environment Variables Reference

> **Generated:** 2026-12-18 | **Branch:** `batch1-frontend` | **Status:** All backend B-01 through B-08 implemented (syntax-verified)

---

## 1.1 Required Environment Variables (Must Configure)

These variables are **mandatory** — the system will return "service unavailable" errors without them.

| Variable | Source | Example | Used By |
|----------|--------|---------|---------|
| `SUPABASE_URL` | Supabase Dashboard → Settings → API | `https://abcdefghijklmnop.supabase.co` | All backend modules, `api/config.js` endpoint |
| `SUPABASE_ANON_KEY` | Supabase Dashboard → Settings → API | `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...` | Frontend config, public auth, `api/config.js` |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase Dashboard → Settings → API | `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...` | Backend RPCs, workers, admin operations |
| `OPENAI_API_KEY` | platform.openai.com → API Keys | `sk-proj-...` | Screening pipeline (GPT-5.4, GPT-6.2-sol) |
| `OPENAI_MODEL` | **Set to:** `gpt-5.4` | `gpt-5.4` | Stage 4 AI reasoning |
| `OPENAI_QUALITY_MODEL` | **Set to:** `gpt-6.2-sol` | `gpt-6.2-sol` | Stage 1 quality gate |
| `AZURE_DI_ENDPOINT` | Azure Portal → Document Intelligence | `https://pigem-di.cognitiveservices.azure.com/` | OCR extraction (Stage 3) |
| `AZURE_DI_KEY` | Azure Portal → Keys | `a1b2c3d4e5f6...` | OCR extraction |
| `DYNAMSOFT_SERVER_LICENSE` | Dynamsoft License Portal | `DLS2eyJvcmdhbml6YXRpb25JZCI6...` | Document normalization (Stage 2) |
| `RECAPTCHA_SITE_KEY` | Google reCAPTCHA Admin → v2 Checkbox | `6LeOtSQuAAAAAKT1qnD6vPQkTvXC22Zg4XgUumnq` | Frontend widget (public) |
| `RECAPTCHA_SECRET_KEY` | Google reCAPTCHA Admin → v2 Checkbox | `6LeOtSQuAAAAAK...` | Server verification (private) |
| `SMTP_HOST` | **Set to:** `smtp.gmail.com` | `smtp.gmail.com` | Gmail SMTP |
| `SMTP_PORT` | **Set to:** `465` (SSL) or `587` (STARTTLS) | `465` | SMTP port |
| `SMTP_USER` | Your Gmail address | `pigem.notifications@gmail.com` | SMTP username |
| `SMTP_PASSWORD` | Gmail App Password (16 chars) | `abcd efgh ijkl mnop` | SMTP password |
| `APP_BASE_URL` | Your Vercel production URL | `https://pigem-seven.vercel.app` | Links, callbacks, CORS |
| `PIGEM_RECOVERY_CALLBACK` | `APP_BASE_URL` + `/login.html` | `https://pigem-seven.vercel.app/login.html` | Password recovery redirect |
| `SCREENING_WORKER_SECRET` | Generate: `openssl rand -hex 32` | `a1b2c3d4e5f6...` | Worker auth (Bearer token) |

---

## 1.2 Optional Environment Variables (Have Defaults)

| Variable | Default | Purpose |
|----------|---------|---------|
| `OPENAI_REASONING_EFFORT` | `medium` | OpenAI reasoning effort (low/medium/high) |
| `OPENAI_TIMEOUT_SECONDS` | `45` | Request timeout |
| `SMTP_FROM_NAME` | `PIGEM Combined Facilities Support Services` | Sender display name |
| `TEXTBEE_API_KEY` | *(empty)* | SMS gateway — **required only for SMS** |
| `TEXTBEE_DEVICE_ID` | *(empty)* | Registered Android device ID |
| `TEXTBEE_BASE_URL` | `https://api.textbee.dev/api/v1` | Textbee API base |
| `TEXTBEE_DAILY_LIMIT` | `50` | Daily SMS limit |
| `TEXTBEE_MONTHLY_LIMIT` | `300` | Monthly SMS limit |
| `TEXTBEE_SIM_SLOT_INDEX` | `0` | SIM slot (0-7) |
| `SUPABASE_SEND_SMS_HOOK_SECRET` | *(empty)* | Webhook secret for SMS delivery |
| `PIGEM_PHONE_AUTH_ENABLED` | `0` | Enable phone auth (1=on, 0=off) |
| `PIGEM_SMS_MODE` | `off` | `off`, `simulated`, or `textbee` |
| `PIGEM_GUEST_APPLICATIONS` | `0` | Enable guest flow (1=on, 0=off) |
| `LOCATIONIQ_API_KEY` | *(empty)* | Address autocomplete (optional fallback) |
| `PIGEM_PAUSE_NOTIFICATION_API` | `0` | Pause all emails (1=paused) |
| `VERCEL_PROJECT_PRODUCTION_URL` | *(auto)* | Used by mailer for base URL |

---

## 1.3 Where Each Variable Is Used in Code

### Supabase Variables
- `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` → `api/access.py:21-26` (`service_settings()`), `api/auth.py:86-101` (`_supabase_settings()`, `_supabase_anon_headers()`), `api/index.py:807` (`health()` endpoint), `api/config.js` endpoint

### OpenAI Variables
- `OPENAI_API_KEY`, `OPENAI_MODEL`, `OPENAI_QUALITY_MODEL`, `OPENAI_REASONING_EFFORT`, `OPENAI_TIMEOUT_SECONDS` → `api/openai_client.py:13-32` (`configured_model()`, `configured_quality_model()`, `is_configured()`, `complete_with_meta()`)

### Azure Document Intelligence
- `AZURE_DI_ENDPOINT`, `AZURE_DI_KEY` → `api/extraction.py` (OCR extraction Stage 3)

### Dynamsoft
- `DYNAMSOFT_SERVER_LICENSE` → `api/enhancement.py` (Document normalization Stage 2)

### reCAPTCHA
- `RECAPTCHA_SITE_KEY` → `api/index.py:786` (browser config), `web/js/config.js:37` (frontend fallback)
- `RECAPTCHA_SECRET_KEY` → `api/access.py:321-323` (`is_recaptcha_configured()`), `api/auth.py:104-130` (`_verify_recaptcha_v2()`)

### Gmail SMTP
- `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM_NAME` → `api/mailer.py:10-41` (`_get_smtp_*()` functions)

### Textbee SMS
- `TEXTBEE_API_KEY`, `TEXTBEE_DEVICE_ID`, `TEXTBEE_BASE_URL`, `TEXTBEE_DAILY_LIMIT`, `TEXTBEE_MONTHLY_LIMIT`, `TEXTBEE_SIM_SLOT_INDEX` → `api/textbee.py:24-37` (`settings()`)

### App URLs
- `APP_BASE_URL` → `api/communications.py:79-86` (`portal_url()`), `api/mailer.py:55-59` (`_get_app_base_url()`)
- `PIGEM_RECOVERY_CALLBACK` → `api/access.py:161-166` (`request_recovery()`), `api/auth.py:196-198` (`request_otp()`)

### Worker Secrets
- `SCREENING_WORKER_SECRET` → `api/index.py:863-868` (screening worker), `api/index.py:889-897` (notifications worker)

---

## 1.4 Environment Variable Validation

The system checks configuration at these entry points:

| Check | Location | Returns |
|-------|----------|---------|
| `access.is_configured()` | `api/access.py:356` | `True` if Supabase URL + anon key set |
| `access.is_recaptcha_configured()` | `api/access.py:360` | `True` if RECAPTCHA_SECRET_KEY set |
| `screening.is_available()` | `api/screening.py` | `True` if OpenAI configured |
| `extraction.is_configured()` | `api/extraction.py` | `True` if Azure DI configured |
| `enhancement.is_configured()` | `api/enhancement.py` | `True` if Dynamsoft configured |
| `mailer.is_configured()` | `api/mailer.py:75-77` | `True` if SMTP_USER + SMTP_PASSWORD set |
| `textbee.configured()` | `api/textbee.py:40-45` | `True` if Textbee credentials valid |
| `notifications_worker.enabled()` | `api/notifications_worker.py:10-14` | `True` if Supabase + worker secret set |
| `screening_queue.enabled()` | `api/screening_queue.py` | `True` if Supabase + worker secret set |

**Health Check Endpoint:** `GET /api/health` returns all configuration statuses:
```json
{
  "openai": true,
  "idp": true,
  "recaptcha": true,
  "smtp": true,
  "supabase_check": true,
  "auto_screening_ready": true,
  ...
}
```

---

## 1.5 Generating Secrets

```bash
# SCREENING_WORKER_SECRET (32 bytes = 64 hex chars)
openssl rand -hex 32

# For local .env file (never commit!)
cp .env.example .env
# Edit .env with your actual values
```

---

## 1.6 Vercel Environment Variables Setup

**Go to:** Vercel Dashboard → Your Project → Settings → Environment Variables

Add each variable for **all three environments**: Preview, Production, Development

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

**Important:** After adding variables, **redeploy** (Vercel → Deployments → Redeploy) for changes to take effect.