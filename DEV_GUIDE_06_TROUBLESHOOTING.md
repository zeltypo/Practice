# PIGEM Development Guide — Part 6: Troubleshooting "API Connection Unsuccessful" & Common Issues

---

## 6.1 Understanding "API Connection Unsuccessful"

This generic error typically means **one of these root causes**:

| Root Cause | Check | Fix |
|------------|-------|-----|
| **Missing Environment Variable** | `curl /api/health` shows `false` for a service | Add missing var in Vercel → Settings → Environment Variables → Redeploy |
| **Wrong Variable Value** | Key format invalid (extra spaces, wrong key) | Verify exact value from provider dashboard |
| **Supabase Not Connected** | `supabase_check: false` in health | Check `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` |
| **CORS Blocked** | Browser console shows CORS error | `allow_origins=["*"]` in `api/index.py:695` (already set) |
| **Function Timeout** | Screening takes >300s | Upgrade Vercel Pro, optimize pipeline |
| **Auth Token Invalid** | `401` on authenticated endpoints | Re-login, check token expiry |

---

## 6.2 Systematic Diagnostic Steps

### Step 1: Check Health Endpoint
```bash
curl https://your-app.vercel.app/api/health
```
**Expected:** All critical services `true`
```json
{
  "openai": true,
  "idp": true,
  "recaptcha": true,
  "smtp": true,
  "supabase_check": true,
  "auto_screening_ready": true
}
```
**If any `false`:** That service's env vars are missing/wrong.

---

### Step 2: Check Config Endpoint
```bash
curl https://your-app.vercel.app/api/config.js
```
**Expected:** Returns `window.PIGEM_CONFIG` with keys populated
```javascript
window.PIGEM_CONFIG = {
  "SUPABASE_URL": "https://...",
  "SUPABASE_ANON_KEY": "eyJ...",
  "RECAPTCHA_SITE_KEY": "6Le...",
  "LOCATIONIQ_API_KEY": ""
};
```
**If empty strings:** Vercel env vars not deployed → **Redeploy after adding vars!**

---

### Step 3: Check Vercel Function Logs
**Go to:** Vercel Dashboard → Functions → `api/index.py` → View Logs

**Filter for errors:**
```
ERROR
FAILED
401
403
500
timeout
```

---

### Step 4: Test Specific Service

#### Supabase Connection
```bash
# Test anon key
curl "https://YOUR_SUPABASE_URL/rest/v1/plans?select=id" \
  -H "apikey: YOUR_ANON_KEY"

# Test service role
curl "https://YOUR_SUPABASE_URL/rest/v1/users?select=id&limit=1" \
  -H "apikey: YOUR_SERVICE_KEY" \
  -H "Authorization: Bearer YOUR_SERVICE_KEY"
```

#### OpenAI
```bash
curl https://api.openai.com/v1/models \
  -H "Authorization: Bearer YOUR_OPENAI_KEY"
```

#### reCAPTCHA
```bash
curl -X POST "https://www.google.com/recaptcha/api/siteverify" \
  -d "secret=YOUR_SECRET_KEY&response=TEST_TOKEN"
```

#### Gmail SMTP
```bash
# Test with Python
python3 -c "
import smtplib
server = smtplib.SMTP_SSL('smtp.gmail.com', 465)
server.login('YOUR_EMAIL@gmail.com', 'YOUR_APP_PASSWORD')
print('SMTP OK')
server.quit()
"
```

#### Textbee
```bash
curl "https://api.textbee.dev/api/v1/gateway/devices/YOUR_DEVICE_ID" \
  -H "x-api-key: YOUR_API_KEY"
```

---

## 6.3 Common Error Patterns & Fixes

### 6.3.1 Frontend Errors

| Error Message | Likely Cause | Fix |
|---------------|--------------|-----|
| `reCAPTCHA: security check could not load` | Domain not in reCAPTCHA admin | Add domain, wait 30 min |
| `Failed to fetch /api/config.js` | Vercel rewrite not working | Check vercel.json rewrites |
| `PIGEM_CONFIG.SUPABASE_URL is empty` | Env vars not deployed | Redeploy after adding vars |
| `Supabase client not initialized` | anon key missing | Add `SUPABASE_ANON_KEY` to Vercel |
| `CORS policy` | Origin not allowed | Already `allow_origins=["*"]` in code |

### 6.3.2 Backend/API Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `Secure data service unavailable` | Supabase URL/key missing | Check `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` |
| `Sign-in service unavailable` | Anon key missing | Check `SUPABASE_ANON_KEY` |
| `CAPTCHA verification is not configured` | Secret key missing | Add `RECAPTCHA_SECRET_KEY` |
| `Background screening is not configured` | Worker secret missing | Add `SCREENING_WORKER_SECRET` |
| `Gmail SMTP is not configured` | SMTP creds missing | Add `SMTP_USER`, `SMTP_PASSWORD` |
| `SMS delivery unavailable` | Textbee not configured | Add Textbee vars, enable `PIGEM_SMS_MODE=textbee` |
| `Worker authorization required` | Wrong worker secret | Match `SCREENING_WORKER_SECRET` in Vercel + cron header |

### 6.3.3 Database Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `relation "public.xxx" does not exist` | Schema not deployed | Run schema.sql in Supabase SQL Editor |
| `permission denied for table` | RLS blocking | Use service_role key for backend |
| `function pigem_xxx does not exist` | Schema incomplete | Re-run schema.sql, check for errors |
| `JWT expired` | Token old | Re-login |
| `row-level security policy` | Wrong role | Check RLS policies match user role |

### 6.3.4 Worker/Cron Errors

| Error | Cause | Fix |
|-------|-------|-----|
| Worker not processing | Cron not configured | Add cron jobs in Vercel Dashboard |
| `SCREENING_WORKER_SECRET` mismatch | Secret differs | Same secret in Vercel env + cron header |
| Screening stuck "queued" | Worker not running | Check cron, check function logs |
| Notifications not sending | Worker + SMTP/Textbee | Check both worker and provider config |

---

## 6.4 Environment-Specific Issues

### 6.4.1 Local Development
| Issue | Fix |
|-------|-----|
| `vercel dev` not loading env | Run `vercel env pull .env` |
| Supabase local not starting | `supabase stop && supabase start` |
| Port 3000 in use | `lsof -i :3000` → kill process |

### 6.4.2 Preview Deployment
| Issue | Fix |
|-------|-----|
| Preview uses wrong env vars | Check Preview column in Vercel env vars |
| reCAPTCHA fails on preview | Add preview domain to reCAPTCHA admin |
| Preview DB different from prod | Use separate Supabase projects |

### 6.4.3 Production
| Issue | Fix |
|-------|-----|
| Custom domain not working | Check DNS, SSL cert in Vercel |
| Production env vars not applied | Redeploy after adding vars |
| Rate limits hit | Upgrade Vercel/Provider plans |

---

## 6.5 Debugging Checklist

When "API connection unsuccessful" appears:

1. ☐ **Health check:** `curl /api/health` - any `false`?
2. ☐ **Config check:** `curl /api/config.js` - keys populated?
3. ☐ **Vercel logs:** Check `api/index.py` function logs for errors
4. ☐ **Env vars:** All required vars in Vercel for correct environment?
5. ☐ **Redeployed:** After adding vars, did you redeploy?
6. ☐ **Supabase:** Schema deployed? RLS policies correct?
7. ☐ **Providers:** OpenAI, Azure, Textbee, Gmail all valid keys?
8. ☐ **reCAPTCHA:** Domain authorized in Google console?
9. ☐ **Worker secret:** Matches in Vercel env + cron header?
10. ☐ **CORS:** Browser console shows CORS error?

---

## 6.6 Getting Help

### Logs to Collect
```bash
# 1. Health endpoint
curl https://your-app.vercel.app/api/health

# 2. Config endpoint
curl https://your-app.vercel.app/api/config.js

# 3. Vercel function logs (last 100 lines)
vercel logs [deployment-url] -n 100

# 4. Browser console errors (F12 → Console)
# 5. Network tab: failed requests (F12 → Network)
```

### Useful Debug Endpoints
| Endpoint | Purpose |
|----------|---------|
| `/api/health` | All service statuses |
| `/api/config.js` | Frontend config values |
| `/api/admin/workers` | Worker diagnostics (admin only) |
| `/api/auth/session` | Current session validation |

---

## 6.7 Prevention Checklist

Before deploying:
- [ ] All env vars added to **all three environments** in Vercel
- [ ] Schema.sql run on **target Supabase project**
- [ ] reCAPTCHA domains include **new Vercel URL**
- [ ] **Redeploy** after any env var change
- [ ] Health check returns all `true`
- [ ] Worker cron jobs configured in Vercel
- [ ] Supabase Auth redirect URLs include new domain