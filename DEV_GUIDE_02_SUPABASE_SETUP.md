# PIGEM Development Guide — Part 2: Supabase Complete Setup Guide

---

## 2.1 Create Supabase Project

1. Go to https://supabase.com/dashboard
2. Click **"New Project"**
3. Choose organization, enter:
   - **Name:** `pigem-production` (or `pigem-preview`)
   - **Database Password:** Generate strong password (save it!)
   - **Region:** Choose closest to users (e.g., Singapore for Philippines)
4. Click **"Create new project"** — wait 2-3 minutes

---

## 2.2 Run Database Schema (SINGLE SOURCE OF TRUTH)

**⚠️ CRITICAL:** Use `schema.sql` only — do NOT run old migration files.

```bash
# Option A: Supabase SQL Editor (Recommended)
# 1. Go to Supabase Dashboard → SQL Editor → New Query
# 2. Copy ENTIRE contents of schema.sql
# 3. Click "Run" — wait for completion

# Option B: Supabase CLI (Local)
supabase db reset --linked
```

**What schema.sql creates:**
- Tables: `users`, `applications`, `plans`, `documents`, `screenings`, `notifications`, `agent_links`, `offers`, `guest_applications`, `sessions`, `captcha_verifications`, `system_settings`, `website_content`, `application_form_versions`, `provider_updates`, `screening_events`, `login_history`, `system_logs`, `corrections`, `site_announcements`
- 170+ RPC functions (SECURITY DEFINER, search_path=pg_catalog)
- RLS policies on all tables
- Column-level GRANTs (defense-in-depth)
- Audit triggers (7 new in B-08)
- Cleanup functions (8 + master in B-08)
- Integrity verification function

---

## 2.3 Verify Schema Deployment

Run these queries in SQL Editor to verify:

```sql
-- Check tables exist
SELECT table_name FROM information_schema.tables 
WHERE table_schema = 'public' 
AND table_name IN ('users','applications','plans','documents','screenings',
                   'notifications','agent_links','offers','guest_applications',
                   'sessions','captcha_verifications','website_content')
ORDER BY table_name;

-- Check RPC functions (should be 170+)
SELECT COUNT(*) FROM pg_proc p
JOIN pg_namespace n ON p.pronamespace = n.oid
WHERE n.nspname = 'public' AND p.proname LIKE 'pigem_%';

-- Check RLS enabled
SELECT schemaname, tablename, rowsecurity 
FROM pg_tables 
WHERE schemaname = 'public' 
AND tablename IN ('users','applications','documents','screenings','notifications')
ORDER BY tablename;

-- Check column-level grants
SELECT grantee, table_name, column_name, privilege_type
FROM information_schema.column_privileges
WHERE table_schema = 'public' AND table_name IN ('users','applications')
ORDER BY table_name, column_name;
```

---

## 2.4 Configure Supabase Auth

**Go to:** Authentication → Settings

| Setting | Value |
|---------|-------|
| **Enable Email Confirmations** | ✅ ON |
| **Enable Phone Confirmations** | ❌ OFF (we use Textbee) |
| **Secure Email Change** | ✅ ON |
| **Enable Manual Linking** | ✅ ON |
| **OTP Expiry** | `3600` (1 hour) |
| **Rate Limit (Email)** | `60` per hour |

**URL Configuration:**
- **Site URL:** `https://your-production.vercel.app`
- **Redirect URLs:** Add both:
  - `https://your-preview.vercel.app/**`
  - `https://your-production.vercel.app/**`
  - `http://localhost:3000/**` (for local dev)

---

## 2.5 Create Storage Bucket

**Go to:** Storage → Create Bucket

| Setting | Value |
|---------|-------|
| **Name** | `documents` |
| **Public** | ❌ No (private bucket) |
| **File Size Limit** | `12582912` (12 MB) |
| **Allowed MIME Types** | `image/jpeg,image/png,image/webp` |

**Run Storage Policies from schema.sql** — they're included at the end of the file:
```sql
-- These are in schema.sql, search for "storage.objects"
-- Policies for: original/, correction/, provider-evidence/ paths
```

---

## 2.6 Get API Keys for Vercel

**Go to:** Settings → API

| Key | Copy To |
|-----|---------|
| **Project URL** | `SUPABASE_URL` |
| **anon public** | `SUPABASE_ANON_KEY` |
| **service_role secret** | `SUPABASE_SERVICE_ROLE_KEY` |

**⚠️ Never expose service_role key in frontend!** Only use in Vercel Environment Variables.

---

## 2.7 Enable Required Extensions

**Go to:** Database → Extensions

Enable these (some may already be enabled):
- `uuid-ossp` (for `gen_random_uuid()`)
- `pgcrypto` (for cryptographic functions)
- `pg_net` (optional, for HTTP calls from DB)

---

## 2.8 Configure Database Secrets (Optional)

For additional security, you can store some keys in Supabase Vault:
- `AZURE_DI_KEY`
- `OPENAI_API_KEY`
- `TEXTBEE_API_KEY`

Then reference them in Edge Functions — but **we don't use Edge Functions**, all logic runs in Vercel Functions, so this is optional.

---

## 2.9 Supabase Project Settings for Production

**Go to:** Settings → General

| Setting | Production | Preview |
|---------|------------|---------|
| **Project Name** | `pigem-production` | `pigem-preview` |
| **Region** | Singapore (or closest) | Same as production |
| **Pricing Plan** | Pro (for production) | Free tier OK for preview |

---

## 2.10 Quick Verification Commands

```bash
# Test Supabase connection (from local with .env)
cd /mnt/c/pigem-system/api
python3 -c "
import os, httpx
url = os.getenv('SUPABASE_URL')
key = os.getenv('SUPABASE_ANON_KEY')
r = httpx.get(f'{url}/rest/v1/plans?select=id', headers={'apikey': key}, timeout=10)
print('Status:', r.status_code)
print('Plans:', r.json())
"

# Test service role
python3 -c "
import os, httpx
url = os.getenv('SUPABASE_URL')
key = os.getenv('SUPABASE_SERVICE_ROLE_KEY')
r = httpx.get(f'{url}/rest/v1/users?select=id&limit=1', headers={'apikey': key, 'Authorization': f'Bearer {key}'}, timeout=10)
print('Status:', r.status_code)
print('Users:', r.json())
"
```

---

## 2.11 Common Supabase Issues & Fixes

| Issue | Cause | Fix |
|-------|-------|-----|
| `relation "public.plans" does not exist` | Schema not run | Run schema.sql in SQL Editor |
| `permission denied for table applications` | RLS blocking | Check RLS policies, verify service_role key |
| `function pigem_xxx does not exist` | Schema incomplete | Re-run schema.sql, check for errors |
| `JWT expired` | Auth token old | Re-login, check OTP expiry setting |
| `row-level security policy` errors | Wrong role | Use service_role for backend, anon for frontend |
| Storage 403 | Bucket policies missing | Run storage policies from schema.sql |

---

## 2.12 Production vs Preview Databases

**Use separate Supabase projects:**

| Environment | Supabase Project | Purpose |
|-------------|------------------|---------|
| **Production** | `pigem-production` | Live customer data |
| **Preview** | `pigem-preview` | Testing, staging |
| **Local** | Supabase CLI (`supabase start`) | Development |

**Never share databases between environments.** Each gets its own schema.sql deployment.