# Percolator Security Review 3 - Combined Confirmed Findings

**Date:** 2026-01-12
**Scope:** percolator-prog, percolator-match, percolator (core library)

This document consolidates all confirmed security findings from the January 2026 review cycle.

---

## Summary

| # | Finding | Severity | Source |
|---|---------|----------|--------|
| 1 | `unsafe_close` feature makes `CloseSlab` permissionless | CRITICAL | review.md |
| 2 | `test` feature disables SPL token/oracle validation | CRITICAL | review.md |
| 3 | `CloseSlab` can succeed while vault has residual funds | HIGH | review.md |
| 4 | `InitUser`/`InitLP` silently trap fee overpayments | HIGH | review.md |
| 5 | Sweep started gating mismatch with windowed liquidation | HIGH | review.md |
| 6 | Threshold EWMA starting from zero causes slow ramp | HIGH | claude.md |
| 7 | Pending epoch wraparound causes incorrect exclusion | HIGH | claude.md |
| 8 | LP entry price not updated on position flip | HIGH | claude.md |
| 9 | Socialization step haircut order bias | MEDIUM-HIGH | claude.md |

**Total: 9 confirmed findings (2 Critical, 6 High, 1 Medium-High)**

---

## Critical Findings

### 1. `unsafe_close` feature makes `CloseSlab` permissionless and can brick markets / lock vault funds

**Severity:** CRITICAL (deployment footgun)

**Location:**
- `percolator-prog/src/percolator.rs:2976` (CloseSlab handler)
- `percolator-prog/src/percolator.rs:2986` (`#[cfg(not(feature = "unsafe_close"))]` wraps all admin + state validation)
- `percolator-prog/src/percolator.rs:3012` (lamport drain executes regardless of `unsafe_close`)

**Description:**
If the program is built with `--features unsafe_close`, the entire validation block (including `require_admin(...)`, slab shape checks, and "no funds / no accounts" checks) is compiled out, but the lamport-drain still runs.

Any signer can invoke `Instruction::CloseSlab` against a writable slab account owned by the program, draining its rent lamports to themselves and leaving the market state account garbage-collected.

**Impact:**
- Permanent market bricking
- Locking of the vault token account funds (all normal instructions require a valid slab account via `slab_guard` + `require_initialized`)

**Remediation:**
- Never deploy with `unsafe_close` enabled; add a compile-time guard that hard-errors on SBF builds when `unsafe_close` is set.
- If you must keep it, still require `slab_guard(...)`, `require_initialized(...)`, and `require_admin(...)` even under `unsafe_close`, and only skip the expensive parts (e.g., slab zeroing).

---

### 2. `test` feature disables SPL token/oracle validation

**Severity:** CRITICAL (deployment footgun)

**Location:**
- Token account/program checks skipped under `#[cfg(not(feature = "test"))]`:
  - `percolator-prog/src/percolator.rs:1982` (`verify_token_account`)
  - `percolator-prog/src/percolator.rs:2010` (`verify_token_program`)
- Oracle owner checks skipped under `#[cfg(not(feature = "test"))]`:
  - `percolator-prog/src/percolator.rs:1541` (`oracle::read_pyth_price_e6`)

**Description:**
If the SBF build accidentally includes `--features test`, the program stops verifying:
- The token program account is `spl_token::ID` and executable
- User token accounts are valid SPL Token accounts for the expected mint/owner
- Oracle accounts are owned by the expected oracle program

This class of validation is exactly what prevents "swap the token program id to a malicious program" and "feed a fake oracle account" attacks.

**Remediation:**
- Add a compile-time guard that forbids `feature = "test"` in production SBF builds.
- Prefer an explicit `test-sbf` feature for tests and keep security-critical checks always-on for production feature sets.

---

## High Findings

### 3. `CloseSlab` can succeed while the SPL vault still has residual funds

**Severity:** HIGH

**Location:**
- `percolator-prog/src/percolator.rs:2995-3004` (`CloseSlab` only checks `engine.vault`, `engine.insurance_fund.balance`, `engine.num_used_accounts`)
- Dust accounting lives outside `RiskEngine`:
  - `percolator-prog/src/percolator.rs:1411` (`state::read_dust_base`)
  - `percolator-prog/src/percolator.rs:2449-2504` (dust sweep only triggers when `dust_before >= unit_scale`)

**Description:**
With `unit_scale != 0`, deposits can accumulate `dust_base` (base-token remainder) that is held by the SPL vault but not represented in `engine.vault` or `engine.insurance_fund.balance`.

Dust sweep only converts dust into internal units when `dust_base >= unit_scale`; any remainder `< unit_scale` is expected and can persist indefinitely.

`CloseSlab` does not check `dust_base == 0`, and it also does not check the actual SPL token balance of the vault account, so it can close the slab while the vault still holds tokens.

**Impact:**
Once the slab is closed, normal instructions cannot be used to recover remaining vault funds, causing permanent fund lock (bounded by `< unit_scale` for pure dust, but unbounded if someone directly transfers tokens into the vault or if InitUser/InitLP overpayments occur).

**Remediation:**
- In `CloseSlab`, require `state::read_dust_base(&data) == 0`.
- Consider requiring the vault token account be passed to `CloseSlab` and verify its SPL balance is 0 (and optionally sweep any dust remainder to insurance before allowing close).

---

### 4. `InitUser` / `InitLP` silently trap fee overpayments in the vault

**Severity:** HIGH

**Location:**
- Wrapper transfers full `fee_payment` to the vault:
  - `percolator-prog/src/percolator.rs:2175-2187` (InitUser)
  - `percolator-prog/src/percolator.rs:2211-2223` (InitLP)
- Engine only accounts `new_account_fee` and ignores any excess:
  - `percolator/src/percolator.rs:911-927` (`add_user`)
  - `percolator/src/percolator.rs:957-978` (`add_lp`)

**Description:**
The instruction data allows arbitrary `fee_payment` amounts, and the wrapper deposits that full amount into the SPL vault. The engine only increments internal accounting by `required_fee = params.new_account_fee` and does not credit/refund excess.

**Impact:**
Any excess over `new_account_fee` becomes protocol-owned but unaccounted and effectively unrecoverable; it also makes Finding #3 worse (it increases the chance the vault has funds even when `engine.vault == 0`).

**Remediation:**
- Enforce exact payment in the wrapper (e.g., require `units == params.new_account_fee`), or explicitly credit excess to the new account's capital, or add a "refund excess" behavior.
- If "donations" are desired, track them explicitly (e.g., add to insurance fund) so `CloseSlab` checks remain correct.

---

### 5. Sweep started gating for withdrawals/trades does not match windowed liquidation model

**Severity:** HIGH

**Location:**
- Gating uses sweep start, not completion:
  - `percolator/src/percolator.rs:1341-1352` (`require_recent_full_sweep`)
  - `percolator/src/percolator.rs:2988-2990` (`withdraw` calls it)
  - `percolator/src/percolator.rs:3239-3242` (`execute_trade` calls it for risk-increasing trades)
- Crank liquidation is windowed and only scans one window per crank:
  - `percolator/src/percolator.rs:1444-1459` (`keeper_crank` computes `window_start` and calls `scan_and_liquidate_window(...)`)

**Description:**
The code comment claims a "priority-liquidation phase runs every crank", but the current crank logic is a deterministic window scan (one window per crank). An undercollateralized account outside the current window may remain unliquidated for multiple crank calls.

Because withdrawals and risk-increasing trades only require "a sweep started recently", users can withdraw capital / expand risk before the system has had a chance to scan/liquidate all accounts.

**Impact:**
In a system without a direct liquidator reward, this creates a credible liveness + bank-run risk: losses may be realized late, and accounts that exit earlier avoid participating in loss processes, increasing the burden on remaining accounts/insurance.

**Remediation:**
- Consider gating withdrawals (and other value-extracting actions) on `last_full_sweep_completed_slot` freshness rather than `last_full_sweep_start_slot`, or add a true priority liquidation step that runs every crank.
- Consider adding explicit incentives for third-party liquidations (even a small fee share) so off-window liquidations happen promptly.

---

### 6. Threshold EWMA starting from zero causes extremely slow ramp

**Severity:** HIGH

**Location:** `percolator-prog/src/percolator.rs:2469-2497` (threshold auto-update)

**Description:**
The step clamp is computed from `current`:
```
max_step = (current * thresh_step_bps / 10_000).max(thresh_min_step)
```

With defaults (`DEFAULT_THRESH_FLOOR=0`, `DEFAULT_THRESH_MIN=0`, `DEFAULT_THRESH_MIN_STEP=1`) and `current == 0`, `max_step` is `1`, so the threshold can only increase by `1` per update interval even if the target is much larger.

**Impact:**
Risk-reduction-only gating and insurance floor behavior can lag badly after initialization if `risk_reduction_threshold` starts at 0.

**Remediation:**
Special-case `current == 0` (or `current < thresh_min_floor`) to allow a larger initial step, or set a nonzero `thresh_min`/initial threshold at initialization.

---

### 7. Pending epoch wraparound causes incorrect exclusion

**Severity:** HIGH

**Location:**
- `percolator/src/percolator.rs:1403-1408`
- `percolator/src/percolator.rs:2439-2441`
- `percolator/src/percolator.rs:2563-2599`

**Description:**
- `pending_epoch` is a `u8` and advances via `wrapping_add(1)` at the start of each sweep.
- Accounts excluded from profit-funding in the current sweep are tagged with `pending_exclude_epoch[idx] = pending_epoch`.
- `socialization_step` skips profit-funding when `pending_exclude_epoch[idx] == pending_epoch`.

After 256 sweeps, `pending_epoch` repeats, so stale exclusion markers can match again and incorrectly exempt accounts from profit-funding in that later sweep.

**Remediation:**
Use a wider epoch type (e.g., `u16`) or clear `pending_exclude_epoch` when `pending_epoch` wraps.

---

### 8. LP entry price not updated on position flip

**Severity:** HIGH

**Location:** `percolator/src/percolator.rs:3350-3372` (LP entry update in `execute_trade`)

**Description:**
On LP sign flips, entry should be set to `exec_price` for the newly opened opposite-direction position. Current logic only updates entry on a flip when `abs(old) < abs(new)`; many valid flips produce `abs(new) <= abs(old)`, leaving `lp.entry_price` stale and producing incorrect MTM PnL / margin checks.

**Remediation:**
When `sign(old_pos) != sign(new_pos)` and `new_pos != 0`, set `new_lp_entry = exec_price` unconditionally.

---

## Medium-High Findings

### 9. Socialization step haircut order bias

**Severity:** MEDIUM-HIGH

**Location:** `percolator/src/percolator.rs:2562-2611` (`socialization_step`)

**Description:**
`socialization_step` iterates accounts in deterministic index order and stops early once `pending_profit_to_fund` and `pending_unpaid_loss` reach 0. This creates an order bias where earlier indices in a window are more likely to contribute to paying down pending buckets than later indices.

**Remediation:**
Use a proportional haircut scheme based on a snapshot, or rotate ordering so responsibility isn't index-biased.

---

## Notes

Things checked that did not become findings:
- `percolator-prog/src/percolator.rs` instruction handlers consistently validate SPL token program id (in non-`test` builds) and enforce oracle feed identity via feed-id matching.
- `TradeCpi` matcher ABI validation appears tight for replay (nonce), identity binding (registered matcher program/context), and bounded exec size.
