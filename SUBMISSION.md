**Submission Header:** Problem 1 - High-Precision Bond Pricing Engine

**Candidate Name:** Taher Batterywala

**Institution & Roll Identifier:** Vellore Institute of Technology | 23BAI10502

**GitHub Repository Link:** https://github.com/TaherBatterywala/yubi-challenge-1

**Target Commit Hash:** e916fe46583b70224ea524f210de549483a74c10

---

## 1. Problem Definition
Institutional fixed-income platforms require deterministic, auditable bond valuation across heterogeneous term-sheet conventions—day-count fractions, coupon frequencies, business-day rolls, and front-stub periods—coupled with fast yield-to-maturity (YTM) inversion and institutional demand-elasticity modeling. IEEE-754 floating-point arithmetic introduces cumulative rounding drift in accrued interest and multi-period discounting, while naive root-finders can diverge on distressed or negative-yield instruments.

## 2. Solution Approach with usecase
**Workflow:**
1. Define an immutable `BondSpec` (face value, coupon, dates, frequency, day-count, business-day convention).
2. `schedule.py` generates chronological `CashFlow` schedules backward from maturity, handling short/long front stubs and business-day rolls.
3. `pricer.py` computes accrued interest, dirty/clean price, Macaulay/modified duration, convexity, and solves YTM from clean or dirty price.
4. `elasticity.py` evaluates institutional demand curves (isoelastic or piecewise order-book depth) under price/supply shocks to determine market-clearing price and yield.

**Trade-off:** Standard-library `decimal.Decimal` (28-digit precision) was chosen over `float64` to guarantee zero float leakage and exact accounting parity at the cost of higher per-operation CPU overhead than C-backed floats.

## 3. User Interface Design wherever applicable
The engine exposes a deterministic CLI (`python -m bond_engine.main`) and `Makefile` (`make run`) that execute the 53-test invariant suite, value a 4-bond sample portfolio (IG corporate, zero-coupon sovereign, front-stub quarterly, distressed high-yield), print elasticity/clearing tables, and run a 50,000-bond throughput benchmark.

## 4. System Architecture & Technical Approach
- **Domain & Conventions (`models.py`, `conventions.py`):** Frozen `dataclass` models enforce input invariants at construction. Exact ISDA/SIFMA day-count fractions (`30/360 US` with Feb EOM rules, `ACT/360`, `ACT/365F`, `ACT/ACT ISDA`) and `FOLLOWING`/`MODIFIED_FOLLOWING` rolls operate in a 28-digit `Decimal` `localcontext`.
- **DCF & Hybrid YTM Solver (`pricer.py`):** Dirty price uses $P(y) = \sum CF_i (1 + y/m)^{-t_i}$ via an iterative discount-factor recurrence $df_i = df_{i-1} / (1 + y/m)$, requiring only one fractional `pow()` per bond. `solve_ytm` combines analytical-derivative Newton-Raphson ($P'(y) = -P \cdot D_{\text{mod}}$) with a pure-`Decimal` Brent's method fallback on bracket $[y_{\min}, y_{\max}]$ for guaranteed convergence.
- **Demand Elasticity (`elasticity.py`):** `ConstantElasticityDemandCurve` and `PiecewiseOrderBookCurve` compute point elasticity, symmetric midpoint arc elasticity, yield-spread sensitivity, and clearing $(P^*, y^*)$.

## 5. Invariants, Concurrency & Edge Conditions
- **Guaranteed Invariants:** `Clean + Accrued == Dirty` to `< 10^-12`; Par bond parity (`Coupon == YTM` on coupon dates); `Price(YTM(Price)) == Price` round-trip parity; strict monotonicity ($dP/dy < 0$); zero float leakage (`isinstance(x, Decimal)` on all outputs); law of demand ($dQ/dP < 0$).
- **Adversarial & Edge Cases Tested:** `settlement >= maturity`, negative yields (`-1.5%`), `0%` coupon, `50%` distressed yield, leap-day EOM rolls (`2028-02-29`), short/long front stubs, 1-day-to-maturity settlement, and out-of-depth order-book supply shocks.
- **Concurrency:** All domain models and pricing functions are stateless and immutable, making them inherently thread/process-safe.

## 6. Empirical Benchmarks & Performance Metrics
- **Environment:** Python 3.11.5 (local Windows) / `python:3.12-slim` (Docker), 28-digit `Decimal` context, `numpy==2.1.3` for percentile aggregation.
- **Correctness:** **53/53** `pytest` invariants passed in **0.21s**; sample portfolio YTM round-trip error **<= 4.48e-20**.
- **Throughput & Latency (50,000 bonds across 20 convention templates):** Completed in **6.465s** (**7,734 bonds/sec**); **p50 = 110.75 us**, **p95 = 183.80 us**, **p99 = 405.60 us**.
- **Optimization Impact:** Replacing per-cash-flow `Decimal.__pow__` calls with the discount-factor recurrence cut 50,000-bond runtime from **41.015s** to **6.465s** (6.3x faster, >5x speedup).

## 7. Trade-Off Analysis & Scalability Limits
- **Trade-offs:** Pure-Python `Decimal` provides audit-grade determinism and zero C-extension build friction at ~110 us/bond, whereas vectorized `float64` would be faster but violates exact accounting parity.
- **10x Scale Bottleneck & Remediation:** At 500,000+ bonds, single-threaded Python execution becomes CPU-bound (~65s). Remediation: shard bond batches across `multiprocessing` workers (leveraging stateless `BondSpec`/`PricingResult` immutability) or compile the DCF inner loop in Cython/Rust `decimal128`.

## 8. AI Assistance Audit Log (Mandatory)
- **Tools Used:** Antigravity AI coding assistant (Google Deepmind) for scaffolding, test generation, and refactoring.
- **Bug Diagnosed & Fixed:** During Phase 2 hardening, the AI-generated `_subtract_months` helper in `src/bond_engine/schedule.py` used `min(anchor.day, max_day)` without checking whether `anchor` was an End-of-Month (EOM) date. On a leap-day maturity (`2028-02-29`), stepping back 6 months yielded `2027-08-29` instead of `2027-08-31`, and the loop break condition (`prev_date <= issue_date`) misclassified regular EOM periods as front stubs. Diagnosed via `test_end_of_month_roll_integrity` and fixed by snapping EOM anchors to `max_day` and distinguishing `prev_date == issue_date`.
