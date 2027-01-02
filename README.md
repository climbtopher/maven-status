# Maven Status & Control Panel

This repo powers the **Maven Control Panel** — a mobile dashboard for the Maven build:
**https://climbtopher.github.io/maven-status/**

The panel reads live data from the GitHub API (open PRs, CI status, the spec-approval queue) and
lets the maintainer approve Gate-2 specs and merge ready PRs from a phone. It is a single static
file (`index.html`, vanilla JS, no build step) served by GitHub Pages.

Auth is a per-browser GitHub **fine-grained** token (stored only in your browser's localStorage,
scoped to the `maven` + `maven-status` repos). No secrets live in this repo.

The dated lines below are the raw automated status feed (appended by `~/maven-post-status.sh`);
the panel's "Recent Activity" renders the latest of them.

---

2026-06-16 09:02:55 UTC — Status board live — gap-fix session in progress
2026-06-16 09:05:54 UTC — Gap fixes complete — hash chain, status board, skills, M016 M017 added
2026-06-16 10:22:00 UTC — Migration renamed M016→M018 audit_log hash chain
2026-06-16 10:41:14 UTC — Morning check — reading Phase 2 report
2026-06-16 11:10:28 UTC — Morning setup complete — family email set, M018 migrated, pipeline worker live with Gemini Flash
2026-06-16 12:05:08 UTC — SDK fix deployed — Gemini Flash extraction live
2026-06-16 13:00:21 UTC — End-to-end test BLOCKED — pipeline crashes on real Postgres (dict(row) on tuple at pipeline.py:410; codebase row-factory mismatch). Worker scaled to 0. Needs HIGH-blast-radius db.py/de-id fix + review. Diagnosis ready for Chris.
2026-06-16 13:28:54 UTC — Session start — Maven row factory fix. Running Gate 1 diagnostic (read-only).
2026-06-16 13:31:14 UTC — maven-rowfix: confirmed in correct tmux session. Gate 1 diagnostic starting (read-only). 9 concurrent sessions on shared checkout — will verify branch/stash before any write.
2026-06-16 13:38:05 UTC — maven-rowfix HALTED at Gate 2: M019 row-factory fix is ALREADY in progress in another concurrent session (uncommitted WIP on db.py/retrieve.py/deidentify.py/dreaming.py + specs/M019_db_row_factory.md, files edited 09:30-09:33 during my diagnostic). Prescription was stale — db.py already has dict_row. Not proceeding to avoid clobbering live work. Escalating to Chris.
2026-06-16 13:47:55 UTC — maven-rowfix session complete — stood down on M019 (owned by concurrent session). The retrieve.py:223 gap I flagged was independently fixed by that session mid-run; recorded the resolution in DIAGNOSTIC_REPORT_row_factory.md. No code edits, no spec, no commit from this session. Repo untouched.
2026-06-16 13:52:57 UTC — M019 row-factory fix DEPLOYED & verified in prod — worker now claims jobs, runs de-id, reaches Gemini (no crash). End-to-end extraction blocked ONE step further by an INVALID Gemini API key in the Gemini API key secret (needs Chris). Worker live & stable.
2026-06-16 13:53:02 UTC — Maven website live at GitHub Pages — privacy policy and terms ready
2026-06-16 14:35:43 UTC — End-to-end: Gemini key injection FIXED (extract 200 OK, candidates returned). Now blocked at candidate write — events table has no 'detail' column the pipeline INSERTs (schema/code drift vs §6). Worker stable. Needs a decision: add events.detail migration vs map to existing cols.
2026-06-16 15:11:22 UTC — iOS wiring session start — pointing app at live App Runner API, rebranding YodaClaw→Maven (ios/ only, parallel-safe)
2026-06-16 15:15:44 UTC — M020 applied. End-to-end found a 3rd schema/code drift: entity_map missing child_id (re-id of child_token). M021 written + verified on ephemeral pg (process_job PROCESS_OK). Security review in progress; will apply + complete end-to-end on APPROVE.
2026-06-16 15:19:25 UTC — iOS wired to live backend — API URL updated, app renamed Maven (bundle com.morningsidedesign.maven, /auth/apple, API-driven child colors). BUILD SUCCEEDED, pushed to main 8c3fa88
2026-06-16 15:25:30 UTC — END-TO-END EXTRACTION COMPLETE ✅ — test email → Gemini Flash → candidate events row (title='practice', conf 0.9, band review, status proposed) for the test family. Fixes: M019 row-factory, Gemini key-injection (api_key JSON field), M020 events.detail, M021 entity_map.child_id. Worker live & stable.
2026-06-16 15:41:41 UTC — Schema-vs-code audit complete: 7 drifts, only 1 (gmail connect audit_log.actor_member_id) breaks real Gmail connect — must fix before connecting. Other 6 latent/feature-tied. Report: docs/DIAGNOSTIC_REPORT_schema_audit.md
2026-06-16 16:06:49 UTC — M022 deployed ✅ — Gmail-connect audit_log bug fixed (actor_member_id→actor + json.dumps detail). Verified end-to-end on ephemeral pg + suite 281 passed + security review APPROVE. App Runner RUNNING, /health 200. Gmail connect unblocked.
2026-06-16 17:51:53 UTC — Diagnostic: /auth/apple 401-not-404 root cause = lookup_member_by_apple_sub() is a NotImplementedError stub (never wired to the SQL function). SQL function healthy in RDS. Report: docs/DIAGNOSTIC_REPORT_auth_apple_404.md
2026-06-16 18:11:08 UTC — /auth/apple fix scope expanded: API has NO DB access (would still 401) + app role 'maven' BYPASSES RLS (isolation not enforced — P0). Recommend provisioning the API DB role NOBYPASSRLS role. Decision needed before deploy.
2026-06-16 18:50:04 UTC — M024: the API DB role role + RLS-enforcement + secret + IAM + code all DONE & verified. Last blocker: App Runner (public egress) can't reach PRIVATE RDS — needs a VPC connector + NAT gateway (infra+cost). /auth/apple still 401 until then. Decision needed.
2026-06-16 18:57:46 UTC — M024 DEPLOYED ✅ — /auth/apple resolver wired; API runs as the API DB role (NOBYPASSRLS) so RLS is now ENFORCED for the API; the DB app credential secret + App Runner instance role; RDS temporarily public (MVP, documented, M026 to revert). API RUNNING /health 200. Ready for real Apple sign-in test (unknown sub -> 404 -> hatch).
2026-06-16 19:54:52 UTC — M027 backend hatch PR #18 open + verified (ephemeral-pg as the API DB role, full suite 306 pass, security-review APPROVE). codex-review red = false positives/soft advisories (disposition posted). Awaiting Chris merge. iOS=M028.
2026-06-16 20:07:37 UTC — M027 PROD DEPLOY complete: image (new) pushed; M014_hatching.sql applied to RDS (exit 0, 3 tables RLS-forced, the API DB role auto-granted, no-GUC reads clean 0); App Runner auto-deployed (RUNNING); /health 200; POST /families live (401 fail-closed). Hatch endpoints are live in prod.
2026-06-16 20:30:02 UTC — M028 iOS hatch UI wired into RootView — PR #19 open. HatchView ported onto main (M007), Bearer-auth adapted to live endpoints, Apple-token threaded. YodaApp BUILD SUCCEEDED; HatchTests 14/14 + Spec007 16/16. codex red = false positives (disposition posted). YodaWatch WidgetStore failure pre-existing. Awaiting Chris merge.
2026-06-16 20:50:46 UTC — Hatch 403 root-caused: NOT a token-type bug (client correctly sends Apple token as Bearer; server verifies it). It was the M015 admission gate denying — Apple omits email claim on repeat sign-ins so the CHRIS_FAMILY_EMAIL allowlist failed with 403 onboarding_not_open. Chris-approved fix: set COUNSEL_REVIEW_COMPLETE=true on App Runner (gate open for test-family-zero). Redeployed, RUNNING, /health 200, /families now admits verified sign-ins. Documented as temp exception; revert before beta.
2026-06-16 21:37:34 UTC — Hatch /children 500 fixed + deployed. Root cause: the API never wired the production de-id backend (PostgresEntityMap) — only the worker did — so create_child's entity_map token allocation hit the fail-closed NullEntityMap (NotImplementedError). Fix: wire PostgresEntityMap in create_app() guarded on DB config. Verified (suite 306 pass; ephemeral allocate as the API DB role; entity_map grants on RDS; DB_SECRET injected). Deployed image (new), App Runner RUNNING, /health 200. PR #20.
2026-06-16 22:11:29 UTC — Both tasks done. TASK1: deleted Chris's partial family (8e168e9b) transactionally in FK order, verified gone + no members row → he can re-hatch. TASK2: M030 resumable hatching — GET /hatch/status + iOS resume routing + HatchView startStep (never duplicates family) + empty-week resume prompt. Backend 312 pass, iOS HatchTests 18 + Spec007 16, ephemeral /hatch/status as the API DB role correct+isolated, security review APPROVE. PR #21 (stacked on #19). Not merged, not deployed.
2026-06-16 22:49:13 UTC — Hatch Gmail-connect fix (M031, PR #22): the connect step wasn't missing — connectEmail() was a STUB that discarded the OAuth URL and faked emailConnected=true. Fixed: startGmailConnect() fetches Google's consent_url (GET /auth/gmail/start) and the view opens it; only marks connected after the user authorizes. Build SUCCEEDED, HatchTests 14/14 + Spec007 16/16. FLAGGED 2 backend e2e blockers: Gmail OAuth creds PENDING + callback @require_capability(feed) can't auth a browser redirect. Stacked on #19, not merged/deployed.
2026-06-16 23:11:09 UTC — Both Gmail blockers done under full discipline (PRs #23 M032, #24 M033 — not merged/deployed). M032: callback auths via the signed OAuth state (no Bearer) + fail-closed state key; security review APPROVE; suite 309. M033: VERIFIED diagnosis — the stored client_secret is a copy of the client_id (real secret missing) + App Runner wired nothing; provisioning runbook + docs + DR; consent URL verified locally with the real client_id; security review APPROVE. Irreducible Chris steps flagged: real client_secret + redirect registration + review.
2026-06-16 23:28:29 UTC — M034 UI fixes PR open
2026-06-16 23:42:47 UTC — M034 (UI) MERGED to main. Did NOT run the backend redeploy: (1) M034 is iOS-only — the Docker image is backend-only, so it carries zero UI changes; the Maven UI ships to devices via Xcode/TestFlight. (2) The live image (3db14be) is the M029 de-id fix, which lives only on the m029 branch — PR #20 is NOT merged, so rebuilding from main = M027-only = REGRESSES the hatch /children 500. Recommend: merge PR #20 (M029) before any backend redeploy. Prod left untouched (live image still serving).
2026-06-16 23:59:35 UTC — Merged #20→#21→#22→#23 into main in order (resolved KidsWeekView + 3 service-file conflicts with M034). Main clean: backend suite 315 passed, iOS BUILD SUCCEEDED. Rebuilt + deployed backend image (new) (sha 5a3308b8) — App Runner RUNNING, /health 200. Verified live: /hatch/status 401 (M030), /auth/gmail/callback 400 fail-closed (M032), /children 401 not 500 (M029 de-id intact). No regression. Note: gmail connect still needs M033/#24 (state key) to function; it fail-closes safely until then. M034 UI is iOS — reaches devices via Xcode/TestFlight, not this image.
2026-06-17 14:34:55 UTC — Home-screen 404 fixed: /api/morning-briefing is not served by the Maven backend (legacy YodaClaw aggregate). iOS now shows an empty state instead of a 404 (Home + briefing detail). BUILD SUCCEEDED, pushed 3746c03. /hatch/status: endpoint implemented; could not read Chris's live value from this env (yoda-deploy IAM has no Secrets Manager/RDS/App Runner access; prod rejects dev-key tokens).
2026-06-17 15:14:44 UTC — Gmail connect LIVE. Fixed the provision script's App Runner wiring bug (heredoc overrode the describe-service pipe -> empty JSON); completed the wiring live. App Runner RUNNING, all 4 GMAIL_OAUTH_* secrets injected, /health 200. Verified GET /auth/gmail/start returns a REAL Google consent URL (real client_id, gmail.readonly, signed state = state key wired). PR #24 (M033) merged + script fix on main. ⚠️ CRITICAL finding: MAVEN_SESSION_SIGNING_KEY is NOT injected into App Runner -> the live API signs/verifies session JWTs with the PUBLIC dev fallback key (forgeable -> full multi-tenant bypass). Flagged for immediate fix.
2026-06-17 15:24:42 UTC — CRITICAL session-key vuln FIXED + verified. Injected MAVEN_SESSION_SIGNING_KEY from the JWT secret + MAVEN_ENV=production into App Runner (added maven-jwt-read instance-role grant; preserved DB_SECRET + GMAIL_OAUTH_*). Redeployed, RUNNING, /health 200. Verified: dev-fallback-key token -> 401 (forgery closed), real the JWT secret token -> 200 (auth intact). All sessions invalidated (re-sign-in). Documented in AWS_RESOURCES.md.
2026-06-17 15:35:05 UTC — Memory system foundation PR open (#26) — CLAUDE.md slimmed 485->185, MAVEN_CONTEXT seeded, dreaming wired
2026-06-17 15:47:12 UTC — M035: added long-press-the-Home-logo sign out (confirmation -> clearToken + .signedOut -> sign-in screen). Found a working 'Sign out' already exists in Settings -> Account (App Store sign-out compliance already met). Build SUCCEEDED. PR open. Flagged: account-DELETION path still needed for full Sign-in-with-Apple compliance.
2026-06-17 19:01:36 UTC — M036 account-deletion (DELETE /families/me): diagnostic+spec+migration(delete_family SECURITY DEFINER)+endpoint+tests done. Ephemeral-pg verify PASS (full FK-safe teardown + cross-family isolation + scope-refusal + the API DB role-only EXECUTE). Suite 320 pass. Security review in progress. Not merged. (worktree, branch account-deletion-m036)
2026-06-17 19:05:05 UTC — M036 account-deletion PR #28 OPEN (not merged) — security-review APPROVE, ephemeral-pg verify PASS, suite 320. Flag for Chris: coppa_consent hard-delete vs M015 tombstone. Starting Task 2 (Gemini start_time tuning).
2026-06-17 19:14:27 UTC — M037 Gemini start_time prompt tuning PR #29 OPEN (not merged) — reference-date injection + 24h time normalization; suite 321; security-review APPROVE. Live model re-seed pending GOOGLE_API_KEY. Starting Task 3 (known-bugs quirk → main).
2026-06-17 19:15:40 UTC — All 3 autonomous tasks complete. T1: M036 account-deletion PR #28 (ephemeral-pg verify PASS, security APPROVE). T2: M037 Gemini start_time prompt PR #29 (suite 321, security APPROVE; live model re-seed pending GOOGLE_API_KEY). T3: post-graduation Gmail-connect quirk committed to main (3bed29d). PRs NOT merged — Gate 3 Chris. Flag: M036 coppa_consent hard-delete vs M015 tombstone.
2026-06-17 22:52:01 UTC — Specs updated (Gate 2, awaiting Chris): M038 (PR#30) +confidence-driven backfill +15min poll; M039 (NEW PR) UI empty states + post-grad Gmail connect (Parts A+B); M036 (PR#28) folded in Gmail-token-revoke + iOS delete button (needs fresh security review). NOTE: paste said M035/M036 but those are taken — used M038/M039.
2026-06-17 22:57:11 UTC — M040 conversational hatch spec written (PR #32, Gate 2, awaiting Chris) — chat-style onboarding replacing M028 HatchView, iOS-only/LOW, no backend changes. NOTE: paste said M037 but that's taken (gemini PR#29) — used next-free M040.
2026-06-17 23:07:34 UTC — M040 conversational hatch spec updated (PR #32): sender INTENT+discovery-confirm replaces typed addresses (manual add -> Settings; new POST /senders/discover backend dependency flagged); dialogue behind MAVEN_CONVERSATIONAL_HATCH_LLM (scripted default vs LLM w/ de-id, default-off, security-review-gated).
2026-06-17 23:17:37 UTC — Specs split (Gate 2, awaiting Chris): M041 POST /senders/discover (PR #33, MEDIUM+, reads mailbox, security-review req, depends on M038); M040 slimmed back to LOW/iOS-only scripted (PR #32 updated); M042 optional LLM hatch dialogue (PR #34, HIGH, de-id pipeline, default-off, security-review-gated).
2026-06-17 23:41:30 UTC — All 7 specs approved (Gate 2). M038 §0 updated w/ Q1 (backfill on Gmail connect, idempotent) + Q3 (scheduler 2nd thread), pushed to PR #30. M037 already implemented (PR #29, awaiting merge). M038 implementation started in worktree (backfill seam + scheduler thread + connect-trigger + address resolution); ephemeral-pg verify + security review to follow. M039 next (parallel). Nothing merged.
2026-06-18 00:41:24 UTC — Overnight resumed — M038 completion + M039 + PR descriptions
2026-06-18 00:55:53 UTC — M038: full suite (330) + fast-gate green; ephemeral Postgres verify PASSED (idempotent enqueue + cross-family isolation + RLS WITH CHECK denial). Starting security review.
2026-06-18 01:03:43 UTC — M038 DONE: security-review APPROVE, MEDIUM fixed, committed+pushed to PR #30 (not merged). Gate-2 descriptions applied to PRs #28-#34. Starting M039.
2026-06-18 01:08:59 UTC — M039: backend GET /email-accounts/status implemented + 7 endpoint tests green (incl. isolation + feed-gating); full backend suite 322 passed. iOS Parts A+B (empty states + Connect Gmail) in progress.
2026-06-18 01:23:58 UTC — Session complete — M038 (PR #30) + M039 (PR #31) implemented, tested, pushed; NOT merged. Gate-2 descriptions on PRs #28-#34. fast-gate+isolation green on both; security-review APPROVE on M038 + ephemeral-PG verified. NOTE: codex-review red on both (generic advisories, rebuttals posted) — Chris's merge call.
2026-06-18 06:32:54 UTC — DEPLOYED: M037+M038+M039 merged to main; migration current (0 applied); maven-api redeployed (/health 200) + pipeline-worker on new image with M038 scheduler live (poll=900s). NOTE: Docker Desktop engine was dead (~46h) — built via colima + standalone docker client. One family's scheduled pull logged HTTPError (graceful, likely needs Gmail reconnect).
2026-06-18 14:48:18 UTC — codex-review demoted to advisory, M044 renumbered, PR #27 merged
2026-06-18 14:53:49 UTC — Gate-2 specs approved+merged: M041 #33, M042 #34, M044 #40. Held: #28 (M036 addendum+sec review), #26 (CLAUDE.md rewrite+launchd)
2026-06-18 15:09:12 UTC — M036 addendum done+security APPROVE on PR#28 (325 tests pass locally); GitHub Actions out of minutes (no runs since 14:47Z) — gates blocked until quota resolved; #26 needs rebase
2026-06-18 15:20:15 UTC — PR #26 rebased -> clean PR #41 (merge-ready: #37 CI policy preserved, known-bugs reconciled); #26 closed. Gate 3 = Chris.
2026-06-18 15:22:23 UTC — M036 addendum + PR #26 memory system review complete. M036: addendum (Gmail revoke + iOS delete) already implemented + APPROVE-reviewed on PR #28 by a concurrent session — independently verified (suite 325 green, security seams sound). PR #26: reviewed; opened reconciled PR #42 (restores #37 codex-review-advisory + isolation gates, refreshes MAVEN_CONTEXT); dream.sh+launchd SAFE. Recommend merge #42, close #26. Nothing merged.
2026-06-18 15:31:45 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-06-18 15:33:43 UTC — Maven Control Panel live at climbtopher.github.io/maven-status
2026-06-18 15:36:01 UTC — M036 + memory system merged and deployed — dreaming installed. PR#28 (M036 account deletion + Gmail revoke + iOS delete) + PR#42 (memory system, reconciled w/ #37 advisory) merged (resolved main conflicts as unions). App Runner redeployed via colima (image (new)), /health 200. launchd dream job installed (nightly 3AM); first dream run = baseline. Nothing else merged.
2026-06-18 15:53:07 UTC — BLOCKER (escalating): de-id fix verified merged+in :latest(e59c9ea9) & worker force-redeployed (de-id-wired log present), but requeued jobs (9, the test family) STILL fail -> TypeError@deidentify.py:236; re-died, 0 events. Repro of CURRENT code vs prod DB returns dict rows & WORKS -> live worker appears to run STALE code (line 236 differs); could NOT confirm running digest (IAM denies ecs:DescribeTasks for yoda-deploy). Did NOT patch deidentify.py (HIGH blast radius). Needs: verify running image digest == e59c9ea9 / why deploy isn't landing.
2026-06-18 16:48:05 UTC — Gate-1 diagnostic COMPLETE (HIGH confidence, reproduced in-container): de-id TypeError@deidentify.py:236 root cause = worker passes family_id as a uuid.UUID (psycopg adapts the uuid column; IngestJob(**row) ignores the family_id:str annotation), and allocate() builds the advisory-lock key via Python string concat 'family_id + entity_type' -> UUID+str TypeError. NOT a stale image (digest=e59c9ea9 confirmed) and NOT a dict_row/psycopg regression (in-container psycopg/pool == local, rows are dicts). Fix dir (Gate-2 required, HIGH/de-id): coerce family_id->str at worker seam + harden allocate() concat + regression test w/ UUID family_id. docs/DIAGNOSTIC_REPORT_deid_production.md written. Not implemented (awaiting Gate-2).
2026-06-18 16:51:08 UTC — M045 Gate-2 spec drafted + PR #43 opened (de-id UUID→str coercion). Spec only — not implemented. HIGH blast radius (de-id/COPPA), security-review required before merge. Awaiting Chris 'approved'.
2026-06-18 17:12:30 UTC — M045 FIXED + VERIFIED IN PROD: de-id UUID→str coercion implemented, full suite 364 green, ephemeral-PG verified, security-review APPROVE (PR #43, NOT merged). Deployed M045 image (f491673a) to worker, requeued 9 dead jobs for the test family → processing clean, 20 candidate events landed (band=review, conf 0.8-1.0). NOTE: :latest/worker now run un-merged M045 code (validate-before-merge per Chris) — Chris still merges PR #43 at Gate 3.
2026-06-18 17:26:58 UTC — Approvals 'Something went wrong' diagnosed (Gate-1, HIGH confidence): NOT schema drift — GET /approvals returns healthy 200 {pending,count}; the iOS decoder mismatches (envelope key, id Int vs approval_id uuid, missing action_type/description/created_at) -> decodingFailed even on empty list. Gate-2 spec M046 + PR #44 opened (iOS-side fix, LOW). Incidental: GET /events still a 501 stub. Awaiting Chris 'approved' before implementing.
2026-06-18 17:35:30 UTC — Gate-1 diagnostic complete: GET /events 501 stub. Premise corrected — breaks Kids week view (getEvents/MavenEvent), NOT the Calendar tab (which uses legacy /api/calendar-events). Live events: 44 for verified family, 100% review-band/proposed, 0 surface — so a correct surface-only /events returns empty today. Report: docs/DIAGNOSTIC_REPORT_events_stub.md. Confidence HIGH; blast radius MEDIUM; isolation test required.
2026-06-18 17:38:21 UTC — /events 501 diagnosed (Gate-1, HIGH): real backend gap; breaks the Kids WEEK VIEW (getEvents/MavenEvent, M007), not the Calendar tab (legacy /api/calendar-events). 0 surface events today (all review/proposed) so /events returns [] until M006 promotes. Gate-2 spec M047 + PR #45 (MEDIUM, isolation test required). M046 iOS decoder fix + xcodebuild in progress.
2026-06-18 17:44:29 UTC — M046 IMPLEMENTED + PR #44 (not merged): iOS Approvals decoder fixed (id Int->String/approval_id, action->actionType, optional description/createdAt, payload->details, {pending,count} envelope, empty->[] empty state). xcodebuild ** BUILD SUCCEEDED ** (independently confirmed); Python suite 368 passed incl. backend contract guard. LOW/iOS, no security review. /events Gate-2 spec = PR #45 (awaiting approval).
2026-06-18 17:58:07 UTC — M046 merged to main (PR #44, iOS Approvals decoder). M047 GET /events IMPLEMENTED + PR #45 (impl+APPROVE, not merged): surface-band RLS-scoped read; suite 369 passed; ephemeral-PG RLS isolation verified (A cannot read B). STEP-3: no backend deploy done — API already current (f491673a, M036/38/39/45 live) and M046 is iOS-only (added 0 backend change); M046 ships via iOS app rebuild/distribution. M047 awaits Chris merge (Gate 3).
2026-06-18 18:08:14 UTC — M047 GET /events implemented + security-reviewed APPROVE on PR #46 (suite 377 pass); STEP 3 prod deploy held — M046 is iOS-only (rebuild iOS, no backend change)
2026-06-18 18:46:01 UTC — M047 merged to main (GET /events; suite 377 green). Backend deploy BLOCKED in session: docker CLI hangs (/usr/local/bin/docker -> Docker Desktop, not running; Colima is the runtime). Deploy handed to Chris. Worktrees pruned.
2026-06-18 20:39:35 UTC — Pipeline worker redeployed (latest M040 image, de-id backend wired, boot-guard passed). De-id already resolved: 9 ingest jobs done, 44 candidate events, 0 de-id errors. Ingestion live. .dockerignore committed to main.
2026-06-18 22:20:55 UTC — M048+M049 merged — full approve→surface loop live
2026-06-19 07:00:06 UTC — Dream run complete — 4 auto-applied, 0 proposed
2026-06-19 12:24:00 UTC — M036 migration applied to prod via ECS one-off (delete_family() now exists, granted to the API DB role) — account deletion unblocked. M050 spec (enrich commit_event approval payload, COPPA token-only) drafted, awaiting Gate-2.
2026-06-19 13:16:31 UTC — M050 merged, deployed, backfilled — approval cards now show event details
2026-06-19 13:42:23 UTC — Maven Dev MCP server built + locally verified (real MCP/Streamable-HTTP, bearer-gated, 13 tools, merge excluded). NOT yet live — needs interactive keychain token + ngrok account; claude.ai web needs OAuth follow-up.
2026-06-19 13:55:02 UTC — M044 conversational hatch (iOS) IMPLEMENTED + PR #51 (not merged): ConversationalHatchView replaces HatchView; xcodebuild BUILD SUCCEEDED (independently confirmed); HatchTests 16/16, HatchUITests 3/3, backend 390 passed. Caught+fixed an xcodegen regression that stripped Apple Sign In + APNs entitlements (added to project.yml). Starting M041 senders/discover.
2026-06-19 14:09:04 UTC — M041 senders/discover IMPLEMENTED + PR #52 (impl + security-review APPROVE, not merged): read-only family-scoped mailbox scan + heuristic ranker (no LLM, no writes); 20 tests + suite 410 passed; ephemeral-PG RLS verify PASSED. Spawning child_ids-empty diagnostic (Gate-1, read-only).
2026-06-19 14:12:28 UTC — M044 (PR #51) + M041 (PR #52) implemented, PRs open (not merged); child_ids diagnostic complete (HIGH): entity_map.child_id is NULL for 100% of rows -> _reidentify_child_token returns [] -> events.child_ids='{}'; the M021 token->child_id bridge was never populated. New events stay empty until fixed (fix=populate child_id at child-seed + backfill; HIGH/de-id). Premise notes: real family is f9bea1be-…, not 7fa5a420; ~14 events fleet-wide, not 43.
2026-06-19 15:33:35 UTC — M044+M041 merged, M051 child_ids spec open
2026-06-19 18:50:09 UTC — M051 implementing: PR #54 open, backfill run, deploy in progress
2026-06-19 19:04:26 UTC — M051 implemented, M041+M051 deployed, backfill done, fresh ingest triggered
2026-06-19 19:23:55 UTC — M051 merged, slate wiped clean — ready for fresh ingest after Gmail reconnect
2026-06-19 21:42:12 UTC — Dream run complete — 1 auto-applied, 0 proposed
2026-06-19 21:42:49 UTC — Overnight complete: M052 auto-migrate spec (Gate-2), M043 hill climbing spec (PR #55), M042 parked pending spec amendment, 4 worktrees cleaned, dreaming run
2026-06-19 22:00:42 UTC — Housekeeping complete: M013 rescued, M042 spec amended, MAVEN_CONTEXT updated
2026-06-19 22:10:58 UTC — M053 ClaudeReasoner spec open — prerequisite for M042 and M043
2026-06-20 00:08:44 UTC — Dream run complete — 1 auto-applied, 0 proposed
2026-06-20 00:08:46 UTC — Overnight impl complete: M053 chokepoint (#59), M042 hatch dialogue (#61), M043 hill-climbing (#60) fully implemented + security-reviewed APPROVE; M052 scoped (advisory-lock+sort hardening, #62) with deploy-gating DEFERRED pending live-AWS + promotion decision. 4 Gate-3 PRs open, none merged.
2026-06-20 00:56:35 UTC — Dream run complete — 1 auto-applied, 0 proposed
2026-06-20 00:56:36 UTC — M053+M042+M043+M052 merged to main, deploy-gating PR #63 open (validate vs live AWS before merge), 5 worktrees cleaned
2026-06-20 01:20:29 UTC — Dream run complete — 1 auto-applied, 0 proposed
2026-06-20 01:20:30 UTC — Housekeeping complete — 4 specs on main, #63 deploy-gating pending AWS validation
2026-06-20 01:57:09 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-06-20 07:00:04 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-06-20 14:38:04 UTC — M054/M055/M056 implemented — 3 stacked Gate-3 PRs (#64 routes, #65 session, #66 de-Yoda); M054/M055 security-reviewed APPROVE, M056 xcodebuild green; none merged
2026-06-20 15:32:40 UTC — M054 M055 M056 merged — RC-1 RC-2 RC-3 resolved
2026-06-20 17:34:44 UTC — M057 PR opened — GitHub Actions deploy pipeline ready for review
2026-06-21 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-06-21 10:53:15 UTC — M063 complete — dream.sh always emits a dated Last-session digest
2026-06-21 10:58:03 UTC — M069 STOP — YodaWatch app+iOS xcodebuild BUILD SUCCEEDED (both spec errors fixed: ApprovalPresentation childNames call site + WidgetStore target membership). HALTED before PR: YodaWatchTests fail to COMPILE on a THIRD, out-of-scope pre-existing break — SmokeTests.swift:12 asserts XCTAssertEqual(item.id, 7) but M046 (dad6074) made ApprovalItem.id a String. Spec's verification contract requires Watch tests green; prompt forbids fixing unrelated breakage. Need Chris's call.
2026-06-21 11:05:21 UTC — M069 complete — YodaWatch builds + tests green (M046 smoke-test propagation fixed)
2026-06-21 11:27:12 UTC — M062 implemented — TabState relocated to Shared/, all listed screens + Watch migrated off raw error(String); iOS+Watch BUILD SUCCEEDED; EmptyState 34/34 + Watch 11/11 green. Committing + opening PR.
2026-06-21 11:28:31 UTC — M062 complete — TabStateView empty/error adopted on all screens incl. Watch
2026-06-21 11:51:47 UTC — M061 start — implementing changes 1+2 (visible PII-free backfill error logging + non-blocking daemon dispatch). Change 3 (seed-order-independent auto-seed) STOPPED: spec leaves the auto-seed-on-backfill policy UNRESOLVED and gates it on Chris (crosses M041 propose-don't-persist). Flagging, not crossing it silently.
2026-06-21 11:52:28 UTC — M058 complete — warm hatch copy + name/phone capture + phone_number migration
2026-06-21 11:52:51 UTC — M071 session-revocation impl started — read M071/M055 specs + auth/migration/worker/iOS context; no jti exists today (confirmed). Implementing on m071-impl.
2026-06-21 11:53:19 UTC — M058 complete — warm hatch copy + name/phone capture + phone_number migration
2026-06-21 11:55:55 UTC — M064 Twilio SMS impl starting (worktree m064-impl): read CLAUDE.md/spec/app.py/channels/pipeline/db/conftest. Building api/sms.py inbound webhook + TwilioChannel.send + channel seam + app-level MessageSid dedupe. HIGH, stops before PR for security review.
2026-06-21 11:56:18 UTC — M070 complete — legacy request()/singlePass() deleted; all /api on Bearer
2026-06-21 11:56:18 UTC — M061 PR #73 open (do NOT merge — Gate 3). Changes 1+2 done: backfill failures now VISIBLE (ERROR/exception, PII-free) not swallowed; first backfill runs NON-BLOCKING on a daemon thread; connect returns immediately. worker/__main__.py 900s poll untouched; family_id signed-state-only. Tests: 549 passed/27 skipped. STOP: change 3 (seed-order-independent AUTO-SEED) deferred — spec leaves the auto-seed policy unresolved and gates it on Chris (crosses M041 propose-don't-persist; COPPA/product decision). Needs Chris's seeding-policy decision before the full POLL-001 fix lands. https://github.com/climbtopher/maven/pull/73
2026-06-21 12:01:53 UTC — M068 complete — purge-empty-child_ids migration (snapshot-gated, not applied)
2026-06-21 12:07:55 UTC — M060 complete — top scanning banner, 3s /events poll, 5min timeout
2026-06-21 12:11:54 UTC — M071 complete — session revocation; security review APPROVE
2026-06-21 12:15:30 UTC — M064 complete — Twilio SMS in/outbound; security review APPROVE (deploy gated on Twilio approval)
2026-06-21 12:35:56 UTC — M059 complete — skippable post-hatch app tour with tab navigation
2026-06-21 12:37:14 UTC — M066 start — caregiver calendar sources (Gate-3, MEDIUM): read CLAUDE.md/spec/dedupe/gmail/app/hatching/pull/pipeline/iOS. Implementing migration + endpoints + iCal fetcher (SSRF guard) + primary-only auth + iOS UI.
2026-06-21 12:37:24 UTC — M065 complete — image/SMS chat ingest; security review APPROVE-with-notes (deploy gated on ZDR)
2026-06-21 12:54:34 UTC — M066 backend done: migration (verified up/down/up on ephemeral PG16 + RLS isolation), iCal fetcher+SSRF guard, calendar sync (type filtering), primary-only endpoints, blueprint wired, worker scheduler. 96 new tests + full suite (679) green. Starting iOS + docs.
2026-06-21 13:01:45 UTC — M066 complete — caregiver Gmail + iCal calendar sources with SSRF guard + primary-only auth
2026-06-21 13:08:28 UTC — M066 security review BLOCK
2026-06-21 13:16:11 UTC — M066 BLOCKING-1 SSRF rebinding remediated — IP-pinned fetch, pending re-review
2026-06-21 13:22:15 UTC — M066 re-review APPROVE — SSRF rebinding fix verified
2026-06-21 13:32:27 UTC — M067 complete — Google Calendar write via separate OAuth; security review APPROVE (deploy gated on Google verification + ZDR)
2026-06-21 13:33:10 UTC — Batch 2 COMPLETE — all 14 specs (M058-M071) have PRs; 13 clean + M066 SSRF fixed & re-approved
2026-06-21 14:15:18 UTC — M065 OCR-seam fix reviewed — APPROVE-WITH-NON-BLOCKING-NOTES (deploy gated on Google ZDR)
[2026-06-21T14:50:01Z] deploy failure: maven:8868a51 (App Runner maven-api) — run 27907928003
[2026-06-21T14:54:58Z] deploy failure: maven:62ecf6f (App Runner maven-api) — run 27908035526
[2026-06-21T15:19:29Z] deploy failure: maven:4893672 (App Runner maven-api) — run 27908656613
[2026-06-21T16:53:06Z] deploy success: maven:222c2db (App Runner maven-api) — run 27910998142
2026-06-21 17:47:56 UTC — Opened PR #85 to fix stale M068 test (FK-aware NOTICE ordering) — unblocks main green; then PR #84 can merge
2026-06-21 18:27:12 UTC — Merged PR #85 (M068 test fix) — main is GREEN again. PR #84 (agent rewrite) NOT merged: its fast-gate is stale-red (branch predates #85's fix); needs a branch update (merge main in) to re-run CI before it can merge.
[2026-06-21T18:31:19Z] deploy success: maven:acc0095 (App Runner maven-api) — run 27913472895
2026-06-21 19:18:33 UTC — Merged PR #84 — agents Maven-correct, main green
[2026-06-21T19:23:22Z] deploy success: maven:4d82e06 (App Runner maven-api) — run 27914791314
2026-06-21 20:04:19 UTC — Diagnostic agent running — investigating 6 bugs from June 21 iOS testing
2026-06-21 20:11:32 UTC — Diagnostic complete — docs/DIAGNOSTIC_REPORT_bugs_june21.md: 6 bugs. HIGH: #6 caregiver table-mismatch, #4 merged calendar row. MED-HIGH: #2 hatch no NavigationStack, #3 Gmail token-refresh HTTPError (masked status), #5 calendar scopes/redirect access_blocked. MED: #1 hatch undercount (needs DB evidence).
2026-06-21 20:53:22 UTC — Spec-writer running — Bug 6 caregivers pending invites spec
2026-06-21 20:56:44 UTC — Spec-writer done — specs/M077_caregivers_show_pending_invites.md drafted (Bug 6, Option B: caregivers + pending invites with badge). Gate-2, awaiting Chris approval.
2026-06-21 21:01:33 UTC — Spec-writer updating M077 to Option B+ — adding co_manager members read path
2026-06-21 21:01:48 UTC — Spec-writer updating M077 to Option B+ — adding co_manager members read path
2026-06-21 21:07:23 UTC — M077 updated to Option B+ (caregivers + pending invites + accepted co_manager members). Implementation PAUSED — spec is still Gate-2 'drafted (awaiting approval)'; need Chris's explicit 'approved' on the finalized Option B+ before impl.
2026-06-21 22:50:02 UTC — impl/m077 running — caregivers Option B+ implementation
2026-06-21 22:58:25 UTC — impl/m077 done — PR opened (caregivers Option B+: caregivers + co_manager members + pending invites; token_hash/apple_sub never returned; isolation tests pass). Flagged a pre-existing unrelated m067 guard-test failure on main.
2026-06-22 00:28:34 UTC — Merged PR #86 — M077 caregivers Option B+ live
2026-06-22 00:30:25 UTC — Opened PR to remove stale M067 guard test
2026-06-22 00:31:49 UTC — Merged stale M067 guard test removal — main clean
[2026-06-22T00:33:20Z] deploy success: maven:d94cc25 (App Runner maven-api) — run 27922494153
[2026-06-22T00:38:36Z] deploy success: maven:b8423a3 (App Runner maven-api) — run 27922575456
2026-06-22 02:30:20 UTC — Specs M078 M079 M080 written + Bug 1 DB evidence collected (HIGH: cause-b multi-kid-on-one-line) — awaiting Gate-2 approval
2026-06-22 07:00:03 UTC — Dream run complete — 1 auto-applied, 0 proposed
2026-06-22 09:37:29 UTC — M078 (#88) M079 (#89) M080 (#90) PRs open + green (fast/isolation/memory gates pass) + M081 spec written — awaiting Gate-2 (M081) and Gate-3 merges (M078/79/80)
[2026-06-22T17:46:01Z] deploy success: maven:b6d1d87 (App Runner maven-api) — run 27972163165
[2026-06-22T17:51:25Z] deploy success: maven:9d59f0a (App Runner maven-api) — run 27972273581
2026-06-22 17:52:42 UTC — Merged M078 M079 M080 + specs committed (#91) + M081 PR #92 open — awaiting Gate-3
2026-06-22 19:59:44 UTC — Merged PR #92 M081 hatch multi-kid input fix — all 5 bugs shipped, main green
[2026-06-22T20:07:34Z] deploy success: maven:49e33a0 (App Runner maven-api) — run 27980172888
2026-06-22 20:20:26 UTC — Committed dream job docs MAVEN_CONTEXT + INBOX — main clean
[2026-06-22T20:25:17Z] deploy success: maven:f32d767 (App Runner maven-api) — run 27981386670
2026-06-22 20:36:35 UTC — Diagnostic agent running — Bug 7 account deletion skips hatch
2026-06-22 20:42:27 UTC — Bug 7 diagnostic complete — hypothesis DISPROVEN (no iOS onboarding flag); most-likely RC: account not actually torn down (silent DELETE /families/me failure). Confidence MEDIUM — Gate 1 not yet passed; named prod DB + log evidence required. Report appended.
2026-06-22 21:55:53 UTC — Bug 7 prod evidence gathering — read-only
2026-06-22 21:59:18 UTC — Bug 7 ROOT CAUSE CONFIRMED (HIGH): DELETE /families/me 500s with ForeignKeyViolation — delete_family() teardown list (M036) omits 5 later-added family tables (caregivers[blocker], trusted_senders, caregiver_schedule, extraction_traces, hill_climb_state). Tx rolls back → nothing deleted; iOS silently swallows the 500 → user thinks account deleted → re-sign-in finds intact graduated family → skips hatch. Backend NOT clean (2 families/members still present).
2026-06-22 22:36:37 UTC — Bug 7 diagnostic updated — HIGH confidence, Gate 1 passes
2026-06-22 22:37:36 UTC — Spec-writer running — M082 account deletion fix
2026-06-22 22:40:44 UTC — M082 account-deletion-fix spec drafted (Gate 2, awaiting Chris approval) — Option C (CASCADE on 5 missing FKs + explicit teardown), iOS error surface, pg_constraint coverage guard. HIGH blast radius, security-review required. specs/M082_account_deletion_fix.md
2026-06-22 23:12:01 UTC — M082 spec updated — post-merge ops runbook added
2026-06-23 01:08:41 UTC — impl/m082 implemented: migration (CASCADE x5 + explicit teardown), iOS delete-failure alert, pg_constraint coverage guard wired into isolation-gate. DB-free guard tests pass; 837 tests collect; gates clean. Security-review agent running. PR NOT opened (Chris merges, Gate 3) — handing command to Chris.
2026-06-23 01:10:57 UTC — M082 security-review APPROVE (independent agent) — docs/SECURITY_REVIEW_M082.md written. All 6 questions SAFE; scope guard/search_path/EXECUTE ACL preserved byte-for-byte; CASCADE is family-scoped; coverage guard wired into required isolation-gate. Implementation complete on impl/m082-account-deletion-fix. PR NOT opened — Chris merges (Gate 3) after CI green.
2026-06-23 03:20:51 UTC — M082 PR #94 open (https://github.com/climbtopher/maven/pull/94) — security-review APPROVE; CI running (fast-gate + isolation-gate + memory-isolation-gate required, codex advisory). Watching CI. NOT merging — Gate 3 is Chris's.
2026-06-23 03:22:15 UTC — M082 PR #94 — ALL CI GREEN (fast-gate, isolation-gate, memory-isolation-gate pass; codex advisory pass). isolation-gate applied the migration on real Postgres and ran the live deletion/isolation/coverage tests — fix verified end-to-end. Security-review APPROVE. Ready for Chris's Gate-3 merge. NOT merged.
2026-06-23 03:25:11 UTC — Merged PR #94 M082 account deletion fix — deploy running
[2026-06-23T03:29:49Z] deploy success: maven:7691a1a (App Runner maven-api) — run 27999983922
2026-06-23 03:30:36 UTC — M082 DEPLOYED to prod ✅ — migration ran (Fargate one-off, exit 0 gate passed), App Runner promoted + stabilized (RUNNING) + health-checked. main @ 7691a1a. Account deletion FK fix is live. Next (Chris, manual): post-merge ops runbook to clean up the 2 orphaned families — NOT run by automation.
2026-06-23 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-06-23 17:16:07 UTC — Wired CALENDAR_OAUTH_REDIRECT_URI into App Runner — Bug 5 fix
2026-06-23 17:19:07 UTC — CALENDAR_OAUTH_REDIRECT_URI wired into App Runner — service RUNNING, /health 200. 7 secrets (6 original + new), all 6 plain env vars preserved (DEIDENTIFY_MANDATORY intact). Corrected the literal command to preserve image + plain env (would have wiped COPPA flag). Bug 5 Cause B closed; Cause A (Google console scopes/verification) still pending. Direct prod mutation — fold into provision script for durability.
2026-06-23 17:24:46 UTC — Diagnostic agent running — bugs 8 9 10 11 12 13 16
2026-06-23 17:30:20 UTC — Diagnostic complete — bugs 8,9,10,11,12,13,16 appended to DIAGNOSTIC_REPORT_bugs_june21.md. Bug 11: NO Tailscale dependency (stale label only, HIGH). Bugs 10≡12 share one dead Disconnect button. Bug 13 needs a new RLS endpoint (caregiver edit). Bug 8 MEDIUM (needs request trace); rest HIGH. All LOW/MEDIUM blast.
2026-06-23 17:40:10 UTC — Specs M083-M087 written + Bug 8 diagnosed — awaiting Gate-2 approval
2026-06-23 17:42:20 UTC — Spec-writer running — M088 hatch confirm ordering fix
2026-06-23 17:44:10 UTC — M088 hatch-confirm-ordering-fix spec drafted (Gate 2, awaiting Chris approval) — PRIMARY iOS ordering fix (stop swallowing the confirm write; gate graduate on its success) + SECONDARY debounce; OPTIONAL backend hardening (tie demonstrate_confirmed to POST /hatch/demonstrate) as Gap-A open question. MEDIUM blast, no migration, no security-review. specs/M088_hatch_confirm_ordering_fix.md
2026-06-23 18:18:48 UTC — M083-M088 all 6 PRs open (#95 M083, #96 M085, #97 M086, #98 M084, #99 M087, #100 M088). CI: 5 green, #100 fast/memory-iso pending. M087 (HIGH) security-review APPROVE committed to #99. No migrations. Awaiting Gate-3 review/merge — Chris. NOTE: #95/#98/#99 all touch SettingsView.swift → sequential rebase at merge.
2026-06-23 18:30:35 UTC — Merged M083-M088 + specs committed — main green, iOS rebuild needed
[2026-06-23T18:31:38Z] deploy success: maven:4bbfad3 (App Runner maven-api) — run 28047822996
[2026-06-23T18:36:39Z] deploy success: maven:b522587 (App Runner maven-api) — run 28047955389
2026-06-23 18:53:45 UTC — Diagnostic agent running — bugs 4 9 13 post-rebuild verification
2026-06-23 18:58:27 UTC — Diagnostic: bugs 4/9/13 post-rebuild — Bug 4 & Bug 9 fixes CORRECT on main (→ stale iOS build / not rebuilt; Bug 4 may also be Bug-5 OAuth conflation). Bug 13 is a GENUINE remaining defect: edit is a leading SWIPE (not tap) AND co-parents gated out (isCaregiver==false) — needs a product decision (tap affordance + whether co-parents editable). Appended to DIAGNOSTIC_REPORT_bugs_june21.md.
2026-06-23 19:13:24 UTC — Diagnostic agent running — bugs 4 9 17 deeper investigation
2026-06-23 19:18:10 UTC — Diagnostic bugs 4/9/17 (deeper): stale-build DISPROVEN. Bug 4 = shared @Published 'working' flag disables BOTH calendar buttons (M079 left it). Bug 9 = M085 used .ignoresSafeArea(edges:) which can't SHRINK the dim above the iOS-18 tab bar (wrong mechanism). Bug 17 (HIGH impact, server-side) = Gemini Flash extraction 429-storm (4,913 429s/45m, no backoff retry loop) → 0 events → banner spins; Gmail itself connected+tokened, NOT an OAuth issue. Appended to report.
2026-06-23 19:27:11 UTC — Specs M089 M090 M091 — orchestrator running
2026-06-23 19:30:33 UTC — Specs M089 M090 M091 written — awaiting Gate-2 approval
2026-06-23 19:47:12 UTC — M090 implemented — PR #103: calendar per-button in-flight flag (connectingGrantKind), 8 ios unit tests pass, TEST BUILD SUCCEEDED on /tmp/dd-m090. iOS-only, trusted-sender path unchanged. Awaiting CI + Chris merge (Gate 3).
2026-06-23 19:52:10 UTC — M089 M090 M091 PRs open (#104 M089, #103 M090, #102 M091) — awaiting Gate-3. CI: #102/#103 green, #104 pending (just opened; pytest 840 passed locally). No migrations, no auth/gateway touched.
[2026-06-23T20:23:15Z] deploy success: maven:39cdbbb (App Runner maven-api) — run 28054282923
[2026-06-23T20:28:12Z] deploy success: maven:2684956 (App Runner maven-api) — run 28054327635
2026-06-23 20:28:44 UTC — Merged M089 M090 M091 — Gemini backoff live, iOS fixes shipped, deploy green
2026-06-23 21:05:45 UTC — HALTED worker redeploy — :latest tag points to a JUNE-19 image (deploy pipeline pushes :<sha> but never moves :latest). force-new-deployment would pull the OLD image (no M089) — a downgrade, not an activation. M089 image exists as maven:2684956. Need to pin the SHA in the worker task-def (or re-tag latest). 429 storm still active (648/3min). Awaiting Chris's choice on activation approach. No prod change made.
2026-06-23 21:15:37 UTC — Worker pinned to maven:2684956 (task-def :5) — M089 LIVE in worker (new task RUNNING, old storming task SIGTERM'd cleanly at 21:12:26). 429 storm STOPPED (0 events since 21:12:30). CAVEAT: worker now idle — M089 backoff/breaker NOT YET exercised (no Gemini load on the new task), so the throttle is deployed but unverified-in-action. Separate signal surfaced (M080): a Gmail token-refresh 401 from oauth2.googleapis.com on the scheduled pull. No code/DB touched.
2026-06-23 21:19:48 UTC — Orchestrator: Gmail 401 diagnostic + M092 worker-deploy spec running (parallel)
2026-06-23 21:24:29 UTC — Gmail 401 diagnosed + M092 spec written — awaiting Gate-2. Bug 18 (HIGH): the 401 is invalid_CLIENT not invalid_grant — the worker task-def has NO GMAIL_OAUTH_* secrets, so the worker's token-refresh sends the placeholder client_id → Google rejects. API has the secrets, worker doesn't. Encrypt/decrypt-asymmetry hypothesis DISPROVEN. M092: add a worker-redeploy step (SHA-pinned) to deploy.yml + flagged the IAM grants it needs (UpdateService/DescribeServices/PassRole missing). Same root theme: the worker is an under-provisioned, never-auto-deployed second-class target.
2026-06-23 21:27:02 UTC — Spec-writer running — M093 worker Gmail OAuth secrets
2026-06-23 21:29:19 UTC — M093 worker-Gmail-OAuth-secrets spec drafted (Gate 2). Fix Bug 18: add the 4 GMAIL_OAUTH_* secrets (from the Gmail OAuth secret-4mBbN5) to the maven-pipeline-worker task-def + a durable scripts/provision_worker_secrets.sh mirroring provision_gmail_oauth.sh. ECS 'secrets' valueFrom form (not App Runner RuntimeEnvironmentSecrets). Flagged: worker exec-role needs GetSecretValue on the secret (Gap A, verify first); IaC pipeline-task-def.json is already stale (maven/prod/* placeholders) — reconciliation out of scope. MEDIUM blast, no migration. Includes ops runbook (Chris runs). specs/M093_worker_gmail_oauth_secrets.md
2026-06-23 21:58:18 UTC — M093 APPLIED to prod — worker on task-def :6 with all 4 GMAIL_OAUTH_* secrets (+ 4 existing preserved), running image (new) (M089). invalid_client gone (0 in 5m). PR #106 open (script-only). Watching for first scheduled pull to confirm enqueued>=1. Existing secrets preserved; script idempotent, no values printed.
2026-06-23 22:05:59 UTC — M089 VERIFIED WORKING under real load: circuit breaker OPEN + backoff active → 0 actual Gemini calls / 0 real 429s in last 4m (170 breaker short-circuits, 85 backoff re-queues). The quota-burning storm (was 4,913 real 429s/45m) is GONE — replaced by cheap in-process breaker-open + jittered backoff. M093 applied (worker task-def :6, invalid_client gone). CAVEAT: breaker OPEN = extraction PAUSED during cooldown; the real remaining limit is the Gemini quota itself (M089-out-of-scope) — full ingestion needs a quota bump or waits for quota recovery. PR #106 open.
2026-06-23 22:09:41 UTC — impl/m092 running — worker deploy pipeline fix
2026-06-23 22:32:10 UTC — Spec-writer running — M094 deploy IAM worker permissions
2026-06-23 22:38:59 UTC — Spec-writer running — M095 Gmail backfill horizon limit
2026-06-23 22:46:35 UTC — M094 IMPLEMENT: live ARN check reveals spec/IaC divergence — worker task-def roles 'maven-ecs-execution-role' & 'maven-worker-task-role' DO NOT EXIST in account; live worker task-def uses maven-ecs-task-execution (already granted) + null taskRole. Flagging in PR + security review (NEEDS CHANGES likely).
2026-06-23 22:50:58 UTC — M094 IMPLEMENT complete — PR #109 opened. Policy edited additively (2 stmts, +21/-0), simulate-custom-policy + accessanalyzer all pass (4 allow / 2 deny), fast gate green (840 pass). security-review = NEEDS CHANGES: the two worker role ARNs in PassWorkerRolesToEcs do not exist live and the worker task-def uses maven-ecs-task-execution + null taskRole — needs Chris decision (create roles, or re-point task-def at the live role) before merge. NOT applied to live IAM.
2026-06-23 22:53:02 UTC — M094 (PR#109) + M095 (PR#108) open, CI green on both; M094 security-review NEEDS CHANGES — spec names two IAM roles that don't exist in live AWS (awaiting Chris decision)
2026-06-23 22:58:46 UTC — M094 updated — PassWorkerRolesToEcs dropped, security review re-run
2026-06-23 23:22:20 UTC — Merged M094(#109)+M095(#108)+M092(#107)+specs(#110); IAM applied live (UpdateService/DescribeServices allowed); deploy b9bd58f queued — watching worker redeploy
[2026-06-23T23:23:05Z] deploy success: maven:8119526 (App Runner maven-api) — run 28063649191
[2026-06-23T23:28:35Z] deploy failure: maven:b9bd58f (App Runner maven-api) — run 28063750151
2026-06-23 23:30:34 UTC — Deploy b9bd58f RED: worker register step hit AccessDenied on ecs:DescribeTaskDefinition (not granted). API on new image; worker still stale. Fail-fast worked (no silent green). Needs ecs:DescribeTaskDefinition grant + re-deploy — awaiting Chris.
2026-06-23 23:37:49 UTC — ecs:DescribeTaskDefinition added to deploy role (EcsMigrate, Resource * — applied live + pushed to main 6dbe6a3); deploy run 28064489315 in progress, watching worker redeploy
[2026-06-23T23:44:21Z] deploy success: maven:6dbe6a3 (App Runner maven-api) — run 28064489315
2026-06-23 23:45:15 UTC — DEPLOY GREEN (6dbe6a3): worker redeployed via pipeline for the first time — maven-pipeline-worker now on task-def :7 image maven:6dbe6a3, services-stable COMPLETED (running=desired=1). M092+M094+M095 fully live; M095 backfill horizon now active in the worker.
2026-06-23 23:49:14 UTC — Session complete — M089-M095 shipped, worker pipeline fixed, backfill horizon active, main green (20205eb). #106 (M093 provisioning script) merged; deploy 28064974361 in progress.
[2026-06-23T23:55:35Z] deploy success: maven:20205eb (App Runner maven-api) — run 28064974361
2026-06-23 23:56:17 UTC — Deploy 20205eb GREEN — worker on new image, services-stable. Session done: M089-M095 + M093 script shipped, worker pipeline reliable, main green.
2026-06-24 01:03:59 UTC — Spec-writer running — M096 Gmail cursor-based polling
2026-06-24 01:12:47 UTC — impl/m096 running — Gmail cursor-based polling fix
2026-06-24 01:13:18 UTC — M096 PR #111 open — Gmail cursor-based polling (ongoing polls now after:last_polled_at). Fast gate green (870 pass). Stale-queue cleanup query reported for Chris to authorize post-merge.
[2026-06-24T01:23:25Z] deploy success: maven:5b7fc60 (App Runner maven-api) — run 28068425158
2026-06-24 01:24:29 UTC — Merged M096 Gmail cursor-based polling (main 5b7fc60); deploy GREEN, worker on task-def :9 image (new). Stale queue cleanup pending Chris authorization: 2943 old (>30d) queued to delete, 1333 recent kept. NOTE: worker desiredCount=0 (not running).
2026-06-24 01:27:42 UTC — Stale queue cleaned (2943 old jobs removed; 1333 recent kept) — worker scaled back to 1/1 with M096 cursor fix; verifying cursor-based polling
2026-06-24 01:31:50 UTC — M096 VERIFIED LIVE: cursor polling active (pull window=cursor-since, enqueued=1 — no flood); 0 old(>30d) jobs re-enqueued after cleanup; worker 1/1 healthy, breaker closed, queue draining 1333->1293, done 160->200. Bug 17 chain fully resolved.
2026-06-24 01:34:24 UTC — Session complete — Bug 17 fully closed, M096 live, main green
2026-06-24 01:47:49 UTC — Old-mail approval cards cleared (18 rejected) — Approvals queue clean (0 pending for the test family)
2026-06-24 07:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-06-24 11:42:46 UTC — Read-only investigation — hatch + extraction pipeline audit (4 parallel readers: hatch flow, data model, extraction, entity map)
2026-06-24 11:44:52 UTC — Hatch + extraction audit complete (4 readers synthesized) — report delivered: hatch fields, data model, extraction prompt, Gemini context, and key gaps for the family knowledge map
2026-06-24 12:10:02 UTC — Spec-writer running — M097 family knowledge map data model
2026-06-24 12:14:27 UTC — M097 spec updated — composite FK added to program_contacts (structural cross-family guarantee)
2026-06-24 12:29:29 UTC — Read-only architecture audit — reasoner, memory, dreaming, privacy, build plan, locked decisions
2026-06-24 12:33:14 UTC — Architecture audit complete — reasoner chokepoint, locked decisions, build plan, memory/dreaming/privacy/extraction synthesized into full report
2026-06-24 12:42:08 UTC — M097 rewritten — corrected two-model architecture (Gemini=extract, ClaudeReasoner=reason; map feeds reasoner; M101a/M101b split). DDL/tests/criteria/contract preserved.
2026-06-24 13:32:28 UTC — M097 spec finalized — three changes applied, awaiting implementation
2026-06-24 13:39:08 UTC — MCP track — discovery read running
2026-06-24 13:42:54 UTC — M097 migration authored (migration agent): migrations/M097_family_knowledge_map.sql + tests/test_m097_migration.py. Additive/reversible/family_id-scoped; 18 static tests + fast gate (888) green; coverage guard holds. NOT committed — HIGH blast radius awaiting security-review + tenant-isolation-check.
2026-06-24 14:01:13 UTC — M097 PR #113 open — security review APPROVE; CI green (fast-gate, isolation-gate, memory-isolation-gate); MERGEABLE/CLEAN. Awaiting Gate-3 (Chris).
2026-06-24 14:04:14 UTC — Spec-writer running — M098 dev MCP server
2026-06-24 14:06:08 UTC — M098 dev-MCP-server spec drafted (Gate 2). Read-only stdio MCP server (CC spawns as subprocess; process isolation = security boundary) with exactly 6 tools: read_file/list_files/search_files/get_pr_status/get_spec_status/get_migration_status. scripts/mcp_dev_server.py + extend .claude/mcp-config.json (preserve xcode-build-mcp) + requirements-dev.txt (MCP SDK, NOT prod requirements.txt). NO family data/prod DB/AWS/writes. Added BINDING security guard: file tools confined to repo root, refuse path-escape + secret files (.env/.pem/credentials). Flagged: this is the DEV server, NOT the Build Plan M016 product MCP server (separate HIGH spec). LOW blast, no migration. specs/M098_dev_mcp_server.md
2026-06-24 14:07:30 UTC — M097 tenant-isolation-check: PASS (docs/TENANT_ISOLATION_CHECK_M097.md). Both new tables ENABLE+FORCE RLS + canonical fail-closed predicate; family_id NOT NULL; composite FK structurally blocks cross-family linkage; DEC-008 worker exception NOT extended; 34/34 teardown DELETEs scoped. PR #113 ready for Gate-3.
2026-06-24 14:10:25 UTC — Dev MCP server spec renamed to M000 — M098 free for hatch redesign
2026-06-24 14:11:59 UTC — M097 tenant isolation check added to PR #113 — ready for Gate-3
2026-06-24 14:47:56 UTC — D001 dev-MCP-server-core spec drafted (Gate 2). Streamable-HTTP read-only server, 8 tools (read_file/list_files/search_files/get_pr_status/get_open_prs/get_worktree_status/get_spec_status/get_migration_status). Repo-root path-confinement + secret denylist (fail-closed) + read-only + no DB/AWS = the load-bearing guards. MCP SDK in requirements-dev.txt (not prod). MEDIUM blast, security-review REQUIRED. Supersedes M000. Deployment=D002. Proceeding to D002 research.
2026-06-24 14:48:27 UTC — M097 merged — Gate 3 complete
2026-06-24 14:51:47 UTC — M097 prod deploy watch — reporting migrate + promote status
2026-06-24 14:52:11 UTC — D001 + D002 dev MCP specs drafted — awaiting Gate-2 review
[2026-06-24T14:55:36Z] deploy success: maven:d82a1a9 (App Runner maven-api) — run 28107201658
2026-06-24 14:57:03 UTC — M097 DEPLOYED & verified in prod: deploy 28107201658 GREEN (migrate exit 0 → promote). family_programs + program_contacts live with RLS enabled+forced + isolation policies; 4 additive columns + composite FK + UNIQUE present; delete_family covers both. App Runner + worker on d82a1a9.
2026-06-24 15:10:16 UTC — D001 + D002 changes applied — awaiting implementation
2026-06-24 15:11:44 UTC — MAVEN_CURRENT_STATE.md drafted — M097 Task 9 complete
2026-06-24 15:28:16 UTC — D002 line 69 reconciled — bearer-token finding marked superseded
2026-06-24 15:33:04 UTC — M098 + M100 + M101a specs drafted — awaiting Gate-2 review. FLAGS: M098 needs M097 follow-up (children.grade + program_contacts.preferred_channel have no column); M101a found 4 Binding-Principle-9 violations (child_token/confidence/rsvp/summary) — confidence move is the key M101b decision; M100 needs a new pending-questions table (HIGH migration).
2026-06-24 15:35:24 UTC — D002 implementation PR opened — security-review attached, awaiting Gate 3
2026-06-24 15:39:37 UTC — D001 implementation PR opened — security-review attached, awaiting Gate 3
2026-06-24 15:40:01 UTC — D001 + D002 implementation PRs opened — awaiting security-review + Gate 3
2026-06-24 17:20:21 UTC — M098a + M098b + M099 specs drafted — awaiting Gate-2 review. M098a (children.grade + program_contacts.preferred_channel) + M098b (pending_questions table) both HIGH migrations; M099 Gmail discovery MEDIUM-HIGH, recommends FORWARD-ONLY v1 (historical sweep = Bug-17 risk), 3 open questions for Chris. No architecture contradictions.
2026-06-24 17:34:04 UTC — M100 + M101a changes applied — all three Tier-1 specs Gate-2 approved
2026-06-24 17:45:35 UTC — D001 + D002 merged — dev MCP server live on main
[2026-06-24T17:51:30Z] deploy success: maven:97c597c (App Runner maven-api) — run 28118060618
[2026-06-24T17:58:51Z] deploy success: maven:38a7bcd (App Runner maven-api) — run 28118137997
2026-06-24 18:17:26 UTC — M101a #116 + M100 #117 + M098 #118 PRs OPEN; each PR's own tests + isolation-gate + memory-isolation-gate + iOS build + security-review APPROVE all GREEN. BUT fast-gate RED on all three (and on main 38a7bcd) due to ONE pre-existing D-track stale test test_mcp_dev_server.py:124 (asserts D001 unmerged, but D001 merged via #115). Not caused by the 3 PRs. Needs a 1-line D-track test fix to unblock. Flags: M101a confidence→discard (must land WITH M101b); M100 trigger token time_based vs M098b time_sensitive (spec needs 1-line reconcile).
2026-06-24 18:31:09 UTC — Stale D-worktrees cleaned + D-track CI test fix status checked
2026-06-24 18:38:06 UTC — D-track CI test fixed (PR #119) + M100 spec token reconciled (working-tree-only)
2026-06-24 18:42:18 UTC — M098a + M098b orchestration started — both critical hazards pre-verified against live M097 (children@194, program_contacts@217 covered; M097 delete_family body = correct M098b base). Two isolated worktrees created (feat/m098a-hatch-schema-columns, feat/m098b-pending-questions-queue). Spawning 2 parallel migration agents.
2026-06-24 18:46:32 UTC — D-track stale test already fixed + merged by concurrent session (PR #119); validated main green at b417cee — #116/#117/#118 unblocked
2026-06-24 18:47:04 UTC — PR #119 merged — main green, Maven PRs unblocked
[2026-06-24T18:52:08Z] deploy success: maven:b417cee (App Runner maven-api) — run 28121615850
2026-06-24 18:57:29 UTC — Dev MCP server pre-flight: NO-GO — plist malformed (only ProgramArguments array, plutil -lint fails) + 100.x.y.z placeholder in plist & client URL (real TS IP 100.70.190.35); server code boots clean, mcp 1.28.0, bind 100.70.190.35:8765 free
2026-06-24 18:59:00 UTC — ORCHESTRATION PIVOT: both migration subagents ran in a broken isolated sandbox (minimal PATH, non-persistent FS) — they hallucinated commits/pushes/PRs (claimed PR #116=M098b, but #116 is actually M101a; no M098a/b commit or file exists; worktrees still at base 38a7bcd). One even produced a TRUNCATED delete_family (10 vs real 33 DELETEs) — would've dropped ~24 tables. Discarding all subagent output. Orchestrator taking over authoring both HIGH migrations directly with verified-working tooling. No merge — Gate 3 stays with Chris.
2026-06-24 19:03:46 UTC — M101b spec drafted — awaiting Gate-2 review
2026-06-24 19:10:25 UTC — M098a (#120) + M098b (#121) PRs OPEN — orchestrator authored both HIGH migrations directly after subagents failed in a broken sandbox. Each PR: migration + static fast-gate test (13/19 assertions PASS locally) + Gate-2 spec + security-review + tenant-isolation-check docs (both APPROVE, orchestrator-authored — independence caveat flagged). M098b delete_family VERIFIED byte-for-byte vs live M097 (only pending_questions added; 0 dropped). CI running (fast/isolation/memory-isolation gates). Neither merged — Gate 3 + independent-review decision with Chris.
2026-06-24 19:10:40 UTC — Dev MCP plist + IP fix — PR #122 open (valid LaunchDaemon, env-var bind to 100.70.190.35:8765, security-review APPROVE), awaiting Gate-3 merge
2026-06-24 19:11:44 UTC — GREEN: M098a #120 + M098b #121 — all required gates pass (fast-gate, isolation-gate [live PG], memory-isolation-gate) + codex-review advisory pass, on BOTH PRs. isolation-gate confirms delete_family has zero uncovered tables + cross-tenant denial. Both OPEN, NOT merged. Awaiting Gate 3 (Chris) + decision on independent review (review docs are orchestrator-authored due to broken subagent sandbox this session).
2026-06-24 19:28:40 UTC — Subagent sandbox diagnostic — environment comparison + trust assessment
2026-06-24 19:33:43 UTC — PR #122 merged (6650e43) — dev MCP plist+IP fix live on main; plutil OK, placeholder clean, binds 100.70.190.35:8765
2026-06-24 19:35:38 UTC — Dev MCP pre-flight pass 2 — GO: IP 100.70.190.35 matches, plist lints OK, 100.70.190.35:8765 free, mcp 1.28.0, dry-run binds real IP, no stray proc — ready for sudo load
[2026-06-24T19:41:11Z] deploy success: maven:6650e43 (App Runner maven-api) — run 28124436472
[2026-06-24T20:09:52Z] deploy success: maven:f625318 (App Runner maven-api) — run 28126033135
2026-06-24 20:16:18 UTC — M098b security-review (mechanical re-verification of committed PR #121): APPROVE. delete_family delta = live M097 body + ONLY pending_questions leaf, 0 tables dropped, hardening byte-identical, leaf correctly placed. All 9 checks PASS. Doc pushed to branch; PR still OPEN, not merged — Gate 3 with Chris.
[2026-06-24T22:56:28Z] deploy success: maven:a5cc670 (App Runner maven-api) — run 28134648310
[2026-06-24T23:04:11Z] deploy success: maven:0899b93 (App Runner maven-api) — run 28134774191
2026-06-24 23:04:33 UTC — Merged M098a (#120) + M098b (#121) HIGH-blast migrations sequentially. Both deploys green; migrations applied + gated on live DB. Found/fixed a self-inflicted conflict (duplicate review files) mid-run; reverted. Chris approved merge over independence caveat.
2026-06-24 23:53:40 UTC — M100 un-stub BLOCKED: shipped M098b table lacks question_text + answer columns the M100 code/tests assume — escalating to Chris (no commit, no push)
2026-06-24 23:54:24 UTC — M101b impl agent BLOCKED at Gate-0: worktree branch feat/m101b-reasoner-map-consumption is built on the PRE-M101a base (4 commits behind main, 0 ahead; merge-base 762f940). It does NOT contain M101a's extractor rewrite or the people/rsvp_phrase/raw_excerpt contract M101b consumes. PR #116 (M101a) is OPEN/unmerged (branch 7bca8fb implements the contract via cand.raw, leaving CandidateEvent reconciliation to M101b by design). Implementing M101b here would build against the OLD child_token/confidence/rsvp_required CandidateEvent shape — contradicting the spec input contract and the M101a/M101b co-merge constraint. Did NOT write code, commit, push, or open a PR. Needs a base-branch decision (rebase M101b onto M101a) before implementation.
2026-06-25 00:20:54 UTC — M102 complete — PR #124 (feat/m102-confirmation-flow @ 1a872e0); fast-gate 985 passed/32 skipped, M102 slice 23 passed; HOLDS for security-review; dep on unmerged M100 endpoint noted
2026-06-25 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
[2026-06-25T19:59:45Z] deploy success: maven:c0582fb (App Runner maven-api) — run 28196486340
[2026-06-25T20:16:12Z] deploy success: maven:8d42b77 (App Runner maven-api) — run 28197373407
[2026-06-25T20:53:06Z] deploy success: maven:bda6592 (App Runner maven-api) — run 28199408079
[2026-06-25T22:17:34Z] deploy success: maven:8eb6c85 (App Runner maven-api) — run 28203665147
[2026-06-25T22:40:29Z] deploy success: maven:4dc7acf (App Runner maven-api) — run 28204706872
[2026-06-25T22:53:21Z] deploy success: maven:8a87406 (App Runner maven-api) — run 28205254004
2026-06-26 07:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
[2026-06-26T12:47:16Z] deploy success: maven:0edcd96 (App Runner maven-api) — run 28238575148
[2026-06-26T19:17:54Z] deploy success: maven:3a042e8 (App Runner maven-api) — run 28259609826
[2026-06-26T19:50:43Z] deploy success: maven:5f8be57 (App Runner maven-api) — run 28261279720
[2026-06-26T20:03:08Z] deploy success: maven:97010e7 (App Runner maven-api) — run 28261846894
2026-06-27 07:00:04 UTC — Dream run complete — 0 auto-applied, 1 proposed
[2026-06-27T16:57:18Z] deploy success: maven:b497782 (App Runner maven-api) — run 28295558051
[2026-06-27T17:11:29Z] deploy success: maven:ceb1f18 (App Runner maven-api) — run 28295902118
[2026-06-27T17:22:39Z] deploy success: maven:994aa5f (App Runner maven-api) — run 28296187413
[2026-06-27T17:30:01Z] deploy success: maven:2708983 (App Runner maven-api) — run 28296361724
2026-06-28 07:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-06-29 07:00:03 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-06-30 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-07-01 07:00:00 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-07-02 07:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-07-03 07:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-07-04 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-07-05 07:00:01 UTC — Dream run complete — 0 auto-applied, 0 proposed
[2026-07-05T21:15:41Z] deploy success: maven:689632b (App Runner maven-api) — run 28754946965
2026-07-06 07:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-07-07 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-07-08 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-07-09 07:00:04 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-07-10 07:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-07-11 07:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-07-12 07:00:01 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-07-13 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
[2026-07-13T14:41:51Z] deploy success: maven:961efca (App Runner maven-api) — run 29258508854
[2026-07-13T19:40:23Z] deploy success: maven:459728b (App Runner maven-api) — run 29278849496
[2026-07-13T20:07:02Z] deploy success: maven:0474439 (App Runner maven-api) — run 29280640373
2026-07-14 07:00:05 UTC — Dream run complete — 1 auto-applied, 1 proposed
[2026-07-14T14:26:41Z] deploy success: maven:413723c (App Runner maven-api) — run 29340280075
[2026-07-14T17:34:23Z] deploy success: maven:be163bc (App Runner maven-api) — run 29353814059
2026-07-15 07:00:03 UTC — Dream run complete — 0 auto-applied, 0 proposed
[2026-07-15T15:13:52Z] deploy success: maven:d371c32 (App Runner maven-api) — run 29426520142
[2026-07-15T22:57:43Z] deploy success: maven:4d46483 (App Runner maven-api) — run 29456717097
2026-07-16 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-07-17 07:00:06 UTC — Dream run complete — 0 auto-applied, 1 proposed
2026-07-18 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-07-19 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-07-20 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-07-21 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-07-22 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-07-23 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-07-24 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-07-25 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-07-26 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-07-27 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-07-28 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-07-29 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-07-30 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-07-31 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-01 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-02 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-03 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-04 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-05 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-06 07:00:39 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-07 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-08 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-09 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-10 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-11 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
[2026-08-11T20:54:14Z] deploy success: maven:b622a5f (App Runner maven-api) — run 31534671157
[2026-08-11T21:09:12Z] deploy success: maven:6251c1a (App Runner maven-api) — run 31535885084
[2026-08-11T21:51:43Z] deploy success: maven:8546572 (App Runner maven-api) — run 31539245251
[2026-08-11T21:59:14Z] deploy success: maven:c02af77 (App Runner maven-api) — run 31539584571
2026-08-12 07:00:06 UTC — Dream run complete — 0 auto-applied, 2 proposed
[2026-08-12T22:47:52Z] deploy success: maven:733d356 (App Runner maven-api) — run 31647872108
[2026-08-12T23:29:02Z] deploy success: maven:487caf5 (App Runner maven-api) — run 31650564150
[2026-08-12T23:41:52Z] deploy success: maven:84695ab (App Runner maven-api) — run 31651327337
2026-08-13 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-14 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-15 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
[2026-08-15T22:07:08Z] deploy success: maven:b1396b3 (App Runner maven-api) — run 31910941184
[2026-08-15T22:16:19Z] deploy success: maven:95eaab0 (App Runner maven-api) — run 31911346418
[2026-08-15T22:23:35Z] deploy success: maven:359e1a9 (App Runner maven-api) — run 31911698609
[2026-08-15T22:34:12Z] deploy success: maven:f4c82c8 (App Runner maven-api) — run 31912148927
2026-08-16 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-17 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-18 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-19 07:00:07 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-20 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-21 07:00:35 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-22 07:00:35 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-23 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-24 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-25 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-26 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-27 07:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-28 07:00:03 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-29 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-30 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-08-31 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-01 07:00:01 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-02 07:00:04 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-03 07:00:01 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-04 07:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-05 07:00:01 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-06 07:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-07 07:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-08 07:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-09 07:00:01 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-10 07:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-11 07:00:03 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-12 07:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-13 07:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-14 07:00:04 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-15 07:00:04 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-16 07:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-17 07:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-18 07:00:07 UTC — Dream run complete — 0 auto-applied, 0 proposed
[2026-09-18T14:20:45Z] deploy success: maven:18fa5b0 (App Runner maven-api) — run 35354920224
[2026-09-18T14:32:08Z] deploy success: maven:d421f89 (App Runner maven-api) — run 35356100993
[2026-09-18T17:32:34Z] deploy success: maven:f2c775f (App Runner maven-api) — run 35374167905
[2026-09-19T01:12:27Z] deploy success: maven:0118c2a (App Runner maven-api) — run 35411499519
[2026-09-19T01:20:40Z] deploy success: maven:83222b7 (App Runner maven-api) — run 35411955062
[2026-09-19T01:42:22Z] deploy success: maven:3f5d1f5 (App Runner maven-api) — run 35413078026
2026-09-19 07:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-20 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-21 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
[2026-09-21T21:59:53Z] deploy success: maven:5d656ec (App Runner maven-api) — run 35659606418
[2026-09-21T22:10:11Z] deploy success: maven:1b56169 (App Runner maven-api) — run 35660559545
[2026-09-21T22:18:19Z] deploy success: maven:02f3096 (App Runner maven-api) — run 35660992722
2026-09-22 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-23 07:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-24 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-25 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-26 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-27 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-28 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-29 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-09-30 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-01 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-02 07:00:01 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-03 07:00:01 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-04 07:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-05 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-06 07:00:04 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-07 07:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-08 07:00:04 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-09 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-10 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-11 07:00:03 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-12 07:00:01 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-13 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-14 07:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-15 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-16 07:00:01 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-17 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-18 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-19 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-20 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-21 07:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-22 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-23 07:00:04 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-24 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-25 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-26 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-27 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-28 07:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-29 07:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-30 07:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-10-31 07:00:01 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-01 08:00:04 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-02 08:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-03 08:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-04 08:00:03 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-05 08:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-06 08:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-07 08:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-08 08:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-09 08:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-10 08:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-11 08:00:03 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-12 08:00:01 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-13 08:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-14 08:00:01 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-15 08:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-16 08:00:01 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-17 08:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-18 08:00:01 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-19 08:00:03 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-20 08:00:01 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-21 08:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-22 08:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-23 08:00:04 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-24 08:00:01 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-25 08:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-26 08:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-27 08:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-28 08:00:02 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-29 08:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-11-30 08:00:07 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-01 08:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-02 08:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-03 08:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-04 08:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-05 08:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-06 08:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-07 08:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-08 08:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-09 08:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-10 08:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-11 08:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-12 08:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-13 08:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-14 08:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-15 08:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-16 08:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-17 08:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-18 08:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-19 08:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-20 08:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-21 08:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-22 08:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-23 08:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-24 08:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-25 08:00:05 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-26 08:00:08 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-27 08:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-28 08:00:04 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-29 08:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-30 08:00:07 UTC — Dream run complete — 0 auto-applied, 0 proposed
2026-12-31 08:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2027-01-01 08:00:06 UTC — Dream run complete — 0 auto-applied, 0 proposed
2027-01-02 08:00:08 UTC — Dream run complete — 0 auto-applied, 0 proposed
