# Vibe-to-Prod: 12-Point Security & Production Readiness Checklist for AI-Built Apps

> Built an MVP with **Lovable, Bolt.new, Claude, Cursor, or Replit**?
> AI tools are incredible at getting you 80% of the way in a weekend — and notoriously blind to the last 20% that keeps real user data, payments, and API bills safe in production.
>
> This is a practical, zero-fluff checklist distilled from 15+ years of shipping production backends, payment flows, and real-time apps. Run through all 12 items **before** sharing your live URL with paying users.

---

## 1. Lock Down Row-Level Security (RLS) & Object Authorization (IDOR)
- **The AI trap**: Leaving Supabase/Firebase tables publicly readable/writable, or checking ownership only on the frontend while any authenticated user can `PATCH /api/orders/123` belonging to someone else.
- **Check**:
  - [ ] Every table has RLS enabled with explicit `SELECT / INSERT / UPDATE / DELETE` policies tied to `auth.uid()`.
  - [ ] Every backend API route verifies resource ownership on the server using the authenticated session — never trust `user_id` sent in the request body.

## 2. Audit Client-Side Bundles for Leaked Secrets
- **The AI trap**: Putting secret keys in `VITE_*` / `NEXT_PUBLIC_*` env vars, or accidentally shipping a Supabase `service_role` key, Stripe secret key, or OpenAI key inside frontend code.
- **Check**:
  - [ ] Inspect built frontend JS bundles (`dist/` or `.next/`) for secret prefixes (`sk_live_`, `sk-`, `service_role`, `ghp_`).
  - [ ] Ensure `.env` files are gitignored and rotate any key that was ever committed to Git history.

## 3. Verify Payments & Subscriptions Strictly on the Server
- **The AI trap**: Unlocking paid features on a client redirect (`?payment=success`) or skipping webhook signature verification.
- **Check**:
  - [ ] Payment provider webhooks (Stripe, Lemon Squeezy, Paddle) verify cryptographic signatures using the raw request body.
  - [ ] Webhook handlers are **idempotent** (processing the same event twice never grants double credits or creates duplicate orders).
  - [ ] Feature gates read subscription/entitlement status from your server database, never from localStorage or URL params.

## 4. Put Hard Rate Limits & Spend Caps on AI / External APIs
- **The AI trap**: Exposing `/api/generate` or LLM/TTS/image routes with no per-user quota or rate limit. One script loop can burn hundreds of dollars overnight.
- **Check**:
  - [ ] Enforce per-IP and per-user rate limits on every expensive endpoint.
  - [ ] Set hard monthly spend limits directly inside OpenAI / Anthropic / Google / cloud provider billing dashboards.
  - [ ] Add server-side timeouts and max payload/token bounds so requests cannot hang workers indefinitely.

## 5. Enforce Admin & Role Permissions Server-Side
- **The AI trap**: Hiding the "Admin" link in the React navbar without checking `role === 'admin'` on the actual API endpoint.
- **Check**:
  - [ ] Every admin endpoint validates role/permissions on the server against the database or verified signed claims.
  - [ ] CORS is restricted to explicit production origins (never `Access-Control-Allow-Origin: *` combined with credentials).

## 6. Prevent Mass Assignment & Unsafe Input Handling
- **The AI trap**: Passing raw `req.json()` straight into `db.update(user, body)`, letting an attacker send `{"role": "admin", "credits": 99999}` in a profile update request.
- **Check**:
  - [ ] Explicitly allowlist accepted fields with strict schema validation (Zod / Pydantic / Go structs) on every write route.
  - [ ] Use parameterized queries everywhere; never interpolate user input into raw SQL or shell commands.

## 7. Lock Down File Uploads & Object Storage Buckets
- **The AI trap**: Leaving S3 / Cloudflare R2 / Supabase Storage buckets public-write or serving private customer uploads from predictable URLs.
- **Check**:
  - [ ] Validate file size and actual MIME/magic bytes on upload (not just the filename extension).
  - [ ] Serve private user files via short-lived signed URLs after checking ownership, never permanent public links.

## 8. Fix Race Conditions on Credits, Quotas & Inventory
- **The AI trap**: Doing `balance = getBalance(); if (balance >= cost) deduct()` without a transaction or row lock — two parallel requests spend the same balance twice.
- **Check**:
  - [ ] Perform balance/credit deductions inside atomic database transactions (`UPDATE ... WHERE balance >= $1 RETURNING balance` or `SELECT ... FOR UPDATE`).

## 9. Stop Leaking Stack Traces & Secrets in Responses or Logs
- **The AI trap**: Returning raw database errors or full exception traces to the browser, or logging full request headers including `Authorization` tokens and user passwords.
- **Check**:
  - [ ] Return generic error messages with a correlation ID to clients; log full structured errors server-side only.
  - [ ] Strip tokens, API keys, cookies, and payment details before writing logs.

## 10. Set Up Automated Database Backups & Safe Schema Changes
- **The AI trap**: Editing production tables by hand in a web dashboard with no automated backups and no way to roll back a broken AI-generated migration.
- **Check**:
  - [ ] Automated daily database backups are enabled and you have verified at least one restore test.
  - [ ] Schema changes run through versioned migrations tested on staging before touching production.

## 11. Add Minimal Health Checks & Failure Alerts
- **The AI trap**: Deploying and assuming everything works until an angry user emails three days after webhooks or cron jobs silently broke.
- **Check**:
  - [ ] Expose a `/healthz` endpoint checking app + database reachability, wired to a free uptime monitor.
  - [ ] Send immediate alerts (email / Slack / Discord) on 5xx spikes or failed payment webhooks.

## 12. Audit Outbound Third-Party SDKs & Privacy Baseline
- **The AI trap**: Dropping in random analytics, chat widgets, or tracking scripts that quietly exfiltrate user data without consent (a common cause of compliance failures and platform bans).
- **Check**:
  - [ ] Inspect the browser Network tab and backend outbound calls; remove every third-party SDK you don't strictly need.
  - [ ] Publish clear Privacy Policy & Terms pages accurately stating what data is stored and which AI providers process user inputs.

---

### Need a Second Pair of Eyes Before Launch?
I'm **Andy Xu**, a 15+ year full-stack & backend architect (Go, Python, PostgreSQL, AI systems).
If you've built a promising prototype with Lovable, Bolt, or Claude and want an independent production readiness & security review before onboarding real customers, feel free to open an issue or reach out via my profile.

---

*License: MIT — free to fork, copy, and adapt for your own pre-launch workflow.*
