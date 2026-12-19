# PIGEM Development Guide — Part 3: Vercel Deployment Complete Guide

---

## 3.1 Connect Repository to Vercel

1. Go to https://vercel.com/dashboard
2. Click **"Add New..."** → **"Project"**
3. Import from GitHub: `your-org/pigem-system`
4. **Framework Preset:** `Other`
5. **Build Command:** *(leave empty — no build step)*
6. **Output Directory:** `web`
7. **Install Command:** *(leave empty)*
8. Click **"Deploy"**

---

## 3.2 Vercel Project Settings

**Go to:** Project → Settings → General

| Setting | Value |
|---------|-------|
| **Project Name** | `pigem-system` |
| **Framework** | Other |
| **Root Directory** | `./` |
| **Build Command** | *(empty)* |
| **Output Directory** | `web` |
| **Install Command** | *(empty)* |
| **Development Command** | `cd api && python3 -m uvicorn index:app --reload --port 3000` |

---

## 3.3 Configure Environment Variables

**Go to:** Project → Settings → Environment Variables

**Add each variable for ALL environments:** Preview, Production, Development

### Required Variables (from Part 1)

| Variable | Preview Value | Production Value | Development Value |
|----------|---------------|------------------|-------------------|
| `SUPABASE_URL` | Preview Supabase URL | Production Supabase URL | `http://localhost:54321` (local) |
| `SUPABASE_ANON_KEY` | Preview anon key | Production anon key | Local anon key |
| `SUPABASE_SERVICE_ROLE_KEY` | Preview service key | Production service key | Local service key |
| `OPENAI_API_KEY` | Same for all | Same for all | Same for all |
| `OPENAI_MODEL` | `gpt-5.4` | `gpt-5.4` | `gpt-5.4` |
| `OPENAI_QUALITY_MODEL` | `gpt-6.2-sol` | `gpt-6.2-sol` | `gpt-6.2-sol` |
| `AZURE_DI_ENDPOINT` | Same for all | Same for all | Same for all |
| `AZURE_DI_KEY` | Same for all | Same for all | Same for all |
| `DYNAMSOFT_SERVER_LICENSE` | Same for all | Same for all | Same for all |
| `RECAPTCHA_SITE_KEY` | Same for all | Same for all | Same for all |
| `RECAPTCHA_SECRET_KEY` | Same for all | Same for all | Same for all |
| `SMTP_HOST` | `smtp.gmail.com` | `smtp.gmail.com` | `smtp.gmail.com` |
| `SMTP_PORT` | `465` | `465` | `465` |
| `SMTP_USER` | Your Gmail | Your Gmail | Your Gmail |
| `SMTP_PASSWORD` | Gmail App Password | Gmail App Password | Gmail App Password |
| `APP_BASE_URL` | `https://pigem-preview.vercel.app` | `https://pigem.vercel.app` | `http://localhost:3000` |
| `PIGEM_RECOVERY_CALLBACK` | `https://pigem-preview.vercel.app/login.html` | `https://pigem.vercel.app/login.html` | `http://localhost:3000/login.html` |
| `SCREENING_WORKER_SECRET` | `openssl rand -hex 32` | `openssl rand -hex 32` (DIFFERENT!) | `openssl rand -hex 32` |

### SMS Variables (Required for All Environments)

| Variable | Preview | Production | Development |
|----------|---------|------------|-------------|
| `TEXTBEE_API_KEY` | Test device key | Production device key | Test device key |
| `TEXTBEE_DEVICE_ID` | Test device ID | Production device ID | Test device ID |
| `TEXTBEE_SIM_SLOT_INDEX` | `0` | `0` | `0` |
| `PIGEM_SMS_MODE` | `textbee` | `textbee` | `textbee` |
| `PIGEM_PHONE_AUTH_ENABLED` | `1` | `1` | `1` |

> **Note:** `PIGEM_SMS_MODE` MUST be `textbee` in all environments for SMS to work. `simulated` mode only works locally and returns fake success. `off` disables SMS entirely.

---

## 3.4 Vercel.json Configuration (Already in Repo)

The `vercel.json` at root handles routing:

```json
{
  "functions": {
    "api/index.py": {
      "maxDuration": 300,
      "excludeFiles": "web/**"
    }
  },
  "rewrites": [
    { "source": "/api/(.*)", "destination": "/api/index" },
    { "source": "/(health|verify-captcha|screen-async|screen|notify|polite-remark)", "destination": "/api/index" },
    { "source": "/", "destination": "/web/html/index.html" },
    { "source": "/html/css/(.*)", "destination": "/web/css/$1" },
    { "source": "/css/(.*)", "destination": "/web/css/$1" },
    { "source": "/html/js/(.*)", "destination": "/web/js/$1" },
    { "source": "/js/(.*)", "destination": "/web/js/$1" },
    { "source": "/html/(.*)", "destination": "/web/html/$1" },
    { "source": "/(index|about|apply|privacy|login|activate|customer|staff-login|agent|manager|admin-login|admin|agent-register)\\.html", "destination": "/web/html/$1.html" },
    { "source": "/(index|about|apply|privacy|login|activate|customer|staff-login|agent|manager|admin-login|admin|agent-register)", "destination": "/web/html/$1.html" }
  ]
}
```

**Key Points:**
- Python function timeout: 300 seconds (5 min) for screening
- All `/api/*` routes → `api/index.py` (FastAPI app)
- Static files served from `web/` directory
- HTML files served from `web/html/`

---

## 3.5 Configure Cron Jobs for Workers

**Go to:** Project → Settings → Cron Jobs

Add these cron jobs (requires Vercel Pro for production):

### Screening Worker (every 5 minutes)
```
Path: /api/screen/worker
Schedule: */5 * * * *
Method: POST
Headers: Authorization: Bearer YOUR_SCREENING_WORKER_SECRET
```

### Notifications Worker (every 10 minutes)
```
Path: /api/notifications/worker
Schedule: */10 * * * *
Method: POST
Headers: Authorization: Bearer YOUR_SCREENING_WORKER_SECRET
```

**Alternative: Use `vercel.json` crons (if supported):**
```json
{
  "crons": [
    {
      "path": "/api/screen/worker",
      "schedule": "*/5 * * * *"
    },
    {
      "path": "/api/notifications/worker",
      "schedule": "*/10 * * * *"
    }
  ]
}
```

> **Note:** The `SCREENING_WORKER_SECRET` must be the same value in Vercel Environment Variables AND in the cron job headers. Generate once: `openssl rand -hex 32`

---

## 3.6 Domain Configuration

**Go to:** Project → Settings → Domains

1. **Add Production Domain:** `pigem.yourdomain.com` (or use `*.vercel.app`)
2. **Add Preview Domain:** Auto-generated `pigem-git-branch.vercel.app`
3. **Update Google reCAPTCHA:** Add both domains to authorized domains
4. **Update Supabase Auth:** Add both domains to Redirect URLs

---

## 3.7 Deploy & Verify

```bash
# Trigger deploy from CLI (optional)
vercel --prod

# Or push to main branch (auto-deploys)
git push origin main
```

### Post-Deploy Verification Checklist

| Test | URL | Expected |
|------|-----|----------|
| Health Check | `https://your-app.vercel.app/api/health` | All `true` for configured services |
| Config Endpoint | `https://your-app.vercel.app/api/config.js` | Returns `PIGEM_CONFIG` with keys |
| Public Website | `https://your-app.vercel.app/` | Loads index.html |
| Apply Form | `https://your-app.vercel.app/apply.html` | Form loads, reCAPTCHA renders |
| Login Page | `https://your-app.vercel.app/login.html` | Loads login form |
| Admin Login | `https://your-app.vercel.app/admin-login.html` | Loads admin login |

---

## 3.8 Vercel Function Logs

**Go to:** Project → Functions → View Function Logs

**Filter by:** `api/index.py`

**Key Log Markers to Watch:**

```
# Screening pipeline
screening check=<id> stage=quality_gate verdict=fixable score=72
screening check=<id> stage=photo_preparation front=cropped back=cropped
screening check=<id> stage=idp available=True confidence=high
screening check=<id> stage=validation complete
screening check=<id> stage=llm completed=True triage=green

# Worker runs
notification worker processed=3
screening worker processed=1

# Errors to investigate
openai model=gpt-5.4 endpoint=responses status=401
textbee reason=invalid_credentials
SMTP delivery failed: authentication failed
```

---

## 3.9 Vercel Limits & Optimization

| Limit | Value | Mitigation |
|-------|-------|------------|
| Function Timeout | 300s (Pro) / 60s (Hobby) | Screening uses 300s |
| Function Size | 250 MB | `excludeFiles: "web/**"` in vercel.json |
| Concurrent Executions | 1000 (Pro) | Workers use advisory locks |
| Cron Jobs | 20 (Pro) | We need 2-3 crons |
| Bandwidth | 1 TB/mo (Pro) | Optimize images, use CDN |

---

## 3.10 Production vs Preview Deployments

| Branch | Deployment | Environment Variables |
|--------|------------|----------------------|
| `main` | Production | Production values |
| `preview/*` | Preview | Preview values |
| Feature branches | Preview | Preview values |
| Local | `vercel dev` | `.env` file |

---

## 3.11 Common Vercel Issues & Fixes

| Issue | Cause | Fix |
|-------|-------|-----|
| `Function RUNTIME_ERROR` | Missing env var | Check all vars in Vercel dashboard, redeploy |
| `Module not found: fastapi` | Requirements not installed | Add `requirements.txt` to api/, or use `pip install -r api/requirements.txt` in build |
| `CORS error` | Wrong origin | Check `allow_origins=["*"]` in `api/index.py:695` |
| `reCAPTCHA not loading` | Domain not authorized | Add Vercel domain to Google reCAPTCHA admin |
| `Screening timeout` | 60s limit on Hobby | Upgrade to Pro, or optimize pipeline |
| `Worker not running` | Cron not configured | Add cron jobs in Vercel dashboard |
| `SMS not sending` | Textbee not configured | Verify TEXTBEE_API_KEY, DEVICE_ID, SIM_SLOT |

---

## 3.12 Local Development with Vercel CLI

```bash
# Install Vercel CLI
npm install -g vercel

# Login
vercel login

# Link project
vercel link

# Pull environment variables
vercel env pull .env

# Run locally
vercel dev
# Starts at http://localhost:3000
```

**Note:** `vercel dev` uses `.env` file. Create it from `.env.example`:
```bash
cp .env.example .env
# Edit .env with your local/test values
```