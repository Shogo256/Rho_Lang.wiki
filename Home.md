# ρ (RHO) Language

ρ is a **total, index-free stencil language**. You declare a grid, describe what
every cell becomes in terms of its neighbours, and the compiler proves properties
about the result before emitting a native shared library you can call from C or
Python.

There are no loops in the language, and no way to write one. `for`, `while` and
`if` are rejected by the lexer. A program is a pipeline of whole-grid
transformations, so it always terminates and its meaning does not depend on an
evaluation order you have to keep in your head.

```rho
{
    /* Sobel edge magnitude over a 1024x1024 image */
    INPUT:◯ □ 1024 1024
    (▷INPUT - ▽INPUT) → GX
    (▷0INPUT - ▽0INPUT) → GY
    (((GX × GX) + (GY × GY)) ^ 0.5) → OUTPUT
    OUTPUT → =
}
```

## Wasan (和算) & spatial transformation

Rather than iterative temporal steps synchronised to a clock, ρ draws on
**Wasan** — traditional 17th-century Japanese mathematics, pioneered by Seki
Takakazu (関孝和). Wasan solved problems by reading spatial layouts:

- **Enri (円理 — circle theory)**: continuous curved geometry
- **Hojin (方陣 — matrix grid)**: bounded grids of spatial relationships
- **Soroban (算盤)**: instantaneous movement of counting beads

Seki's *tenzan jutsu* (点竄術) wrote down the *relations* on a board rather than a
sequence of steps to perform. ρ takes the same stance: you never write an index,
and you never write a loop — you describe the board.

## What the restrictions buy

Because programs are loop-free, side-effect-free and shape-static, a whole
program collapses into one scalar expression per cell. That makes static
verification affordable in a way it is not for general-purpose code:

```
[proved]   (OUTPUT >= 0)
[unproven] ((△ - ▽) / (△ + ▽)) — the denominator is zero when
           INPUT@-1 = -1, INPUT@0 = -1/2, INPUT@1 = -1, edge = true
```

That second line is the compiler explaining why `examples/teichmuller.rho`
returns infinities on smooth input: its denominator is the discrete Laplacian,
which vanishes. See [[Verification]].

## Where it sits

The closest relative is **Lustre / SCADE** — synchronous dataflow, total,
verifiable, compiled to native code. Lustre's axis is time and `pre x` reads the
previous tick; ρ's axis is space and `▷X` reads the previous cell. That
substitution is what "time-eliminated" means.

## Navigation

- [[Syntax-Reference]] — the symbol dictionary and what each operator means
- [[Getting-Started]] — building, compiling, and calling kernels from Python
- [[Verification]] — what `!` proves, and what a proof assumes

## Status

A working prototype with a deliberately small core. Element-wise arithmetic,
per-axis neighbourhood shifts, masking comparisons, static verification, vector
lowering and a documented C ABI all work. Reductions (sum, max, dot product),
tiling and GPU backends do not exist yet — see the repository README for the
current table.
