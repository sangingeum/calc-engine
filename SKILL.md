---
name: calc-engine
description: "Deterministic calc CLI for agent math, stats, verification."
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
| `references/subcommands.md` | anything beyond a plain `eval` expression — constants, conversions, the rest of the CLI |
| `references/verification.md` | a figure that must be verified rather than computed — distributions, GoF, symbolic, assert/check |
| `references/input-resolver.md` | piping a file or stdin into a data positional |
