# Verification

Every claim the compiler makes is measured against something that does not
share its code.

## The reference interpreter

`src/interp.rs` executes a program directly from the specification's rules,
generic over the number type (f64, f32, fixed point). It is the meaning of a
program. It is slow and simple on purpose.

## The differential test

`difftest` generates random programs — several inputs, folds, scans, lifts,
turns, gathers, rolls, functions with bodies, `⇒` loops — compiles each at f64
and f32 with every sweep split across three threads, runs it through both C
entrypoints, and compares the cells with the interpreter **bit for bit**. It
also takes whatever the `!` check claimed about the program and holds it to the
run: a claim the run contradicts is reported as unsound. CI runs six seeds on
every push; locally, `./target/release/difftest 20260909 300`.

```
seed 20260909: compared 235 (86 with two inputs, 101 iterating, 51 through a function),
  skipped 65, mismatches 0, f32 mismatches 0, claims checked 156, unsound 0
```

## The circuit leg and the JAX test

`DIFFTEST_SV=1` adds a leg that emits each program as a circuit, simulates it
with Verilator and compares the cells with the interpreter, again bit for bit
(87 of 88 generated programs at the last count; the one left is a construct the
emitter refuses with a line). Fixed-point circuits are compared with the
fixed-point interpreter. The JAX module is held to the interpreter bit for bit
where XLA allows, and within one ulp at the scale of the space where XLA
reorders a fold or uses its own `exp`; the tolerances were measured, not
assumed.

## What `!` checks

`! (expr)` asserts a property of every cell for every input, at compile time.
The check is interval arithmetic over binary64 rounding (binary32 under
`--f32`): every operation's result is the exact one times `(1 ± 2⁻⁵³)`, so a
claim that only holds over the reals is not accepted.

```
[Phase 3] Static Constraint Solver (!) Validation...
  └─ Backend: interval at f64
  └─ [proved]   (OUTPUT >= 0)
  └─ [unproven] ((△ - ▽) / (△ + ▽)) — the denominator ranges over [-inf, +inf], which includes zero
  └─ Output ∈ [0, +inf]
```

`proved` means the interval argument closes; `unproven` means it does not, and
the build continues; `VIOLATED` means the claim is false for some cell and the
build stops. The check assumes no overflow, subnormals or NaN. It is refuted,
never trusted: the differential test compares its claims with real runs.

## Determinism and threads

The same source gives byte-identical IR (CI checks two builds); the result
does not depend on the number of threads or the grain (the threads test builds
the same program for 1, 4, 7 and all threads and compares the bits); `?` is a
hash, so a Monte Carlo run is reproducible.

## Where to look

- `tests/compiler_test.rs` — 158 tests: the language, the ABI, threads, fusion,
  kept scratch, the circuit (Verilator; skipped when it is not installed), the
  JAX module (skipped when JAX is not importable), the command line, the
  diagnostics
- `src/bin/difftest.rs` — the generator and the comparison
- `.github/workflows/ci.yml` — what runs on every push
