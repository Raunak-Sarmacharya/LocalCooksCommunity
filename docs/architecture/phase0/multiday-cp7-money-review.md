# Multi-day CP7: independent money review (Oct 17, 2026)

**Reviewer:** independent money review (read-only product code).
**Scope:** `git diff e46900cc^1 e46900cc` (merge `e46900cc`, “Merge multi-day CP7”). Read against:
- `multiday-cp7-implementation.md`;
- spec row 9 (Change), row 7 (refunds), row 12 (per-day payout), “Consistency with single-day bookings”;
- CP5/CP6 money-review style.

**Method:** code reading of the merge diff and live files; ran `npx vitest run --config vitest.config.server.ts server/services/dated-booking-cp7.test.ts` (10/10) and a new proof file `dated-booking-cp7-money-review.test.ts`. No tsc, Stripe, DB, or deploy.

## Verdict

- Equal / negative / positive apply paths conserve the per-day ledger in the builder’s tests (sum of non-superseded paid cents = captured; fee shares = actual fee; change charge separate and conserved).
- Auth, quote hash, sessions-only deadline move, superseded installment kill, and the stated “support-only” limits fail closed for wrong money.
- **1 Must fix** before treating keep-refund recovery as safe on dated bookings. **2 Should fix**, **3 Notes**. No Blocker that creates money on the happy path; M1 over-refunds after a documented recovery action.

## Ranked findings

### M1 (Must fix): after `close_keep_refund`, the same price-down change refunds the chef again

`server/services/dated-booking-changes.ts:134-135,219-236` (`termsOf` / `priceDatedChange`); `server/services/kitchen-booking-changes.ts:1026-1031` (dated keep-refund writes `outsideRefunds` with `kitchenDebitCents: 0` only).

- Keep-refund leaves the **original schedule and full day ledger** in place and marks the Stripe refund as Local Cooks-funded so CP5 can resume payouts. That is intentional for the stuck booking.
- `priceDatedChange` then rebuilds old totals only from **active** allocation cents. It never subtracts `outsideRefunds` or `changeGrossRefundedCents` (single-day `priceChange` at least caps gross with `priorGross` / `refundAmount`, which still does not fix this economic case).
- **Scenario (cents):** Mon/Wed/Fri captured **65880**, fee **1941**. Change to Tue 4h + Thu full day (new total **32940**). Refund **31969** succeeds; apply fails → `recovery_required`. Support `close_keep_refund`. Booking still revision 1 at **65880**; chef already holds **31969**. Chef requests the **same** cheaper schedule again. Quote again shows refund **31969**. Approve applies; Stripe refunds **31969** a second time (total refunded **63938**). Net left on the charge: **1942** for a **32940** booking. Local Cooks ate the first **31969** with no clawback; the second apply still kitchen-debits **30079**.
- Proof: `server/services/dated-booking-cp7-money-review.test.ts` seeds the post-`close_keep_refund` payment/ledger shape and shows `previewKitchenChange` still quotes **31969**. (A full re-approve of that quote would post the second Stripe refund; the quote hole is the defect.)
- **Fix (smallest fail-closed):** in `ledger()`, if any `outsideRefunds` entry has `kitchenDebitCents === 0` (or any change-sourced outside refund), throw `datedChangeSupport` until support reconciles. Better: on keep-refund, write a settled `change-refund:<id>` allocation (and shrink “moved” the same way apply would) without moving visits, or reduce quote `oldTerms` by LC-funded outside refunds before computing the difference.

### S1 (Should fix): second sequential price-down can refuse with `refundReview` over a 1¢ fee-share rounding edge

`dated-booking-changes.ts:226-229` (`kept > moved.fee`).

- Fee kept uses `round(sourceFee × gross / sourceCaptured)` on the **full** source, while `moved.fee` is only the fee left on active rows after a prior applied change refund.
- **Scenario:** first change refunds gross **32940**, keeps fee **971**, leaves moved fee **970**. A second change that refunds the remaining **32940** recomputes kept **971** again (`round(1941 × 32940 / 65880)`), then `971 > 970` → `refundReview` support-only. Fail closed (no wrong money), but a legitimate unwind needs support.
- **Fix:** `kept = Math.min(gross, moved.fee, Math.round(fee * gross / captured))`, or cumulative target `round(fee × Σgross / captured) − priorKept` (match cancellation-style cumulative rounding).

### S2 (Should fix): open change + CP6 day drop do not close each other

Builder note; `assertDatedStillValid` at `dated-booking-changes.ts:273-274` refuses approve with `bookingChanged`; day drop paths never consult `OPEN_KITCHEN_CHANGE_STATES`.

- **Scenario:** change open with a card hold for +**8540**; chef drops Friday via CP6 (refund ~**21313**). Approve then fails; hold releases only on decline/expiry. Money paths refuse wrong apply (fail safe), but the chef can hold two money intents in flight and the change lingers.
- **Fix:** refuse day drops while an open change exists, or auto-withdraw the change (and release the hold) when a day refund commits.

### S3 (Should fix): change-charge subtotals are spread by **new absolute** day weights, not by which days increased

`dated-booking-changes.ts:333-336`; same idea in `moveLedger` for residual cents (`:371-378`).

- Equal-rate add-a-day nets out so each day still gets one day’s kitchen share (weights cancel). Uneven adds (equipment on one day, hours on another) still conserve **totals**, but early days can receive a slice of the price-up charge before later days run.
- **Scenario:** old three × **18000**; add a **2500** mixer on Wednesday only. `allocateCents(2500, [18000,18000,2500,18000,…])` puts hundreds of cents of the change charge onto Monday; Monday’s installment can include part of Wednesday’s add-on.
- Spec row 12 wants per-day payout of that day’s share. Totals are right; attribution timing is soft.
- **Fix (if owner wants strict per-day deltas):** put the entire positive difference on new/increased components only (delta weights), not on unchanged days’ absolute subtotals.

### N1 (Note): day drops after a positive change are support-only — fails safe

`dated-booking-cancellation.ts:129` (`ctx.supplemental.length` → contact Local Cooks).

- Confirmed: refuses; does not invent a multi-source day refund. Spec row 8 (“drop any day before the deadline”) is unmet after a price-up change until multi-source CP6 exists. No wrong money.

### N2 (Note): self check-in is not carried — fails safe for money

`applyDatedChange` → `ensureChallengesForBooking` (`visit-code-challenge.ts:179-181`) always inserts `mode: 'staffed'`. Old visit codes revoked. Not a money path; kitchen must re-enable self check-in.

### N3 (Note): `change-refund:<id>` is hung on the first **old** (superseded) visit

`dated-booking-changes.ts:361-366`. CP6 `verifiedSource` treats it as `earlier()` (`dated-booking-cancellation.ts:135-136`). Entitlement 0 via `managerDebitedCents`. Odd lineage, not a double-pay.

## Verified OK

1. **Conservation (happy path):** after equal / negative / positive apply, live (`!supersededBy`) paid cents and fee shares match each source; change charge **7000/1050/490/278**; both sources sum to new total **74420** (`dated-booking-cp7.test.ts`). `allocateDatedCapture` throws if it would not conserve.
2. **Double money (core engine):** capture / refund use durable operation keys + Stripe idempotency; `applyAfterMoney` savepoint; finish does not re-capture/re-refund (tested); compensate uses `installmentReversals: []` on dated change charges; webhook/worker re-entry no-ops when state is `applied` or operation key mismatches. Sent / `evidence.state === 'pending'` installments → support-only at quote and approve (`ledger` `:104`). Money guard freezes non-matching ops while change capture/refund/compensate is `pending` (includes `recovery_required`).
3. **Refund amount (single applied negative change):** **31969** = **32940 − round(1941 × 32940 / 65880)**; kitchen **30079**, platform **1890**; matches single-day `rescheduleMoney` arithmetic with per-source plans. `installmentReversals: []`; no funding check on per-day sources.
4. **Positive change:** holds/captures only **8540** once; `recordCharge` amount must equal `payCents`.
5. **Payout:** old installments `noEntitlement` + `supersededBy`; `context()` throws on `scheduleState === 'superseded'`; new revision rows get fresh keys via `ensureDayPayoutRows`. Moved-away days cannot be paid.
6. **Refund deadline:** eligibility uses `cancellation_policy_snapshot.sessions` min start; apply replaces **only** `sessions` (0098); new deadline follows new first day (tested **2099-11-02T09:00** after move to Tue).
7. **Authorization:** request/preview chef-only and `chefId` match; approve/decline manager-only and `change.managerId === row.managerId`; withdraw chef-only; recovery admin-only. `quoteHash` = sha256(`datedChangeFingerprint(…)`); mismatch → `priceChanged`.
8. **Builder limits:** day-drop-after-positive and self check-in both refuse / re-staff rather than mis-allocate money (N1, N2).

## Lead disposition

_(empty — awaiting lead)_
