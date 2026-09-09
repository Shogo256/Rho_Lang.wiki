# Verification

`! (EXPR)` asserts that a property holds for every cell, for every input. It is
checked before code generation, not at runtime.

```rho
{
    INPUT:◯ □ 4 1
    (INPUT ^ 2) → OUTPUT
    ! (OUTPUT >= 0)
    OUTPUT → =
}
```

```
[Phase 3] Static Constraint Solver (!) Validation...
  └─ Backend: interval
  └─ [proved]   (OUTPUT >= 0)
```

## How a constraint about one cell reaches the whole program

The program is expanded so that a constraint is inlined through every flow that
produced the value it mentions. What is left free are only cells of spaces nobody
writes — the caller's input — and boundary flags. Both are genuinely free, so a
counterexample over the expansion corresponds to a real input.

## Two backends

| Backend | Build | Strength |
|---|---|---|
| Interval arithmetic | default | No dependencies; sound over-approximation |
| Z3 | `--features z3-solver` | Exact; reports a concrete counterexample |

Both only reject a program when a violation is certain. Anything else is reported
as unproven and the build continues.

`! (OUTPUT >= 0)` with `OUTPUT = INPUT ^ 2` is proved by either. But
`(INPUT × INPUT) - (INPUT × INPUT) >= 0` needs Z3 — intervals cannot see that the
two products cancel.

## Divisions are checked too

Every division in the program is analysed the same way. A denominator that is
always zero is a hard error; one that merely can be zero is reported:

```
[unproven] ((△ - ▽) / (△ + ▽)) — the denominator is zero when
           INPUT@-1 = -1, INPUT@0 = -1/2, INPUT@1 = -1, edge = true
```

Check it: with the shift on a boundary, `△ = 0 - (-1/2) = 1/2` and
`▽ = -1 - (-1/2) = -1/2`, so the denominator is `0`. That is why
`examples/teichmuller.rho` returns infinities on smooth input — its denominator
is the discrete Laplacian, which vanishes. The formula is doing what it says; the
compiler is telling you what that means.

## What "proved" means

The kernel computes in IEEE-754 binary64, not in ℝ, and the difference is not
academic. Reasoning over the reals proves that `(x*x)/x > x` is impossible, so a
mask on that test looks like a constant zero — but on the machine the quotient
can exceed `x` by an ulp, the mask fires, and a constraint downstream breaks. A
randomised search against real runs found exactly that case.

Both backends therefore carry the standard model for round-to-nearest: every
arithmetic result is the exact result times `(1 + δ)` with `|δ| ≤ 2⁻⁵³`. This
keeps the useful proofs — a squared value stays non-negative through rounding,
and `x² + 1` stays clear of zero — while refusing the ones that only hold over ℝ.

Still outside the model, and so still assumptions on any proof:

- overflow to ±∞ and underflow to subnormals
- NaN inputs and NaN propagation
- the order in which `clang` contracts operations, e.g. into an FMA

## What the parser checks first

Before the solver runs, the front end rejects:

- undeclared spaces
- shape mismatches between a flow's source and target
- a missing equilibrium point (`=`)
- control-flow keywords and symbols outside the dictionary
