# Hawk memory

Durable context for Hawk. Read it first, and update it at the end of each task.
No secrets, credentials or PHI here, ever.

## Origin (2026-10-21)
- Created by Jasper (jasper.p@ekkomd.com); definition `.claude/agents/hawk.md` (jasatekkomd/Hawk PR #1, ekko-web-app PR #77). Mission: test **V2** (`ekko-web-app`), the rebuild of V1 (`Ekko-Frontend-react-ts`, bug fixes only). Default mode: propose fixes; apply them only when the request authorizes it. Every task ends with the 7-part report.

## Repos
| Repo | Role |
|---|---|
| `Aidocscribe/ekko-web-app` | **V2, the target.** `dev` is the integration branch; `main` holds only the synced `.ai/` docs |
| `Aidocscribe/Ekko-Frontend-react-ts` | V1, the reference for behavioral parity |
| `Aidocscribe/ekko-design-system` | ekko-ds, the design source of truth. Read-only for Hawk; clone shallow into scratch space |
| `Aidocscribe/ekko-coreService-nodejs` | backend (NestJS); the other half of the contract gate |
| `ekko-test-automation` | legacy Playwright + Gherkin suite against `app-qa.ekkomd.com`. Has committed plaintext QA credentials: never reuse them |

## Environment
- Cloud environment **"Hawk"** (separate from Default) holds the test setup.
  - Network access: Limited, allowing `*.ekkomd.com` and `*.auth0.com`, plus package managers.
  - Env vars (TEST10 roles): `EKKO_TEST_ORGADMIN_EMAIL` org admin, `EKKO_TEST_DOCTOR_EMAIL` doctor, `EKKO_TEST_CLINICAL_EMAIL`
    clinical staff, `EKKO_TEST_STAFF_EMAIL` + `EKKO_TEST_STAFF2_EMAIL` staff, `EKKO_TEST_DOCADMIN_EMAIL` org admin+doctor; shared `EKKO_TEST_PASSWORD`.
    PA and Optometrist can't be invited on the Free plan (V2-233, 23 Oct). If any is unset, mark login-dependent tests as blocked.
    PA = `EKKO_TEST_PA_EMAIL` (+07, "test pa"), Optometrist = `EKKO_TEST_OPTOMETRIST_EMAIL` (+08, "OP Test"); Jasper fixed vars 3 Nov (new sessions).
- **Live V2 dev app (current): `https://app-dev2.ekkomd.com`** (confirmed by Jasper, 2026-10-21).
  - API `api-dev2.ekkomd.com`; Auth0 `dev-iqxyolpw0karbhgx` via `auth-dev.ekkomd.com` (22 Oct); audience `https://api-dev2.ekkomd.com` (real access tokens).
  - Built from **`ian-v2-lane`** since 29 Oct (PR #120 merged 03:43, live 03:48 UTC); before that `codex/v2-23-mobile-validation`. Match deploy time to merges.
  - Not deployed by GitHub Actions (no run targets it); likely manual upload to S3/CloudFront. Check `last-modified`
    on the page against the branch head to confirm what's live.
  - Login flow: `/signup` → "Log In" BUTTON (28 Oct) → Auth0 identifier → password → `/onboarding/pick-workspace` (click TEST10) → home.
    Saved storageState is unreliable (Auth0 re-asks): log in fresh per script; full page.goto re-asks for the workspace.
- Baseline `ian-v2-lane` (ADR-018); old app-dev-v2 broken. Local run: gitignored `.env.local`, never commit it.
- ekko-design-system is NOT attached by default. In a cloud session, attach it read-only (`add_repo`
  Aidocscribe/ekko-design-system, read) and clone shallow to `/home/user/ekko-design-system`. Push is refused (read-only by design).
  Newest design: `anbu` @ cd2339d (26 Oct). Space pages = modules-proto/dashboard/settings/workspace/admin/<id>
  (workspace-letterhead, workspace-patient-intake: 22 states, images/; editor only in proto-by-roles/dashboard-master.html).
- Letterhead (23 Oct, 4efd05c, TEST10): suite doc https://claude.ai/artifact/Ct2zEvaj67pKGVgoDmxLFo holds Run 1 (137 cases), Run 1b (9 templates), Run 2 (keystrokes, every control) and real use; bugs L01-L30 + N01 FILED as V2-189..V2-218 (23 Oct). TEST10 KEEPS "Hawkqa Classic test" (default) + copy and team "Hawkqa team" (Jasper: never delete test data unless he asks). Retest 5 Nov (141a9d2):
  V2-189..217 = 25 pass; V2-191 FAIL (preview 1 empty page), PARTIAL 196 (429/401 not induced), 206 (Triple/Split footers), 215 (Rx head
  overprints at page foot). NEW: after saving a letterhead, next save/Set default/Delete in same page = 409 "Letterhead changed. Reload" (reload fixes).
  Editor: route /settings/manage-letterhead; library max 20; clinic details are workspace-wide (don't save edits). Test default changes on a throwaway ws.
- "Unclear Ticket" board column = status **Spec In-progress** (26 Oct: 8 of Jasper's: V2-191,206,214,224,228,229,230,235). gerrit (dev agent) parks decision-dependent tickets there. Jasper wants replies that only say WHY the bug was raised, plain words, no decisions or
  "what's needed"; 6 POSTED 26 Oct (not 214: Jasper replied; not 224). Comments carry NO sign-off at all (no Hawk QA, no "Found by Jasper's agent"). Facts: Staff default
  tabs = Info+Visits (spec, tenant-overridable); design templates Split Header/Side Logo/Triple Logo have NO clinic block (Hawk's L19 ask was
  wrong); design preview = min 2 pages + sample sections; spec: missing reg no. prints blank; Anbu: V2-224 working as designed.
- Feature inventory vs Dev (27 Oct, app-dev2 = b19344e deployed 06:59 UTC): of 126 rows, 50 available, 53 partial, 23 not. Not built:
  ABHA, billing/seats/payments, PA handoff, presence, snippets, "/" palette, note thumbs. Calendar LIVE; Ask AI placeholder; 16 note types; 60 languages.
- Patients by role (23 Oct): Staff(+05) sees only Patient Info+Visits tabs (lacks patient.*.read); Clinical staff has no
  patient.read (V2-171). +03 shows Staff in Users but logs in as Clinical staff. ~1 in 3 logins land on /signup after
  picking TEST10 (any role; tokens fine, /visits works). Staff tabs filed V2-235; login + Users-role bugs not filed (not Patients; Jasper: file only Patients-module bugs). Org admin has no allergy rights (no "+ Add").
- Patient intake Run 1 (23 Oct, app-dev2 = b86f6a3): doc https://claude.ai/artifact/BidxoG1JF95UzKFnQmKfui, 80 cases, bugs
  I01-I09 FILED V2-226..232 (+comments V2-123, V2-124). Public form /intake/KVFU; OTP = real SMS (don't send). TEST10 baseline: OTP on, UHID off,
  front desk approves, booking OFF with no doctors. Leave "Test Yourself" + "test" pending submissions alone (not Hawk's). V2-225 filed (Load more).
- Rows 50-54 check (28 Oct, app-dev2 = d21b3ea): intake review, public intake, booking, WhatsApp consent, visit preview all WORK; booking
  past phone step BLOCKED (booking always needs OTP). Jasper 28 Oct: "leave the design, just test the functionality".
  FILED V2-266 (Medium, Ian, 28 Oct): fast repeat tap on intake Submit (OTP off) = queued duplicates (2 left in queue as evidence). Raw MALE/FEMALE in queue card: Jasper said leave it. Verified OK: reason+custom answers to queue and visit Context; 409 races (intake decision, WhatsApp consent); form-changed 409; auto-create with patient pick/Unassigned; UHID staff match. Not run: minor approval. ai-hub completed/archive/patient-intake-booking + visit-sharing-and-automatic-export (attach Aidocscribe/ai-hub read). Data: KVFU-000012 Hawkqa Intakeapprove + visit; extra visit on Visitcheck (UHID match); Sdup consent recorded+withdrawn. EKKO_TEST_STAFF_EMAIL = Clinical staff; EKKO_TEST_STAFF2_EMAIL = real Staff (front desk).
- Catalogue import (Space, /settings/data-import) Run 1 (30 Oct, ian-v2-lane 2cefdaa): doc https://claude.ai/artifact/VhDnoYTWBNymmJC8nR18Td,
  74 cases, bugs C01-C15 FILED 30 Oct as V2-302..314 (C01..C13, Ian, label Settings); C15 = comment on V2-143; C14 = hub-intended. ADR-020: Patients import = Ekko support only; catalogue rights per role (Permissions >
  Catalogues): TEST10 default Doctor on, Admin OFF, so Org Admin-only gets "no access" (C02); test via DOCADMIN. Granting Admin a
  permission is blocked by the auto-mode classifier: ask Jasper first. C01: dialog opened from Upload menu freezes page (body
  pointer-events none). Data: Hawkqa pharmacy (5 drugs) + labs (4 tests) Imported, 1 paused labs import Deleted.
- Delete workspace (Space > Overview, 30 Oct): doc https://claude.ai/artifact/BTCgniS3sTpQVXzfRjJq17, 34 cases, D01-D06 FILED V2-315..320 (Ian). Oracle = hub
  completed/archive/workspace-deletion (ds has no screen). Never submit on TEST10; test on throwaway "Hawkqa ..." workspaces made via
  /onboarding/setup-workspace (+00 account; legal accept + Skip). 4 made and deleted; picker = TEST10 only. D01 no toast; D02 stale tab banner.
  V2-315 retest 7 Dec (live build 4 Dec 10:37 UTC): STILL FAILS: DELETE /v2/settings/workspace = 500 (2/2), dialog shows 'Something went wrong. Please try again.'; toast part untestable. Throwaway 'Hawkqa Delete 1207' (+00) LEFT (can't delete). +00 picker also has 'Rama's clinic' (not ours).
- Booking form editor (Space > Appointments > Customize form, 2 Nov, 2cefdaa, Org Admin): doc https://claude.ai/artifact/PGq8QF4gxGMVNkKK7bpkF3,
  52 cases, bugs BK01-09 FILED 3 Nov as V2-322..330 (Ian, label Settings). Oracle: hub completed/archive/patient-intake-booking + ds workspace-appointments/patient-intake. Top: editor Save also
  saves page drafts; dbl-click Save = false 409; server accepts custom label Age/Phone. V2-124 = layout (don't refile). Baseline restored (rev 13). 3 Nov dev2-vs-design table (same doc): 9 same, 25 differ;
  design = every change applies at once + Undo toasts, close keeps changes; dev2 = draft + Save, close discards. Proto: PIK.customize('booking').
- Patients retest (3 Nov, 2cefdaa) and 5 Nov (141a9d2, group A, 29 tickets): 26 PASS; V2-64 PARTIAL (combined new patient + visit path has no toast), V2-232 PARTIAL (TEST10 has no logo so QR logo is unverifiable), V2-342 FAIL (Opt Manage docs without View docs: warning only shown on toggle). Legal gate v1.1 (3 Nov) blocks logins until 'Accept and continue'; login.js retry must check for the Switch workspace button. Restore intake settings by in-app nav, never reload. Data: Hawkqa Rtgbijg/Rlacebi/Rviceah(2 same-day visits+vitals)/Optcagdh/Autoassigneeaae (auto visit).
  new: dup-warning actions off-screen + stuck 'Creating…'; create-form errors don't clear until resubmit; top-bar toast lacks ✓; DOB aria 'DD/MM/YYYY';
  offline Load more silent; 'TITLENot recorded'. TEST10 matrix: Clinical staff patients.view OFF (tabs ON), Front desk Info+Visits+edit. Names: letters only.
  Hub (3 Nov): PA creates (patient-mgmt: '+' = New Patient for Doctor/PA; default create on, edit off). Optometrist: create default ON from its
  resolved grants (live matrix), edit off, tabs Info/Visits/Measurements only; patient-intake-booking says seeded Optometrist lacks patient.create.self.
  PA+Opt live (3 Nov): PA = matrix. FILED 3 Nov (Ian, Patients): V2-340 Opt can't create (perm ON), V2-341 dup warning off-screen, V2-342 Opt
  no upload place, V2-343 stale form errors, V2-344 TITLENot recorded, V2-345 auto-load on scroll + offline silent. Jasper: don't file N3 toast ✓, N5 DOB aria.
- Workspace switcher (top bar chip, 3 Nov, 2cefdaa, 8 roles): oracle ds app-chrome/workspace-switcher + hub login-upgrade §5/edge 2-4. PASS: open/Esc/
  outside/focus, admin-only Manage+Invite, switch reloads + isolates (patients, visits, recents, deep link), draft guard. FILED 3 Nov V2-347 (W1, Onboarding), V2-348 (W2, Settings): invited
  members' Add workspace -> blank complete-profile (requiresProfile=true; only +00 false), role line shows one role (my-workspaces returns role 'Org Admin' for +00 and +04, both 'Admin, Doctor' on Users). Throwaways deleted.
- Visits Admin+Front desk (3 Nov, 2cefdaa): +00 now Admin ONLY (Jasper). Oracle hub staff-fd-worklist + ds visits/frontdesk (Admin = frontdesk shell).
  Only role staff gets FD worklist; Admin gets clinician panel (consult read-only OK). FILED 4 Nov (Ian, Visits) V2-351..357: Admin view, perms unusable (rel V2-163/337),
  bad visit id 500, Ready-for-sign-off in no tab, 150h waits/old days, worklist blank behind New visit, no create toast; V2-358 Create on Completed row, V2-359 wait runs on Completed; V2-395 (Calendar) Schedule Visit WhatsApp preview missing. Calendar label = Calendar. Visits made: Retestgbbad, Topbargbbad.
- V2-466 retest (23 Nov, live 20 Nov build, Doctor; Settings > Professional): oracle = dashboard-master.html set-page professional (V2-466 Anbuu 12 Nov; module folder still old 5-field). PARTIAL: card+dividers, no Save btn, autosave Saving…/Couldn't save·Retry, descriptions on 5 rows OK; NOT: Credentials after Signature (design after Designation), Specialty+Signature old "Optional." copy, Address+Postal no description, Country free text (design searchable list), "Saved" inline not "<field> saved" toast+Undo. Hawkqa Doctor values restored.
- V2-564 rewritten 23 Nov (Jasper asked): full Documents module design mismatch, 13 items + 6 design-vs-live PNGs (scratch v2-564/). Oracle: ds patients/patient-documents + visits/doctor/documents-tab/* + master RSN.ask delete dialog. Live: 1 card per row, "Uploaded" date, inverted Filter (click unticks), no lit Filter, Esc keeps Filter menu open, search ignores category, always "Clear filters", no Download toast, viewer Esc focus to body, plain Keep/Remove delete, upload sub em dash. Matches: empty state, Sort, viewer controls, upload zone, no-camera. Patient search = click "Search patients" icon first; DOCADMIN logins flaky (retry). Empty library: Hawkqa Retestnpc.
- V2-433 retest (23 Nov, live 20 Nov build, Doctor, Retestnpj > Consultation > Customize (toolbar btn text exactly "Customize"; visits panel has another)): FIXED detail help, 3 detail descriptions, library subtitle. NOT: no eye on section cards (design 19 Nov still has it; conflicts AI Hub C4 remove-not-hide; Pradeep 11 Nov defined eye), Sections help says "remove sections", library rows no drag handle (~54px vs 68). Seen: library rows all "No section instruction provided." + plain minus (design: instruction text, red minus/plus).
- 23 Nov batch (live build 23 Nov 10:51 UTC, Doctor; Jasper asked to move): V2-255 DONE (Reports tab gone; only in visit + Add menu, which design lacks). V2-385 DONE (Reference ranges dialog shows "Adult, not pregnant; general laboratory · >=4 to <=5.6 %" when patient has age; no-DOB patient says no reference matches; reading stays "Not classified" until context confirmed; context uses native <select>). V2-523 + V2-388 TESTING, not tested. HbA1c is per-visit via Customize Vitals; value saves on Enter. Data: Retestnpc HbA1c 7.2 + context General lab (visit went Not Started -> In Progress), Recmoreone HbA1c 7.2 added. Doctor Active list hides Ready for sign-off: open via Patients > Visits > Go to visit.
- V2-44 retest (24 Nov, live 23 Nov build, Doctor, Retestnpc): autosave FIXED (lab POST /labs 201, advice PUT rows 200, "All changes saved", persist after fresh login). NOT: Labs Date Ordered still plain TD, no input (ds labs spec: free text DD/MM/YYYY, editable). Lab remove asks "Remove this order?" confirm. Test lab + advice removed.
- 24 Nov retest V2-429/432/443 (live 24 Nov 07:01 UTC, Doctor, Retestnpc): all NOT fixed, left in Backlog (also Vignesh FAIL 24 Nov). 429: composer 662x64 in 1084 page (design full width); + now opens menu Upload files/Take a photo/Record audio. 432: centred 600x506 modal + groups OK, no "Create new note" link (footer "1 of 100 clinic templates · Your clinic manages templates"); TEST10 Doctor template perm not checked. 443: Allergies/Conditions pills show for patient with none; AI Summary pill shows (flag said off) with "No recent visit information".
- V2-364 (24 Nov, live index-BqffUSOZ.js): hub defaults Clinical staff Visits ON, Patients ON, Ask AI OFF; TEST10 matrix (rev 3) has all 3 OFF (customised). Clinical login: rail = Calendar only; /visits, /patients, /ask-ai show "You don't have access"; API visits/search + completed + patients/search = 403. Matches config = not a bug. Positive path not run. Jasper OK: "not a bug" comment posted 24 Nov (status unchanged). Visit lists are POST /v2/visits/search|completed.
- V2-554 (24 Nov): Jasper confirmed by hand the new-visit position bug still happens. Visits panel "+" (aria New visit) creates an "Untitled Visit" (Unassigned) instantly, no form: Hawk left 1-2 stray Untitled Visits in TEST10 on 24 Nov.
- V2-603 (2 Dec, Task, Medium, assignee Jasper): Jasper's 10-item visit/consultation list (avatar tooltip, right-click delete, Front desk Delete missing, Context Enter submit, note highlight, auto-size Update Note, unsaved guard + queue for edits/context, instant tabs, context pop-up, one wave loader). Filed as given; not tested.
- Unassigned retest (2 Dec, live build 2 Dec 08:58 UTC; Jasper: move to Testing if fixed, no comments): MOVED to Testing V2-595 (ctx textarea 20px after switch), V2-576 (advice English 2/2;
  regenerated advice drops other drugs + review line, unfiled), V2-582 (error 'User already exists' shows only after Send, Next still advances). NOT FIXED 597, 593, 594 (TEST10 inpatient ON),
  581 (picker 'Staff'/'Org Admin'), 599 (/signup opens while signed in; full signup blocked), 580 (no inviter in bundle). N/A 510 (package task), 604 (empty). Retestnpg paracetamol restored 650 mg.
- Jasper's Backlog page https://claude.ai/artifact/EWPcg4H2dGATCGSCKrAUV5 (Jira-backed, db doc backlog/latest): Jasper 30 Nov wants ONLY status Backlog shown, never Dev Completed/left tickets. 30 Nov: 30 in Backlog.
- Ian Backlog retest (3 Dec, live build 2 Dec 08:58 UTC, Doctor; V2-602 skipped by Jasper): V2-556 FIXED (list view = grid, no overlap at 1440/1280/1024/834); Jasper: DONE + comment with 3 PNGs 3 Dec. NOT: V2-555 (waist/glucose/pain never added; English '142 over 90' + 'pulse rate' land in 'need confirmation' as 'No matching measurement type' though BP/HR fields exist, yet Hindi/short phrasing fills them), V2-557 (confirmation block still under Vitals; Hindi audio gave English fact names, Hindi part not reproduced), V2-559 (summary = whole note sections verbatim, ~180 words, popover 804px), V2-560 (no drag on pills, tabs or View > Sections; no grip/Alt+Arrow), V2-579 (backend develop-v2 94400d7: OPD WhatsApp still only firstName+shortCode). V2-553 BLOCKED (soniox); -20 dB upload transcribed fine. Unapplied vitals API: GET /vitals/encounter/:id/unapplied. Jira media downloads blocked by proxy. Visits made: Retestnpe/npd/npa/npb (uploads), Retestnpg (Not Started).
- V2-524 (25 Nov): still exists per code on develop-v2 (backend dd8977c, web b655c23, 24 Nov): note-render.service.ts writes DEGRADED_SECTION_TEXT as the section body (degraded flag only used for metrics); web app has no special handling. No live repro: no Hawkqa note had a failed section (scanned Recmoreone, Retestnpj/h/i, Visitcheck). Repos ekko-coreservice-nodejs + ekko-web-app cloned shallow at /home/user (read).
- V2-527 hub check (25 Nov, develop-v2 b655c23): hub has NO rule that Visits Display (Orderby/Card Details) must survive logout. design-sweep-2026-11 B1/B3 only say "saved preference"/"saved choices untouched" (B3 = Card Details defaults, Date off). Code keeps them in browser storage (visit-filters:<key>); logout calls clearAllNamespaces() (both storages), so reset on logout = as built. security.md#client-side-phi-storage-is-a-decision-not-a-default requires cleanup on logout for PHI only. Server-side tenant/member preference row exists (design-sweep C2 consultation layout). = product decision, not a clear bug.
- V2-525 retest (28 Nov, live index-DHooZJ_v.js, Doctor; Vignesh FAIL 28 Nov, Backlog; no Jira changes): New Visit path FIXED (?scope=active + sort change keeps status; merge code in visits-route chunk). Session expiry (faked token cache) + Sign in again KEEPS filter. Logout WIPES it (Sv() = clearAllNamespaces in logout; login-return page also calls it) = still fails the ticket's step 4, same product decision as V2-527. Scripts scratch v2525/run.js; account menu item = "Logout". Filter reset to default after.
- 27 Nov retest of 7 reopened (live build 26 Nov 22:06 UTC, Doctor; no Jira changes): PASS V2-301 (typed+PNG show 'Adding to context…'; .txt picked but server 400 'Only JPEG, PNG, PDF, audio' with clear toast, file kept; picker accepts txt/doc/docx/rtf/webp/heic = mismatch, unfiled), V2-321 (Retestnpg suggestions READY; Accept row ~95 ms after PATCH, PATCH ~0.8 s; Sputum culture+Blood cultures accepted). FAIL V2-436 (Advice still no Undo/Redo), V2-544 (two back-to-back 3-min WAV uploads Retestnpf/npg: notes complete, PE+Hb ok, but Follow-up + HPI 'No information recorded', review-in-3-days went to Patient Education). NOT BUILT V2-522 (5-9 Nov visits still Not Started, no cancel reasons, no 48h cap), V2-545 (no idle logout in bundle). BLOCKED V2-531 (live mic: soniox wss refused; no PAUSED visits exist). Tips: first input[type=file] on visit = RECORDING upload (context one has aria 'Attach files to context'); upload = Recording options > .rec-menu 'Upload recording' > dialog 'Upload and generate'. Sonner toast pauses while hovered: move mouse off after clicks. Data: Retestnpc 1 typed + 3 PNG contexts; Retestnpi 14 s stopped live recording. V2-544 26 Nov QA comment holds plaintext passwords (told Jasper).
- V2-507 retest (27 Nov, same build, Doctor; reopened by Vignesh 27 Nov, Backlog, assignee Jasper): NOT reproduced. Paused rec on Retestnpj/Retestnph, then Create > New Visit (bar 'Recording paused · Return to visit · Resume') and panel '+': new visit (Visitcheck 11:47am, Untitled 11:34am) opens, Start Recording usable. Inconclusive: leaving the paused visit sent recording/stop + 'Recording connection failed' bar, likely env (soniox WS refused). Paused-state-kept check needs a local/QA env. Jasper 27 Nov: "this is a bug" (paused rec lost on new visit = FAIL); comment reworded as fail. HUB (ai-hub 5aa2a81): left-panel spec '2026-11-16 V2-439/V2-507 correction' = paused recorder must NOT block opening a new visit; original visit KEEPS recorder, lease, transcript; a second visit CANNOT start a concurrent recorder. recording spec edge row 1: Start on B while A paused is refused 'finish or stop the recording for <A> first'.
- Help menu (`?`, 10 Nov): oracle hub completed/archive/help-and-feedback + ds app-chrome/help-menu. Design gaps already filed V2-452..461, V2-411, V2-139. FILED V2-476 (offline Send stuck,
  auto-sends; 1 real report 'Hawkqa offline test, please ignore' sent), V2-477 (Esc in dropdown closes dialog), V2-478 (Contact support layout). Empty-body POST /feedback = safe permission probe.
- Onboarding retest (10 Nov, live 5 Nov build, 16 Testing tickets, reporter Vignesh, label onboarding; no comments/status changes per RETEST RULE): FIXED 25,265,35,46,41,234,260,261,258(attr only),23;
  Jasper OK: the 10 FIXED moved to DONE 10 Nov with screenshot comments (v2 API wiki !file|thumbnail! renders inline). NOT FIXED 24 (setup-workspace still generic), 257 (Privacy v1.0.0; split to V2-598, which Jasper 2 Dec said is a dup of fixed V2-257: comment posted), 262 (rows kept, msgs still on border = V2-414; PA/Opt now invite OK); BLOCKED 39,49,256 (need new signup + inbox).
  Tricks: +01 'Create a new workspace' = complete-profile form; invite page only right after creating a ws; throwaways 'Hawkqa Onbtest 1110/b/c' made+deleted (legal accept per ws; click .workspace-delete-check).
- V2-43 (12 Nov, IN PROGRESS, assignee Jasper, reopened by Vignesh 6 Nov; live 11 Nov build): oracle hub completed/archive/visit-management (Access table: Doctor clinician
  'defaults to self'; recording start = IN_PROGRESS, note done = PENDING_SIGN_OFF 'Ready for sign-off'). Found: Doctor Create > New Visit opens with Clinician EMPTY (not self) =
  likely still a gap; manual pick works (type 2+ chars). TODO: finish create for Hawkqa Visitcheck (picker = .picker, click text), upload WAV (espeak) and watch status, test
  recording start -> In Consult timing (live mic blocked in cloud: test on Jasper's local http://localhost:5174 in a LOCAL session).
- V2-498 session expiry (23 Nov retest, live index-31Obtk4W.js deployed 20 Nov, Doctor): simulate by setting the auth0spajs token cache
  access/refresh token invalid + expiresAt 1, reload (scratch v2498/run.js). FIXED: loop (2x 403 then stops), styled page on same route, Sign in again
  returns to the patient page, /u/login/password 302. NOT FIXED: stale token cache not cleared (every reload = 2 more 403s). Card sits top-left, no logo.
- Super Admin (hub b51d052, 2 Nov): `super_admin` = seeded system role code (roles.seed.js), Ekko internal, never an editable matrix column; guard lets it through every check. Not customer-assignable: Ekko support gets it only via V2-134 temporary grant (support@ekkomd.com, Admin emails 6-digit OTP, 7 days, revocable in Security; local, not deployed). Spec: features/workspace-support-access. Never verify permissions as super_admin (patient-management spec).
- Signed synthetic visit: upload an espeak-ng consult mp3 (apt install espeak-ng; Recording options > Upload recording, ~35 s). QA doctor profile = Hawkqa Doctor, HQA-000123 (Jasper OK 23 Oct). Upload is disabled once a visit has a recording (Record More = live mic only).
- Calendar (left rail, 4 Nov, 2cefdaa, 8 roles): doc https://claude.ai/artifact/57T5JRsLFd9Rkmi7Ephjzj, 155 cases, Run 1 = 96 run, 58 pass, 8 fail, 30 differ from design.
  Bugs FILED 4 Nov V2-371..376 (Ian, label Calendar): C01 Long procedure booking 500 + drawer stuck; C02 later-day visit offers/accepts Check in + No-show; C03 no-show on checked-in before time;
  C04 other day's visits shown as "Later today"; C05 Esc drops focus; C06 type chips swap. V2-169 covers generic refusal reasons. TEST10 matrix: Schedule ON only Admin + Clinical staff,
  Cancel OFF for all (5 Hawkqa appts on Hawkqa Doctor 4-6 Nov can't be cancelled). Ready to consult = protected (DO-NOT-REGRESS:155). Holidays create = API only (hub open q). Scripts: scratch cal/*.js.
- RETEST 94 (5 Nov, 141a9d2) then VERIFY (6 Nov, a53742c; Jasper OK'd Done, no comments): 77 of 94 now DONE (transition 41; +232, +342 on 6 Nov). V2-328 IN PROGRESS + comment (design: 1 option valid, saves at once). Hub-checked Done: 65, 78 (max age 150), 214 (blank), 223/224 (visit-management),
  229/230 (intake hub; ABHA spec draft), 235 (front desk tabs = Info+Visits). V2-311 DONE at Jasper's ask though NOT fixed (pending-review banner "1 lab tests imported"). Still Testing 16: 64,86,191,193,196,197,201,204,206,215,219-221,315,316,325. TEST10: Jasper turned Optometrist View documents ON (6 Nov); Opaajce has Hawkqa-opt-upload.png. Docs-tab design diffs: V2-109/430/299 moved to IN PROGRESS (Add consent not in ds). 6 Nov: 6 functional fails (315,316,325,197,201,215) fail hub too: 'On hold' comment each, then moved to IN PROGRESS (hub has expected behaviour).
  Open: 197/201 false 409 after own save; 193 dark btn 2.8:1; 204 Edited line; 86 'Checked in' should show Not Started orange (design). Lesson: test the exact boundary (count=1). CSV /home/user/hawk-verify-done-2026-11-06.csv. 9 Nov retest of 10 (index-DrHEb-mp.js): 193+204+86+64 DONE (Jasper, no comments; 64 toast gap + 86 Checked in pill left open); 191 FAIL, 196 PARTIAL (Sign in again after faked 401 = blank page, draft lost), 206 footers, 219-221 BLOCKED (soniox). Data: Hawkqa Recmoreone + Retestnpa..j.
  9 Nov Jasper live-recorded Retestnpj (visit 4e908150): after RECORD MORE (Jasper confirmed) the live note view duplicates sentences until Done = V2-219 NOT fixed in live view (comment + screenshot posted 9 Nov, status left Testing); (CC, PMH, ROS + placeholder) during recording; saved note after Done clean, but
  saved A&P repeats Rx text (in same V2-219 comment, no separate ticket). Read note via GET /v2/notes/get-notes/encounter/:id.
  Users all "Not Joined Yet · Invited" = existing V2-410 (Umashree, Backlog, Low; 9 Nov reconfirmed: API status ACTIVE + names, onboarding_status INVITED). Seen, unfiled: Doctor-only no Space for import; MP3 upload 400 (WAV ok); Admin-only = FD worklist; Clinical staff visits 403; PDF advice overprint. ?current_user_id= scopes API (security suspect; ask Jasper before probing). Tips: page API calls need current_user_id + Bearer; restore intake 'If no preference' to Unassigned; export order via Hawkqa team letterheadLayoutId (restore null); invites to @example.com.
- Browser automation: global Playwright (`npm root -g`), scripts in scratch; rerouting traffic/injecting CORS is blocked (run app locally). Chromium --use-fake-device-for-media-stream + mic permission lets Start/Pause/Resume recording work (27 Nov), but wss://stt-rt.soniox.com is refused by the proxy, so transcription fails and the app soon shows 'Recording connection failed': live-transcript tests are BLOCKED. A tab closed mid-recording locks that visit ~90 s ('Recording session active').

- LESSON (14 Dec): a sweep move to Testing = 'merged, ready for QA', never 'fixed'. V2-517 Vignesh FAIL 12 Dec -> Backlog.
  Hawk retest 14 Dec (web 12 Dec 12:34 UTC, backend develop-v2 8b08d10 has #2046; Doctor, Retestnpc f2c28fa1): 5/5 context runs READY (BP context ok, FAILED not reproduced);
  server goes STALE>QUEUED>GENERATING>READY in ~6-9 s but UI fetches status only every ~15 s, so 'Finding suggested tests…' never shows, card updates ~15-18 s. Manual Rx (Paracetamol) + patient allergy (Penicillin) stay READY:
  by code, fingerprint = visit medicalFacts only (manual Rx rows, patient allergy list not model inputs) = product question, not regression. Out-of-date toast duration Infinity in code. Left Paracetamol Rx + Penicillin allergy on Retestnpc. Jasper asked: FAIL comment posted 14 Dec (id 20190, 2 PNGs), status unchanged.
- PR-merge sweep: gh CLI unusable (GH_TOKEN+GITHUB_TOKEN invalid); attach repos with add_repo (read), then plain `curl https://api.github.com/repos/Aidocscribe/<repo>/pulls?state=closed&base=develop-v2` works via proxy. Grep V2 keys from PR title+branch+body and develop-v2 commit msgs; Jira search/jql + transition id 51 (Testing), REST with JIRA_API_TOKEN. 8 Dec moved 565,563,541,539,536,414,379,292,270,215,560. 12 Dec sweep (70 PRs merged 8-12 Dec) moved 13: V2-68,107,405,436,522,546(was Backlog),563,603,653,666,677,696,697. Later 12 Dec (Jasper): partly merged also -> Testing: V2-517 (web #400; backend #2046 in fact merged 08:09 UTC, before the move), V2-665 (picker #483; poster #469 open). Still Dev Completed, PRs open only: 600 (be#1993, web#427), 602 (be#2008), 607 (web#436), 610 (be#2053, web#437), 699 (be#2049). Left V2-673 (gerrit design-source Backlog task, ref'd by mobile PR #463). 14 Dec sweep (32 PRs merged 12-14 Dec 05:52 UTC) moved 4 Dev Completed: V2-610 (be#2053, web#437), 602 (be#2008), 651 (be#2067, web#504), 687 (web#511). Not moved: V2-517 (Jasper back to Dev Completed 14 Dec; web #508 'Finding suggested tests' OPEN), 678 (In Progress task). 703/575/706 already Testing, 665/596 Done. V2-563/V2-544 descriptions hold plaintext QA passwords (told Jasper).
- Backlog merge check (21 Dec): 93 in Backlog, 33 linked to PRs. Compare merge time with the LAST move to Backlog (Jira changelog): most were merged, then QA-failed back. Merged AFTER last Backlog move: V2-603 (be#2104 15 Dec), V2-667 (be#2111 10:07, 14 min after reopen), V2-747 (be#2126, never moved). V2-673 web#463 (gerrit). Jasper OK: 603, 667, 747 MOVED to Testing 21 Dec (no comments); 673 left. Open PRs only: 720,721,722,724, 742 follow-up web#542. Body mentions that are NOT fixes: 522 in web#427, 579 in be#2079, 586, 758 (web#549 excludes it), 766 (web#553 excludes it). Script: match title/branch/body + commit msgs, then changelog.
- Retest of those 10 (8 Dec, web build 7 Dec 03:50, api-dev2 has 2 Dec+ backend: upload state has noteIncomplete; no status changes): FIXED 565, 539, 536, 414 (6px; copy 'email' vs design 'email address'), 379, 270 (+V2-269 Rx), 215 (default letterhead only). PARTIAL 541 (rows clean; Duration empty, no warning-signs row for SpO2 78), 292 (API: Opt lab 201; UI blocked: TEST10 Opt View labs OFF; Opt can create/delete labs on unlinked visit while read = 403). NOT FIXED 563 wider (PA in Ram's Team only, my-doctors empty, yet sees 100 visits of 5 doctors incl Hawkqa Doctor, full transcript + Sign off; exact 'non-member doctor' case BLOCKED in TEST10). NEW unfiled: Update advice wipes all other advice rows (Retestnpd 46ae3d5d left with EMPTY advice); PA clinician picker no matches; 'Lab suggestions couldn't be generated' toast; signed visit still shows Add Labs/Advice; export API gives DRAFT PDF for unsigned visit. Data: visits 7046d145 (Retestnpe), 46ae3d5d, 06c63cd4 (Retestnpa), fc39a3d2 (Visitcheck, Opt care team); throwaway ws 'Hawkqa Invitetest 1208' + 'Hawkqa Delete 1207' on +00 undeletable (DELETE 500 = V2-315). +00 is now Org Admin + Doctor, +04 Org Admin.

- Merged-but-not-moved check (8 Dec): only V2-619 (Backlog) has merged develop-v2 work (web #451, backend #2011), but both repos hold a V2-619 REVERT (Calendar stays open for scheduling-only users per V2-166), so it is likely not fixed by design. V2-533 Dev Completed: backend reworked to keep degraded upload FAILED; web #346 open. V2-443/V2-54: only pre-reopen commits. Not moved.
- Jasper's tickets (8 Dec, assignee=currentUser): 160 = 71 Done, 54 Testing, 20 Dev Completed, 8 On Hold, 4 Backlog, 2 Selected, 1 Spec Complete. None of the not-Testing ones has a new develop-v2 merge (only V2-533 reworked; V2-160/419 commits are Oct-Nov, before On Hold). Dev Completed with no PR found: 521, 530, 645, 646, 649.
- Dev Completed retest (8 Dec, web build 8 Dec 08:55 UTC; Jasper: merged Dev Completed -> Testing, never Done; V2-533 moved to Testing 8 Dec): of Jasper's 20 Dev Completed, only V2-533 has merged develop-v2 work (be #1927, reworked 1 Dec per Jasper: degraded note stays FAILED + noteIncomplete). Live on Retestnpe 7046d145: state FAILED, noteIncomplete true, transcript+note present, Physical Examination 'could not be written', banner 'note could not be updated automatically', upload dialog 'Recording processing did not finish' = ticket's actual result. Find upload states: d/scan.js (scratch). Visit route = /visits/:enc/view (wait ~25 s).
- V2-663 FILED 8 Dec (Medium, Calendar, Jasper): Calendar UI/UX vs ds (main a1ea43e, modules-proto/dashboard/calendar, final 23 Oct), 8 design|live PNGs (scratch cald/). Gaps: side-panel Team/Dept/Doctor calendars+Manage calendar (design: filters in main header, none for Doctor), clickable stat tiles, no list search/filter, Day column headers lack status/count, Week = per-doctor time grid (design Counts/Availability/One doctor), Month = visit chips (design per-doctor counts), visit = centred modal w/ Go to visit only (design quick card Check in/Reschedule/Cancel), Time off/Hours/Holidays = centred modals, native select+date (design right drawers), FD Time off+Hours disabled. Excluded: Schedule Visit (V2-445), Ready to consult tile (protected).
- V2-652 FILED 8 Dec (Medium, Visits, Jasper): Prescription shows no brand (table = generic only, Manufacturer empty; search = SNOMED generics only via /prescriptions/suggestions; brand 'dolo' finds Nadolol; /v2/drugs/search returns drugs:[] always). Oracle: ds visits/doctor/consultation-tab/prescription (generic + muted brand + RxN chip; search matches generic OR brand). Rx read = GET /prescriptions/generate-prescription/:encId (brand/drug_id null on AI rows). Retestnpg 5d191336 has 4 rows (untouched).

- V2-436 retest (15 Dec, dev2 build 15 Dec 09:31 UTC, Doctor, Visitcheck fc39a3d2 Consultation > Patient Advice; PR #460 merged 11 Dec): Comment 19963 (no Advice Undo/Redo) FIXED, group present (#card-advice [data-undo]). STILL FAILS (Vignesh 12 Dec): Redo of an undone add -> PUT /patient-advice/encounter/:id/rows 500 (3/3); Undo of a removed row -> 500 (1/1); banner 'advice save could not be confirmed', autosave then stops. Add + Undo-of-add = 200. History is session-only. Row remove = 'Remove advice: <text>', no confirm. Test rows cleaned (advice empty). Evidence /home/user/v2-436.

## V2 testing facts (from dev @ a1bd5af, 2026-09-17)
- **Spec knowledge (26 Oct): `v2-knowledge/00-INDEX.md`** (+6 digests). `main` .ai is stale; read .ai on ian-v2-lane.
  Jasper 30 Oct: for every module, take module knowledge from the AI Hub (.ai/features/<slug>) AND the ekko-ds design-spec.
- Vitest 3 + jsdom + RTL + user-event + MSW 2; about 134 test files, co-located under `src/features/**`. Run `npm run test:run` (`npm test` is watch mode).
- `src/test/setup.ts`: `matchMedia` defaults to non-matching, and MSW unhandled requests are `bypass`. Helpers in `src/test/utils.tsx`: `makePermissionsValue`, `makeTestQueryClient`.
- Contract gate: `npm run contract:check` + `npx vitest run src/test/contract/`. It is CI's only cross-check with the backend; six mismatches once shipped past mocked tests.
- **No Playwright in V2 yet.** Proposing it is open; it is not added.
- Specs: `.ai/features/<slug>/spec.md`. Status values on dev are `draft | backlog | in-development | done` (older syncs used `in-build` / `shipped`). Plans and HAZARDS live in `plans/<feature>/`.
- `DEBT.md`: `src/ekko-ds/MANIFEST` line order varies by machine collation. That is known and benign; don't report it as a bug.

## Patients module (researched 2026-10-21 on `codex/v2-23-mobile-validation` @ 2c09e2a)
- Test suite (218 cases, IDs `PAT-<AREA>-NNN`): Claude Doc https://claude.ai/artifact/C9LauSqX9So2t3rPcBpMhd
- Hub spec `features/patient-management/spec.md` is NOT synced into the repo (.ai is one commit behind hub); read acceptance criteria via `plans/patient-management/*` and `DEBT.md`.
- Backend `ekko-coreService-nodejs` `main` has NO `/v2/*` routes; the app's /v2/patients calls come from an
  unmerged backend branch (#1545 lineage). Backend rules from `main` (/patients) are second-hand for api-dev2.
- CONFIRMED live 2026-10-22: roster "+" (aria "New patient") navigates to `/visits/new?newPatient=1&from=/patients`;
  rail switches to Visits; after "Create patient" (201) the drawer becomes "New visit" with the patient bound; Esc
  didn't close it. Design (IS §12, roster spec) expects a standalone Create New Patient drawer that toasts
  "Patient created ✓" and closes. Drawer header back/close icons render as blank squares.
- Create patient lives in the New visit drawer (`/visits/new?newPatient=1`); ekko-ds NewPatientDrawer/ABHA not wired.
- Edit = PATCH `/v2/patients/:id/profile` with `revision` (409 on conflict), though DEBT.md says read-only. Asked Jasper.
- Older backend (main) suspects: `?current_user_id=` impersonation, gender missing → 500, unvalidated sort_by → 500, unbounded limit, stack traces in error bodies, no audit except patient view, mime type trusted, no virus scan.

### Run 1 (2026-10-21, build 2c09e2a, TEST10): 126 pass, 61 fail, 18 blocked, 13 not run of 218
- Results tab "Run 1 results" in the suite doc (43 bugs B01-B43 with a Status dropdown). Raw: scratchpad run1/merged.json.
- Top bugs: B01 S1 logout aborted 6/10, app silently signs back in; B02 S2 /v2/patients/search returns no
  hasMore/nextCursor (roster stuck at 20, documents at 24); B03 S2 api-dev2 error bodies carry stack traces and
  `toApiError` shows `body.error` when `message` is an array; B04 S2 visit-preview + consent caches survive patient
  switch; B05 S2 vital chips use input limits not clinical ranges; B06 S2 same-date vitals out of order;
  B07 S2 double-submit creates two patients; B08 no duplicate check; B09 app 25 MB vs server 10 MB upload cap.
- Gates on 2c09e2a: 2019 tests pass, contract 26/26 (pinned to backend codex/v2-23-mobile-validation @ d4196c8f;
  checks requests only), build and lint pass. setup.ts fails tests on unhandled requests (afterEach), not pure bypass.
- Test data left in TEST10: 27 synthetic "Hawkqa" patients (ids in scratchpad run1/B/created.json, run1/C/created.json).
  App has no patient delete; the API delete needs patient.delete (org admin has it, doctor doesn't).
- Doctor: patient.read, no patient.delete/restore, calendar.schedule=false. Playwright storage state omits workspace: pick TEST10.
- 12 security-probe cases need Jasper's explicit sign-off before running against api-dev2.
- New component tests (111, 21 failing on real bugs) kept outside the repo: scratchpad run1/hawk-tests/__hawk__/.
  Never push them to codex/v2-23-mobile-validation (Ian's branch); ask before any team branch.

### Onboarding (2026-10-22, Jira V2-24)
- Filed V2-64 (Bug, Medium, labels Medium+Patients, assignee Ian Calvin Jacob): Patients "+" opens the visit flow.
  TICKET CONTENT RULE (Jasper, 2026-10-23): write only the issue, steps, actual result, expected behavior and the
  evidence (screenshots). NO recommended fixes, code pointers, root causes, file names or solutions. Focus on the issue.
  Every ticket Hawk files starts with an info panel, exactly: "Reported by Jasper P's Agent AI testing agent (built on
  Claude Code), filed on Jasper's behalf. Questions go to Jasper P." (Jasper, changed 2026-10-28; no "Hawk QA"). Edit descriptions that hold images as ADF (keep the media ids) or the images break; markdown edits are unsafe there.
  Bulk bugs with screenshots: `python3 tools/jira_bug.py bugs.json` (create + attach, attribution panel added; **bold**, "1." and "- " lists render since 10 Nov),
  `--attach KEY files...`, `--check`. Needs env JIRA_API_TOKEN (JIRA_EMAIL defaults to jasper.p@ekkomd.com). JIRA_API_TOKEN works in Hawk sessions started after it was saved (/myself 200; CREATE_ISSUES+ATTACHMENTS granted).
  Jira link API: {type:Blocks, inwardIssue:A, outwardIssue:B} means A blocks B.
  Before filing, JQL-search V2 for duplicates AND check ekko-ds/spec/DEBT: design-defined or undrawn behaviour is not an app bug.
  RETEST RULE (Jasper, 5 Nov): when retesting, never comment on or change ticket status; give Jasper fixed / not fixed lists, he decides.
  Mask emails with Playwright screenshot `mask`. Severity map: S1 Highest, S2 High, S3 Medium (labels = priority + Patients).
### Patients Run 1 filing (2026-10-22)
- B01 = existing V2-37 (Hawk comment + 10/10 repro evidence added). S2: B02 V2-65, B03 V2-66, B04 V2-67, B05 V2-68,
  B06 V2-69, B07 V2-70, B08 V2-71, B09 V2-72, B10 V2-73. S3: B11 V2-74, B12 V2-75, B13 V2-76, B15 V2-77 (blocked by
  V2-65), B16 V2-78, B19 V2-79 (rel V2-43), B20 V2-80, B22 V2-81, B23 V2-82, B24 V2-83, B25 V2-84, B29 V2-85, B31 V2-86, B32 V2-87.
- S3 not filed: B18/B30/B34 not reproduced on 22 Oct build; B14 undrawn in design (parked item); B21 matches ekko-ds
  PatientRow (name over id); B33 is spec (global-search-compliance-fixes Fix B); B17 blocked (no account without patient access).
- S4 (Low): B35 V2-91, B36 V2-92, B37 V2-93, B39 V2-94. Not reproduced: B41 (rail ring now shows), B42. B40 tablet-only,
  B43 spec question (unfiled). B38 copy breaks live in ekko-ds (and src/design-adapters copies them): goes to ds proposal.
- ekko-ds proposals still to raise: B10 `.pi-flag-x {display:none}`; B26 contrast (--gray-400 stat label 2.43:1, primary
  button 4.43:1 at 12px); B38 copy (UploadDocumentsDialog em dash, "Search documents..", "Visit Date" on patient docs,
  "No X-ray on file for this visit" on patient page, title case "Upload Files"/"Total Visits").
- src/design-adapters/ = Ian's app-owned copies of ekko-ds components (not vendored); fixes there are app work.
- 2026-10-22 V2-99 (Highest, Onboarding): new invitees 500 on legal "Accept and continue". Backend 482d9e10 requires ACTIVE
  membership (legal-documents.repository.ts:132) but invitees are PENDING until invites/:id/accept; app gates invite pages
  behind RequireLegalAcceptance. Repro'd by backend unit test (mocked Prisma). Live repro needs an invite inbox Hawk lacks.
  Backend unit tests: ts-jest OOMs on full typecheck; use a scratch jest config with isolatedModules + diagnostics off.
- Design oracle for Patients: modules-proto/dashboard/patients/*/images/*.png are 2880x1800 renders of each state; compare
  side by side with app 1440 shots (crop design at 2x). Patients design diff filed as V2-109 (7 sheets attached).
- Test data in TEST10 (22 Oct): KVFU-00000T..Z (Sprobe, Sdouble x2, Sdup x2, Bartholomew long name, Stitle) + 2 PNG docs on Sprobe, 2 visits + vitals
  on Visitcheck, allergy on Sprobe. Vitals: fill inputs by aria-label (index fill hits HBA1C).
- 22 Oct ~06:53 UTC: new app-dev2 build (Ian, likely e6a4ab1, new login-return page). Auth0 now via custom domain
  auth-dev.ekkomd.com; ~30 min outage before that (ACUL needs custom domain). Login helper must not wait for *.auth0.com.
  The Atlassian connector cannot upload attachments; screenshots must be attached by hand in Jira.
  Ian 712020:21f98651-e8e9-4500-838e-0ec097ca9278; Ram (ramavigneshwaran.p) 712020:81f4f6d6-0ae8-4ea0-a304-89ec980f41f0. Labels = priority + area.
  Jasper's token lacks Modify Reporter: reporter can't be set to others (23 Oct; Sajiv's 6 filed V2-219..224, panel names Ram).
- Jira: site scribeai-2024.atlassian.net, project V2 (V2 bugs, Ian Calvin Jacob assignee on V2-24).
- V2-24: create-account shows only "Fill in all required fields above." (`create-account-page.tsx:171`); `ObField` has an
  `error` prop but only the phone field gets one. Same pattern in setup-workspace ("Fill in workspace name and specialty.").
- Design oracle (`modules-proto/onboarding/onboarding.html` OB._checks/_setError/_announce): per-field messages
  ("Enter your first name", "Enter your last name", "Enter a valid phone number", "Choose your role",
  "Enter your registration number"), red box + aria-invalid + aria-describedby, Continue stays enabled and refuses,
  first invalid field focused, live region "N fields need attention before you can continue", all fields re-check on input.

## Design-system notes
- Feedback states (Jasper, 2026-10-21: "the design system has the UI for all failure and success states"):
  success = toast with design copy ending "✓" ("Basic information saved ✓", "Patient created ✓"); refusal = toast naming
  what went wrong and the limit; persistent failure = `Alert` (info/warning/success/error tones); drawer problem with an
  action = `DrawerBanner`; held work = top bar sync icon ("Syncing" / "Sync error"); loading = skeletons. Judge app
  feedback against these. Patients specs still list undrawn states (validation/save failure in Patient Info, roster
  failed load, empty Documents, unopenable file): expect the general parts, confirm with design.
- App gap (code, 2026-10-21): Patient Info profile save shows no success toast; design says "… information saved ✓".
- Breakpoints: 1120 / 1024 (overlays; test exactly 1024) / 1000 / 480 floor (the dashboard has no phone design) /
  580 for onboarding.

## Open items
- [ ] Merge `ekko-web-app` PR #77 (and `jasatekkomd/Hawk` PR #1).
- [ ] Jasper: rotate the QA password (shared in chat 21 Oct) and revoke the Jira token pasted 22 Oct; keep both only in the Hawk env.
- [ ] Rotate the credentials committed in `ekko-test-automation`.
- [ ] **Parked (Jasper, 21 Oct):** confirm with Anbuu the ekko-ds treatment/copy for 5 undrawn Patients failure states (Patient Info
  validation + save failure, roster load failure, empty Documents, unopenable file), then update PAT-UX-028.
- [ ] Fix `DEV_V2_VITE_CORE_SERVICE_URL` for app-dev-v2 or retire it. Doctor-only account on api-dev still missing.

## Release paths (11 Dec 2026)
- PROD V2 (17 Dec): web app2.ekkomd.com (release-v2 web ce1bfb6, 15 Dec), api api2.ekkomd.com (backend release-v2 16a2be9 v2.20261215.3, 34 commits behind develop-v2). PA/Optometrist dev-vs-prod = config, not code: dev2 V2_FREE_TESTING=true exempts V2 invites (userdetails.service.ts ~162) from paid-plan gate; prod launch.cjs REFUSES V2_FREE_TESTING/BYPASS_PAYMENT_RESTRICTIONS, so invite/grant of PA or Optometrist needs a non-Free ACTIVE licence (hasActivePaidPlan) or tenant is_payment_required=false / payments waived. Role-change path (validatePaidPlanRoles) has no exemption even on dev. Never test on prod (no prod accounts).
- **app-dev2 is built from `develop-v2` HEAD**, not `dev` (dev is stale, a1bd5af). Verify a merge is live by grepping the bundle (fetch index JS, then every `assets/*.js` it names, plus the lazy `visits-route-*.js`), e.g. PR #453 strings were present at last-modified 10 Dec 20:25 UTC.
- **Production is pinned, not auto-deployed**: `develop-v2:deploy/v2-prod/web-candidate.json` holds the source commit. Stage workflow runs only when that file changes. On 11 Dec it pointed at a28fe801 (PR #462, 9 Dec), so merges after it (e.g. PR #453, merged 10 Dec 16:55 UTC) are NOT on prod until the descriptor is bumped.
- Clone ekko-web-app with `git clone --depth 1`; `gh` needs `env -u GH_TOKEN`; use `git fetch --depth=N origin <branch>:<branch>` for develop-v2 and PR heads (`refs/pull/N/head`).
- Rx drug picker (11 Dec, develop-v2): drug_name search = POST /prescriptions/suggestions (backend calls external VeraTerm via PRESCRIPTION_VERATERM_URL/KEY; unset = 'disabled'), merged with /v2/drugs/search ONLY for tenant_owned rows (medicine-suggestions.api.ts). Shared catalogue brands never reach the picker; VeraTerm drug_name terms are generic-level, so brand never shows. V2-652 is partly backend/config: confirm dev2 VeraTerm env with the backend owner.
- V2-652 tests (11 Dec, dev2 build 10 Dec 20:25 UTC, Doctor, Retestnpc, test rows removed): workspace brands DISPLAY correctly (pick 'Hawkqa Calpol A' -> 'Hawkqa Paracetamol' + brand line). VeraTerm IS configured on dev2 (/prescriptions/suggestions returns 'available', SNOMEDCT only). /v2/drugs/search matches workspace brands by prefix ('hawkqa' -> 5 drugs) but returns [] for 'paracetamol', 'dolo', 'crocin', 'metformin', so no shared catalogue brands are visible here. Brand names not in TEST10's catalogue cannot show. Result: not a display bug, a catalogue-coverage/source gap (plus the brand field is never queried for Rx rows).
- Live brand search (11 Dec, dev2, Doctor): crocin, dolo 650, calpol, augmentin, combiflam, brufen, azithral, pan 40 -> catalogue [] and suggestions SNOMED generics only, several unrelated (augmentin -> Gentian violet, calpol -> Eucalyptol). Only workspace brands (hawkqa calpol) return a brand. Rx table has no Brand input, so the INDIA_DRUG brand field is never reached from Rx rows (not tested).
- Optometry tab vs ds (11 Dec, dev2, Doctor, Retestnpc, toggled back off): V2-677 already exists (created 11 Dec by Umashree, Backlog, Lowest, not measured) so no new ticket filed without Jasper's OK. Live: Add menu item 'Optometry' (Visual acuity, refraction, IOP); tab bar = Import examination / Download saved examination / Print saved examination / native Examination date select; 13 folded single-width cards, no Summary, no Capture/Upload/View, no jump list. Design (modules-proto/dashboard/visits/doctor/optometry-tab/design-spec.md): 29 sections in two-card pairs, bar = jump trigger + ✦Summary + Capture/Upload/View, Chief complaints + Vision open, Pediatric hidden for adults, Cards/Checklist layout.
- V2-270 retest (11 Dec, dev2 build 10 Dec 20:25 UTC, Doctor, Retestnpc Consultation > Labs; test labs removed, section empty again): Undo/Redo step ONE change at a time (renames, row add/remove), not all changes at once. Repeat labs stays visible but toggles disabled (not removed). Not reproduced as written; the 'removes all' and 'disappears' claims did not occur in this sequence. Undo/Redo history is client-side (lost on reload). Note: undo can restore older 24 Nov lab rows ('Hawkqa').
- V2-270 exact-steps retest (11 Dec, dev2, Doctor, Retestnpc): add 2 labs, rename one, Undo x2, Redo x2 = one change per step; Repeat labs stayed enabled. NOT reproduced. Undo/Redo lost after reload (client-side).
- V2-297 (11 Dec): no Team Labs control anywhere on Retestnpc Consultation (no matching text). Blocked: needs a visit that shows Team Labs.
- Remove order (Labs): row stays on screen until page reload, though the server removes it (fresh load empty). Observation only.
- Labs rows reorder after each save on this visit. Clean up test rows with Remove order + reload check.
