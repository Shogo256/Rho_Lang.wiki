# Verification

Every claim the compiler makes is measured against something that does not
share its code. On every push: over two thousand random programs compiled
and compared with the reference interpreter bit for bit — kernels at f64 and
f32, threaded and single, integer programs, circuits in Verilator — an
aarch64 kernel under QEMU, the `!` claims held to the runs, and 206 tests.
Mismatches: zero.

## The reference interpreter

`src/interp.rs` executes a program directly from the language's rules,
generic over the number type (f64, f32, fixed point). It is the meaning of a
program. It is slow and simple on purpose.

## The differential test

`difftest` generates random programs — several inputs, folds, scans, lifts,
turns, gathers, rolls, grades, functions with bodies, `⇒` loops, walks that
carry a state along an axis, spaces larger than the grid read shifted —
compiles each at f64
and f32 with every sweep split across three threads, runs it through both C
entrypoints, and compares the cells with the interpreter **bit for bit**. It
also takes whatever the `!` check claimed about the program and holds it to the
run: a claim the run contradicts is reported as unsound. CI runs six seeds on
every push; locally, `./target/release/difftest 20260909 300`.

```
seed 20260909: compared 232 (67 with two inputs, 85 iterating, 41 through a function,
  63 stretching through a lift, 62 walking, 44 grading, 102 picking), skipped 68,
  mismatches 0, f32 mismatches 0, claims checked 144, unsound 0
```

## Integer programs

`DIFFTEST_MODQ=1` generates programs over integers mod q = 3329 shaped like an
ML-KEM kernel: products and sums under tracked bounds, floors, division by a
power of two and by q, the folding and conditional subtraction of a
reduction, comparisons whose `ind` masks a term, and a `⌷` by a public
permutation. Each is held to the interpreter at binary64; the interpreter in
32-bit fixed point is held to the one in binary64, so a value that passes
2^31 shows as the two parting; the constant-time rules are checked; and with
`DIFFTEST_SV=1` the circuit at `--fixed 32.0` is simulated against the
fixed-point interpreter. With the bound loosened to 2^40 the mode reports
fixed point parting from binary64 in 9 of 300 programs; at 2^31, none.

```
seed 20260909 (integers mod q): compared 300, skipped 0, mismatches 0,
  fixed point parted from binary64 0, constant-time refusals 0
```

and with `DIFFTEST_SV=1` over 20 rounds, the circuits as written and, where
fusing changes them, fused:

```
seed 20260909 (integers mod q): compared 20, skipped 0, mismatches 0,
  fixed point parted from binary64 0, constant-time refusals 0
  circuit at 32.0: 37 compared (17 of them fused), 0 mismatches, 0 failed
```

## The circuit leg and the JAX test

`DIFFTEST_SV=1` adds a leg that emits each program as a circuit, simulates it
with Verilator and compares the cells with the interpreter, again bit for bit
— walks, grades, choices `◐` and spaces read under two lifts at once
included: at seed 424242 over 80 rounds, 111 circuits compared (50 of them
fused), 0 mismatches (94 before 1.7, which refused a space read under two
lifts). Where
fusing changes the circuit (`--fuse`), the fused circuit is simulated and
compared too. Fixed-point circuits are compared with the fixed-point
interpreter. The JAX module is held to the interpreter bit for bit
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

## Other machines and vector widths

A vector step is 32 bytes on x86-64 and 16 on aarch64, and the width is a
matter of speed alone: a test builds the same programs at 16, 32 and 64
bytes, at f64 and f32, and every one gives the interpreter's cells. That is
what lets a target have its own width.

A kernel for aarch64 is held to the interpreter where it runs. A test builds
it with `--target aarch64-linux-gnu` as a static library, with every sweep
split across three threads, links it into a C program and runs that under
`qemu-aarch64`: arithmetic, both shifts, a fold, a square root and a `⇒`,
over cells that include both zeros and subnormals, bit for bit at f64 and
f32. CI runs it on every push, and fails if it was skipped. `exp`, `log`,
`sin` and `cos` are the target C library's and are measured rather than held:
with the same glibc on both sides (2.43 here, and CI's older one), 0 of 65
cells differed at either precision. Another C library may differ.

Both kernels are held to the same interpreter, so one built for aarch64 gives
the bits one built for x86-64 gives, those four functions and a NaN apart.
A NaN is held as a NaN: its sign, its payload and whether it is quiet are the
machine's. A NaN made by arithmetic is `fff8…` on x86-64 and `7ff8…` on
aarch64.

## The caller's floating-point control

A kernel linked into a program would otherwise compute under whatever that
program left in the control register (MXCSR on x86-64, FPCR on aarch64). A
program built with `-ffast-math` flushes subnormals to zero, another may have
changed the rounding, a third traps on an invalid operation. So every
entrypoint saves the caller's control, computes under round-to-nearest with
subnormals kept and every exception masked, and puts the caller's control
back; the pool's threads are set the same. The register is read first and
written only when it is not already the default, so the usual caller pays a
read. The caller's exception flags stay raised; whether the kernel adds its
own is not specified.

A test calls kernels for this machine and for aarch64 under flush-to-zero,
each rounding mode and trapping exceptions, over cells that include NaN and
both infinities, through arithmetic, `⌈` and `⌊`, and a program that makes
NaN out of numbers. Every state gives the usual state's bits, the usual
state gives the interpreter's, and the caller's control comes back. With the
save and restore taken out, the kernel on x86-64 dies of SIGFPE and the one
on aarch64 gives other bits under flush-to-zero. `qemu-aarch64` has no trap
enables, as most arm cores have none, so there that state runs as usual.

## Where to look

- `tests/compiler_test.rs` — 206 tests: the language, the ABI, threads, fusion,
  kept scratch, the circuit (Verilator; skipped when it is not installed), the
  JAX module (skipped when JAX is not importable), the vector widths, the
  aarch64 kernel (skipped without `qemu-aarch64` and a cross toolchain), the
  command line, the diagnostics
- `src/bin/difftest.rs` — the generator and the comparison
- `.github/workflows/ci.yml` — what runs on every push
