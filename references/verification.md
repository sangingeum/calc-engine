# calc — verification backends

Read when a figure must be *proved* rather than computed: distributions, goodness-of-fit, symbolic equivalence, assertions, or the QA-gate check.

## distribution — probability distributions (verification backend)

Eleven families; parameters are always **named flags** (abbreviations are
disabled on this subcommand — exact flags only):

| family | flags | parameterization / constraints |
|---|---|---|
| `uniform` | `--low --high` | pdf = 1/(high−low) on [low, high]; low < high |
| `beta` | `--alpha --beta` | shape/shape; both > 0 |
| `normal` | `--mu --sigma` | N(mu, sigma^2); sigma > 0 |
| `lognormal` | `--mu --sigma` | log X ~ N(mu, sigma^2); sigma > 0 |
| `exponential` | `--scale` | rate = 1/scale; scale > 0 |
| `gamma` | `--shape --scale` | both > 0 |
| `binomial` | `--n --p` | n non-negative INTEGER, 0 ≤ p ≤ 1 |
| `poisson` | `--lam` | lam > 0 |
| `t` | `--df` | Student's t (standard); df > 0 |
| `chi2` | `--df` | df > 0 |
| `kumaraswamy` | `--a --b` | a > 0, b > 0; closed-form CDF/PPF; sample via inverse-CDF on the PCG64 uniform stream |

Moments that do not exist (t mean for df ≤ 1) are `MathError: moment
undefined`; moments that are infinite by definition (t variance for
1 < df ≤ 2) render `inf` — never `nan`.

Operations (one value per stdout line, byte-exact):

```bash
calc distribution mean beta --alpha 2 --beta 2           # 0.5000
calc distribution variance beta --alpha 2 --beta 2       # 0.0500
calc distribution variance beta --alpha 4.05 --beta 4.05 # 0.0275  ← named regression case; NOT 0.05
calc distribution stddev beta --alpha 2 --beta 2         # 0.2236
calc distribution skewness beta --alpha 2 --beta 2       # 0.0000
calc distribution kurtosis normal --mu 0 --sigma 1       # 3.0000
calc distribution excess-kurtosis normal --mu 0 --sigma 1 # 0.0000
calc distribution pdf beta 0.5 --alpha 2 --beta 2        # 1.5000 (positional x; --x also accepted)
calc distribution cdf beta 0.5 --alpha 2 --beta 2        # 0.5000
calc distribution ppf beta 0.5 --alpha 2 --beta 2        # 0.5000 (positional q; --q also accepted)
calc distribution validate beta --alpha 2 --beta 2       # true
calc distribution sample beta --alpha 2 --beta 2 --size 5 --seed 123
                                                         # [0.1486,0.7646,0.4182,0.5289,0.7776]
calc distribution compare-moments beta --alpha 2 --beta 2 --family2 uniform --low2 0 --high2 1 --moment mean
                                                         # true (preferred explicit form)
calc distribution compare-moments beta --alpha 2 --beta 2 uniform --low 0 --high 1 --moment mean
                                                         # true (positional form also accepted)
```

Definitions and conventions (pinned by tests):

- **kurtosis** = fourth standardized moment, NON-excess (normal = 3);
  `excess-kurtosis` = kurtosis − 3.
- **sample determinism**: numpy PCG64 (`np.random.default_rng(seed)`,
  numpy 1.26.4 / scipy 1.17.1 pinned in `uv.lock`). `--seed` is REQUIRED; no
  implicit time source; the same seed reproduces the same stream across runs
  and environments. It is NOT expected to match another language/runtime's RNG
  stream — it is for "does theory predict this?" checks, not bit-exact replay.
- **sf**: survival function P(X > x) computed via the library's survival
  function (NOT `1 − cdf`) so extreme tail probabilities keep precision:
  `calc distribution sf normal 8 --mu 0 --sigma 1` → `6.221e-16`.
- **validate** prints `true` on valid parameters; invalid parameters fail
  with a typed `MathError` (e.g. `uniform requires low < high`). Missing
  required parameters are `ArgumentError`.
- **compare-moments** prints `true`/`false` comparing ONE moment
  (`--moment` = mean|variance|stddev|skewness|kurtosis) of two families.
  Preferred form: `compare-moments <fam1> <fam1 params> --family2 <fam2>
  <fam2 params with *2 suffixes> --moment <m>`; the positional form
  (`... <fam1 params> <fam2> <fam2 unsuffixed params>`) is also accepted.
  compare-moments is the ONLY distribution op that accepts parameters of two
  families at once. Every other op rejects a parameter that does not belong
  to the chosen family: `distribution mean normal --mu 0 --sigma 1 --alpha 3`
  → `ArgumentError: --alpha is not a parameter of normal`.
- **unknown `--flags` are rejected on every subcommand**:
  `ArgumentError: unrecognized arguments: <tokens>` (exit 1). A mistyped
  option can never silently change the computation. An explicit `--`
  separator still forces its operands to be taken literally as positionals.
- **describe** is deliberately rejected (it would emit structured output);
  call `mean`/`variance`/`stddev` individually instead.
- `ppf` requires q ∈ [0,1] (else `MathError`); `ppf(0)` on continuous
  families renders `-inf`.
- `cdf(ppf(p)) ≈ p` holds for representative probabilities (tested roundtrip).
- **fit**: closed-form moment matching, `calc distribution fit <family>
  --mean M --variance V --field <param>` (one fitted parameter per call).
  Supported families: `beta` (c = M(1−M)/V − 1; alpha = M·c, beta = (1−M)·c;
  requires 0<M<1, 0<V<M(1−M)), `gamma` (shape = M²/V, scale = V/M),
  `normal` (mu = M, sigma = √V), `lognormal` (sigma² = ln(1+V/M²),
  mu = ln M − sigma²/2), `uniform` (M ∓ √(3V)). Infeasible targets are
  `MathError`; `kumaraswamy` and other families are `ArgumentError`.
```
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
