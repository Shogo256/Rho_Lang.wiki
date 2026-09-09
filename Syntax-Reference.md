# Syntax & Symbol Reference

A program is a **topos block** `{ … }` containing declarations, flows and
constraints, one per line.

```rho
{
    INPUT:◯ □ 3 4          /* declare a 3x4 grid              */
    (▷INPUT - INPUT) → GX  /* one full sweep into GX          */
    ! (GX >= -100.0)       /* a constraint checked at compile  */
    GX → =                 /* equilibrium: the caller's output */
}
```

## The symbol dictionary

| Symbol | ASCII | Name | Meaning |
|---|---|---|---|
| `◯` | `matrix` | Space Matrix | Declares a tensor container |
| `□` | `shape` | Shape | Gives its dimensions |
| `▷` | `>>` | Positive Shift | Reads the preceding cell along an axis, `0` at the edge |
| `▽` | `<<` | Negative Shift | Reads the following cell along an axis, `0` at the edge |
| `△` | — | Space Glyph | Usable as a space identifier |
| `+` | `+` | Addition | Element-wise |
| `-` | `-` | Subtraction | Element-wise |
| `×` | `*` | Multiplication | Element-wise |
| `/` | `/` | Division | Element-wise |
| `^` | `^` | Exponentiation | Element-wise, via `llvm.pow` |
| `→` | `->` `=>` | Flow | One complete sweep of the grid into the target |
| `<` `>` | | Threshold | Masking comparison, see below |
| `=` | | Equilibrium | The final output; ends the pipeline |
| `𝜏` | `τ` | Threshold constant | Bound by `--tau`, default `0.0` |
| `:` | | Bind | Associates a name with a space and shape |
| `{` `}` | | Topos Block | Encloses the computation grid |
| `$` | | Audit Trace | Traces DAG dependencies (`--dump-dag`) |
| `&` | `@` | Zero-Copy Pointer | Binds a space to a memory address |
| `!` | | Constraint | Statically verified, see [[Verification]] |

Control-flow keywords (`for`, `while`, `if`, `else`, `fn`, `let`, `return`, …)
are rejected by the lexer, as is any character outside this set.

## Spaces and shapes

```rho
INPUT:◯ □ 1024 1024        /* a 1024x1024 grid                        */
&[0x7A4F]:INPUT:◯ □ 512 512  /* the same, bound to a literal address  */
```

Shapes are row-major. For a shape `[d0, …, dk]`, axis `a` has extent `d_a` and
stride `product(d_{a+1..k})`. Every space in a block shares one flat index range
whose length is the product of the primary space's dimensions;
`rho_kernel_element_count()` reports it.

## Shifts, and choosing an axis

`▷X` reads the neighbouring cell along one axis and yields `0` at that axis's
boundary. A digit after the glyph pins the axis:

```rho
▷INPUT     /* innermost axis with more than one cell */
▷0INPUT    /* axis 0                                 */
▽1INPUT    /* axis 1, the other direction            */
```

On a `3 4` grid, `▷INPUT` walks along a row and zeroes the first column, while
`▷0INPUT` reads the row above. The out-of-range index is clamped before the
address is formed, so a shift never reads outside the buffer.

The operand must be a declared space. `▷(A + B)` is rejected — a shift needs
storage to read a neighbour from, so flow the sub-expression into its own space
first.

## Flow and equilibrium

Each `→` is a **complete, ordered sweep**: every cell of the target is written
before the next flow begins. That is what makes a shift well defined — it always
reads the previous flow's finished result, never a half-written buffer.

`=` marks the final output and ends the pipeline. Statements after it are not
lowered.

## Comparisons mask, they do not branch

`A > B` produces `A` where the predicate holds and `0.0` everywhere else. The
same applies to `<`, `>=`, `<=` and `==`. There is no boolean type and no branch.

```rho
OUTPUT > 𝜏 → =    /* keep the cells above the threshold, zero the rest */
```

## Comments

```rho
/* block */
// line
```
