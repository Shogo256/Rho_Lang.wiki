# 1. Home.md
=====================================================

# Welcome to the ρ (RHO) Language Wiki

$\rho$ (RHO) is a high-dimensional, mathematics-driven dataflow language designed to redefine parallel computation by eliminating temporal control loops.

## 🌸 Core Philosophy: Wasan (和算) & Spatial Transformation

Unlike Western sequential programming models built around iterative temporal steps (`for`/`while` loops synchronized to CPU clock cycles), RHO draws inspiration from **Wasan (和算)** — traditional 17th-century Japanese mathematics (pioneered by Seki Takakazu).

In Wasan, mathematical problems were solved by perceiving spatial layouts:
- **Enri (円理 - Circle Theory)**: Continuous curved geometries.
- **Hojin (方陣 - Matrix Grid)**: Bounded grids of spatial relationships.
- **Soroban (算盤)**: Instantaneous vector-like movement of counting beads.

RHO maps these concepts directly to execution flows, allowing developers to model calculations as topological flows rather than sequence iterations.

## 🚀 Navigation
- [[Syntax-Reference]]: Detailed guide on the 20 topological symbols.
- [[Getting-Started]]: Installation, compiling, and Python/C++ FFI binding.


# 2. Syntax-Reference.md
=====================================================

# RHO Syntax & Symbol Reference

RHO operates strictly under a 20-symbol syntax library. Below is a detailed mapping of their semantics and compiler mappings.

## 🔣 The Wasan Topological Symbol Mapping

| Symbol | ASCII Alias | Description | Compiler / Hardware Lowering |
|---|---|---|---|
| `◯` | `matrix` | Space Container | Memory allocation for continuous tensor buffers. |
| `□` | `shape` | Shape Boundary | Defines dimensions, bounds, and layout strides. |
| `▷` | `>>` | Soroban Right Shift | Neighborhood read, shift vector right (0-padding). |
| `▽` | `<<` | Soroban Left Shift | Neighborhood read, shift vector left (0-padding). |
| `→` | `->` / `=>` | Flow Operator | Asynchronous data transfer; marks parallel threads. |
| `=` | `==` | Equilibrium Point | Primary synchronization barrier; output flush. |
| `:` | `:` | Bind Symbol | Type / dimension binding. |
| `&` | `@` | Zero-Copy Pointer | Direct pointers (NumPy/PyTorch/C ABI) mapping. |
| `!` | `assert` | Constraint Check | Evaluated at compile-time via Z3/SMT. |

## 💻 Expression Evaluation

### Zero-Copy Memory Binding
```rho
@[0x7A4F]:INPUT:◯ □ 1024 1024
```
Directly binds target memory address `0x7A4F` without duplication.

### Spatial Shift Superposition
```rho
(>>INPUT - INPUT) -> △
```
Extracts spatial differences instantly using vector shift operations (SIMD lower).


# 3. Getting-Started.md
=====================================================

# Getting Started & Compilation Guide

Learn how to build the compiler, execute RHO scripts, and call high-performance kernels from Python.

## 🛠️ Prerequisites

- **Rust toolchain** (Cargo 1.80+)
- **LLVM 22 / Clang 22**

## 1. Building the Compiler

Compile the `rhoc` compiler CLI:
```bash
cargo build --release
```

## 2. Compilation and Execution

To compile a `.rho` script to a native shared library (`libkernel.so`):
```bash
cargo run -- examples/teichmuller.rho
```

To output the topological Directed Acyclic Graph (DAG) and LLVM IR:
```bash
cargo run -- examples/teichmuller.rho --dump-dag --dump-llvm
```

## 3. Python FFI Integration

RHO compiler emits a highly optimized C-ABI library. You can invoke it from Python with zero memory copy overhead:

```python
import ctypes
from rho import RhoEngine

engine = RhoEngine(kernel_so_path="libkernel.so")

# Retrieve metadata
meta = engine.get_metadata()
print(f"Kernel Spaces: {meta}")

# Run FFI with direct arguments
input_buffer = (ctypes.c_double * 1024)()
output_buffer = (ctypes.c_double * 1024)()
engine.execute_kernel_with_args(input_buffer, output_buffer)
```
