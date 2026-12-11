# calc — verification backends

Read when a figure must be *proved* rather than computed: goodness-of-fit, symbolic equivalence, assertions, or the QA-gate check.

## gof — goodness-of-fit tests (verification backend)

`--field` is REQUIRED for every op (omitting it is an `ArgumentError`):
`statistic` or `p` (all ops), plus `df` for `chi2`/`chi2-bins`.

```bash
calc gof ks DATA FAMILY [family flags] --field statistic|p
calc gof chi2 OBSERVED EXPECTED [--ddof N] --field statistic|p|df
calc gof chi2-bins DATA FAMILY [family flags] --bins K [--ddof N] --field statistic|p|df
```

- **ks**: one-sample two-sided Kolmogorov–Smirnov test against the family's
  CDF, identical to `scipy.stats.kstest(data, cdf, method='auto')` (pinned
  convention). Continuous families only (`uniform beta normal lognormal
  exponential gamma t chi2 kumaraswamy`); `binomial`/`poisson` are
  `ArgumentError`.
- **ks on `two-point`** (the step-CDF family): a two-point mixture — two point
  masses at authored locations with authored weights. Flags: `--low`/`--high`
  are the mass locations (`low < high`), `--weight-low`/`--weight-high` their
  masses (both positive, summing to 1) — e.g. the sweep's 25/75 bimodal arm is
  `--low 0.25 --high 0.75 --weight-low 0.25 --weight-high 0.75`. A step CDF has
  no density, so the pinned continuous convention does not apply here: the
  statistic is the **exact discrete two-sided supremum** (the route the
  reference bimodal preflight uses), and `--field p` is an `ArgumentError` (no
  pinned p for a step CDF; the continuous asymptotic p is conservative under
  ties). `chi2-bins` is likewise `ArgumentError` (equiprobable PPF bins are
  undefined for point masses).
  - **Ties / duplicate support points** (degenerate-but-well-defined): equal
    data values collapse to ONE support point — a value appearing k times
    contributes a single (post-jump, pre-jump) pair, not k steps. At each
    distinct value `p` the statistic charges the post-jump theoretical value
    `F(p)` against the post-jump empirical CDF, and the pre-jump (left-limit)
    theoretical value `F(p − 1e−12)` against the pre-jump empirical CDF. The
    `1e−12` left-limit offset is the precision-12 hygiene rule (calc-engine #10,
    per the #4 resolution): the offset is authored rather than obtained by
    rounding the support points, and support points/weights are used as given.
    A sample
    that matches the mixture exactly therefore scores `D = 0` (whereas
    `scipy.stats.kstest` on the same step CDF reports the maximum possible
    `D = 0.5`).
- **chi2**: OBSERVED/EXPECTED are JSON arrays of counts of equal length; sums
  must match (else `MathError`); `df = k − 1 − ddof`.
- **chi2-bins**: K equiprobable bins from the family's PPF at i/K; expected
  count n/K per bin; data outside the family's support ⇒ `MathError` (no
  silent clipping); requires n/K ≥ 5 else `MathError: expected count per bin
  < 5`; `df = K − 1 − ddof`.
- DATA/OBSERVED/EXPECTED accept `@file` / `@-` (see Input resolver).

```bash
calc gof ks "[0.05,0.2,0.35,0.5,0.65,0.8,0.95]" uniform --low 0 --high 1 --field statistic
                                             # 0.0929
calc gof chi2 "[18,22,20,20]" "[20,20,20,20]" --field p   # 0.9402
# bimodal preflight: sample in a file, mixture authored inline
calc gof ks @bimodal.json two-point --low 0.25 --high 0.75 \
  --weight-low 0.25 --weight-high 0.75 --field statistic   # exact step-CDF D
```
## sym — symbolic equivalence / simplify / expand (real domain)

Symbols must be declared with `--var` (undeclared ⇒ `SyntaxError`). Decimal
literals are parsed as EXACT rationals (0.35 → 7/20) so identities with
decimal coefficients hold exactly.

- `sym equiv EXPR1 EXPR2 --var A ...` prints `true` iff simplify(E1−E2) = 0;
  `false` iff provably non-zero (non-zero constant, or differs by > 1e-9 at
  any point of the fixed rational test grid {1/2, −1/3, 7/5, 3, −2, 11/13,
  1/100}); otherwise `MathError: undecided`. No randomness.
- `sym simplify EXPR` / `sym expand EXPR` print the sympy-style string.

```bash
calc sym equiv "-0.35*(1+0.5*(0.5-A)*2)" "-0.525+0.35*A" --var A   # true
calc sym equiv "(x+1)**2" "x**2+1" --var x                          # false
calc sym expand "(x+1)**2" --var x                                  # x**2 + 2*x + 1
```
## assert — deterministic assertions

```bash
calc assert approx 0.5 0.4999999            # true — |a−e| ≤ atol + rtol·|e|; atol=rtol=1e-6 default
calc assert approx 1 1.000001 --atol 1e-5   # true
calc assert equal 1 1                       # true
calc assert between 0.5 0 1                 # true — endpoints INCLUSIVE
calc assert sign 0.35 positive              # true
calc assert sign 0 zero                     # true
calc assert abs-lt 0.01 0.05                # true — |a| < |b|
calc assert abs-gt 0.10 0.05                # true — |a| > |b|
```

Sign names (exhaustive): `positive, negative, zero, nonnegative, nonpositive`.
Failure is a domain failure: stdout stays empty, stderr is exactly one
`AssertionError: description` line, exit code 1. Malformed calls (unknown
sign, wrong operand count, `low > high` in between) are `ArgumentError`.
## check — expression assertion (QA-gate one-call)

`assert` takes numeric literals; `check` evaluates FULL eval expressions on
both sides — use it instead of re-deriving a value to compare.

```bash
calc check --actual "0.1+0.2" --expected "0.3"          # true  (tolerances atol=rtol=1e-9)
calc check --actual "1/3" --expected "0.333"            # false — but exit 0 (a negative answer is a valid result)
calc check --actual "1/3" --expected "0.333" --strict   # exit 1, stderr CheckFailed: actual=... expected=...
calc check --actual "1000.0001" --expected "1000" --rtol 1e-6 --atol 0   # true
```

- Comparison: `abs(a−e) ≤ atol + rtol·abs(e)`.
- Output is literally `true`/`false`; exit 0 in both cases — a false check
  is a valid ANSWER, not a failure. With `--strict` a false check is a
  domain failure: stderr `CheckFailed: actual=<a> expected=<b>`, exit 1,
  empty stdout.
- Both expressions run through the same evaluator (all eval functions;
  `--let` bindings and assignments are NOT supported in check operands).
