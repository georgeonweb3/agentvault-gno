# AgentVault security audit (2026-12-08)

Scope: `caps/caps.gno` (pure cap library), `realm/vault.gno`,
`realm/render.gno`, checked against the Gno security guide rules the
code already follows (IsCurrent frame guards, IsUserCall +
OriginSend payment reads, single-denom GetCoin, sanitized Render,
no stored realm values, getters return copies).

Method: manual review of every crossing function and cap path,
plus adversarial reasoning on each state transition. Fixes below
landed in this repo with regression tests; the full suite passes
(25 tests: 10 caps + 15 realm).

## Fixed

1. **Day rollover could move backward** (`caps.RefreshDay`). The old
   code reset `SpentToday` whenever the stored day differed from
   the current day, in either direction. A backward clock reading
   (skew or forged input to the library) would clear the day's
   spend and launder the daily limit. Fix: rollover is forward-only
   (`day > b.DayIndex`). Regression: `TestRefreshDayBackwardClock`.
2. **Daily-cap check was overflow-fragile** (`caps.CheckSpend`).
   `SpentToday + amount > DailyCap` wraps negative if a caller
   forges `SpentToday` near the int64 ceiling, and a negative
   forged value reads as headroom. The realm maintains the
   invariant itself, but the library is importable by any realm,
   so it now compares against the remaining allowance and refuses
   negative spent values. Regression: `TestCheckSpendForgedSpent`.
   `ApplySpend` now panics on a non-positive amount for the same
   reason. `RemainingToday` no longer grants a fresh allowance to
   a future-dated budget.
3. **Escrow release sent coins before updating state**
   (`vault.ConfirmEscrow`). Gno bank sends execute no recipient
   code, so this was not exploitable today, but the order is now
   effects-first (status flip + held-amount freed, then send), so
   double-release is impossible by construction even if a future
   send path gains callbacks.
4. **Unbounded spend purpose** (`vault.Spend`). The purpose string
   is stored in the public attempt log; a caller could bloat realm
   storage with megabyte purposes (caller pays gas, realm carries
   the bytes). Purposes over 200 bytes are now refused and logged
   truncated. Regression: `TestPurposeTooLong`.
5. **Render showed a stale spent figure** (`render.gno`). After a
   day rollover, "Spent today" printed yesterday's stored number
   while the bar showed a full allowance. The page now prints the
   current day's spent figure consistently with the bar.

## Reviewed, no change (with reasoning)

- **Access control.** Owner-only paths (`Fund`, `SetCap`,
  `SetCapByName`, `SetName`, `PayByName`, `RefundEscrow`,
  `SetOwner` rotation) all route through `mustOwner` under an
  `IsCurrent` guard; caller identity never comes from a parameter.
  `Spend` and `ConfirmEscrow` derive the caller from the live
  frame. No spoofing path found. `TestOwnerOnly` covers lockout
  and rotation.
- **Cap enforcement.** `SetCap` preserves `SpentToday` on update
  (limits cannot be laundered by re-setting); blocked spends
  persist the refreshed day so rollovers stick; the balance check
  runs against available (non-escrowed) funds; budget state is
  written before the bank send in `Spend`, so a failed send cannot
  double-spend the allowance. A panicked transaction rolls back
  realm state atomically in Gno, so partial updates cannot strand.
- **Escrow lifecycle.** Release requires held status + recipient
  caller; refund requires held status + height strictly past the
  deadline; double-confirm and double-refund are refused. Confirm
  and refund race after the deadline and the first to land wins:
  a recipient who delivered late can still confirm until the
  owner refunds, so owners should refund promptly. This is a
  documented design choice, now stated in the code comments.
  Recipient address is snapshotted at creation, so a later name
  re-registration cannot redirect a held escrow.
- **Name resolution.** The on-chain registry (`r/sys/users`,
  current name only) takes precedence over the owner's local map,
  so the local map cannot shadow a registered name.
- **Reentrancy / sequencing.** Gno bank sends run no recipient
  code; there are no callbacks into the realm. State-before-send
  ordering is maintained in both payout paths regardless.
- **Render injection.** User-controlled strings (names, purposes)
  pass through `sanitize.InlineText` plus a pipe escape; reasons
  are internal constants. Attempt IDs are monotonic; the log is
  capped at 500 entries, oldest dropped first.
- **`TotalSpent` semantics.** It counts agent `Spend` payouts
  only, not escrow releases. The accounting identity is
  VaultBalance = TotalFunded − TotalSpent − escrow releases, and
  releases are individually visible in the attempt log. Now
  documented in code and covered by `TestTotalSpentExcludesEscrow`.

## Known limitations (accepted, documented)

- **Owner bootstrap race.** `SetOwner` is callable by anyone while
  the owner is unset (Gno has no safe deployer getter in `init`).
  The deployed realm was claimed in the same session (height
  1610031). A production version needs a constructor-time owner or
  a claim window.
- **Single-key owner.** Cap changes are owner-only transactions;
  there is no multisig or timelock yet. The trust model: the owner
  key is the human's, agent keys are separate and capped. An owner
  who sets caps for their own key is trusted by definition.
- **Single denom.** Only `ugnot` is accounted. Other denoms sent
  to the realm address outside `Fund` would sit unaccounted (no
  sweep function); `Fund` only credits the ugnot in the send
  envelope.
- **Day boundary is UTC wall-clock**, not a rolling 24h window:
  an agent can spend the daily cap at 23:59 and again at 00:01.
  Standard for budget windows; stated here so nobody mistakes it
  for a rolling limit.

## Deployed code vs this repo

The live Onyx realm (`agentvault/v1`) runs the code that produced
the Dec 8 demo arc. This audit's fixes are in the repo with tests
and are the v1.1 hardening; they change no arc behavior (every fix
is a refusal-path tightening or a display correction). Redeploying
mid-judging would reset the public proof log, so the live realm
keeps the arc code and this file records the delta honestly. A v2
redeploy with these fixes is the first post-hackathon step.
