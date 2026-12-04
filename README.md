# Yubi Engineering Campus Challenge — High-Precision Bond Pricing Engine

A deterministic, high-throughput fixed-income pricing and institutional demand elasticity engine built with 28-digit `decimal.Decimal` arithmetic and zero external API dependencies.

## System Architecture

```text
+-----------------------------------------------------------------------+
|                         CLI & Benchmark Runner                        |
|               (bond_engine.main / bond_engine.benchmark)              |
+-----------------------------------+-----------------------------------+
                                    |
          +-------------------------+-------------------------+
          v                                                   v
+-----------------------------+               +-----------------------------+
|   Schedule & Conventions    |               |   Demand Elasticity Engine  |
|  (schedule.py, conventions) |               |       (elasticity.py)       |
| - 30/360 US, ACT/360,       |               | - Constant-Elasticity Curve |
|   ACT/365F, ACT/ACT ISDA    |               | - Piecewise Order-Book      |
| - EOM & Business-Day Rolls  |               | - Point/Arc Elasticity      |
| - Short/Long Front Stubs    |               | - Clearing P* & YTM*        |
+--------------+--------------+               +--------------+--------------+
               |                                             |
               +----------------------+----------------------+
                                      v
                        +-----------------------------+
                        |   Deterministic DCF Pricer  |
                        |         (pricer.py)         |
                        | - Accrued Interest          |
                        | - Dirty & Clean Price       |
                        | - Macaulay/ModDur/Convexity |
                        | - Hybrid Newton-Brent YTM   |
                        +-----------------------------+
```

## Mathematical Formulations

- **DCF Valuation & Discount Recurrence**:
  For future cash flows $CF_i$ at compounding-period times $t_i = t_0 + i$ with compounding frequency $m$ and yield $y$:
  $$P_{\text{dirty}}(y) = \sum_{i=0}^{N-1} CF_i \cdot \left(1 + \frac{y}{m}\right)^{-t_i}, \quad P_{\text{clean}} = P_{\text{dirty}} - AI$$
  Discount factors are evaluated via $df_0 = (1 + y/m)^{-t_0}$ and $df_i = df_{i-1} / (1 + y/m)$, eliminating $N - 1$ transcendental `pow()` calls while preserving 28-digit `Decimal` precision.

- **Day-Count Fractions & Accrued Interest**:
  Supports `30/360 US` (with end-of-February rules), `ACT/360`, `ACT/365F`, and `ACT/ACT ISDA` (calendar-year leap splitting). Accrued interest prorates the current period coupon by $\frac{\text{DCF}(t_{\text{start}}, t_{\text{settle}})}{\text{DCF}(t_{\text{start}}, t_{\text{end}})}$.

- **Hybrid YTM Solver**:
  Solves $P_{\text{dirty}}(y) - P_{\text{target}} = 0$ using analytical-derivative Newton-Raphson ($P'(y) = -P_{\text{dirty}} \cdot D_{\text{mod}}$) with pure-`Decimal` Brent's method fallback on bracket $[y_{\min}, y_{\max}]$ for guaranteed convergence to $10^{-14}$ across distressed and negative-yield regimes.

- **Institutional Price Elasticity of Demand**:
  Models isoelastic demand $Q(P) = Q_0 (P/P_0)^{-\varepsilon}$ and piecewise-linear order-book depth $Q(P)$, computing point elasticity $E_p = \frac{dQ}{dP}\frac{P}{Q}$, symmetric midpoint arc elasticity, yield-spread sensitivity, and market-clearing $(P^*, y^*)$ under supply shocks.

## One-Command Execution

Run the full invariant test suite (53 tests), sample portfolio valuation, elasticity scenarios, and 50,000-bond throughput benchmark (~9 seconds total, well within the 3-minute limit):

```bash
make run
```

Or run inside a deterministic `python:3.12-slim` container:

```bash
docker build -t yubi-bond-engine . && docker run --rm yubi-bond-engine
```

Individual targets:
- `make test` — Run `pytest -v`
- `make benchmark` — Run `python -m bond_engine.main`
- `make docker-run` — Build and run the Docker image

## Sample Output

```text
============================= 53 passed in 0.80s ==============================
=== Yubi High-Precision Bond Pricing Engine ===
Settlement Date: 2025-06-16

Bond ID              Clean   Accrued      Dirty   ModDur     Conv     YTM Err
------------------------------------------------------------------------------
CORP-IG-2030     1027.3485    5.5972  1032.9457   4.1511  20.8190    4.00e-28
ZCB-SOV-2029      831.9658    0.0000   831.9658   3.4928  13.9014    7.10e-28
STUB-QTR-2027    1006.8264    0.1957  1007.0221   2.2691   5.9650    4.48e-20
HY-DIST-2028      675.5977   27.8493   703.4470   1.8683   5.2203    3.03e-20

=== Institutional Demand Elasticity Scenarios ===
[Isoelastic e=2.5] Base P=1027.3485 | Point El=-2.5000 | Arc El=-2.4999 | Clearing P*=988.9189 (YTM*=6.7670%)
[Order-Book Depth] Base P=1027.3485 | Point El=-25.2721 | Arc El=-22.0987 | Clearing P*=1032.0000 (YTM*=5.7418%)

=== Throughput Benchmark ===
Evaluated 50,000 bonds in 8.200s (6,098 bonds/sec)
Latency (us): p50=113.90 | p95=268.80 | p99=1264.53
```
