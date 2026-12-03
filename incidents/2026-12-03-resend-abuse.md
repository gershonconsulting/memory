# Incident 2026-12-03 — Resend API key abused to send phishing from gershon.ai

Status: ❌ OPEN — key not yet revoked (read-only investigation, nightly push 2026-12-03 ~02:45 UTC).
No secret values in this file. NOTE: this `memory` repo is PUBLIC (see "Repo exposure" below).

## Summary
- A Resend API key named **"Client"** (key id `4e78e5f8-…`, created 2026-07-09 16:39 UTC, full access) was
  hard-coded in a commit to the **public** repo `gershonconsulting/client`, picked up by secret scanners,
  and used by an attacker to read our email history/contacts and send phishing via Resend SMTP.
- Phishing sent: **2 emails** (both status 200), both to **1 external recipient** (a gmail address — attacker
  test inbox), from `"Epiq" <noreply@gershon.ai>`:
  - 2026-12-03 01:00:54 UTC — subject "Epiq security information reset" (Okta-style template, empty link)
  - 2026-12-03 02:08:02 UTC — subject "Microsoft security information reset", link to `recoversso-office[.]com`
  - plus 1 failed test send 00:55:43 UTC (curl, 422, placeholder from-address, to Resend's test inbox).
- No other unknown sending in the last 7 days of logs (2026-11-26 → 2026-12-03).

## Evidence the "Client" key is the one
- Resend `GET /api-keys` responses (in logs) show the "Client" key `last_used_at` = **exactly** the timestamps of
  the attacker requests: 2026-12-01 21:21:54 (betterleaks validation), 2026-12-02 00:30:36 (credrisk),
  2026-12-03 00:53:33 (first curl), 2026-12-03 02:08:02 (2nd phishing send). No other key matches.
- `client` repo history: commit `ef50c863` (2026-07-09 16:44 UTC, "feat: add Resend API key fallback for email
  reports") adds `const RESEND_API_KEY_FALLBACK = 're_NDg…'` in `src/index.tsx` line 45 — five minutes after the
  "Client" key was created. Removed from the file on 2026-07-27 (`9fb6eb82`) but **still in git history**.
- Full-history scan of all 50 public org repos: this is the only Resend key literal found. No Stripe/GitHub/AWS/
  Supabase service-role literals found either.

## Timeline (UTC)
| Time | Event |
|---|---|
| 2026-07-09 16:39 | "Client" key created; 16:44 committed to `client/src/index.tsx` |
| 2026-07-27 | Literal removed from file (history keeps it) |
| 2026-12-01 20:45 | `GET /domains` from a generic "Mozilla/Chrome 126 Linux" UA (unattributed, probably first scanner) |
| 2026-12-01 21:21 | `betterleaks-secret-validation/1` validates the key (`GET /domains`) |
| 2026-12-02 00:30 | `credrisk-r15/1` validates (`GET /api-keys`) |
| 2026-12-02 22:44 | `TruffleHog` validates (`GET /api-keys`) |
| 2026-12-03 00:53–00:55 | attacker (curl/8.14.1): `/domains`, `/api-keys`, `/contacts`, test send (422) |
| 2026-12-03 00:56–00:58 | `/usage`, then pages **entire `/emails` history twice** (data exposure: recipients, subjects) |
| 2026-12-03 00:59 | `python-requests/2.32.3` `GET /domains` |
| 2026-12-03 01:00:54 | phishing #1 via `resend-smtp:1.0.0` |
| 2026-12-03 02:08:02 | phishing #2 via `resend-smtp:1.0.0` |

## Normal traffic (for comparison)
`resend-remote-mcp` (Claude), `Deno … SupabaseEdgeRuntime` (ref pkzee…, ggudr…), `Next.js Middleware`,
empty UA (Cloudflare Workers fetch), `gershon-tools/1.0`, `gershon-harvey-reports/*`, `gershon-talkingpoints/1.0`.
Nothing else in 7 days except the scanners/attacker above.

## App endpoints (confirm/deny)
- `resend-smtp` UA = SMTP with an API key as password → only possible with a key. Attacker calls went straight to
  api.resend.com (curl/python), not through any of our apps (those carry their own UAs). **Confirmed: key leak.**
- report.gershoncrm.com `/api/relay-email` and `/api/campaign-report`: GitHub OIDC (allow-list) / bearer secret,
  and recipients are forced to internal addresses → cannot send to an outside gmail. Not the vector.
- form `app/api/submit`: fixed welcome template, no caller-supplied HTML/from. Not the vector.

## Which apps read RESEND_API_KEY (from code)
client (Cloudflare worker env), report (Pages secret), radar (Pages + EOD cron Worker + GitHub Actions secret
+ Supabase function secret), nexashare (Worker secret), social (Pages secret set from GitHub secret
RESEND_API_KEY), finance (env or KV `report_settings.resendKey`), harvey (VPS env), gauge (worker),
talkingpoints, task, form, publish, socialtracking, linalysis (worker + Supabase li-health), company, E2
(now via report relay), pulse.
- The **"Client"** key shows **no legitimate use** in the 7-day log window (the client app's sends match the
  lowercase **"client"** key, id 576eb87f-…). Revoking "Client" should break nothing; if something does fail,
  it is an app still holding that old value — give it a fresh key.

## Human steps (Charles — Resend / Cloudflare / GitHub dashboards)
1. Resend → API Keys → **revoke "Client"** (created 2026-07-09). Also revoke "Claude" (value pasted in chat on
   2026-12-02) and the never-used keys (gauge.gershon.ai daily report, Pelican Bay site inquiries,
   command-center-health-check(-send), Industrial Newsletter) to shrink exposure.
2. Only if an app breaks: create a new **sending-only** key restricted to gershon.ai, put it in that app's
   RESEND_API_KEY secret (Cloudflare Pages/Worker secret, GitHub Actions secret, or Supabase function secret).
3. Rotate REPORT_CRON_SECRET (report Pages secret + any caller) — it appeared in Supabase function logs on 12-02.
4. DNS for gershon.ai: confirm SPF includes Resend only as needed, DKIM ok, and set **DMARC p=quarantine or
   p=reject** with rua reporting.
5. Email Resend support/abuse: report the 2 abusive sends (log ids 69e76c40-…, ac8518cd-…), the phishing
   domain, and ask whether any other SMTP sessions used the key.
6. Purge the key from `client` history is optional once revoked (revocation is what matters).
7. Review org repo visibility: 50 of 60 repos are PUBLIC, incl. `client`, `finance`, `radar`, `harvey`,
   `memory`, `report`. Make private any that are not meant to be open source.
