# PIGEM Development Guide — Part 5: Manual Commands & Operations

---

## 5.1 Local Development Commands

### 5.1.1 Syntax Verification (Run Before Every Commit)

```bash
# Python syntax check
cd /mnt/c/pigem-system
python3 -m py_compile api/*.py

# JavaScript syntax check (MUST loop - node --check accepts ONE file)
for f in web/js/*.js; do
    node --check "$f" || exit 1
done
echo "All JS modules PASS"

# Full verification
python3 -m py_compile api/*.py && \
for f in web/js/*.js; do node --check "$f" || exit 1; done && \
echo "✅ All syntax checks passed"
```

### 5.1.2 Local Development Server

```bash
# Option A: Vercel CLI (recommended - uses Vercel env)
npm install -g vercel
vercel login
vercel link
vercel env pull .env
vercel dev
# → http://localhost:3000

# Option B: Direct Python (for API only)
cd /mnt/c/pigem-system/api
python3 -m uvicorn index:app --reload --port 3000
# → http://localhost:3000 (API only, no frontend rewrites)

# Option C: Simple HTTP server for frontend only
cd /mnt/c/pigem-system/web
python3 -m http.server 8080
# → http://localhost:8080 (static only, no API)
```

### 5.1.3 Supabase Local Development

```bash
# Install Supabase CLI
npm install -g supabase

# Start local stack
supabase start
# → Local URLs:
#   API: http://localhost:54321
#   DB: postgresql://postgres:postgres@localhost:54322/postgres
#   Studio: http://localhost:54323

# Apply schema (run schema.sql)
supabase db reset --linked

# Generate types (optional)
supabase gen types typescript --local > types/supabase.ts
```

---

## 5.2 Database Operations

### 5.2.1 Deploy Schema to Supabase (Production/Preview)

```bash
# Via Supabase Dashboard (Recommended)
# 1. Go to SQL Editor → New Query
# 2. Copy ENTIRE schema.sql
# 3. Click "Run"

# Via Supabase CLI
supabase db push --linked
# Or for full reset:
supabase db reset --linked
```

### 5.2.2 Run Maintenance Cleanup (Manual)

```bash
# Via Supabase SQL Editor
SELECT public.pigem_run_maintenance_cleanup();

# Expected output:
{
  "guest_applications": 0,
  "captcha_verifications": 0,
  "expired_sessions": 0,
  "screening_jobs": 0,
  "notification_deliveries": 0,
  "login_history": 0,
  "system_logs": 0
}
```

### 5.2.3 Verify Database Integrity (Manual)

```bash
# Via Supabase SQL Editor
SELECT public.pigem_verify_database_integrity();

# Expected output:
{
  "orphaned_applications": 0,
  "applications_missing_documents": 0,
  "orphaned_documents": 0,
  "screenings_without_results": 0,
  "stuck_screening_jobs": 0,
  "failed_notifications": 0,
  "customers_without_auth": 0,
  "tables_without_rls": 0
}
```

### 5.2.4 Create First Admin User

```bash
# Option A: Supabase Dashboard → Authentication → Users → Invite User
# Email: admin@yourdomain.com
# After they sign in, run in SQL Editor:
UPDATE public.users SET role = 'admin' WHERE email = 'admin@yourdomain.com';

# Option B: SQL Editor (if you know the auth_user_id)
INSERT INTO public.users (id, username, email, full_name, role)
VALUES ('auth-user-uuid-here', 'admin', 'admin@yourdomain.com', 'System Admin', 'admin')
ON CONFLICT (id) DO UPDATE SET role = 'admin';
```

---

## 5.3 Worker Operations

### 5.3.1 Run Screening Worker Manually

```bash
# Local (with .env loaded)
cd /mnt/c/pigem-system/api
python3 -c "
import screening_queue
result = screening_queue.run_one()
print('Processed:', result)
"

# Via Vercel (production)
curl -X POST https://your-app.vercel.app/api/screen/worker \
  -H "Authorization: Bearer YOUR_SCREENING_WORKER_SECRET"
```

### 5.3.2 Run Notifications Worker Manually

```bash
# Local
cd /mnt/c/pigem-system/api
python3 -c "
import notifications_worker
result = notifications_worker.run_one()
print('Processed:', result)
"

# Via Vercel
curl -X POST https://your-app.vercel.app/api/notifications/worker \
  -H "Authorization: Bearer YOUR_SCREENING_WORKER_SECRET"
```

### 5.3.3 Check Worker Diagnostics

```bash
# Requires admin auth
curl -X GET https://your-app.vercel.app/api/admin/workers \
  -H "Authorization: Bearer ADMIN_ACCESS_TOKEN"
```

---

## 5.4 Testing Commands

### 5.4.1 Health Check

```bash
# Full health check
curl https://your-app.vercel.app/api/health

# Quick config check
curl https://your-app.vercel.app/api/config.js
```

### 5.4.2 Test reCAPTCHA

```bash
# Frontend: Open apply.html, check widget loads
# Backend verification test:
curl -X POST https://your-app.vercel.app/api/verify-captcha \
  -H "Content-Type: application/json" \
  -d '{"token": "test-token", "application_intake": false}'
# Expected: {"verified": false, "reason": "..."}
```

### 5.4.3 Test Email (SMTP)

```bash
# Local test
cd /mnt/c/pigem-system/api
python3 -c "
import mailer
result = mailer.send(
    to='test@gmail.com',
    subject='PIGEM Test',
    message='Test email from local',
    template_type='general'
)
print(result)
"
```

### 5.4.4 Test SMS (Textbee)

```bash
# Local test (requires Textbee configured)
cd /mnt/c/pigem-system/api
python3 -c "
import textbee
print('Configured:', textbee.configured())
if textbee.configured():
    print('Device:', textbee.device(hook=True))
"
```

### 5.4.5 Test Screening Pipeline

```bash
# Requires: application with uploaded docs, agent/manager auth
# 1. Submit application via apply.html
# 2. Sign in as agent
# 3. Open application → Click "Run Screening"
# 4. Watch Vercel logs for:
# screening check=<id> stage=quality_gate verdict=...
# screening check=<id> stage=llm completed=True triage=green
```

---

## 5.5 Deployment Commands

### 5.5.1 Deploy to Vercel

```bash
# From CLI
vercel --prod

# Or push to main (auto-deploys)
git add .
git commit -m "Deploy: description"
git push origin main
```

### 5.5.2 Preview Deployment

```bash
# Any push to non-main branch creates preview
git checkout -b feature/new-feature
git push origin feature/new-feature
# → Check Vercel for preview URL
```

### 5.5.3 Rollback

```bash
# Vercel Dashboard → Deployments → Click "..." → "Promote to Production"
# Or CLI:
vercel rollback [deployment-url]
```

---

## 5.6 Supabase Management Commands

### 5.6.1 Backup Database

```bash
# Supabase Dashboard → Database → Backups → Create Backup
# Or CLI (requires pg_dump):
pg_dump -h db.xxx.supabase.co -U postgres -d postgres > backup.sql
```

### 5.6.2 Restore Database

```bash
# Supabase Dashboard → Database → Backups → Restore
# Or CLI:
psql -h db.xxx.supabase.co -U postgres -d postgres < backup.sql
```

### 5.6.3 Run SQL Migration

```bash
# For any schema changes, ALWAYS edit schema.sql first, then:
# 1. Test locally: supabase db reset --linked
# 2. Deploy to preview: supabase db push --linked (preview project)
# 3. Deploy to production: supabase db push --linked (production project)
```

---

## 5.7 Debugging Commands

### 5.7.1 View Vercel Function Logs

```bash
# Vercel CLI
vercel logs [deployment-url] --follow

# Or Dashboard: Functions → api/index.py → View Logs
```

### 5.7.2 Test Specific API Endpoint

```bash
# Get applications (requires auth)
curl -X GET "https://your-app.vercel.app/api/applications?limit=5" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"

# Submit application (public)
curl -X POST "https://your-app.vercel.app/api/applications" \
  -H "Content-Type: application/json" \
  -d '{"details":{...}, "front":"documents/original/uuid.jpg", "back":"documents/original/uuid.jpg"}'

# Verify captcha
curl -X POST "https://your-app.vercel.app/api/verify-captcha" \
  -H "Content-Type: application/json" \
  -d '{"token": "recaptcha-token", "application_intake": true}'
```

### 5.7.3 Check Supabase Logs

```bash
# Dashboard → Logs → Database / Auth / Storage / Realtime / Edge Functions
# Filter by time, level, service
```

---

## 5.8 Environment-Specific Commands

### 5.8.1 Development (Local)

```bash
# Start all services
vercel dev                    # Frontend + API at localhost:3000
supabase start               # Local Supabase at localhost:54321

# Use local env
cp .env.example .env
# Edit .env with local values
```

### 5.8.2 Preview (Vercel Preview Deployment)

```bash
# Automatic on push to any branch except main
# Uses Preview environment variables
# URL: https://pigem-git-branch-username.vercel.app
```

### 5.8.3 Production

```bash
# Push to main OR vercel --prod
# Uses Production environment variables
# URL: https://pigem.vercel.app (or custom domain)
```

---

## 5.9 Emergency Commands

### 5.9.1 Pause All Notifications

```bash
# In Vercel Dashboard → Environment Variables
# Set PIGEM_PAUSE_NOTIFICATION_API = 1
# Redeploy
```

### 5.9.2 Disable Screening

```bash
# In Supabase SQL Editor
UPDATE public.system_settings SET ai_enabled = false WHERE id = 'main';
```

### 5.9.3 Maintenance Mode

```bash
# In Supabase SQL Editor
UPDATE public.system_settings 
SET maintenance_mode = true, 
    maintenance_message = 'System under maintenance. Back soon.' 
WHERE id = 'main';
```

### 5.9.4 Revoke All Sessions

```bash
# Supabase Dashboard → Authentication → Users → Click user → "Revoke All Sessions"
# Or SQL:
DELETE FROM public.sessions;
```

---

## 5.10 Quick Reference Card

| Task | Command |
|------|---------|
| **Syntax check** | `python3 -m py_compile api/*.py && for f in web/js/*.js; do node --check "$f"; done` |
| **Local dev** | `vercel dev` |
| **Deploy preview** | `git push origin feature/branch` |
| **Deploy prod** | `git push origin main` OR `vercel --prod` |
| **Run schema** | Supabase SQL Editor → paste schema.sql → Run |
| **Health check** | `curl https://app.vercel.app/api/health` |
| **Screening worker** | `curl -X POST https://app.vercel.app/api/screen/worker -H "Auth: Bearer SECRET"` |
| **Notifications worker** | `curl -X POST https://app.vercel.app/api/notifications/worker -H "Auth: Bearer SECRET"` |
| **DB cleanup** | `SELECT public.pigem_run_maintenance_cleanup();` |
| **DB integrity** | `SELECT public.pigem_verify_database_integrity();` |
| **View logs** | `vercel logs --follow` OR Dashboard → Functions |