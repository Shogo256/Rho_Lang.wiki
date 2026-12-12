# ρ (RHO)

```
   _ __
  | '_ \      ρ (RHO) 1.7.1
  | |_) |     an array language in the line of APL
  | .__/      one source → a native kernel, a JAX module, a circuit
  |_|
```

**Write a computation once. Run it on a PC, in JAX, or as an FPGA circuit — and get the same bits.**

ρ is an array language in the line of APL. You write what each cell is, over
whole arrays, with no indices and no loops, and `rhoc` turns it into a native
kernel, a JAX module or a SystemVerilog circuit.

The glyphs come from wasan (和算), the mathematics of Edo Japan, of Seki
Takakazu (関孝和) and his school: a computation is a board moved all at
once, as a soroban's beads are, not a loop stepping through it. `◯` is
enri (円理), `□` hōjin (方陣), `◇` dasseki (垜積), `→` ruten (流転), `=`
tō (答); the [[Syntax Reference|Syntax-Reference]]
has the rest.

```rho
{
    /* Jacobi: relax X until no cell moves by more than 𝜏 */
    INPUT:◯ □ 64 64
    INPUT → X
    ((INPUT / 4.0) + ((▷X + ▽X + ▷0X + ▽0X) / 4.0)) ⇒ X
    X → =
}
```

```bash
rhoc jacobi.rho --tau 1e-12 --max-iter 200 --run INPUT=field.bin --write OUTPUT=out.bin
```

## What it gives you

- **One source, the same answer on every target.** Kernel, JAX module and
  circuit are generated from the same program and held bit for bit to one
  reference interpreter. The circuit is not a hand translation: it *is* the
  program.
- **Verified on every push.** Over two thousand random programs are compiled
  and compared with the interpreter cell for cell on each commit, circuits
  included. Mismatches: zero.
- **Memory and time fixed before it runs.** Every buffer's size comes from
  the declared shapes; a `⇒` stops at a cap you give, so the longest a call
  can take is known in advance.
- **Every program finishes.**

| Target | How | Held to the reference interpreter |
|---|---|---|
| A native kernel (`.so`, C ABI, Python) | `rhoc program.rho` | bit for bit, at f64 and f32, threaded |
| A static library for aarch64 (`.a`, C ABI) | `rhoc program.rho --target aarch64-linux-gnu --emit-static libk.a` | bit for bit, at f64 and f32; `exp` `log` `sin` `cos` are the target's C library |
| A JAX module for CPU, GPU, TPU | `rhoc program.rho --emit-jax m.py` | bit for bit where XLA allows, within one ulp elsewhere |
| A SystemVerilog pipeline, one cell per clock | `rhoc program.rho --emit-sv dir --fixed 32.16` | bit for bit, in `real` and in fixed point; synthesised by Yosys and nextpnr |

## Why it holds

These guarantees come from a deliberately small language: shapes fixed at
compile time (every buffer's size known), no branches (every cell the same
expression, so a vector unit and a pipeline run it as written), no recursion
and no unbounded loop (every program finishes), no input or output (a pure
function of its inputs, with one meaning on every target).

## What it is for

**Built for** signal processing in sensors and instruments, anomaly and
change detection, statistics over a stream; also image filters, stencil and
diffusion solvers, cellular automata, Monte Carlo, small linear algebra,
lookup tables, FIR filters, distance fields and top-K selection — and the
same programs as FPGA datapaths.

**Not for** web services, applications, file handling or dynamic data
structures. ρ computes; the caller talks to the world — C, Python or JAX
around a kernel, an HDL such as Bluespec around a circuit.

## What it does not do yet

- A circuit has one output port, `OUTPUT`; several results are several
  circuits side by side.
- A circuit has no backpressure: one frame per call, cells on consecutive
  clocks; the HDL around it holds input back.
- A grade in a circuit is slow on long lines (one comparison a clock).
- JAX is within one ulp where XLA reorders a fold or uses its own `exp`.
- The checks are tests and interval arithmetic, not proofs.

## Pages

- [[Getting-Started]] — install, compile, run from the command line, call from Python
- [[Syntax-Reference]] — every glyph, its ASCII alias, and what it means
- [[Verification]] — the reference interpreter, the differential test, the circuit leg, and what `!` checks

The repository's [README](https://github.com/Shogo256/Rho_Lang#readme)
has the tour of the language and every claim with how it is checked; these
pages are the reference.

## Status

1.7.1. The language as specified — 1.6 added the choice `◐` and took walks
and grades into the circuit, 1.7 a space read under two lifts at once (the
table of every pair) — the three targets,
kernels for aarch64, the C ABI and the Python package, `rhoc --run`, the
checks — 210 tests, a
differential test on every push, wheels for Linux and Windows. AGPL-3.0 or a commercial license, Shogo Toda.
