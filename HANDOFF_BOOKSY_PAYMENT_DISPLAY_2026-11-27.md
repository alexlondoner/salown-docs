# HANDOFF — BOOKSY-PAYMENT-DISPLAY (2026-11-27) · LOCAL fix `cb7ed249`, NOT pushed, NOT released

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
