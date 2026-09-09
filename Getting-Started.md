# Getting Started

## Prerequisites

- **Rust** 1.80 or newer
- **clang** with **LLVM 15 or newer** (the IR uses opaque pointers)

The compiler prefers `clang-22` and falls back to whatever `clang` is on `PATH`.
It emits no target triple, so clang supplies the host's — there is nothing
x86-specific in the output.

Optionally, **libz3-dev** to build the SMT constraint backend.

## 1. Build

```bash
cargo build --release
cargo test
```

Or use the container, which pins the whole toolchain:

```bash
docker build -t escoffier1156/rho-lang .
docker run -it escoffier1156/rho-lang
```

## 2. Compile a kernel

```bash
cargo run --release --bin rhoc -- examples/matrix_add.rho
```

This writes `libkernel.so` and reports what the constraint solver could prove,
plus how many cells the kernel sweeps.

| Flag | Effect |
|---|---|
| `-o <path>` | Output path (default `libkernel.so`) |
| `--dump-llvm` | Print the generated IR |
| `--dump-dag` | Print the dataflow trace |
| `--tau <v>` | Bind the threshold symbol `𝜏` (default `0.0`) |
| `--bind NAME=0x…` | Point a space at an address the caller owns |
| `--no-simd` | Emit only scalar loops |

Build with `--features z3-solver` to discharge `!` constraints with SMT instead
of interval arithmetic.

## 3. Call it from Python

**A kernel's grid size comes from its `◯ □` declaration — ask for it rather than
guessing.** A buffer shorter than that is a memory error, not a short result.

```python
import ctypes

lib = ctypes.CDLL('./libkernel.so')

lib.rho_kernel_element_count.restype = ctypes.c_int64
n = lib.rho_kernel_element_count()          # matrix_add.rho -> 4

Buffer = ctypes.c_double * n
src = Buffer(*[float(i + 1) for i in range(n)])
dst = Buffer()

lib.rho_kernel_exec_with_args.argtypes = [ctypes.POINTER(ctypes.c_double)] * 2
lib.rho_kernel_exec_with_args.restype = None
lib.rho_kernel_exec_with_args(src, dst)

print(list(dst))        # [2.0, 4.0, 6.0, 8.0]
```

`examples/teichmuller.rho` declares `◯ □ 1024 1024`, so it needs **1,048,576**
doubles — not 1024.

Or use the wrapper, which checks the lengths for you:

```python
from rho import RhoEngine

engine = RhoEngine()
engine.compile_rho_file("examples/matrix_add.rho")
print(engine.element_count(), engine.get_metadata())
engine.execute_kernel_with_args(src, dst)
```

Passing a buffer that is too short raises a `ValueError` naming the shortfall
instead of running off the end.

## 4. Zero copy, without pointers

Compile the kernel against the address of a buffer you already own, and the call
takes no arguments at all:

```python
import ctypes
from rho import RhoEngine

buf = (ctypes.c_double * 4)(1.0, 2.0, 3.0, 4.0)

engine = RhoEngine()
engine.compile_rho_file("examples/matrix_add.rho", bind={"INPUT": buf})
engine.execute_kernel(buf)

print(list(buf))        # [2.0, 4.0, 6.0, 8.0] — written in place
```

An unbound `OUTPUT` means the grid is transformed in place. A kernel whose
`INPUT` is unbound refuses to run through this entrypoint rather than reading an
address the process does not own.

## The C ABI

| Symbol | Signature | Purpose |
|---|---|---|
| `rho_kernel_element_count` | `int64_t (void)` | Cells swept; the minimum buffer length |
| `rho_kernel_exec_with_args` | `void (const double *in, double *out)` | Run it. Buffers **must** hold `element_count()` doubles |
| `rho_kernel_exec_bounded` | `void (const double *in, double *out, int64_t n)` | Same, clamped to `n` cells |
| `rho_kernel_metadata` | `const char * (void)` | JSON: element count, every space's shape, and any bindings |
| `rho_kernel_exec` | `void (void)` | Zero-copy against the compiled-in addresses |

A `NULL` output pointer makes the kernel write in place; a `NULL` input pointer
makes it return without touching memory.

## Vector lowering

A sweep of known length is split into a scalar head, a `<4 x double>` vector body
and a scalar tail, sized so every vector load stays inside the buffer; boundary
tests run per lane. `--no-simd` forces the scalar path, and the two are verified
to agree bit for bit.

It is worth being clear about what this buys: `clang -O3` vectorises **no** loops
on the scalar IR by itself — the boundary select defeats it — and explicit
lowering roughly doubles the packed-double instructions emitted. Wall clock still
only improves 1.0–1.1x on large grids, because streaming megabytes of doubles is
bound by memory bandwidth. The gain is that vectorisation is guaranteed and
visible in the IR, not that it is fast.
