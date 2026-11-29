# HANDOFF — BOOKSY-PAYMENT-DISPLAY (2026-11-27, updated 2026-11-29) · RELEASED `98e0efe41e0d8b29` (29 Nov 18:13Z) from `60a10946`; MAIN TWIN DONE `e52a3689`, claim closed `599373ad`

**Status:** `IN_PROGRESS` (local). Branch `work/booksy-payment-display`, worktree `~/release-work/booksy-payment-display-20261127/wt`, base = live Admin source `5b7cae07` (R-2026-11-26-A lineage). Claim `BOOKSY-PAYMENT-DISPLAY--alish--booksy-payment-display.claim` pushed to main (`5068742e`), `working`, 4 paths. **No product push, no deploy, no mail, no data/settings write, no import/replay.**

## 1. What was proven (read-only, 27 Nov)
- The reported booking (Booksy, £32) is stored correctly: `price £32.00`, `paymentType DEPOSIT`, `paidAmount 10`, `platformDepositAmount 10`, `CONFIRMED`, created 22 Nov 19:30:24Z, doc last written 19:30:28Z, no `discount`, no `updatedAt`. External evidence (Booksy): £10 paid 22 Nov 19:29, £22 at venue. **No import error.**
- Whitecross Booksy bookings: 118; open (not checked-out/cancelled): 2, both with a stored positive deposit and consistent fields. Zero-payment open candidates: **0**. No evidence of bulk change.
- `settings.platforms.booksy` now: `paymentType deposit`, `depositAmount 10`, `depositEnabled true`; doc `updateTime` 25 Nov 14:29:04Z. Who/what wrote it is **not established** (no audit row exists for platform payment settings).
- Real Admin (`hub.salown.com/app`, owner session, new tab): the Bookings panel for this booking rendered Total £32.00 · Deposit paid −£10.00 · Remaining at venue £22.00. The owner then reported the deposit was missing after a hard refresh and visible after sign-out/sign-in. **The cause of the earlier session symptom was NOT verified** (not concluded to be cache; tenantId vs `getActiveTenant()` and the raw settings path were not read in the browser).
- Client history ("£10.00 prepayment recorded (not verified)") reads stored fields via `resolvePrePaidAmount` — correct, no setting involved.

## 2. Defect fixed (design, reproduced with the real panel on `5b7cae07`)
The Admin `BookingDetailPanel` platform payment block chose its layout from the CURRENT platform setting and, in the deposit layout, filled a missing stored deposit from the setting's amount:
- stored £10 + `pay_at_venue` → "Payment due £32 / Pay at venue", deposit hidden; stored £10 + `prepaid` → "Prepaid £32";
- stored zero + `deposit` → "Deposit paid −£10 / Remaining £22" (a collection invented from config); stored zero + `prepaid` → "Prepaid £32".

## 3. Fix (`platformPaymentSummary.tsx`, `BookingDetailPanel.tsx` only)
- `readStoredPrepayment(booking)` → `recorded` (positive `platformDepositAmount`, else `paidAmount`) · `zero` (stored numeric 0) · `unknown` (no usable field).
- `readPlatformDepositSummary` ignores the setting's deposit (third arg kept for compatibility); `PlatformDepositRows` shows: recorded → Total · Deposit paid · Remaining; zero → "Prepayment: None recorded" + Remaining = total; unknown → "Prepayment: Not recorded", **no remaining figure**.
- Panel layout: deposit setting or a partial recorded prepayment → rows; recorded ≥ total (and not deposit setting) → existing Prepaid row; prepaid setting with nothing recorded → rows (not "Prepaid £price") unless the booking itself says `twPaymentMode: prepaid`; pay_at_venue with nothing recorded → unchanged "Payment due".
- Labels never claim processor verification. CHECKED_OUT path untouched (the block is the pre-checkout one).

## 4. Verification
- `BookingDetailPanelPlatformPayment.test.tsx` (new, REAL panel in jsdom, Firebase mocked, synthetic data, no contact fields) + updated `platformPaymentSummary.test.tsx`: **29/29 pass**.
- **Negative control:** the same tests against the previous `BookingDetailPanel.tsx`/`platformPaymentSummary.tsx`: **12 fail** (incl. stored £10 under pay_at_venue and prepaid, zero/unknown under deposit/prepaid).
- eslint on the 4 files: clean. `npm run build` (Admin): OK. `tsc --noEmit`: no error in the changed source; the new test shares the existing "Cannot find module '@testing-library/react'" error (18 such in the repo — package not in `package.json`).
- Test harness note: jsdom 29.1.1 / @testing-library/react 16.3.3 / dom 10.4.2 are NOT in `package.json`; run via a local vitest config aliasing them (kept untracked: `vitest.panel.local.config.ts`, not committed). Not run: full suite, emulator, signed-in browser on the fixed build.

## 5. Open / deliberately not touched
1. **Prepaid checkout fallback (OPEN RISK, separate):** `resolveDeskPrePaid` (shared with the Staff sheet through `resolvePrePaidAmount`) treats the booking price as already paid when the platform setting is `prepaid` and nothing is stored (stored-zero + prepaid → £32 pre-paid at the desk). Not changed; needs its own decision on the shared payment contract.
2. **Staff readers** (BookingDetailSheet / CheckoutSheet) were not compared against this matrix.
3. Cause of the owner's earlier "deposit not shown after hard refresh" session: **unverified**.
4. Release decision for `cb7ed249` (Admin hosting only, from live lineage `5b7cae07`); release needs its own claim/ledger row; main twin to follow. Claim stays `working` until then.
5. Carry-overs: BOOKSY-SETTINGS-SAVE demo-tenant Save test PENDING; per-service Booksy payment rule + parser `36a03648` (BOOKSY-MULTISERVICE) unchanged.

---
# 6. RELEASE CANDIDATE (2026-11-29 17:40–18:10Z) — rebased onto the CURRENT live Admin source

**Do NOT release `cb7ed249` (base `5b7cae07`, obsolete).** Live Admin moved: `hosting:salown` = version **`cfdd57a7a78dadd1`** (28 Nov 20:56:59Z; previous `b996a02830317e86` → `f342df4f344d89aa` → `9a22c6990ac8e34c`). Its source pin is `release/christmas-schedule-sendnext-admin-gate-on-live-92a359de` @ `baecd2033865054e33360f5dfc2c744d6aebd4e6` (records: `~/release-work/christmas-campaign-20261126/RELEASE-PINS.md`). `5b7cae07` is an ancestor of it; the delta contains Schedule (CampaignSchedulePanel + SendNext gate), the public-salon `exists()` fix (resolvePublicSalon / PublicSalonRoute), christmasTemplate, i18n — **none touches my 4 files**.

| Item | Value |
|---|---|
| Release branch (LOCAL, not pushed) | `release/booksy-payment-display-on-live-baecd203` |
| Pinned source | commit `60a1094652b996365211a9c9036d4f14b6d3289b`, tree `3f7c220927af97a23a2dcbe86f0f5d1394137d66`, parent `baecd2033865054e33360f5dfc2c744d6aebd4e6` (live pin) |
| Delta vs live pin | 4 files, +177/−18: `BookingDetailPanel.tsx`, `platformPaymentSummary.tsx`, `platformPaymentSummary.test.tsx`, new `BookingDetailPanelPlatformPayment.test.tsx` (same content as `cb7ed249`, cherry-picked clean, no conflicts) |
| Worktrees | `~/release-work/booksy-payment-display-20261127/rel` (candidate), `…/base` (live pin, comparison) |
| Target | `hosting:salown` ONLY. Not deployed: any function, Staff (`salown-staff`), rules, config, scheduler, other sites |
| Rollback | re-release version `cfdd57a7a78dadd1` (current live; not executed) |

## 6.1 Live state re-checked now
- Hosting API: `salown` live release = `cfdd57a7a78dadd1`, FINALIZED, DEPLOY, 2026-11-28T20:56:59Z; no newer release.
- **Served bytes vs the Christmas Admin manifest: 102/102 SHA-256 equal** (fetched from salown.com). So the live source pin above is the real lineage.
- origin/main `d376a589`. Active claims: BOOKSY-MULTISERVICE (parser), BOOKSY-PAYMENT-DISPLAY (mine, `working`, 4 paths, unchanged), SAAS-OWNER-INVITE-R1 (blocked), SEC-P0-STORAGE-BOOKING, STAFF-NATIVE-D1-P0, WHATSAPP-B7 (blocked). CHRISTMAS-PLANNER claim is gone. No claim overlaps my paths.
- **Marketing schedule-edit session:** worktree `~/release-work/schedule-edit-20261129`, branch `work/schedule-edit` at `d376a589`, clean, **no commits, no claim yet**. It will likely edit `CampaignSchedulePanel*`/campaign UI — no path overlap with mine. Release-window rule: whoever deploys second must re-pin on the then-live version; **re-check the live version immediately before deploying** (if it is no longer `cfdd57a7a78dadd1`, stop and re-base). Christmas batch 3 sends 2026-11-30 15:00Z — do not deploy Admin 14:50–15:30Z that day (Worker/Admin share the send window); batch 2 (29 Nov 15:00Z) is past.

## 6.2 Verification (toolchain recorded)
Node v24.14.1 · npm 11.11.0 · vite 8.0.14 · vitest 4.1.9 · typescript 6.0.3 · eslint 10.4.1 · `package-lock.json` sha256 `7e0188504d06adc97f5e0917c0b57a6e6207b72650bde4c91abd57580698302e` · `npm ci` (clean) before the build. **Test dependencies NOT in `package.json`:** jsdom 29.1.1, @testing-library/react 16.3.3, @testing-library/dom 10.4.2 — installed OUTSIDE the repo (scratch dir) and wired through an untracked vitest config (`rel/vitest.local.config.ts`, default env `node`, jsdom via per-file docblock); never committed. This is a missing dependency of the repo's existing DOM tests too, not a pass for it.
- **29 payment tests** (`BookingDetailPanelPlatformPayment` + `platformPaymentSummary`): **29/29 pass** on the candidate.
- **Related regressions** (23 files: Schedule/SendNext UI, public-salon, settings save, BookingDetailPanel readers, checkout/prepaid, unpaid state): candidate **457 tests pass**, 2 suite-level load failures; base `baecd203` same run: **428 pass, the SAME 2 load failures** (no regressions, +29 new): (a) `CampaignSchedulePanel.dom.test.tsx` needs `functions/lib/marketing/campaignSchedulePlan.js`, which does not exist in this lineage's functions tree; **re-run with the planner transpiled from the live functions pin `08b146b9` (tsc 6.0.3, commonjs): 45/45 pass on the candidate**; (b) `futureStartKadimReaders.test.ts` imports `../staff/lib/staffCutoff`, absent in this lineage (pre-existing on base).
- eslint on the 4 files: clean (exit 0). `tsc --noEmit`: `src/` errors 56 on the candidate; the only error not environmental-equal is the new test's `@testing-library/react` module-not-found (same class as 17 existing ones); **0 errors in `BookingDetailPanel.tsx` / `platformPaymentSummary.tsx`**. (The base worktree had no `functions/node_modules`, so its raw count (105) is not comparable.)
- Not run: full vitest suite, emulator suites, signed-in browser on the built candidate.

## 6.3 Reproducible build + manifest
- Clean `npm ci` → `npm run build` twice: **both builds byte-identical** (102 files, per-file SHA-256 equal).
- **Method check:** a clean build of the LIVE pin `baecd203` reproduces the live manifest **102/102 exactly** → this toolchain reproduces production bytes.
- Candidate vs live pin build: 30 lazy chunks were renamed (content hash cascade from `index`), `index.html`/`reset-password.html` only reference the new names; after normalising the renamed references **the only chunk whose content differs is the main `index` chunk (+764 bytes = the payment block)**; the Schedule/SendNext bundle (`salownCampaignScheduleSendNext`, `…Create`) is present; the new strings "None recorded"/"Not recorded" are present only in the candidate.
- Manifest (same format as `admin-hosting-manifest.json`): `~/release-work/booksy-payment-display-20261127/release-prep/admin-hosting-manifest.json` (file sha256 `197fd818bfdf2df140c32290eb776822f983ee09d12046b99cdc5173800ecc20`; digest of the path→raw map with `json.dumps(sort_keys=True)`: `fc5ef67fcda72f865db97afadcfce54fa67d38f376b9cc762166bbde1d5b39f5`; the live manifest's recorded digest `e34bf7da…` uses a method I could not reproduce — compare per file, not by digest). Public entry hashes (candidate): see the manifest; `index.html` changes only in its entry script name.

## 6.4 Concrete release approval requested (NOT executed)
Approve **`hosting:salown` only** from pin `60a10946…` (tree `3f7c2209…`) built clean from `release/booksy-payment-display-on-live-baecd203`, deploy from a CLEAN checkout of that exact commit; immediately before: re-read the live version (must be `cfdd57a7a78dadd1`, else stop). After: served bytes must equal the manifest 102/102; owner opens the Antonio booking (Total £32 / Deposit paid −£10 / Remaining £22) in Bookings and in the calendar sidebar; ledger row `R-2026-11-29-?` with rollback `cfdd57a7a78dadd1`; **then** main twin (separate step: cherry-pick `60a10946` onto main on top of `d376a589`, expect no conflict, update claim/ROADMAP, release the claim). Update the claim note (still names base `5b7cae07`) at that time.
**Still open and separate:** prepaid checkout fallback (`resolveDeskPrePaid`/`resolvePrePaidAmount` treat the booking price as paid under a `prepaid` setting with nothing stored); Staff readers not compared; cause of the owner's earlier stale display unverified.

---
# 7. RELEASED (2026-11-29 18:13Z) — see RELEASE_LEDGER `R-2026-11-29-A`
- `hosting:salown` `cfdd57a7a78dadd1` → **`98e0efe41e0d8b29`**, pin `60a1094652b996365211a9c9036d4f14b6d3289b`, one deploy command, exit 0. Served **102/102 SHA-256 == manifest**; other 9 sites, 165 Functions and both rules releases unchanged (baselines in `~/release-work/booksy-payment-display-20261127/release-prep/{pre,post}-*`; deploy log `deploy-admin.txt`; `PRE-RELEASE-RECORD.txt`). Release branch `release/booksy-payment-display-on-live-baecd203` @ `60a10946` pushed (no main).
- Coordination: SCHEDULE-EDIT claim (`working`, local dev only, `e9950943` on local `work/schedule-edit`, paths disjoint) — no deploy overlap. Its later Admin release must re-pin on `98e0efe41e0d8b29`.
- **Antonio's booking** is now CHECKED_OUT (27 Nov 18:18Z): `platformDepositAmount 10` + `paidAmount 22` = £32, CARD, no double charge.
- **PENDING:** UI check of the pre-checkout payment block on a real open Booksy booking (1 exists, not visible in the list this session). Synthetic real-panel tests cover the matrix.
- **NEXT (not done):** main twin (cherry-pick `60a10946` onto main, expect no conflict; main now `0409423a` + SCHEDULE-EDIT claim commits), claim release, ROADMAP row; cleanup of worktrees `rel`, `base`, `deploy`. **Still open:** prepaid checkout fallback; Staff readers vs this matrix; cause of the owner's earlier stale display unverified.

---
# 8. SOURCE CLOSURE (2026-11-29) + HANDOVER to the schedule-edit session
**Done:** main twin = cherry-pick of `60a10946` onto `0409423a` in an isolated worktree → **`e52a3689`** (pushed to main, `[skip ci]`; 4 files; 3 of them blob-identical to the released ones, `BookingDetailPanel.tsx` differs only by the pre-existing one-line import-line difference between main and the live Admin lineage). Gates on that tree: 29 payment tests, 23 related files / **601 tests pass** (incl. Schedule DOM, christmasTemplate/campaignScheduleUi, public-salon `exists()`, settings save, checkout/prepaid), eslint clean, build OK. Claim `BOOKSY-PAYMENT-DISPLAY` **released** (`599373ad`; only my file removed; SCHEDULE-EDIT, BOOKSY-MULTISERVICE and the others untouched). SYNC.md line `1b72b7ae`. No deploy, no data/settings write, no mail in this step. Schedule-edit work (`e9950943`) NOT carried. UI check of the pre-checkout block stays **PENDING**.

**For the schedule-edit session (SCHEDULE-EDIT claim, `work/schedule-edit`, `e9950943` local, based on `d376a589`):**
1. **Live Admin is now `hosting:salown` `98e0efe41e0d8b29`** (source `60a1094652b996365211a9c9036d4f14b6d3289b`, branch `release/booksy-payment-display-on-live-baecd203`, = `baecd203` + the payment fix; served 102/102, manifest `~/release-work/booksy-payment-display-20261127/release-prep/admin-hosting-manifest.json`). Rollback of THAT release = `cfdd57a7a78dadd1`.
2. **Main now contains the payment fix** (`e52a3689`). `git pull --rebase` onto main is expected to be conflict-free (your claimed paths are campaign/schedule files; mine were `BookingDetailPanel.tsx`, `platformPaymentSummary*.tsx` and a new test). Please do not edit those four files.
3. **Your Admin release must be re-pinned on the then-live version** (`98e0efe41e0d8b29`, i.e. build from the live source pin lineage — `60a10946` — + only your Admin diff, as the Christmas and payment releases did), not straight from main; re-read the live version immediately before deploying and stop if it changed.
4. **Do not deploy Admin 14:50–15:30Z on 30 Nov** (Christmas batch 3 at 15:00Z). Your new function (`salownCampaignScheduleEdit`) is a separate Functions deploy with its own approval; nothing here deployed it.
5. Test facts you will hit: `CampaignSchedulePanel.dom.test.tsx` needs `functions/lib/marketing/campaignSchedulePlan.js` (transpile `campaignSchedulePlan.ts` with the functions' tsc, commonjs) and jsdom/@testing-library are not in `package.json` (run through an untracked vitest alias config); `futureStartKadimReaders.test.ts` is a pre-existing load failure on the live lineage (absent `staffCutoff`) but passes on main.
6. Still open and not yours: prepaid checkout fallback, Staff readers vs the payment matrix, the owner's earlier stale-display cause (unverified).

## 8.1 Deploy-time observation (recorded for honesty)
`firebase deploy --only hosting:salown` also ran the **`salown-staff` entry's predeploy** (`npm run build:staff`) — both hosting entries in `firebase.json` run their predeploy script — which regenerated the tracked `hosting/staff-bundle/*` artifacts in the deploy checkout (`staff-CLriqZe3.js` → `staff-DX9cZGOe.js`, `index.html`): the checkout was clean when the pin/build were verified and had 3 build-artifact changes after the deploy. **Nothing of it was released:** only `hosting[salown]` released; `salown` ignores `staff-bundle/**`; `salown-staff` stayed `a446a22f5465163d`; served bytes 102/102. Not a source change; discard with the worktree.

## 8.2 CLEANUP PLAN (EXECUTED — see §9; the table below is the plan as approved)
Root `~/release-work/booksy-payment-display-20261127` (≈1.4 GB). Planned removal order (symlinked `node_modules` of `base`/`wt` point into `rel`, so remove those first); every step preceded by `git -C <wt> status --short` (must be clean except the listed untracked harness config / build artifacts) and the preservation check shown.

| Path | Size | What it is | Preserved where (checked 29 Nov) | Plan |
|---|---|---|---|---|
| `…/base` | 33 MB | detached `baecd203` (live pin, comparison builds) | on origin (`release/christmas-schedule-sendnext-admin-gate-on-live-92a359de`) | `git worktree remove` |
| `…/wt` | 33 MB | branch `work/booksy-payment-display` @ `cb7ed249` (OBSOLETE base `5b7cae07`) | **local only, not on origin**; superseded by pushed `60a10946` (same 4-file delta) and main `e52a3689` | remove worktree; **keep the branch ref** (tiny) until you confirm it can go, or delete it with an explicit OK |
| `…/rel` | 316 MB (282 MB node_modules) | branch `release/booksy-payment-display-on-live-baecd203` @ `60a10946` | on origin (`git ls-remote` returns `60a10946…`); untracked `vitest.local.config.ts` = the documented test harness → **copy to `release-prep/` first (small)** | remove worktree; keep the pushed branch |
| `…/deploy` | 316 MB | detached `60a10946`, the checkout the deploy ran from | same commit as `rel`, on origin; 3 build-artifact changes (see 8.1) | remove worktree with `--force` after noting them (discardable) |
| `…/main-twin` | 713 MB (339 MB root + 330 MB `functions/node_modules`) | branch `work/booksy-payment-display-main-twin` @ `1b72b7ae` | ancestor of `origin/main` (`merge-base --is-ancestor` = yes), clean | remove worktree, delete the local branch (`git branch -d` succeeds only because merged) |
| `…/release-prep` | 92 KB | manifests, pre/post baselines, `deploy-admin.txt`, `PRE-RELEASE-RECORD.txt` | **EVIDENCE — KEEP** | keep (optionally copy into docs `evidence/`) |
| session scratchpad `/private/tmp/claude-501/-Users-alish/3b4c0451-26c9-4223-a2ed-6377635d6a0b/scratchpad` | 33 MB (32 MB `deps/` = jsdom/@testing-library used by the test harness) | session-owned temp | n/a | leave to session cleanup, or delete `deps/` after the harness config is archived |

Not touched (other sessions): `~/release-work/schedule-edit-20261129`, `christmas-campaign-20261126`, all other `~/release-work/*`. Pre-delete gate for each: worktree list entry matches the table, `status` as described, preservation check re-run.

---
# 9. CLEANUP EXECUTED (2026-11-29 ~18:45Z, owner-approved; rules read from `/Users/alish/AGENTS.md`)
**Free disk:** `/` **1.05 GiB → 2.51 GiB** (measured with `df`, before = recorded in `release-prep/.df_before.txt`; ≈1.46 GiB freed; the 2 GiB floor in AGENTS.md was not met before). No new `npm ci`/build/deploy/live write/mail.

**Pre-checks (re-run):** no process with these paths in its command line or cwd (`ps`, `lsof -d cwd`); symlink scan of all 5 worktrees + scratch + other `~/release-work/*` sessions: no other session links into these dirs. Commits: `60a10946` on origin (`release/booksy-payment-display-on-live-baecd203`, also `release/schedule-edit-admin-on-live-60a10946` of the other session); `baecd203` on origin (`release/christmas-schedule-sendnext-admin-gate-on-live-92a359de`); `e52a3689`, `1b72b7ae` in `origin/main`; `cb7ed249` kept by the local branch ref.

**Symlinks removed (links only, targets untouched):** `…/base/node_modules` → `…/rel/node_modules`; `…/wt/node_modules` → `/Users/alish/Desktop/alex/salown-app/node_modules` (**shared main checkout, intact: 169 entries**); `…/main-twin/node_modules/jsdom/jsdom` → scratch `deps/node_modules/jsdom` (a stray link created inside the real jsdom dir — main has jsdom as a devDependency); scratch `deps/node_modules/{react,react-dom,scheduler}` → `…/main-twin/node_modules/*`.

**Untracked harness configs removed (copies kept):** `base/vitest.local.config.ts`, `wt/vitest.panel.local.config.ts`, `rel/vitest.local.config.ts`, `main-twin/vitest.local.config.ts`.

**`deploy` worktree — the 3 changes inspected:** exactly `hosting/staff-bundle/assets/staff-CLriqZe3.js` (D), `hosting/staff-bundle/index.html` (M, only the entry script name), `hosting/staff-bundle/assets/staff-DX9cZGOe.js` (??) — all regenerated by the `salown-staff` entry's predeploy `build:staff` (mtime 18:11:52, deploy-admin.txt lines 59–68); nothing else was dirty. Evidence + sha256 saved to `release-prep/deploy-staff-bundle-evidence.txt`. Restored only those explicit paths: `git restore -- <the 2 tracked paths>` and `rm` of the untracked one → status empty.

**Worktrees removed with `git worktree remove` (no force; all clean, exit 0):** `/Users/alish/release-work/booksy-payment-display-20261127/{base (33 MB), wt (33 MB), deploy (316 MB), rel (316 MB), main-twin (713 MB incl. 339 MB root + 330 MB functions/node_modules)}`. `git worktree list` shows none for this job.

**Scratch removed (named paths):** `/private/tmp/claude-501/-Users-alish/3b4c0451-26c9-4223-a2ed-6377635d6a0b/scratchpad/{deps (32 MB: jsdom/@testing-library), plan, BDP.new, PPS.new, ext.json, manifest_base.json, manifest_build1.json, manifest_build2.json, manifest_deploy_pre.json, mkmanifest.py, q.py, q2.py, step1.py, step3.py}` — scratch is now empty (the removed step scripts contained a customer-named booking id; nothing with contact data was kept).

**Kept:** local branch refs `work/booksy-payment-display` @ `cb7ed249`, `work/booksy-payment-display-main-twin` @ `1b72b7ae`, `release/booksy-payment-display-on-live-baecd203` @ `60a10946`; `~/release-work/booksy-payment-display-20261127/release-prep/` (≈100 KB): `admin-hosting-manifest.json`, `pre-deploy-build-manifest.json`, `live-pin-baecd203-build-manifest.json`, pre-/post- hosting/functions/rules baselines, `deploy-admin.txt`, `PRE-RELEASE-RECORD.txt`, `deploy-staff-bundle-evidence.txt`, `HARNESS-AND-RESTORE.md` (extra-tool versions + restore commands), `harness/` (3 vitest configs, `mkmanifest.py`), `.df_before.txt`. Other sessions' workspaces (`schedule-edit-20261129`, `christmas-campaign-20261126`, …) untouched.

**Active consumers:** none. **Disposable leftovers:** none for this job.
