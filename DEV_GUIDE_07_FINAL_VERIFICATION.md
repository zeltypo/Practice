# PIGEM Development Guide — Part 7: Final Integration Verification Checklist

---

## 7.1 Pre-Deployment Verification (Run Before Every Deploy)

### 7.1.1 Code Syntax Checks
```bash
# Python backend
cd /mnt/c/pigem-system
python3 -m py_compile api/index.py api/access.py api/auth.py api/openai_client.py api/textbee.py api/notifications_worker.py api/communications.py api/mailer.py
echo "Python syntax: OK"

# JavaScript frontend (run individually)
for f in web/js/*.js; do node --check "$f" && echo "$f: OK"; done
```

### 7.1.2 Environment Variables Inventory
```bash
# Check all required vars are in .env.example
grep -E '^[A-Z_]+=' .env.example | wc -l
# Should show 52 variables

# Check all are referenced in code
grep -r "os.environ\[" api/ | grep -oE 'os\.environ\["[^"]+"' | sort -u
```

---

## 7.2 Supabase Deployment Verification

### 7.2.1 Deploy Schema
1. Go to Supabase Dashboard → SQL Editor
2. Paste entire `schema.sql` content
3. Click **Run** (takes 60-120 seconds)
4. Verify no errors in output

### 7.2.2 Verify Core Tables
```sql
-- Run in Supabase SQL Editor
SELECT table_name FROM information_schema.tables 
WHERE table_schema = 'public' 
AND table_name IN ('users', 'applications', 'documents', 'plans', 'notifications', 'verification_requests', 'screening_results')
ORDER BY table_name;
-- Should return 7 rows minimum
```

### 7.2.3 Verify RPC Functions
```sql
-- Check key RPCs exist
SELECT proname FROM pg_proc 
WHERE pronamespace = 'public'::regnamespace
AND proname IN (
  'pigem_sign_in', 'pigem_request_otp', 'pigem_verify_otp',
  'pigem_submit_application', 'pigem_create_guest_application',
  'pigem_get_application_status', 'pigem_submit_offer_response',
  'pigem_get_dashboard_stats', 'pigem_run_screening_pipeline',
  'pigem_queue_screening', 'pigem_send_notification'
);
-- Should return 11+ rows
```

### 7.2.4 Verify RLS Policies
```sql
-- Check RLS enabled
SELECT schemaname, tablename, rowsecurity 
FROM pg_tables 
WHERE schemaname = 'public' 
AND tablename IN ('users', 'applications', 'documents', 'notifications', 'verification_requests', 'screening_results');
-- All should show rowsecurity = true
```

### 7.2.5 Configure Supabase Auth
1. **Authentication → URL Configuration**
   - Site URL: `https://your-app.vercel.app`
   - Redirect URLs: `https://your-app.vercel.app/**`
2. **Authentication → Providers → Email** → Enable
3. **Authentication → Settings** → Disable "Enable email confirmations" (OTP handles this)

### 7.2.6 Configure Supabase Storage
1. **Storage → Create bucket** → `documents`
2. **Public bucket**: No
3. **Policies**: Add policy for authenticated users to upload/read own files

---

## 7.3 Vercel Deployment Verification

### 7.3.1 Add Environment Variables (All Three Environments)
**Vercel Dashboard → Settings → Environment Variables**

| Variable | Source | Required |
|----------|--------|----------|
| `SUPABASE_URL` | Supabase → Settings → API | ✅ |
| `SUPABASE_ANON_KEY` | Supabase → Settings → API | ✅ |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase → Settings → API | ✅ |
| `OPENAI_API_KEY` | OpenAI Dashboard | ✅ |
| `OPENAI_MODEL_PRIMARY` | Use `gpt-6.2-sol` | ✅ |
| `OPENAI_MODEL_FALLBACK` | Use `gpt-5.4` | ✅ |
| `RECAPTCHA_SITE_KEY` | Google reCAPTCHA Admin | ✅ |
| `RECAPTCHA_SECRET_KEY` | Google reCAPTCHA Admin | ✅ |
| `SMTP_USER` | Gmail address | ✅ |
| `SMTP_PASSWORD` | Gmail App Password | ✅ |
| `SCREENING_WORKER_SECRET` | Generate: `openssl rand -hex 32` | ✅ |
| `PIGEM_SMS_MODE` | Set to `textbee` | ✅ |
| `TEXTBEE_API_KEY` | Textbee Dashboard | ✅ |
| `TEXTBEE_DEVICE_ID` | Textbee Dashboard | ✅ |
| `AZURE_DI_ENDPOINT` | Azure Portal → Document Intelligence | ✅ |
| `AZURE_DI_KEY` | Azure Portal → Keys | ✅ |
| `DYNAMSOFT_LICENSE` | Dynamsoft License Portal | ✅ |
| `LOCATIONIQ_API_KEY` | LocationIQ Dashboard | ✅ |
| `PIGEM_APP_URL` | Your Vercel production URL | ✅ |
| `PIGEM_ADMIN_EMAILS` | Comma-separated admin emails | ✅ |

**Critical:** Add to **Production**, **Preview**, AND **Development** columns!

### 7.3.2 Deploy
```bash
# From project root
vercel --prod
# Or push to main branch for auto-deploy
```

### 7.3.3 Configure Cron Jobs
**Vercel Dashboard → Settings → Cron Jobs**

| Schedule | Endpoint | Header |
|----------|----------|--------|
| `*/5 * * * *` | `/api/screen/worker` | `x-worker-secret: YOUR_SCREENING_WORKER_SECRET` |
| `*/10 * * * *` | `/api/notifications/worker` | `x-worker-secret: YOUR_SCREENING_WORKER_SECRET` |

---

## 7.4 Post-Deployment Health Checks

### 7.4.1 Health Endpoint
```bash
curl https://your-app.vercel.app/api/health
```

**Expected Response (all true for critical):**
```json
{
  "openai": true,
  "idp": true,
  "recaptcha": true,
  "smtp": true,
  "supabase_check": true,
  "auto_screening_ready": true,
  "textbee": true,
  "azure_di": true,
  "dynamsoft": true,
  "locationiq": true
}
```

**If ANY critical service is `false`:**
1. Check Vercel env vars are set for **Production** environment
2. **Redeploy** after adding/changing vars
3. Check Vercel function logs

### 7.4.2 Config Endpoint
```bash
curl https://your-app.vercel.app/api/config.js
```

**Expected:** All keys populated (not empty strings)
```javascript
window.PIGEM_CONFIG = {
  "SUPABASE_URL": "https://xxx.supabase.co",
  "SUPABASE_ANON_KEY": "eyJ...",
  "RECAPTCHA_SITE_KEY": "6Le...",
  "LOCATIONIQ_API_KEY": "pk..."
};
```

### 7.4.3 Frontend Load Test
```bash
# Check main pages return 200
for page in "/" "/customer.html" "/agent.html" "/manager.html" "/admin.html" "/apply.html"; do
  code=$(curl -s -o /dev/null -w "%{http_code}" "https://your-app.vercel.app$page")
  echo "$page: $code"
done
```

---

## 7.5 End-to-End Functional Tests

### 7.5.1 Test 1: Public Website Loads
1. Open `https://your-app.vercel.app`
2. Verify: Hero, plans, FAQ, contact sections render
3. Check console: No JavaScript errors

### 7.5.2 Test 2: Guest Application Flow
1. Open `/apply.html`
2. Fill form completely (all required fields)
3. Complete reCAPTCHA
4. Submit → Should get application ID
5. Verify in Supabase: `SELECT * FROM applications ORDER BY created_at DESC LIMIT 1;`

### 7.5.3 Test 3: OTP Sign-In Flow
1. Open `/signin.html` (or customer portal)
2. Enter email used in application
3. Request OTP → Check email received
4. Enter OTP → Should redirect to dashboard
5. Verify session: `curl /api/auth/session` with cookie

### 7.5.4 Test 4: Document Upload
1. In customer dashboard, go to Documents tab
2. Upload valid ID (PDF/JPG/PNG < 10MB)
3. Verify: Document appears with "pending" status
4. Check Supabase Storage: File in `documents` bucket

### 7.5.5 Test 5: Screening Pipeline (Auto)
1. Create application with documents
2. Wait 5 minutes (cron runs every 5 min)
3. Check: `SELECT * FROM screening_results ORDER BY created_at DESC LIMIT 1;`
4. Verify application status updated

### 7.5.6 Test 6: Manual Screening Trigger
```bash
curl -X POST https://your-app.vercel.app/api/screen/worker \
  -H "x-worker-secret: YOUR_SCREENING_WORKER_SECRET"
```
Check logs: Should process queued applications

### 7.5.7 Test 7: Notifications Worker
```bash
curl -X POST https://your-app.vercel.app/api/notifications/worker \
  -H "x-worker-secret: YOUR_SCREENING_WORKER_SECRET"
```
Check: Notifications created in DB, emails sent

### 7.5.8 Test 8: Admin Portal
1. Sign in as admin (email in `PIGEM_ADMIN_EMAILS`)
2. Open `/admin.html`
3. Verify: Dashboard stats, application list, worker controls work

---

## 7.6 Integration-Specific Verification

### 7.6.1 OpenAI (AI Screening)
```bash
# Check in screening results
SELECT * FROM screening_results WHERE ai_reasoning IS NOT NULL LIMIT 1;
-- Should show JSON with decision, confidence, reasoning
```

### 7.6.2 Azure Document Intelligence (OCR)
```bash
# Check OCR results stored
SELECT * FROM screening_results WHERE ocr_data IS NOT NULL LIMIT 1;
-- Should show extracted text/fields
```

### 7.6.3 Dynamsoft (Document Enhancement)
- Check document images processed (look for enhanced versions in storage)

### 7.6.4 reCAPTCHA
- Submit application → Should pass without "security check could not load"

### 7.6.5 Textbee (SMS)
```bash
# Check SMS logs
SELECT * FROM notification_deliveries WHERE channel = 'sms' ORDER BY created_at DESC LIMIT 5;
-- Should show sent/delivered status
```

### 7.6.6 Gmail SMTP (Email)
- Check OTP email received
- Check status update emails sent

### 7.6.7 LocationIQ (Geocoding)
- Create application with address → Check `service_area_id` populated

---

## 7.7 Final Sign-Off Checklist

### Infrastructure
- [ ] Supabase project created and schema deployed
- [ ] RLS policies verified working
- [ ] Supabase Auth configured (URLs, providers)
- [ ] Supabase Storage bucket created with policies
- [ ] Vercel project connected to GitHub
- [ ] All 20+ environment variables added to **all three environments**
- [ ] Production deployment successful
- [ ] Cron jobs configured (screening + notifications)
- [ ] Custom domain configured (optional)

### Functional
- [ ] `/api/health` returns all critical `true`
- [ ] `/api/config.js` returns populated keys
- [ ] Public website loads without errors
- [ ] Guest application submits successfully
- [ ] OTP sign-in works end-to-end
- [ ] Document upload works
- [ ] Screening pipeline processes applications
- [ ] Notifications worker sends emails/SMS
- [ ] Admin portal accessible and functional
- [ ] All 4 role portals load (Customer, Agent, Manager, Admin)

### Integrations
- [ ] OpenAI: AI reasoning appears in screening_results
- [ ] Azure DI: OCR data extracted from documents
- [ ] Dynamsoft: Documents enhanced
- [ ] reCAPTCHA: Verification passes
- [ ] Textbee: SMS delivered
- [ ] Gmail: Emails received
- [ ] LocationIQ: Service area matched

### Security
- [ ] reCAPTCHA domain authorized
- [ ] Supabase Auth redirect URLs correct
- [ ] CORS allows your domain
- [ ] Service role key only in backend (not frontend)
- [ ] Admin emails restricted in `PIGEM_ADMIN_EMAILS`

---

## 7.8 Rollback Plan

If critical issues found:

```bash
# 1. Revert Vercel deployment
vercel rollback [deployment-url]

# 2. Or redeploy previous commit
git revert HEAD
git push origin main

# 3. Supabase: Use point-in-time recovery if needed
# Supabase Dashboard → Database → Backups → Restore
```

---

## 7.9 Monitoring After Launch

### Daily Checks (First Week)
- [ ] `/api/health` all green
- [ ] Screening worker processing (check logs)
- [ ] Notifications sending
- [ ] No error spikes in Vercel logs

### Weekly Checks
- [ ] Supabase storage usage
- [ ] API rate limits (OpenAI, Azure, Textbee)
- [ ] Database size growth
- [ ] Failed applications review

---

## 7.10 Quick Reference: All URLs

| Purpose | URL |
|---------|-----|
| Production App | `https://your-app.vercel.app` |
| Health Check | `https://your-app.vercel.app/api/health` |
| Config | `https://your-app.vercel.app/api/config.js` |
| Admin Workers | `https://your-app.vercel.app/api/admin/workers` |
| Supabase Dashboard | `https://supabase.com/dashboard/project/YOUR_REF` |
| Vercel Dashboard | `https://vercel.com/dashboard` |
| OpenAI Dashboard | `https://platform.openai.com` |
| Google reCAPTCHA | `https://www.google.com/recaptcha/admin` |
| Azure Portal | `https://portal.azure.com` |
| Textbee Dashboard | `https://textbee.dev` |
| LocationIQ Dashboard | `https://locationiq.com/dashboard` |

---

**Verification Complete:** When all checkboxes above are ticked, the system is production-ready.