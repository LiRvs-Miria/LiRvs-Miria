# Hi, I'm LiRvs-Miria

I build compilers and debuggers for industrial control systems, with a
security background. My interests converge on one thread: **invariants** —
breaking them (security), guaranteeing them by construction (compilers),
refuting them automatically (program analysis), and eventually proving
them (machine-checked formal methods).

## Public repos

- **[dbgfuzz](https://github.com/LiRvs-Miria/dbgfuzz)** — reflective
  fuzzing built on LLDB.
- **[mlir-mutator](https://github.com/LiRvs-Miria/mlir-mutator)** —
  standalone, out-of-tree grammar-guided fuzzing infrastructure for MLIR.
- **[mlir-opt-fuzzer](https://github.com/LiRvs-Miria/mlir-opt-fuzzer)** —
  upstream fuzzing engineering for MLIR: in-tree fuzz target, campaign
  records, fuzzer-issue guidelines.
- **[symrepl](https://github.com/LiRvs-Miria/symrepl)** — replay KLEE
  symbolic-execution counterexamples under LLDB: path-condition-aware
  breakpoints, step-by-step input injection, state dumps.

## Day job

Closed source, two halves.

**Compiler** — MLIR-based compiler for IEC 61499 / IEC 61131-3
(Structured Text): custom MLIR dialects (TableGen ODS), a multi-stage
lowering pipeline down to LLVM IR, plus the DWARF generation for the
compiled artifacts — carrying high-level information such as
IEC 61499-specific types.

**Debugging** — a browser-based IDE with the debug adapter hosted in the
cloud backend, designed and built end to end: DAP protocol parsing and
handling, remote debugging through liblldb, RSP sessions to the PLC
runtime, and the runtime-side RSP service itself (protocol parsing,
execution control) — driving compiled IEC 61499 binaries on real
hardware.

## Background

- **Security** — binary reverse engineering, PKI/CA trust systems, WAF
  and vulnerability scanning, anti-tamper engineering (Linux anti-hook,
  hardware fingerprinting), fuzzing infrastructure for compilers, and
  symbolic-execution tooling on the debugger side.
- **Compilers & debuggers** — MLIR / TableGen (ODS, DRR), lowering and
  rewrite pipelines, LLVM IR, DWARF, LLDB internals (`lldb-server`,
  ptrace, hardware debug registers), the DAP protocol and tooling.

## Toolbox

C/C++20 · MLIR / LLVM · TableGen · Python · Fuzzing · Haskell

## Direction

Security and program analysis for the infrastructure that builds and
inspects programs — debug protocols, toolchains, and the IR layer:
measuring their attack surfaces, making protection strength measurable,
and closing the loop between symbolic execution and the debugger.
Formal methods stay on the horizon.
