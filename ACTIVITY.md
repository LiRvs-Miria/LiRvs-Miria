# Public community activity record

Running log of upstream and community activity (as of 2026-12). The
profile keeps only the summary; details live here.

## LLVM upstream

### Merged

- [PR #243023](https://github.com/llvm/llvm-project/pull/243023) —
  `[mlir][WasmSSA]` mark `wasmssa.return` as `ReturnLike`: without the
  trait, `-remove-dead-values` erased a function's dead results but left
  the terminator operands behind, leaving IR that no longer verified —
  found by the fuzzer
  ([issue #242375](https://github.com/llvm/llvm-project/issues/242375)).
- [PR #243322](https://github.com/llvm/llvm-project/pull/243322) —
  `[mlir][WasmSSA]` follow-up link fix: `ReturnLike` implicitly requires
  `RegionBranchTerminatorOpInterface`, whose implementation lives in
  `MLIRControlFlowInterfaces`; added the missing `LINK_LIBS` entry after
  two shared-library builders broke on main, verified with a local
  RED→GREEN shared-lib build.
- [PR #226880](https://github.com/llvm/llvm-project/pull/226880) —
  `[lldb-server]` false watchpoint stop on aarch64 single-step: the
  kernel reports single-step as TRAP_HWBKPT, so an uninitialized
  register-context out-param turned every step into a phantom hit.

### In review

- [PR #227263](https://github.com/llvm/llvm-project/pull/227263) —
  `[mlir][tblgen]` error on unsubstituted `$_self` in op trait predicates
  (scope handed to a maintainer-led stack; contributing substantive
  review).
- [PR #239171](https://github.com/llvm/llvm-project/pull/239171) —
  `[mlir]` add an mlir-opt-fuzzer fuzz target.

### Filed / repro / triage

- [Issue #242375](https://github.com/llvm/llvm-project/issues/242375) —
  valid wasmssa module broken by `-remove-dead-values` (fuzzer-found;
  fixed by #243023).
- [Issue #237126](https://github.com/llvm/llvm-project/issues/237126) —
  crash in `Operation::fold` under `symbol-privatize` +
  `remove-dead-values` on OpenACC (fuzzer-found).
- [Issue #226008](https://github.com/llvm/llvm-project/issues/226008) —
  independent repro of the SCCP dataflow abort via a different async
  construct.
- [Issue #184728](https://github.com/llvm/llvm-project/issues/184728) —
  `[lldb]` 22.x debuginfod abort: reproducer, verified workarounds,
  Debian cross-link ([#1152537](https://bugs.debian.org/1152537));
  closed upstream.

### Commit access

- Request
  [#243685](https://github.com/llvm/llvm-project/issues/243685) —
  endorsed by flemairen6 (2026-11-20) and DavidSpickett (2026-12-02).

## Discourse

- Started [RFC] RemoveDeadValues: declared side effects vs derived
  liveness in dead functions
  ([#92871](https://discourse.llvm.org/t/rfc-removedeadvalues-declared-side-effects-vs-derived-liveness-in-dead-functions/92871)).
- Started Fuzzing MLIR Infrastructure: proposal and design iterations
  ([#84855](https://discourse.llvm.org/t/fuzzing-mlir-infrastructure/84855));
  in-tree target proposed and approved in-thread; triager-aggregation
  reporting model adopted.
- Started [RFC] Guidelines for fuzzer-generated issues
  ([#82556](https://discourse.llvm.org/t/rfc-guidelines-for-fuzzer-generated-issues/82556));
  MLIR annex (oracle definitions + input-surface threat model) in
  progress.
- Campaign thread: seeking advice on reporting ~100 MLIR bugs
  ([#92920](https://discourse.llvm.org/t/seeking-advice-on-reporting-100-mlir-bugs-found-by-an-automated-testing-tool/92920)) —
  shaped the filing criteria and drafted the campaign-thread template
  ([#18](https://discourse.llvm.org/t/seeking-advice-on-reporting-100-mlir-bugs-found-by-an-automated-testing-tool/92920/18));
  the upstream issue template
  ([PR #244657](https://github.com/llvm/llvm-project/pull/244657), by
  banach-space, citing these threads) was reviewed.
