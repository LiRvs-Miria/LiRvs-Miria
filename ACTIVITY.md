# Public community activity record

Running log of upstream and community activity (as of 2026-12-04). The
profile keeps only the summary; details live here.

## LLVM upstream

### Merged

- [PR #243023](https://github.com/llvm/llvm-project/pull/243023)
  (2026-11-17) — `[mlir][WasmSSA]` mark `wasmssa.return` as `ReturnLike`:
  without the trait, `-remove-dead-values` erased a function's dead
  results but left the terminator operands behind, leaving IR that no
  longer verified — found by the fuzzer
  ([issue #242375](https://github.com/llvm/llvm-project/issues/242375),
  filed and fixed in-tree within four days).
- [PR #243322](https://github.com/llvm/llvm-project/pull/243322)
  (2026-11-17) — `[mlir][WasmSSA]` follow-up link fix: `ReturnLike`
  implicitly requires `RegionBranchTerminatorOpInterface`, whose
  implementation lives in `MLIRControlFlowInterfaces`; added the missing
  `LINK_LIBS` entry after two shared-library builders broke on main,
  verified with a local RED→GREEN shared-lib build.
- [PR #226880](https://github.com/llvm/llvm-project/pull/226880)
  (2026-09-30) — `[lldb-server]` false watchpoint stop on aarch64
  single-step: the kernel reports single-step as TRAP_HWBKPT, so an
  uninitialized register-context out-param turned every step into a
  phantom hit.

### Closed after review

- [PR #227263](https://github.com/llvm/llvm-project/pull/227263)
  (closed 2026-11-26, not merged) — `[mlir][tblgen]` error on
  unsubstituted `$_self` in op trait predicates: closed in favour of the
  maintainer-led checked-formatting stack (#238148–#238153), after
  contributing a substantive review of that stack — #238150 carries the
  equivalent test coverage (ERROR18) plus the inline-attribute/`withSelf`
  handling the original proposal was missing.

### Open

- [PR #248800](https://github.com/llvm/llvm-project/pull/248800) —
  `[mlir][shard]` keep the verifier verdict consistent when
  `NormalizeSharding` folds constant offsets: check the folded
  `sharded_dims_offsets` with the verifier's helper and skip the fold
  when it would not verify; lit coverage for both the skipped and the
  applied fold; under review, fixes
  [issue #248386](https://github.com/llvm/llvm-project/issues/248386).
- [Issue #248386](https://github.com/llvm/llvm-project/issues/248386) —
  fuzzer-found `shard.sharding` canonicalization: folding a constant
  offset can violate the non-decreasing invariant and leave the op
  failing verification; root cause and minimal repro documented, fix in
  [PR #248800](https://github.com/llvm/llvm-project/pull/248800).
- [PR #239171](https://github.com/llvm/llvm-project/pull/239171) —
  `[mlir]` add an mlir-opt-fuzzer fuzz target; in-tree target under
  review.
- [Issue #237126](https://github.com/llvm/llvm-project/issues/237126) —
  crash in `Operation::fold` under `symbol-privatize` +
  `remove-dead-values` on OpenACC; fuzzer-found, root cause confirmed and
  documented upstream; awaiting a fix.
- [Issue #226008](https://github.com/llvm/llvm-project/issues/226008) —
  SCCP dataflow abort in `visitCallOperation`; independent repro posted
  via a different async construct; validating the fix
  ([PR #226086](https://github.com/llvm/llvm-project/pull/226086)) when
  it lands.

### Triage / non-author contributions

- [Issue #184728](https://github.com/llvm/llvm-project/issues/184728) —
  `[lldb]` 22.x debuginfod abort: `/bin/true` reproducer, verified
  workarounds, Debian cross-link
  ([#1152537](https://bugs.debian.org/1152537)); closed upstream
  (2026-10-16).

### Commit access

- Request
  [#243685](https://github.com/llvm/llvm-project/issues/243685) — opened
  2026-11-18; endorsed by flemairen6 (2026-11-20) and DavidSpickett
  (2026-12-02); invitation pending.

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
