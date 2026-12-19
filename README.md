# `rattle-fin` — Formally Verified Financial Primitives in Rattle

> A `mathlib` for finance: exact 128-bit monetary arithmetic, penny-conserving allocation, zero-tolerance double-entry ledgers, cost-basis-conserving lot booking, and strictly-positive debt settlement — **100% formally verified in Rattle + AnTT down to x86-64 machine code**.

## Philosophy

Most financial and accounting software independently reimplements the same foundational primitives — currencies, rounding, splits, double-entry ledgers, cost-basis lots, and reimbursement solvers — in different languages, repeatedly introducing subtle penny leaks, float rounding bugs, `Number.MAX_SAFE_INTEGER` overflows, tolerance loopholes, and cost-basis drift.

`rattle-fin` implements these primitives **once**, with machine-checked mathematical proofs in AnTT (`0` axioms, `0` unproved modules, `#[total]` on every pure financial operation), so downstream applications compose them directly and inherit every conservation law for free.

## Architecture (5 Verified Sub-Crates)

| Crate | Purpose | Machine-Checked Mathematical Theorems |
|---|---|---|
| `//money:fin_money` | Exact `i128` scaled `Money`, ISO `Currency` (`base >= 2`, `exp <= 18`), all 10 `RoundingMode`s (`Down`, `Up`, `TowardsZero`, `AwayFromZero`, `HalfUp`, `HalfDown`, `HalfEven`, `HalfOdd`, `HalfTowardsZero`, `HalfAwayFromZero`) | `upscale_preserves_value`, `floor_div_identity`, `round_div_exact`, `round_div_brackets`, `round_div_error_bound` (strict `< 1` minor unit error across all 10 modes), `half_even_tie_is_even` (banker's rounding tie-to-even), `sum_z-append`, `sum_z-set`, `sum_z-inc_at`, `sum_z-perm` (permutation invariance) |
| `//allocate:fin_allocate` | Overflow-resistant Hamilton largest-remainder `apportion`, Dinero-compat `allocate_first`, `distribute_even` | `IsAllocation` (`length shares == length weights` & `sum_z shares == amount`), `sum_z-replicate`, `zero_weight_base`, `inc_list_sum`, `even_split_sum` |
| `//ledger:fin_ledger` | Zero-tolerance double-entry `Posting`, `BalancedTx`, `interpolate`, `TrialBalance`, `assert_balance` | `currency_sum-append`, `empty_balanced`, `balanced_append` (Fundamental Accounting Equation preservation), `interpolate_balances` |
| `//lots:fin_lots` | Exact-total-cost `Lot` (`units > 0` ghost invariant), `LotBook`, `FIFO`/`LIFO`/`HIFO`/`AVERAGE`/`STRICT` reduction, `merge_average`, `apply_split` | `partial_lot_conserves` (unit & cost-basis conservation on partial sales), `partial_head_conserves`, `split_preserves_cost_basis` |
| `//settlement:fin_settlement` | Strictly-positive `Transfer` (`amount > 0`, `from != to` ghost invariants), `solve_settlement`, `verify_settled` | `single_xfer_zero_sum`, `settlement_step_preserves_sum`, `valid_transfers_snoc` |

## Downstream Ports Powered by `rattle-fin`

Three heavily-used, actively-maintained open-source finance projects (16,288 combined GitHub stars) have been ported to separate repositories built directly on top of `rattle-fin`:

1. **`rattle-dinero`** *(port of `dinerojs/dinero.js`, 6,822 ★, TypeScript, MIT)* — consumes `fin_money` + `fin_allocate`
2. **`rattle-beancount`** *(port of `beancount/beancount`, 6,319 ★, Python, GPL-2.0)* — consumes `fin_money` + `fin_ledger` + `fin_lots`
3. **`rattle-spliit`** *(port of `spliit-app/spliit`, 3,147 ★, TypeScript, MIT)* — consumes `fin_money` + `fin_allocate` + `fin_settlement`

## Building & Verifying

Requires a bootstrapped [Rattle](https://github.com/anthropics/rattle) toolchain at `../rattle/rattle`:

```bash
bazel build //...
bazel test //...
```

All proofs are checked with zero axioms and zero unproved modules.

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
