# calc — input resolver

Read only when piping data into a data positional (`@file`, `@-`, `@@` escaping).

## Input resolver: `@file`, `@-`, `@@escape` (applies to data positionals)

Every positional that carries data or text accepts:

| token | meaning |
|---|---|
| `@<path>` | read the file at `<path>` |
| `@-` | read all of stdin |
| `@@<text>` | literal text `@<text>` (escape) |

Applies to: JSON dataset arguments of `stat`, `matrix`, `vector`, `gof`, and
`sym` expressions; the **subject** argument of `regex` (the last text
argument — pattern and replacement are always literal); data argument of
`hash`, `crc`, `base64` (read as RAW bytes — no decoding, no newline
stripping; `base64 decode` re-encodes as text). Read-only; regular files
only; default cap
16 MiB, override with `--max-input-bytes N`. Only one `@-` per invocation.
`--input hex` combined with `@file`/`@-` is an `ArgumentError` — file bytes
are always hashed raw and the flag is never silently ignored; use
`--input hex` only with inline hex.

```bash
printf '[1,2,3,4]' | calc stat mean @-      # 2.5000
calc hash sha256 @fixture.bin               # digest of the file's bytes
calc hash sha256 @@hello                    # digest of the literal '@hello'
```

Arguments beginning with `-` (e.g. `calc eval "-2+5"`) work everywhere; the
`--` separator also still works.

> **Warning: a distribution's mean matching another distribution does not
> imply variance, tail behavior, modality, or other shape properties are
> matched.** Beta(2,2) and Uniform(0,1) share mean 0.5 but have variances
> 0.05 vs 1/12; Beta(4.05,4.05) has variance ≈ 0.02747252747, NOT 0.05.
> Always verify shape moments separately via `compare-moments`.
