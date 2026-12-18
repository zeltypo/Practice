# PIGEM Development Guide — Part 4: API Integrations Setup Guide

---

## 4.1 OpenAI API (GPT-5.4 + GPT-6.2-sol)

### 4.1.1 Get API Key
1. Go to https://platform.openai.com/api-keys
2. Create new secret key
3. Copy key (starts with `sk-proj-` or `sk-`)

### 4.1.2 Required Models
| Model | Environment Variable | Purpose |
|-------|---------------------|---------|
| GPT-5.4 | `OPENAI_MODEL` | Stage 4: Screening reasoning, remarks, recommendations |
| GPT-6.2-sol | `OPENAI_QUALITY_MODEL` | Stage 1: Image quality gate (vision + reasoning) |

### 4.1.3 Configure in Vercel
```
OPENAI_API_KEY=sk-proj-xxxxxxxxxxxxx
OPENAI_MODEL=gpt-5.4
OPENAI_QUALITY_MODEL=gpt-6.2-sol
OPENAI_REASONING_EFFORT=medium
OPENAI_TIMEOUT_SECONDS=45
```

### 4.1.4 How It's Used in Code
- `api/openai_client.py` — Main client with Responses API
- `api/quality.py` — Stage 1 quality gate (`assess_document_uploads()`)
- `api/screening.py` — Stage 6 AI reasoning (`OpenAIScreeningService`)

### 4.1.5 API Format Used
- **Endpoint:** `https://api.openai.com/v1/responses` (primary)
- **Fallback:** `https://api.openai.com/v1/chat/completions`
- **Format:** `json_schema` with `strict: true`
- **Authentication:** Bearer token in Authorization header

### 4.1.6 Troubleshooting
| Error | Fix |
|-------|-----|
| `401 Unauthorized` | Invalid API key, check Vercel env var |
| `429 Rate Limited` | Wait, check usage at platform.openai.com |
| `400 Bad Request` | Model name wrong, check `OPENAI_MODEL` value |
| `Timeout` | Increase `OPENAI_TIMEOUT_SECONDS` |

---

## 4.2 Google reCAPTCHA v2 Checkbox

### 4.2.1 Create reCAPTCHA Site
1. Go to https://www.google.com/recaptcha/admin
2. Click **"+"** → Create new site
3. **Label:** `PIGEM Production` (or Preview)
4. **reCAPTCHA Type:** **v2** → **"Checkbox"** (NOT v3!)
5. **Domains:** Add all:
   - `localhost`
   - `your-preview.vercel.app`
   - `your-production.vercel.app`
   - `your-custom-domain.com`
6. Submit

### 4.2.2 Get Keys
| Key | Variable | Where Used |
|-----|----------|------------|
| **Site Key** | `RECAPTCHA_SITE_KEY` | Frontend (`web/js/config.js:37`), `/api/config.js` |
| **Secret Key** | `RECAPTCHA_SECRET_KEY` | Backend (`api/access.py`, `api/auth.py`) |

### 4.2.3 Configure in Vercel
```
RECAPTCHA_SITE_KEY=6LeOtSQuAAAAAKT1qnD6vPQkTvXC22Zg4XgUumnq
RECAPTCHA_SECRET_KEY=6LeOtSQuAAAAAxxxxxxxxxxxxxxxxxxxxxxx
```

### 4.2.4 How It's Used in Code
- **Frontend:** `web/js/secure-access.js` → `renderCaptchaBox()`, `grecaptcha.render()`
- **Backend Verification:** `api/access.py:324-365` (`verify_recaptcha()`), `api/auth.py:104-130` (`_verify_recaptcha_v2()`)
- **Endpoints:** `POST /api/verify-captcha`, `POST /api/auth/verify-captcha`

### 4.2.5 Troubleshooting
| Error | Fix |
|-------|-----|
| `reCAPTCHA: security check could not load` | Domain not authorized — add to Google console, wait 30 min |
| `CAPTCHA verification is not configured` | `RECAPTCHA_SECRET_KEY` missing in Vercel |
| `Complete the security check` | Token invalid/expired — re-render widget |
| `score: 0.1` (if v3) | You're using v2 checkbox, not v3 — ignore score |

---

## 4.3 Azure Document Intelligence (OCR)

### 4.3.1 Create Azure Resource
1. Go to https://portal.azure.com
2. Search **"Document Intelligence"** → Create
3. **Name:** `pigem-di`
4. **Pricing Tier:** `S0` (standard) or `F0` (free tier - 500 pages/mo)
5. **Region:** Same as Supabase (e.g., Southeast Asia)

### 4.3.2 Get Credentials
**Go to:** Resource → Keys and Endpoint

| Value | Variable |
|-------|----------|
| **Endpoint** | `AZURE_DI_ENDPOINT` (e.g., `https://pigem-di.cognitiveservices.azure.com/`) |
| **Key 1** or **Key 2** | `AZURE_DI_KEY` |

### 4.3.3 Configure in Vercel
```
AZURE_DI_ENDPOINT=https://pigem-di.cognitiveservices.azure.com/
AZURE_DI_KEY=a1b2c3d4e5f6g7h8i9j0...
```

### 4.3.4 How It's Used in Code
- `api/extraction.py` — `extract_id_document()` (Stage 3)
- **Models Used:** `prebuilt-idDocument` (front), `prebuilt-read` (back)
- **API Version:** `2024-11-30`

### 4.3.5 Troubleshooting
| Error | Fix |
|-------|-----|
| `401/403` | Wrong endpoint format or key — check trailing slash on endpoint |
| `InvalidImage` | Image format/size — max 12MB, JPEG/PNG/WebP |
| `QuotaExceeded` | Free tier limit — upgrade to S0 |

---

## 4.4 Dynamsoft Document Normalizer

### 4.4.1 Get License
1. Go to https://www.dynamsoft.com/capture-vision/
2. Start free trial or purchase
3. Get **Server License Key**

### 4.4.2 Configure in Vercel
```
DYNAMSOFT_SERVER_LICENSE=DLS2eyJvcmdhbml6YXRpb25JZCI6...
```

### 4.4.3 How It's Used in Code
- `api/enhancement.py` — `prepare_photo()` (Stage 2)
- **Features:** Deskew, crop, perspective correction
- **Fallback:** PIL brightness/contrast if license invalid

### 4.4.4 Troubleshooting
| Error | Fix |
|-------|-----|
| `License expired` | Renew license at Dynamsoft portal |
| `Invalid license` | Check key format, no extra spaces |
| `Module not found` | `pip install dynamsoft-capture-vision-bundle` |

---

## 4.5 Textbee SMS Gateway

### 4.5.1 Setup Textbee
1. Install **Textbee app** on Android phone (from GitHub releases or Play Store)
2. Create account at https://textbee.dev
3. Register device in app → Get **Device ID**
4. Get **API Key** from dashboard
5. Insert SIM card in phone (Philippine number: +639xxxxxxxxx)

### 4.5.2 Configure in Vercel
```
TEXTBEE_API_KEY=your-api-key
TEXTBEE_DEVICE_ID=your-device-id
TEXTBEE_BASE_URL=https://api.textbee.dev/api/v1
TEXTBEE_DAILY_LIMIT=50
TEXTBEE_MONTHLY_LIMIT=300
TEXTBEE_SIM_SLOT_INDEX=0
SUPABASE_SEND_SMS_HOOK_SECRET=generate-with-openssl-rand-hex-32
PIGEM_SMS_MODE=textbee
PIGEM_PHONE_AUTH_ENABLED=1
```

### 4.5.3 How It's Used in Code
- `api/textbee.py` — Gateway class (`send()`, `track()`, `device()`)
- `api/communications.py` — `send_textbee()`, `deliver_queued()`
- `api/notifications_worker.py` — SMS delivery for critical statuses

### 4.5.4 SMS Message Templates
| Status | SMS Template |
|--------|--------------|
| Pending Review | `PIGEM REF: We received your application.` |
| Needs Correction | `PIGEM REF: Sign in to see what needs correction.` |
| Approved | `PIGEM REF: Your application was approved. Sign in for next steps.` |
| Rejected | `PIGEM REF: A decision is available. Sign in for instructions.` |

### 4.5.5 Troubleshooting
| Error | Fix |
|-------|-----|
| `invalid_credentials` | Wrong API key |
| `device_offline` | Phone not connected to internet |
| `sim_slot_empty` | SIM not in slot 0 |
| `quota_exhausted` | Daily/monthly limit reached |
| `acceptance_unknown` | Network timeout — retry |

---

## 4.6 Gmail SMTP (Email Notifications)

### 4.6.1 Create Gmail App Password
1. Go to https://myaccount.google.com/security
2. Enable **2-Step Verification**
3. Go to **App Passwords** → Create new
4. Name: `PIGEM Vercel`
5. Copy **16-character password** (no spaces)

### 4.6.2 Configure in Vercel
```
SMTP_HOST=smtp.gmail.com
SMTP_PORT=465
SMTP_USER=pigem.notifications@gmail.com
SMTP_PASSWORD=abcd efgh ijkl mnop
SMTP_FROM_NAME=PIGEM Combined Facilities Support Services
```

### 4.6.3 How It's Used in Code
- `api/mailer.py` — `send()` with templates (OTP, activation, correction, status_update, promo)
- `api/communications.py` — `deliver_queued()` for application notifications
- `api/notifications_worker.py` — Email delivery for all notifications

### 4.6.4 Email Templates
| Template | Trigger |
|----------|---------|
| OTP | Signup, login, recovery |
| Activation | New customer application |
| Correction | Status → Needs Correction |
| Status Update | Approved, Rejected, Encoding, Resubmitted |
| Promo | Manager publishes offer |

### 4.6.5 Troubleshooting
| Error | Fix |
|-------|-----|
| `Authentication failed` | Wrong app password — regenerate |
| `Connection timeout` | Port 465 blocked — try 587 with STARTTLS |
| `Sender address rejected` | SMTP_USER must match authenticated account |
| `Daily limit exceeded` | Gmail limit: 500/day (free), 2000/day (Workspace) |

---

## 4.7 LocationIQ (Optional - Address Autocomplete)

### 4.7.1 Get API Key
1. Go to https://locationiq.com
2. Sign up → Get API key

### 4.7.2 Configure in Vercel
```
LOCATIONIQ_API_KEY=pk.xxxxxxxxxxxxx
```

### 4.7.3 How It's Used
- `web/js/config.js:35` — Frontend map autocomplete
- `api/index.py:786` — Passed to browser config
- **Fallback:** Built-in service area list if not configured

---

## 4.8 API Integration Verification Checklist

Run after all keys configured:

```bash
# Test all integrations via health endpoint
curl https://your-app.vercel.app/api/health

# Expected response:
{
  "openai": true,
  "openai_model": "gpt-5.4",
  "openai_quality_model": "gpt-6.2-sol",
  "idp": true,
  "idp_provider": "azure",
  "dynamsoft_configured": true,
  "recaptcha": true,
  "smtp": true,
  "supabase_check": true,
  "auto_screening_ready": true,
  "background_screening": true
}
```

**If any are `false`:** Check corresponding environment variable in Vercel.