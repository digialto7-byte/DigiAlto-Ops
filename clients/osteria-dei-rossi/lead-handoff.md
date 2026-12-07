---
slug: osteria-dei-rossi
updated: 2026-12-04
---

# Costì / Osteria Dei Rossi: lead hand-off

Internal. A short brief for a new lead chat. The full history is in [[context]]
(`clients/osteria-dei-rossi/context.md`, recorded up to #167). Facts are in
`knowledge/clients/osteria-dei-rossi/profile.md` and `knowledge/agency/products/costi/brand.md`.
The founder's manual steps are in `founder-steps.md` (next to this file).

## What the project is
- **Costì**: a DigiAlto SaaS back office for restaurants. Osteria Dei Rossi is tenant #1. App repo:
  `digialto7-byte/osteria-dei-rossi-app` (Next.js 16.4.6 on Vercel hobby, Supabase EU, public repo).
- Staging: Supabase `wjowhjsfpcdykxwgjipq`, Vercel project `osteria-dei-rossi-app`
  (https://osteria-dei-rossi-app.vercel.app). A push to `main` runs CI, then `deploy-staging`.
- Go-live happens when the founder judges it ready; no fixed date.

## Compute rules (founder, 2026-11-18): the top priority
The account hits its 5-hour and weekly usage limits. Every turn re-reads the whole context, so:
- **One builder at a time.** A fresh session per feature; retire it when the feature is merged.
  Server and database work on Opus; screens-only work on Sonnet.
- **Retire any session whose context passes about 250k tokens** (see `get_session` → `context_usage`).
  Ask it for a short hand-off first only if it holds state that isn't in a repo.
- **Builders' lean rules** (copy them into every brief): report once when CI finishes, never per
  check; no architect for steps already planned; one code-review round per PR; targeted local tests
  only (CI runs the full suites); short messages; mark the PR ready when review passes (draft PRs skip
  the database CI); never merge.
- **Lead:** no polling. Wake on PR events (`subscribe_pr_activity`) and on builder messages. Keep one
  `send_later` safety net per PR. Read migrations yourself; don't spawn reviewers for the lead's reads.
- The lead itself is replaced the same way: update this file, start a fresh lead, tell the founder.

## Sessions (2026-12-04 midday, lead V7 → V8)
| Session | Id | State |
|---|---|---|
| Lead | V8: the newest "Costì Lead" chat. V7 `session_018fKcCj1krT81tLVaejWcra` retired at ~615k | Talks to the founder; merges; reads every migration |
| Builders | none running | All of V7's builders reported done (#243–#252). Idle sessions the founder may archive: `…mgMsNz99zzmih4EmC` (~690k), `…iz9c4s6obsi9ji55o`, `…mwUTCVfKaBjFcMnKC`, `…k5xdkZ9mHuPqG76Zh`, `…m8mps4qisUQzcGL3U`, `…m6jngpFvtBGaco4sk`, `…n2Y4ABQsyuxG4LVMo`, `…kW8vjjWZZZaNzy6BF`. The lead's archive_session is refused by its permission check |

**Open app PRs:** none (only #114, parked). **Live DB newest migration: 20261209102000** (after the #254 deploy, 2026-12-05).

## Merged by V7 (2026-12-02 → 12-04), CI green on each head, lead read every migration
- #244 `.env.example` VAPID (lead fixed the env test: exact-line pins for the two blank keys). #245 web push PR B. **Web push verified live 2026-12-03** (founder's VAPID keys in Vercel; test push arrived on iPhone).
- #243 invoices → fixed costs (6 categories) — **superseded by #250**. #246 «Ubicazione» asked only when an invoice has a live stock line (20261209100200) + first «Centri di costo» screen. #247 ☰ menu drawer, Home Notifiche box, Personale/Dispositivi into the drawer, «Notifiche sul telefono».
- **SP5 entitlements complete:** #248 plan (docs/plans/2026-12-03-sp5-entitlements.md; lead notes L1–L3 in it), #249 core (catalogue, plans legacy-full + tier-1..3 placeholders, append-only subscription/override/mode events, no mode row = observe, observation counters, feature_check RPC JWT-only, connector switch absorbed), #251 gates (75 procedures +1 line each, gate trigger on cost_centre/location/invoice skipping service-role and nested checks, public booking gated inside SQL after the HMAC gate, cron skips in enforce only), #252 console «Funzionalità» (platform_staff only, require_console first, event + platform audit) + connector booking gated on reservations + extraction_due skip. Every tenant: legacy-full, observe; tenant #1's observation log should stay empty. SP13 flips to enforce (founder's call).
- #250 **Costi fissi = Centri di costo** (founder 2026-12-03): every approved non-stock line counts as a fixed cost of its centre in the invoice month (`cost_centre.counts_as_fixed`, default true); manual link retired (functions dropped, table + enum kept as history); centres managed inside Costi fissi. **Home redesign** (one card style, inline-SVG icons, Notifiche for owner AND admin — alert_select/acknowledge_alert widened to admin, «Da fare» rows, empty Andamento tiles = title + «Dettagli ▾», → go buttons, password link in the drawer).
- Live data by the lead 2026-12-03: cost centres Spese generali, Affitto, Utenze, Manutenzione, Consulenze at tenant #1 (created_by = founder's admin row).
- Founder's invoice CHERICI RICCARDO (2026-11-02, €800 net, non-stock, Consulenze) was still in review on 12-04: once approved it shows under Consulenze for November with no further step.

## CI hazards seen by V7
- "Install Playwright system dependencies" 10-min timeout (infra) and **port 54326 held by the runner's own Runner.Worker** (stack never starts). Lead and builders get 403 on rerun-failed-jobs: ask the founder to click «Re-run failed jobs». **Proposed to the founder, awaiting "fix ports":** move the local stack ports (54320–54329) below 32768 (small Sonnet PR).
- Two PRs adding migrations in parallel collide on numbers; the second to merge renames. A squash-merged base leaves its stacked PR "dirty": merge main (no rebase).
- Builders' own permission checks often refuse mark-ready and sometimes send_message: the lead marks ready via `POST .../pulls/{n}/ccr/ready_for_review` and reads builder transcripts with list_events if a report is missing. Builders don't get PR events: the lead forwards CI failures with the exact failing tests.

## Next (founder's queue)
- **V8 2026-12-07 merged:** #257 «Da confermare» list at the top of Prenotazioni (GET /api/reservations/pending, owner+admin, RLS select + reservations_day per date; Home badge → /prenotazioni?filter=da-confermare). Builder `…Cm1vL8BGmg3pZksZRL` done (archive). Still waiting: founder's look at InfoTip PR 1 before PR 2.
- **V8 2026-12-05 merged:** #255 month card also on /costi/impostazioni (the drawer's «Costi fissi»); #256 InfoTip PR 1 (~40 texts on owner/admin screens; follow-ups in its PR body). Next: founder checks the look on his phone, then InfoTip PR 2 (Cucina, Sala, Personale, console), ports fix, SP6. Idle builders to archive: `…CnPQBDGRRh1H8TX6wT`, `…CjxVRQSJe52H1CJvYK`.
- **Founder 2026-12-05: hide all helping text behind an (i) button** to clean the app. ~217 `<Muted>` uses in 111 files (not all are help). Plan (Sonnet, after the current builder `…CnPQBDGRRh1H8TX6wT` = month card on /costi/impostazioni): PR 1 one accessible `InfoTip` (button «i», aria-expanded, tap to open, Esc/close) + the rule + owner screens; PR 2 the rest. Stays visible: errors, warnings, empty states, loading, figures, legal/privacy text on public pages (booking).
- **V8 2026-12-05 merged:** #253 month picker in Costi fissi (‹ mese precedente / successivo ›), #254 fixed cost = invoice net_total allocated pro rata to live lines (residual vs invoiced line_amount, not net of credit), migration 20261209102000; CHERICI Nov → €800. Both builders done (founder may archive `…ChfzgDYViyZNC1PpAB`, `…CkwqkSnRHb1jovD6sV`). **Permission check refuses the lead's mark-ready and merge (2026-12-05): the founder clicks both.**
- **V8 2026-12-05:** builder `session_018fKcChfzgDYViyZNC1PpAB` (Sonnet) = PR fix/fixed-cost-month-picker (the Costi fissi card showed only months[0]; Nov invoice CHERICI invisible in December). **Founder 2026-12-05: CHERICI counts €800 in fixed costs**, not the €769.23 line (the €30.77 is the 4% contribution, read as «IVA»; lines are frozen after approval by `invoice_line_frozen`). Next builder (Opus, after the picker merges): fixed cost includes invoice-level charges = net_total − Σ live lines, pro rata to the lines, non-stock share only; VAT stays out. Then ports fix, then SP6.
SP6 tenant status (suspended → 423 on writes) → SP7 invitation + onboarding. Small: ports fix (awaiting founder), «Centri di costo» done. Founder still to: approve «da approvare» strings (#237–#252), MCP checks (booking retest, «Revoca», 1-hour refresh, then delete «Costi spike»), AT14 catalogue writes on staging, DPA addendum later.

## Merged by V6 (2026-11-29 → 12-02), all CI green, lead read every migration
- #236 fix: MCP confirmation token cut by the 300-char sanitiser → `toolData(…, verbatim)` for schema-pinned tokens. Lesson: long opaque tokens must bypass the cap only after an inert-alphabet schema.
- #237 home/menu cleanup + ONE invoice upload picker (`src/lib/invoices/upload-plan.ts`); «Impostazioni» nav group in Altro (Collegamento a Claude, Tavoli e coperto).
- #238 manual ingredient price = third cost basis `manual` (unit_price on the append-only `ingredient_cost_basis`; owner/admin; audited). Live migrations 20261208102100/102200.
- #239 + #240 MCP catalogue writes: `crea_ingrediente`, `prezzo_ingrediente`, `crea_ricetta`, `nuova_versione_ricetta` (two-step, preview = real run rolled back, body kept server-side in `app.connector_write_pending`, short token, 30 writes/h/venue, allergens never set) + read `ricette`. Migration 20261208102300.
- #242 Prenotazioni board «Lista | Schema» for owner/admin/waiter (`public.reservation_board()`, migration 20261208102400).
- #241 web push PR A (ADR-051, outbox + delivery, cron 'web-push' every minute only when due, node:crypto VAPID/aes128gcm, endpoint allowlist; migration **20261209100000 = live newest**).
- GitHub merge API gave 502 / "merge already in progress" on #239 for ~10 min; a later retry worked. Don't hammer.

## MCP state (2026-12-02)
- Live and working for the founder and **Luca** (connected via claude.ai; Claude Code works through the claude.ai connector when signed in with a subscription; a local `--client-id` + localhost redirect is NOT set up).
- Founder still to report: booking retest after #236, «Revoca»/switch-off, 1-hour refresh, then delete «Costi spike»; AT14 (catalogue writes) on staging.
- PR 4 later: 401 + WWW-Authenticate on grant expiry, «Rinnova», Playwright, runbook, NUL input → validation code, slotFree capacity, booking notes, clearing a sale price.
- **DPA addendum: founder 2026-12-02 "later"** (Luca already connected).

## Founder decisions 2026-12-03
- **Costi fissi = Centri di costo** (replaces the 6 fixed categories of 2026-12-02): every approved non-stock line counts automatically as a fixed cost of its cost centre in the invoice month (per-centre «Conta nei costi fissi», default on); no manual link; the centres screen lives inside Costi fissi. Typed rent/utilities/labour stay. Builder `session_018fKcCn2Y4ABQsyuxG4LVMo` (one PR with the Home redesign).
- **Home redesign:** one card style with icons; Notifiche for owner AND admin (bug: admin never saw it); «Da fare» rows; Andamento tiles: empty → title + «Dettagli ▾», links → → button; password link to the ☰ drawer.
- SP5 builder `session_018fKcCm8mps4qisUQzcGL3U`: plan #248 OK'd with L1–L3 (trigger skips service/cron and nested gates; public booking gated inside SQL; feature_check JWT-only).

## Waiting on the founder (new)
- DONE 2026-12-03: VAPID keys set in Vercel Production by the founder, redeployed (dpl_F8CBMg56…); test push arrived on his iPhone (Home-Screen app). Web push live. Next live check: a real online booking should notify.
- Web push keys: `npx web-push generate-vapid-keys` (or `npx tsx scripts/vapid-keys.ts`) on his PC; Vercel Production: `VAPID_PRIVATE_KEY` (Sensitive), `NEXT_PUBLIC_VAPID_PUBLIC_KEY`, `VAPID_SUBJECT=https://app.digialto.com`; redeploy. Then, after PR B: iPhone Home-Screen app › Altro › Impostazioni › Notifiche › Attiva › Invia una prova.
- Fixed costs: owner+admin now (founder 2026-12-02; was owner-only — that is why the founder, an admin, could not find them).
- Approve «da approvare» strings from #237–#243.

## How to merge an app PR
0. The lead's GitHub tools only reach repos attached to its session: call `add_repo` (the founder must approve it in chat: "attach the app repo with push access") (owner `digialto7-byte`, repo
   `osteria-dei-rossi-app`, access push) once, and clone to `/home/user/osteria-dei-rossi-app`.
1. On the builder's message: `git fetch origin +refs/heads/main:refs/remotes/origin/main refs/pull/<n>/head:refs/remotes/pr<n>`,
   then `git diff origin/main...pr<n>`. Never read a stale checkout.
2. Security read: new migrations sort after main's newest (`db push` has no `--include-all`); every SECURITY
   DEFINER has `search_path=''` and checks the role first; RLS and `tenant_id` everywhere; nothing new
   for `anon`; the secret key only in `/api/cron/*`, `scripts/` and `src/server/staff-auth/privileged.ts`.
   Read every migration line by line.
3. All CI checks green on the head (`get_check_runs`), then squash-merge with the full 40-character
   `expectedHeadSha`.
4. CI failures: the lead can't re-run jobs (403). Find the root cause. A legitimate push (such as merging
   `main` into the branch) restarts CI; never push an empty commit or close and reopen.
   Known hazard: "ports still in use … 54322" when the runner's own agent holds that port (seen once, on
   #207). If it recurs, fix it by moving the stack ports (54320–54329) below the 32768 ephemeral range.

## Merged by V5 (2026-11-29): #230 (e-invoice zip/bulk import, 1a93aaed), #231 (MCP PR 1 switch + grant, 1a97dd5b; live DB newest migration 20261208101400). #232 (MCP PR 2: hook connector branch, pgrst db_pre_request guard, call log; d99d27af; live newest 20261208101700; rollback: `alter role authenticator reset pgrst.db_pre_request; notify pgrst, 'reload config'`), #233 (.env.example CONNECTOR_OAUTH_CLIENT_ID=replace-me). Lead V5 rulings: L2 revised = connector tokens get no tenant/role anywhere; MFA-satisfied only inside connector RPCs; grant_ok needs a verified factor. PR 3 = (B) one guarded connector_read wrapper (unforgeable context marker, tool allowlist, no guest fields, role re-checked, call log, AT9 parity) + factor removal revokes grants + is_connector refusals in my_memberships/select_tenant/select_console/platform_mfa_*. #229 spike merged (1934784e): hosted C1, C2, e-mail-link login, aal2, C5 (lead) PASS; consent from a non-allowed origin refused; C3/C4/C6/C8 re-run hosted in PR 3b's live smoke via the real consent page and «Claude». «Costi spike» OAuth client kept until that smoke passes (founder 2026-11-29), then deleted.

## Merged since V3 (V4, 2026-11-28/29): #223 #224 #225 (SP3 complete, verified live), #226 (redeploy ignore fix), #227 (origin env safety + pgTAP 297 date fix), #228 (MCP plan + ADR-050). Live DB newest migration 20261208101200.

## State on 2026-11-28 (lead V3 → V4)
Merged and live (lead read of every migration, CI green on each head):
- Comanda per uscita complete (#211–#214). SP2 complete (#215 plan, #216, #217, #218); live sign-in verified by the founder.
- SP0 hosted run (#220): inconclusive, because the cloud session's network proxy injects a saved secret on every request to that host.
  Lesson: user-token checks cannot run from a cloud session with a saved network secret for the same host.
- SP3 plan (#219), PR 1 (#221: platform.staff, append-only audit, guards, bootstrap, script audit, platform MFA, org VAT lock,
  add-owner script), hand-off (#222). Live DB newest migration 20261208100550.
- Live people: the founder = `admin` "DigiAlto" at tenant #1 (verified TOTP) and the one active `platform_admin` (bootstrapped
  2026-11-27, audited); Luca = `owner` (signed in; no TOTP yet). Tenant #1 = "Osteria Dei Rossi", VAT IT00354250524,
  organisation legal name ML SNC DI LANARO E FRESI (fixed by the lead from profile.md; it was the demo tenant's placeholder).
- Online booking live and tested end to end; website V3 live on the osteria's hosting (founder, cPanel) with "Prenota online"
  next to phone and WhatsApp (DigiAlto-Ops #79, #80). Booking URL is in profile.md.

**Build order now:** SP3 DONE 2026-11-28 (#223, #224, #225; builder 3 retired) → set `CONSOLE_HOST=console.digialto.com` in Vercel (founder) and verify T2
live: the founder signs in to the console, the lead checks console reads under `platform_staff` and that tenant sessions are unchanged
(lead decision 2026-11-27, recorded in the SP3 plan §8a by PR 2) → **plan and build the tenant-scoped Claude connector (MCP)** → SP4 → SP5 → SP6/SP7.
**Founder decision 2026-11-28:** MCP per tenant comes right after SP3 (option 1), before SP4/SP5. Scope: read-only first, one tenant per
connection, with its own small on/off switch (SP5 later absorbs it into the general feature switches).
Merge rule until the osteria uses the app daily: no service window needed; after that, risky merges on Mondays (closed Sunday
evening and Monday), others before 10:00 Europe/Rome.

**Small items:** console sign-in: platform_support gets past the password and is refused 403 at the switch (tighten with a migration); per-service weekday closures for online booking (e.g. closed Sunday dinner, Monday lunch; founder 2026-11-27; until then Sunday is closed online for the whole day); CronJob parity in `tests/parity/drift-keys-sql-parity.test.ts`; `price_variance_pct` as a typed, audited setting after
P2-4; remove "segue" at least 30 days after go-live.

**Records:** GitHub Actions doesn't run in this repo (billing); merge on a clean local `python3 scripts/check_repo.py`.

## Founder decisions 2026-11-26 (plan: `deliverables/2026-11-26-costi-next-phase/plan.md`)
- V5 (own booking host) is a paid feature, built after SP5. Vercel stays Hobby until tested; upgrade plan before any sale.
- Resend: one DigiAlto account for all tenants; From the venue's name on `mail.<costi-domain>`, Reply-To the venue.
- New asks: Costì admin (= SP2–SP7), tenant brand kit from client websites (feeds SP9), and a tenant-scoped Claude
  connector (MCP + OAuth, read-only first, behind an SP5 switch). Q1–Q3 answered: Costì admin (SP2–SP7) right after #214; the Claude connector is planned after SP5;
  the app host is `app.digialto.com` (console `console.digialto.com`); digialto.com DNS is managed at Bluehost.

## 2026-11-27: SP2 verified live
The founder signed in at https://app.digialto.com after SP2 merged (e-mail code via Resend). Supabase Auth URL Configuration on the
live project: Site URL https://app.digialto.com and redirect https://app.digialto.com/api/auth/callback** added by the founder
(old vercel.app entries still listed; tidy later).

## 2026-11-27: online booking set-up
- Vault (live): `reservation_gate_key` and `reservation_hash_salt` created by the lead (random, never printed); the founder copied
  the gate key and a temporary link key into Vercel Production (`RESERVATION_GATE_KEY`, `RESERVATION_LINK_KEY`); the temporary
  Vault copy was deleted. Live from the next code deploy (SP3 PR 1).
- Founder's settings: enabled, slug `osteria-dei-rossi`, phone set, privacy e-mail set. Controller name corrected to the legal name by the founder;
  Sunday closed online for the whole day by choice (per-service closures: small later feature).
- Tenant #1 was still the demo tenant ("Osteria Demo", VAT IT00000000000). The lead set, from profile.md facts: tenant name
  "Osteria Dei Rossi", VAT IT00354250524; organisation name, VAT and legal_name ML SNC DI LANARO E FRESI (one transaction, live DB).
- 2026-11-27: website V3 live (founder uploaded via cPanel), with the "Prenota online" button; PR #79 + #80 merged.
- After the test booking passes: add a "Prenota online" button in V3's #prenota section (PR #79 files), keeping phone and WhatsApp.

## Founder decision 2026-11-27: one Supabase project
- The existing project `wjowhjsfpcdykxwgjipq` ("Osteria Dei Rossi - Staging") becomes the osteria's live database. The founder has
  already removed the demo data and started the real set-up (tables). A separate staging project may come later.
- Consequences the lead enforces: every merge to `main` migrates the live database (deploy-staging), so merge only outside service
  hours, and auth or schema-risky PRs (SP2 PR 2) only on a day without service. Service (founder, 2026-11-27):
  closed Sunday evening and all Monday. Until the osteria starts using the app (founder, 2026-11-27: not in use yet), merges
  need no service window; SP2 PR 2/3 merge as soon as SP0 hosted passes. The service-window rule applies from first real use; never run the demo-data workflow or
  `begin_demo_data`/`purge_demo_data` against it; backups (founder-steps B) before real service data. FREE-3 done 2026-11-27: Vault `app_base_url` =
  https://app.digialto.com, `vercel_protection_bypass` deleted, a manual `/api/cron/extract` call answered 200 without it.

## Founder decision 2026-11-27: who is who (addresses are NOT written in any repo; the founder gave them in chat)
- Platform admin (Costì console, DigiAlto) = the founder's own login, which today is the ONLY user of tenant #1, as `owner`.
- The osteria's owner (the venue's own admin) = a new login for the osteria's manager (Luca), not yet an auth user.
- The plan requires two different auth users (platform plan §0a note 2, SP3 `platform_admin_has_member_role`), so the order is:
  DONE 2026-11-27: Luca's auth user created by the founder (dashboard, auto-confirm); the lead inserted his owner row
  (display name "Luca") and a platform audit row `script.add_owner`. 2026-11-27 later: the founder (verified TOTP factor) switched to role `admin`, display name "DigiAlto", and bootstrapped as the one
  active `platform_admin` (platform_bootstrap_admin, audited). Luca is the only owner. SP4 (DigiAlto audit filter for the owner, attach
  flow) and the console (SP3 PR 2–4) are still to build.
  0. (was) Founder 2026-11-27: Luca's access is set up later (when the founder says so). Quick path then: founder adds the auth user
     in the dashboard (Add user, auto-confirm, no password), the lead inserts the owner row.
  1. create Luca's login and owner row at tenant #1 (no tool exists yet: email owners come only from scripts; add a small
     service-role script step, `scripts/` with the secret key, to SP3 PR 1 or run SP2's `create-tenant.ts --existing-owner-id`
     variant if it fits; decide when SP3 building starts);
  2. SP3 bootstrap makes the founder's login the platform admin; SP4/SP13 turn its owner row at tenant #1 into the
     DigiAlto `admin` membership (deactivate the owner row in the same step);
  3. `PLATFORM_ADMIN_EMAIL` goes only into Vercel/GitHub environments (founder step when SP3 lands).

## Standing founder rules
- "Vercel plan is hobby; this is not paid work. Continue and auto-merge without approval. Only ask
  clarifying questions, or ask the founder for manual steps you cannot do."
- Secrets never enter a chat, a transcript or a repo. Never print or decrypt env values. Secrets go only
  in Vercel, GitHub environments or Supabase Vault.
- The platform admin e-mail never appears in the public app repo. Run logs show only masked ids and
  8-character prefixes.
- Facts come only from `knowledge/`; `[unverified]` lines are not facts.
- **Rule A:** events, not polling. **Rule B:** no silent fallbacks; the only pre-store default is
  `FIRST_PAINT_VENUE_SETTINGS`, plus the sanctioned `uscita` default above.
- Test first; never skip or weaken a test; no re-runs to hide flakes.
- Outside parties: research first, then ask one thoughtful question per party.
- Recorded decision: the shared kitchen phone's PIN field keeps `autocomplete="off"`, with paste allowed (2026-11-14).

## Live T2 check after CONSOLE_HOST is set (builder 3 notes, 2026-11-28)
1. A console sign-in must really get role=platform_staff (the hook's supabase_auth_admin policies are only presence-tested); if a policy is
   wrong it fails closed (stays authenticated).
2. Needs the founder's active platform.staff row (bootstrapped 2026-11-27) and admin row at tenant #1; else select_console answers 42501.
3. On app.digialto.com the platform admin at aal1 sees "Inserisci il codice" in the chooser (my_memberships mfa_required): expected.
4. CONSOLE_HOST and APP_ORIGIN both set (Production); /open answers 500 without APP_ORIGIN.
5. platform_add_notice needs the secret-key call to carry role=service_role.

## Incident 2026-11-28 evening: APP_ORIGIN
- The founder's APP_ORIGIN value in Vercel had an invisible flaw; readAppOrigin threw in the (owner) layout, so every owner page on
  app.digialto.com returned 500 (founder and Luca locked out). Same-commit redeploys were skipped by vercel.json (fixed by #226).
- Unblocked: APP_ORIGIN deleted (unset is valid), redeployed (dpl_BaaSpcMgkdKgtZ6k6KRka1j6GQRg); founder confirmed the app works.
  Console sign-in and reads verified live (console.entered audit row, console_session row, /api/platform/tenants without error).
- DONE #227 (merged 598307cc; builder retired): reason codes to origin ConfigErrors and keeps venue pages up when a
  console-only variable is bad. After it merges: founder sets APP_ORIGIN again (typed by hand on a PC), then test «Entra nel locale».
  Also verify APP_PUBLIC_ORIGIN (booking cancel links) with one test booking.

## MCP connector (founder 2026-11-28: "defaults OK", Claude Max)
- SP3 verified live 2026-11-28 (console.entered, console.tenant_opened audit rows; founder entered the osteria from the console).
- Scope: read-only; owner and admin only; bookings as counts per service, no guest data; suppliers/invoices/payables/costs for owner and
  admin; own per-tenant switch (off by default), later absorbed by SP5.
- **Founder 2026-11-29: bookings in v1:** `disponibilita` (read) + `crea_prenotazione` (write, two-step preview + confirmation token,
  same procedure as staff POST /api/reservations, source "claude", audited, write limit). Guard exception for that one commit RPC only.
  Luca has WhatsApp Business, Gmail, Calendar, Docs, Drive (no official Claude WhatsApp connector known: check before promising).
- Planner `session_018fKcCmcArZf1kXWyZSdNPm` (Opus): PR #228 (plan + ADR-050), head 94aae623. Lead L1–L7 sent (all OK; L2 block admin at
  aal1). Waiting for founder F1–F7 (defaults offered: pre-registered client, 30-day grant, 20/min person, 300/h + 2,000/day venue, DPA addendum
  before switch-on, 13-month call log, one venue per connection, beta OK). DONE: founder "approve with defaults" 2026-11-29; #228 merged (63b9554e); planner retired.
- MCP builder `session_018fKcCkot2TASTzkhzRvE8g` (Opus): PR 0 spike on the live project (founder dashboard steps via the lead; C5 SQL
  shown to the lead before running and reverted), then PR 1–4 one at a time.

## Parallel builders (founder 2026-11-29: "go in parallel but reduce model/effort; keep spare for the Mon–Wed reset")
- MCP builder `session_018fKcCkot2TASTzkhzRvE8g` (Opus): PR 1–4. XML builder `session_018fKcCkWzmyh7HrqhL7JXm5` (Sonnet, effort medium):
  plan first (lead OKs), then one PR feat/invoice-xml-import. Both rename migrations to sort after main's newest before reporting.
- New sessions: prefer Sonnet / lower effort unless security-critical server work.

## Queue after MCP (founder 2026-11-29)
1. **E-invoice XML intake:** exact XML import (no AI), then automatic delivery (accountant forwarding, or a provider pulling from the
   cassetto fiscale). Research running: `deliverables/2026-11-29-einvoice-intake-research/`. Ask the accountant one question once the
   research is in. Later an MCP write tool (draft invoice from Luca's Claude). Founder 2026-11-29: XML before home cleanup; accept .xml, .xml.p7m and the AdE zip export (manual weekly route:
   Fatture e Corrispettivi > Fatture ricevute > download). Luca is downloading from AdE now and holds the files until the import ships.
2. **Home screen + bottom menu cleanup (to do, screens-only, Sonnet; founder 2026-11-29: start only after MCP PR 3a and 3b are merged):** the tenant home is too long and cluttered (card list: Personale
   e dispositivi, Prenotazioni, Chiusura del giorno, Importa da file, Menu e prezzi, Tavoli…; bottom bar Home/Gestione/Cucina/Sala/Altro).
   First a short proposal (what stays on Home, what moves to Gestione/Altro, bottom bar items) for founder approval, then build.
   Can run while the MCP builder waits on the founder, but never two builders at once.
3. Then SP5 → SP6 → SP7 (console feature controls, status, invite).
- **Small (founder 2026-12-03):** «Centri di costo» screen in Altro › Impostazioni (add, rename, deactivate; owner/admin; API `/api/cost-centres` exists, no screen). Until then the lead adds centres by SQL. 2026-12-03: the lead added Spese generali, Affitto, Utenze, Manutenzione, Consulenze at tenant #1 (created_by = the founder's admin row) after the founder found the «Centro di costo» list empty.
- Luca needs his own AdE (Fatture e Corrispettivi) access before downloading invoices; the zip import waits (founder 2026-11-29).
- **Note (low priority):** tenant-agnostic UI with per-tenant customisation (logo, colours, fonts) = SP9; keep Osteria look until then.
- Luca reported invoice reading "not working": DB has no invoice rows and no upload since 2026-11-05; likely the APP_ORIGIN outage.
  Asked the founder for Luca's time + message on a retry.

## Founder updates 2026-11-28
- Single tables added as bookable with seats: DONE.
- Booking link in Google Business Profile: later, after the website launch is settled.
- Luca's authenticator: DONE 2026-11-29 (verified TOTP, created 09:48 UTC; owner 07df2e29…).
- Old network secret for `wkdoksxztjjcecglalii.supabase.co`: leave it (a different project from live `wjowhjsfpcdykxwgjipq`; no impact).

## Waiting on the founder (details in `founder-steps.md`)
- FS-2: the console domain in Vercel, plus `CONSOLE_HOST` and `APP_ORIGIN` (Production).
- FS-1: the GitHub `platform-ops` environment.
- The SP0 hosted slot. The production Supabase project (go-live A1).
- Dispatch "Dashboard timing on Slow 4G (staging)" with `base_url` https://osteria-dei-rossi-app.vercel.app,
  then quote p50/p95/max on #182; p95 above 2 s means stop and fix.
- GitHub billing (DigiAlto-Ops checks get no runner); tenant #1's legal name; approve the «da approvare»
  strings; confirm the Q-U1 "Non preparato" default; the Costì logo files (CB11).
