---
name: calc-engine
description: "Deterministic `calc` CLI math engine for AI agents — zero-chat stdout, typed stderr errors, 26 subcommands (eval, batch, stat, finance, matrix, convert-base, convert-unit, calculus, physics-constant, physics, vector, bits, endian, hash, crc, base64, datetime, regex, distribution, assert, check, number, functions, schema, gof, sym). Use whenever an agent needs safe computation or statistical/probabilistic verification offloaded to a subprocess."
---

# calc — CLI math engine for agents

A deterministic CLI that offloads math from the agent's own reasoning. The
contract is byte-exact:

- **stdout**: ONLY the result (one line; trailing newline). No labels, no prose.
- **stderr** (on failure): exactly one line `ErrorType: description`.
- **exit code**: `0` success, `1` domain failure, `2` bad CLI usage (argparse).

## Invocation

```bash
calc <subcommand> [args] [--precision N]
```

If the `calc` console script is not on PATH, run from the repo via
`uv run calc <subcommand> ...`.

Both `calc` and `calcx` resolve to the same entry point — pick whichever is
not shadowed on your platform. **On Windows, use `calcx`.** `calc` there
resolves to the built-in Calculator app (`C:\Windows\System32\calc.exe`),
which is on PATH, so a bare `calc` launches the calculator instead of this
tool; `calcx` has no such collision.

```bash
calcx <subcommand> [args] [--precision N]   # Windows invocation
uv run calcx <subcommand> ...               # from a repo checkout
```

---

## 1. eval — expression evaluation

Safe evaluation via `simpleeval` (no Python `eval`/`exec`). Standard
arithmetic operators (`+ - * / // % **`), comparison (`< <= > >= == !=`),
and boolean (`and or not`) operators all work.

**`**` is exponent; `^` is bitwise XOR** (simpleeval's operator table). `calc eval '2^3'`
returns `1`, not `8` — a confidently wrong answer rather than an error, which corrupts a
whole aggregation when it is used in a formula. Write `a**b` everywhere, and when a
computed figure looks impossible, re-run the expression with `**` before doubting the model.

**Functions — the exhaustive list (41):**

| Category | Functions |
|---|---|
| roots/power | `sqrt`, `cbrt`, `isqrt` (integer sqrt), `pow` |
| trigonometry | `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `atan2` |
| hyperbolic | `sinh`, `cosh`, `tanh` |
| logarithms | `log` (natural; `log(x, base)` two-arg), `ln` (natural-log alias of `log`), `log2`, `log10`, `log1p` |
| exponential | `exp`, `expm1` |
| rounding | `floor`, `ceil`, `trunc`, `fabs`, `round` (banker's rounding) |
| combinatorics | `factorial`, `gcd`, `lcm`, `comb`, `perm` |
| special | `erf`, `erfc`, `gamma`, `lgamma` |
| misc | `hypot`, `degrees`, `radians`, `abs`, `min`, `max` |

**Constants — the exhaustive list (3):** `pi`, `tau`, `e`

Anything else (attribute access, `__import__`, `open`) is rejected.

```bash
calc eval "452.12 * (14 / 3.14)"
calc eval "sqrt(2)" --precision 6            # 1.414214
calc eval "atan2(1, 1) * 2"                  # 1.5708
calc eval "factorial(10)"                    # 3628800
calc eval "erf(1)" --precision 6             # 0.842701
calc eval "gamma(5)"                         # 24
calc eval "comb(5,2)"                        # 10
```

**Compound calculations (two or more steps)**: `eval` accepts multiple
statements — expressions or `name = expr` assignments. Variables persist
across statements; assignments print nothing; one expression result prints
bare, two or more print `N: value` with the 1-based statement index. A failing
statement prints `N: ErrorType: description` in its slot without aborting the
rest (exit 1). `--precision` applies only when rendering, never to stored
variables. **For any calculation with two or more steps, use a single compound
call.** **Statements are separate ARGV entries — `;` is not a separator.** One
argument holding `a=1; a*2` is handed to the evaluator as a single expression:
only the first statement's value is returned, the rest is dropped with just a
stderr `MultipleExpressions` warning, and the partial answer looks like success.

```bash
calc eval 'price=12500' 'qty=37' 'subtotal=price*qty' 'subtotal*1.1' --precision 2
# 508750.00  (single expression result prints bare)
```

For long chains, `calc batch` reads newline-separated statements from stdin
(blank lines and `#` comments ignored):

```bash
calc batch <<'EOF'
price = 12500
qty = 37
subtotal = price * qty
subtotal * 1.1
EOF
```

**Variables with `--let`** (repeatable): `calc eval "a*b" --let a=2 --let b=3`
→ `6`. Numeric literals only; names must be valid identifiers and must not
shadow functions/constants (`--let sqrt=2` is an `ArgumentError`).
Integer-looking literals (`2`, `-3`) bind as integers; `2.5`, `2.0`, `2e0`
bind as floats — results computed from integer bindings render bare
(`3`, not `3.0000`).

**Exact rational arithmetic `--exact`**: evaluates with `fractions.Fraction`
(decimal literals parsed exactly) and prints an integer or `p/q` in lowest
terms: `calc eval "-0.35*(1+0.5*(0.5-0.25)*2)" --exact` → `-7/16`. Allowed:
`+ - * / // % **`, integer-valued exponents only, parentheses, numeric
literals. Functions/names are not allowed; anything not exactly representable
is a `MathError: result not exactly representable`. `--exact` with
`--precision` is an `ArgumentError`.

---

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

## Error handling (self-correction protocol)

On failure, parse the stderr prefix and adjust the call:

| Prefix | Meaning | Typical correction |
|---|---|---|
| `MathError:` | div by zero, bad dimensions, singular inverse, non-real result, fractional base conversion | change the math, not the syntax |
| `SyntaxError:` | unparseable expression, invalid JSON, invalid digit for base | fix quoting/format; matrices are JSON, not Python literals |
| `ValueError:` | unknown unit or physical constant | use a standard unit string (e.g. `degC`) or known symbol |
| `ArgumentError:` | missing/extra args, unknown operation/domain/symbol | provide exactly the required argument set |
| `AssertionError:` | failed `assert` operation | the asserted claim is false; not a usage error |
| `LimitError:` | resource guard: timeout, oversized argument, result beyond the digit limit | shrink the request (fewer digits, smaller arguments) or raise the cap via CALC_* env vars |
| `CheckFailed:` | failed `check --strict` | the compared values differ beyond tolerance |

Always treat non-zero exit as failure; never depend on stderr when exit is 0
(stderr is empty on success).

## Rendering

`--precision N` (default 4) applies to float output on every subcommand.
Fixed-point within magnitude band [1e-4, 1e16); general format (significant
digits) outside it. `inf`/`-inf`/`nan` render literally; complex results are
`MathError`. Symbolic calculus results (indefinite integrate, limits at
infinity) return sympy-style strings, e.g. `x**3/3`.

## Notes for agent callers

- Pass matrices/vectors/datasets as **strict JSON** strings; quote them.
- `eval` has no built-in variables other than `pi`/`tau`/`e` — no free `x` in
  eval (use `calculus` with `--var` for symbolic work); assignment statements
  bind variables within one invocation only.
- `convert-base` is integer-only; fractional input is a `MathError`.
- `stat mode` on multimodal data returns the first mode only; `stat multimode`
  returns ALL modes sorted ascending.
- Resource caps (defaults in parentheses, each overridable via env):
  result digits (`CALC_MAX_RESULT_DIGITS=100000`), factorial/comb/perm
  argument (`CALC_MAX_FACTORIAL_ARG=20000`), comb/perm n
  (`CALC_MAX_COMB_N=100000`), expression length
  (`CALC_MAX_EXPRESSION_CHARS=10000`), wall-clock timeout
  (`CALC_TIMEOUT_SECONDS=10`, `0` disables). A tripped cap is `LimitError`
  — shrink the request or raise the cap explicitly.

## Reference index

Every file here is loaded on demand; the main file above is what you always need.

| Read this | When |
|---|---|
| `this file, §distribution (the contract test reads it here)` | the distribution registry itself — which families exist and their parameters |
| `references/subcommands.md` | constants, base/unit conversion, or any subcommand not shown above |
| `references/verification.md` | a figure that must be verified rather than computed — GoF, symbolic, assert/check |
| `references/input-resolver.md` | piping a file or stdin into a data positional |
