# PIGEM — Claude Code project instructions

## Scope
- Work in `/mnt/c/pigem-system`, the existing WSL checkout of the Windows project.
- PIGEM is a web-based internet service application system with AI-assisted requirements screening. Keep vanilla HTML/CSS/JS, FastAPI, Supabase and Vercel.
- Baseline reference: `6271f2102cbfbb5c9dab46131e05cda0fec809ba`. Never reset to it; verify current state and preserve newer work.
- Batch 1 is UI/UX and existing frontend contracts only. Batch 2 starts after Batch 1 review and covers backend/business logic plus required UI integration.
- No manuscript, diagrams, presentation or defense writing.

## Execution
- Analyze first, map dependencies and propose a plan; wait for owner approval before edits.
- Prefer small readable changes. No speculative rewrites, framework migrations or unnecessary abstractions.
- Track requirement IDs, tests, decisions, unresolved work and review checkpoints. Reuse verified prior findings rather than rereading large files unnecessarily.
- Use synthetic test data, mocked providers and isolated local configuration. Preserve existing account and document security, RLS, RPC grants, CAPTCHA and role access.
- Never claim PASS without evidence. Distinguish local/mocked results, hosted execution, provider acceptance and actual delivery.
- Keep UI language simple for Customer, Agent and Manager; technical details belong mainly in Admin.
- AI-generated screening findings and recommendations must come from the configured model using actual evidence. Python validates, orchestrates and enforces authorized actions; it must not invent OCR output or fake AI findings.
- Do not delete historical migrations, offline practice files, backups or tests merely to clean the tree. Prove dead-code removal with dependency checks and tests.

## Boundaries
- No production SQL, resets, deployments, Git push, unapproved commit, live provider requests, SMS/email sends, changes to production feature flags or credentials.
- **Never execute `git push`** — stop after local commit; the project owner performs the manual push.
- Do not read or expose `.env` secrets, API keys, service-role keys, worker secrets, recovery codes, real ID images or customer records. Use `.env.example` names only.
- FCC routing and Claude effort are development settings, separate from PIGEM's OpenAI screening model configuration.
- No global package installations, sudo, destructive Git cleanup, line-ending churn or global Git changes without explicit approval.

## Compact instructions
When compacting, retain the current batch, exact checkpoint, approved scope, completed and pending F/B IDs, affected files, test evidence, unresolved product decisions, security boundaries and next action. Keep progress succinct. Never infer approval from silence.

## Documentation References
- `docs/DEVELOPMENT_PROGRESS.md` — Current checkpoint, completed/pending requirements, commit history
- `docs/KNOWN_ISSUES.md` — Documented errors (KI-001 through KI-006), root causes, corrections, preventive instructions
- `docs/API_CONTRACTS.md` — Shared API contracts between frontend (Laptop 1) and backend (Laptop 2)

## Known Issues Summary (from docs/KNOWN_ISSUES.md)
- KI-001: Unsafe secret-scanning commands — use metadata-only output
- KI-002: Incorrect validation reporting — count files, qualify scope
- KI-003: Premature staging/tagging — require explicit approval
- KI-004: Incorrect backend requirement mapping — read existing docs first
- KI-005: Pre-existing CRLF warnings — do not normalize without approval
- KI-006: Git author identity — use repository-local config only
- KI-015: Incorrect node --check multiple file syntax — use shell loop

## Node.js Syntax Validation Pattern
```bash
# CORRECT: Loop over files (node --check accepts only ONE file at a time)
for f in web/js/*.js; do
    node --check "$f" || exit 1
done
echo "All top-level JS modules PASS"
```

```bash
# INCORRECT: Multiple files in one command (FAILS)
node --check web/js/manager.js web/js/agent.js web/js/admin.js ...
```
