# Percolator security review

## Verification Status
**All 20 findings independently verified by Claude Opus 4.5 on 2026-01-05.**
| Finding | Status | Evidence |
|---------|--------|----------|
| 1 | ✅ CONFIRMED | `percolator-prog/src/percolator.rs:1882` - no `oracle_key_ok` check before `read_pyth_price_e6` |
| 2 | ✅ CONFIRMED | `percolator-cli/src/commands/trade-nocpi.ts:28` - `--oracle` is required option, no slab config fetch |
| 3 | ✅ CONFIRMED | `percolator-prog/src/percolator.rs:1521` - `collateral_mint: _collateral_mint` ignored, line 1564 uses `a_mint.key` |
| 4 | ✅ CONFIRMED | `percolator-prog/src/percolator.rs:1566-1567` - uses `pyth_index`/`pyth_collateral` from instruction data, not accounts |
| 5 | ✅ CONFIRMED | `percolator-prog/src/percolator.rs:1527` - no SPL Mint owner/len validation on `a_mint` |
| 6 | ✅ CONFIRMED | `percolator-prog/src/percolator.rs:1456-1466` - `verify_vault` unpacks but doesn't check `tok.state == Initialized` |
| 7 | ✅ CONFIRMED | `percolator-prog/src/percolator.rs:1217-1230` - only checks owner + len ≥208, no magic/type validation |
| 8 | ✅ CONFIRMED | `percolator-prog/src/percolator.rs:1236-1238` - only checks `price > 0`, no Pyth status field check |
| 9 | ✅ CONFIRMED | `percolator-prog/src/percolator.rs:1266,1269` - `10u128.pow()` unbounded (positive path has checked_mul, negative path doesn't) |
| 10 | ✅ CONFIRMED | `percolator-prog/src/percolator.rs:1269-1270` - `price_u / div` where `div` could overflow to 0 for extreme exponents |
| 11 | ✅ CONFIRMED | `percolator-prog/src/percolator.rs:1240-1262` - `#[cfg(not(feature = "devnet"))]` gates staleness/conf checks |
| 12 | ✅ CONFIRMED | `percolator-prog/src/percolator.rs:1752,1812` - `allow_panic` from instruction data passed to engine |
| 13 | ✅ CONFIRMED | `percolator/src/percolator.rs:1194` - `let _ = self.accrue_funding(...)` ignores result |
| 14 | ✅ CONFIRMED | `percolator/src/percolator.rs:1662-1665` - `if let Ok(true)` ignores errors silently |
| 15 | ✅ CONFIRMED | `percolator/src/percolator.rs:2606-2656` - O(leftover × n) = O(n²) worst case in largest-remainder loop |
| 16 | ✅ CONFIRMED | `percolator/src/percolator.rs:2586` - `saturating_mul` can clip distinct values to same max |
| 17 | ✅ CONFIRMED | `percolator/src/percolator.rs:437-438` - `mul_u128` is `a.saturating_mul(b)`, used in liquidation math |
| 18 | ✅ CONFIRMED | `percolator-prog/src/percolator.rs:1903` - uses `size` (requested) for risk gating, not validated oracle |
| 19 | ✅ CONFIRMED | `percolator-prog/src/percolator.rs:1882` - unvalidated oracle can push engine into edge states |
| 20 | ✅ CONFIRMED | `percolator-cli/src/abi/accounts.ts:44-52,57-65` - InitUser/InitLP include clock+oracle but handlers (lines 1589-1646) only use accounts 0-4 |

## Fix Status (verified 2026-01-07)
| Finding | Status | Evidence |
|---------|--------|----------|
| 1 | ✅ FIXED | Line 1983 now has `oracle_key_ok(config.index_oracle, a_oracle.key.to_bytes())` check in TradeNoCpi |
| 2 | ❌ NOT FIXED | Line 28 still requires `--oracle <pubkey>` as manual input, no slab config fetch |
| 3 | ✅ FIXED | Lines 1591-1595 now enforce `collateral_mint != *a_mint.key` with explicit error |
| 4 | ❌ NOT FIXED | Lines 1642-1643 still use `pyth_index`/`pyth_collateral` from instruction data without validating against account metas |
| 5 | ✅ FIXED | Lines 1597-1612 now validate mint: owner == spl_token::ID, data_len == Mint::LEN, and unpack succeeds |
| 6 | ✅ FIXED | Lines 1513-1517 now check `tok.state != AccountState::Initialized` in `verify_vault` |
| 7 | ✅ FIXED | Lines 1240-1257 now validate Pyth magic (0xa1b2c3d4), version (2), and account_type (3 = price) |
| 8 | ✅ FIXED | Lines 1267-1275 now check `status == PYTH_STATUS_TRADING` (behind `#[cfg(not(feature = "devnet"))]`) |
| 9 | ✅ FIXED | Lines 1261-1265 now bound exponent with `MAX_EXPO_ABS = 18`, preventing overflow in pow() |
| 10 | ✅ FIXED | Finding #9 fix prevents exponents that would cause div-by-zero (bounded to ±18) |
| 11 | ❌ NOT FIXED | Still behind `#[cfg(not(feature = "devnet"))]` with no compile-time safeguard |
| 12 | ✅ FIXED | Lines 1854-1861 now require admin authorization when `allow_panic != 0` |
| 13 | ✅ FIXED | Line 1403 now propagates errors: `self.accrue_funding(...)?` instead of `let _ =` |
| 14 | ❌ NOT FIXED | Line 2366: `if let Ok(true)` still ignores liquidation errors |
| 15 | ✅ FIXED | Now uses heap-based O(m + take log m) at lines 3138-3146 via `adl_build_heap`/`adl_pop_max` |
| 16 | ❌ NOT FIXED | ADL still uses `saturating_mul` for loss distribution |
| 17 | ❌ NOT FIXED | `mul_u128` still saturating, used throughout liquidation math |
| 18 | ✅ FIXED | Finding #1 fix resolves oracle substitution in risk gating |
| 19 | ✅ FIXED | Finding #1 fix resolves oracle substitution in funding edge cases |
| 20 | ✅ FIXED | CLI `ACCOUNTS_INIT_USER` and `ACCOUNTS_INIT_LP` now have 5 accounts (no unused clock/oracle) |

### Summary
- **Fixed:** 14 (Findings #1, #3, #5, #6, #7, #8, #9, #10, #12, #13, #15, #18, #19, #20)
- **Partially Fixed:** 0
- **Not Fixed:** 6 (Findings #2, #4, #11, #14, #16, #17)

## Scope + assumptions
- Scope reviewed: `percolator-prog/` (program wrapper), `percolator/` (risk engine), `percolator-cli/` (client), quick look at oracle and ADL/keeper pathways.
- Assumptions: owners/admin are trusted; findings should not rely on malicious insiders/admin key compromise.
- I did **not** implement fixes; this file documents issues + remediation ideas only.

## Prior review context
`chatGPT.md` appears to describe an older code state. In the current workspace:
- `CloseAccount` **does** validate token program + user ATA + oracle key (see `percolator-prog/src/percolator.rs:2155`).
- `KeeperCrank` no longer accepts user-supplied funding; it computes funding internally (see `percolator-prog/src/percolator.rs:1802`).
- `KeeperCrank` and `LiquidateAtOracle` **do** validate oracle key (see `percolator-prog/src/percolator.rs:1777` and `percolator-prog/src/percolator.rs:2131`).

## Investigation log (minute-by-minute, approximate)
00:00–00:05 Read `high.cmd`, `perc.md`, and `chatGPT.md` to understand architecture + previously-reported issues.  
00:05–00:10 Enumerated program instruction handlers in `percolator-prog/src/percolator.rs` and compared against `chatGPT.md` claims.  
00:10–00:15 Focused on oracle plumbing and key/owner/shape validation in all instructions that read prices.  
00:15–00:20 Focused on `TradeNoCpi` vs `TradeCpi` differences (CPI binding vs direct trade).  
00:20–00:30 Reviewed `InitMarket` decode vs account usage for “data vs accounts” mismatch risks.  
00:30–00:40 Reviewed `oracle::read_pyth_price_e6` for parsing correctness, bounds, and panic surfaces.  
00:40–00:50 Reviewed engine keeper + liquidation scan behavior for “ignored error” pathways and global side effects.  
00:50–00:60 Reviewed ADL implementation for worst-case compute and overflow/fairness edge cases; reviewed CLI trade builder UX hazards.

## Findings (20 new high/critical issues)

### 1) Critical: `TradeNoCpi` does not validate oracle pubkey against market config (oracle substitution)
**Where**
- `percolator-prog/src/percolator.rs:1850` (TradeNoCpi handler)
- Oracle is read directly from `accounts[4]` with no `oracle_key_ok` check: `percolator-prog/src/percolator.rs:1882`

**Impact**
- A counterparty can be tricked into signing a trade that uses the wrong Pyth feed (still passing owner/staleness/conf checks) which can:
  - bypass margin intent (margin checks are oracle-driven),
  - enable opening positions at a price unrelated to the market’s configured index,
  - induce wrongful liquidations once keeper uses the correct oracle.

**Exploit sketch**
- LP owner runs a bot that signs “TradeNoCpi” quotes without independently verifying the oracle account.
- User supplies a different (but valid) Pyth feed in `accounts[4]`, producing a materially different price.
- Trade executes at that substituted price because `NoOpMatcher` uses oracle price.

**Suggested remediation**
- Add the same oracle key check used elsewhere: `oracle_key_ok(config.index_oracle, accounts[4].key)` prior to reading price.

---

### 2) Critical: `percolator-cli trade-nocpi` forces caller-supplied `--oracle`, enabling easy phishing/misconfiguration
**Where**
- Requires manual oracle: `percolator-cli/src/commands/trade-nocpi.ts:28`
- Uses the provided oracle directly: `percolator-cli/src/commands/trade-nocpi.ts:36` and `percolator-cli/src/commands/trade-nocpi.ts:58`

**Impact**
- Even if a market has a configured oracle, the CLI’s UX trains users to paste an oracle pubkey, and the on-chain program currently accepts it (Finding #1).
- This creates a realistic “transaction builder” attack surface: attackers can provide a seemingly-valid oracle address for a different asset.

**Suggested remediation**
- CLI should fetch slab config (as `trade-cpi` does) and use `mktConfig.indexOracle` by default; optionally allow override behind an explicit `--unsafe-oracle-override` flag.

---

### 3) High/Critical: `InitMarket` ignores the instruction-data `collateral_mint` field (mismatch between signed data and enforced accounts)
**Where**
- Instruction decodes a `collateral_mint` but it’s intentionally ignored: `percolator-prog/src/percolator.rs:1521`
- Config uses `accounts[2]` instead: `percolator-prog/src/percolator.rs:1527` and `percolator-prog/src/percolator.rs:1564`

**Impact**
- A signer/approver tooling that decodes instruction data may think they are initializing one mint, while the program uses a different mint passed in accounts.
- If an admin uses a signing flow that only inspects decoded instruction fields (common), a malicious transaction builder can cause a market to be initialized with an unintended collateral mint.

**Suggested remediation**
- Enforce `collateral_mint == *a_mint.key` in `InitMarket`, or remove the field from the ABI to eliminate the mismatch.

---

### 4) High/Critical: `InitMarket` does not use the oracle accounts listed in the account metas (wallet UIs can be misleading)
**Where**
- CLI spec includes `pythIndex` and `pythCollateral` accounts: `percolator-cli/src/abi/accounts.ts:20`
- Program ignores those accounts entirely and uses the *instruction-data* pubkeys: `percolator-prog/src/percolator.rs:1566` and `percolator-prog/src/percolator.rs:1567`

**Impact**
- Many wallets and review tools show “accounts touched” more prominently than opaque instruction bytes.
- A malicious transaction builder can populate benign oracle accounts in metas (for reviewer comfort) while embedding malicious oracle pubkeys in instruction bytes; the program will store the malicious ones.

**Suggested remediation**
- Either: (a) remove oracle accounts from the ABI to avoid false signals, or (b) require the oracle accounts be passed and verify instruction data matches them.

---

### 5) High: `InitMarket` does not validate that the mint account is a real SPL Mint (type/owner/len)
**Where**
- Uses `a_mint.key` as the mint identity but never checks `a_mint.owner == spl_token::ID` or `Mint::LEN`: `percolator-prog/src/percolator.rs:1527` and `percolator-prog/src/percolator.rs:1564`

**Impact**
- Depending on SPL token invariants and how the vault was created, this can brick the market or create confusing/unsafe UI assumptions about what “collateral mint” actually is.
- More importantly, it increases the “admin signing” attack surface: the only hard check is that the vault token account claims to use that mint (see Finding #6 about vault validation gaps).

**Suggested remediation**
- Validate mint account owner and data length; ideally unpack `spl_token::state::Mint` and sanity-check decimals/supply if needed.

---

### 6) High: `verify_vault` does not check token-account state is initialized (market can be initialized with an unusable vault)
**Where**
- `verify_vault` checks owner, len, mint, and owner fields, but not `tok.state`: `percolator-prog/src/percolator.rs:1456`

**Impact**
- A vault account that is not initialized as an SPL token account (or is otherwise invalid) can pass `TokenAccount::unpack` + mint/owner checks if its bytes look right.
- Later token transfers will fail inside the SPL token program, bricking deposit/withdraw flows and potentially permanently locking the market.

**Suggested remediation**
- Mirror `verify_token_account`’s `AccountState::Initialized` check for the vault too.

---

### 7) Critical: Oracle parser accepts any Pyth-owned account with ≥208 bytes (no account-type/magic validation)
**Where**
- Only owner check is enforced: `percolator-prog/src/percolator.rs:1217`–`1224`
- Then reads fixed offsets without validating account kind: `percolator-prog/src/percolator.rs:1231`–`1234`

**Impact**
- Pyth program owns multiple account types (mapping/product/price variants). Parsing a non-price account as a price can yield garbage values.
- Combined with Finding #1 (oracle substitution in `TradeNoCpi`), this expands the oracle-substitution surface beyond just “wrong feed” to “wrong Pyth account type”.

**Suggested remediation**
- Validate Pyth price account magic/version/type fields (or use an official Pyth client library that does).

---

### 8) High: Oracle parser does not validate Pyth price status (e.g., trading/halted/unknown)
**Where**
- `read_pyth_price_e6` never checks the Pyth status/confidence validity bits; only checks `price > 0`, staleness, and conf ratio: `percolator-prog/src/percolator.rs:1236`–`1260`

**Impact**
- Markets can operate on prices that Pyth itself considers invalid/halted, increasing the chance of wrongful liquidations, margin bypass, or forced global actions.

**Suggested remediation**
- Check the Pyth `status` field and reject non-trading statuses (and/or use EMA price + status).

---

### 9) Critical: Oracle scaling uses `u128::pow` without bounds → silent overflow/wrap produces incorrect prices
**Where**
- `let mul = 10u128.pow(scale as u32);` with unbounded `scale`: `percolator-prog/src/percolator.rs:1266`
- Similar for negative `scale`: `percolator-prog/src/percolator.rs:1269`

**Impact**
- For extreme exponents, `pow` can overflow `u128` and wrap in release builds, yielding a bogus multiplier/divisor.
- This can turn a large real-world price into a tiny on-chain price (or vice-versa), breaking margin safety and liquidation correctness.

**Suggested remediation**
- Clamp supported exponent ranges (e.g., enforce `-12 <= expo <= 12` or similar), and use checked exponentiation (or precomputed tables with bounds).

---

### 10) Critical: Oracle scaling can panic via division-by-zero if `pow` overflows to 0 in the negative-scale path
**Where**
- `let div = 10u128.pow((-scale) as u32); price_u / div`: `percolator-prog/src/percolator.rs:1269`–`1270`

**Impact**
- If `div` becomes 0 due to overflow/wrap, the division will panic, aborting the instruction.
- Any instruction that reads the oracle can become a DoS vector if it ever encounters such an oracle account (and `TradeNoCpi` lets callers choose the oracle).

**Suggested remediation**
- Same as Finding #9, plus guard `div != 0`.

---

### 11) High: Devnet feature disables staleness/conf checks; misbuilt binaries would be oracle-unsafe in production
**Where**
- Staleness/conf disabled behind `#[cfg(feature = "devnet")]`: `percolator-prog/src/percolator.rs:1240`–`1262`

**Impact**
- If the program is accidentally deployed with the `devnet` feature enabled, oracle manipulation defenses are effectively disabled.

**Suggested remediation**
- Add compile-time safeguards (e.g., `#[cfg(all(feature="devnet", not(test)))] compile_error!(...)`) or runtime assertions for cluster.

---

### 12) High: Permissionless `KeeperCrank` exposes `allow_panic` (global state transitions are user-triggerable)
**Where**
- `allow_panic` is user-controlled instruction data: `percolator-prog/src/percolator.rs:1752`
- Passed straight into the engine: `percolator-prog/src/percolator.rs:1812`
- Engine uses it to permit `panic_settle_all` when in stress: `percolator/src/percolator.rs:1242`–`1249`

**Impact**
- Any external caller can trigger global “panic settle” once the engine is in a stress condition, forcing settlement at oracle price across all accounts.
- This is a major griefing/market-manipulation surface: even without insider powers, an attacker can pick *when* the global unwind happens (e.g., during peak volatility).

**Suggested remediation**
- Gate `allow_panic` behind admin/guardian authorization, or require an explicit multi-sig/ratelimit/cooldown.

---

### 13) High: Engine `keeper_crank` silently ignores funding accrual failures (can permanently disable funding)
**Where**
- Funding accrue result is ignored: `percolator/src/percolator.rs:1194`
- Funding accrual can error on bounds (oracle price cap, dt cap, math overflow): `percolator/src/percolator.rs:1751`–`1800`

**Impact**
- If `accrue_funding` errors (e.g., price out of expected range, dt too large), funding stops accruing but the crank still succeeds and advances other state.
- This can permanently “wedge” funding because `last_funding_slot` is not advanced on error, causing `dt` to grow until it exceeds the hard cap and always errors.

**Suggested remediation**
- Propagate funding accrual errors (fail the crank) or handle them explicitly (cap price, clamp dt, or advance `last_funding_slot` with safe behavior).

---

### 14) High: Engine liquidation scan swallows liquidation errors, allowing unliquidatable undercollateralized accounts to persist
**Where**
- Scan ignores all errors and only counts `Ok(true)`: `percolator/src/percolator.rs:1662`–`1666`

**Impact**
- If liquidation fails due to overflow or other edge cases, the account can remain undercollateralized indefinitely, undermining system safety and potentially preventing recovery paths that rely on liquidation.

**Suggested remediation**
- Surface errors (at least record/flag them), and ensure liquidation math is total (no overflows) for all reachable states.

---

### 15) High: ADL “largest remainder” distribution is worst-case O(n²) and can exceed Solana compute (DoS during stress)
**Where**
- ADL distributes `leftover` one unit at a time; each unit scans all accounts to find max remainder: `percolator/src/percolator.rs:2608`–`2656`
- `max_iters` can be up to `MAX_ACCOUNTS` (4096): `percolator/src/percolator.rs:2606`

**Impact**
- In worst-case stress events (exactly when ADL matters), this can make `keeper_crank`, liquidation, or panic/force-realize flows exceed compute limits and fail repeatedly, preventing recovery.

**Suggested remediation**
- Replace with a linear-time selection (bucket/counting by remainder ranges), partial sorting, or a single pass that allocates leftover using a deterministic tie-breaker without repeated global scans.

---

### 16) High: ADL uses saturating multiplication for `loss_to_socialize * unwrapped`, distorting haircut proportions under large values
**Where**
- `let numer = loss_to_socialize.saturating_mul(unwrapped);`: `percolator/src/percolator.rs:2586`

**Impact**
- Saturation collapses distinct large numerators into the same max value, breaking proportionality and potentially allowing adversarial positioning (e.g., one very large `unwrapped` account) to skew haircut allocation and remainder ordering.

**Suggested remediation**
- Use checked wide multiplication (e.g., 256-bit intermediate) or range limits that guarantee no overflow; if overflow is possible, fail safely.

---

### 17) High: Liquidation math relies heavily on saturating arithmetic (can under-close or mis-price in overflow regimes)
**Where**
- `mul_u128` is saturating and is used in margin and liquidation computations (e.g., `compute_liquidation_close_amount`): `percolator/src/percolator.rs:1331`–`1338`

**Impact**
- Saturating overflow can cause liquidation close size calculations to deviate from intended math, potentially leaving accounts under-margined or forcing full closes unexpectedly.
- While “safe” in the sense of avoiding panics, saturation can create hard-to-reason-about edge cases that attackers can target by pushing notional into overflow ranges.

**Suggested remediation**
- Use checked arithmetic with explicit error paths + conservative bounds on position sizes/prices to ensure calculations stay within safe ranges.

---

### 18) High: `TradeNoCpi` risk-reduction gating uses requested size, but still allows oracle-substitution to bypass intent of “risk-only” mode
**Where**
- Gating computes `would_increase_risk(old_lp_pos, -size)`: `percolator-prog/src/percolator.rs:1902`–`1905`

**Impact**
- Even when gating is active, a substituted oracle (Finding #1) can let users open positions whose “risk” under the correct oracle is much larger than under the attacker-chosen oracle. This undermines the effectiveness of risk-reduction-only mode.

**Suggested remediation**
- Fix oracle key binding (Finding #1); consider adding additional constraints under gating (e.g., max abs position delta).

---

### 19) High: `TradeNoCpi` enables a “wrong-market oracle” bypass of `accrue_funding` bounds (secondary DoS wedge)
**Where**
- Funding accrual has strict oracle price bounds: `percolator/src/percolator.rs:1766`–`1778`
- `TradeNoCpi` can use an oracle unrelated to the market: `percolator-prog/src/percolator.rs:1882`

**Impact**
- Even if keeper uses the correct oracle, allowing trades to reference wildly different oracle regimes increases the likelihood of pushing the engine into states where funding/liquidation math hits overflow/edge cases, triggering the “ignored error” wedges in Findings #13–#14.

**Suggested remediation**
- Fix oracle binding in `TradeNoCpi` and consider capping absolute prices/positions in the engine.

---

### 20) High: ABI/account-spec drift in the CLI encourages unsafe assumptions (unused accounts in `Init*` hide what is actually enforced)
**Where**
- CLI declares `InitUser`/`InitLP` include `clock` + `oracle`: `percolator-cli/src/abi/accounts.ts:31` and `percolator-cli/src/abi/accounts.ts:43`
- Program handlers ignore those accounts entirely (only use first 5): `percolator-prog/src/percolator.rs:1589`–`1646`

**Impact**
- Reviewers may assume the program “checks oracle/clock” during account initialization because those accounts are present in metas, but the instruction does not use them.
- This pattern (unused accounts) increases the chance that off-chain tooling/wallet UIs mislead signers about what the program validates, and it makes future refactors risky (people will assume checks exist).

**Suggested remediation**
- Remove unused accounts from the ABI/spec, or enforce/validate them explicitly in the handler.

## Notes / dead ends
- Re-checked the `chatGPT.md` findings: the specific issues called out there appear fixed in the current codebase; I did not re-report them here.
- `TradeCpi` CPI binding and response ABI checks are generally strict and were not the source of new criticals in this review.
