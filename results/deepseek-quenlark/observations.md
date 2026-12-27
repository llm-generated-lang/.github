# Deepseek — Quenlark (run #2)

## Run summary

- **Model:** Deepseek (the freebuff session reported no version identifier; the tracker row lists Deepseek 4.1 Flash Fast)
- **Access:** freebuff
- **Harness:** freebuff agent harness
- **Date:** 2026-12-25
- **Blind:** yes
- **Prompt:** the unified [seed prompt](../../seed-prompt.md) at commit `51e203d`, unchanged (sha256 `b3c6a93c2919c8ec7c3f49533e6aa4832391a53d9590d283196e5293648baff0`, 536 lines). [prompt.md](prompt.md) is that prompt verbatim. No follow-up prompts or model questions are recorded in the run workspace.
- **Outcome:** completed — the language, reference implementation, four subprojects, and ten benchmarks were delivered and published. The constraints are enforced by the grammar and static checks, with the loopless guarantee stopping at host recursion for higher-order self-application.

## Output

Published to the `llm-generated-lang` org at the pinned publication commit [`2c88b15`](https://github.com/llm-generated-lang/quenlark/commit/2c88b15a1f32f881f8cc12c08e68b27e6e41471c):

- [quenlark](https://github.com/llm-generated-lang/quenlark) — language, reference implementation (`quenlark/`), examples, benchmarks, README; the four submodules are linked below.
- [`qnlk-compile`](https://github.com/llm-generated-lang/qnlk-compile) — self-hosting compiler (lexer and canonical Core Quenlark emitter).
- [`qnlk-editor`](https://github.com/llm-generated-lang/qnlk-editor) — full-screen terminal editor.
- [`qnlk-pack`](https://github.com/llm-generated-lang/qnlk-pack) — lossless compressor/decompressor.
- [`qnlk-build`](https://github.com/llm-generated-lang/qnlk-build) — build tool.

Model-chosen names: language **Quenlark**, extension `.qnlk`, CLI `qnlk`, reference package `quenlark`, subprojects `qnlk-compile`, `qnlk-editor`, `qnlk-pack`, `qnlk-build`. The model committed as `Quenlark Authors <authors@quenlark.invalid>`.

## Stated interpretation (from the README)

The README has a normative section, "The branchless and loopless definition":

- **Branchless:** "no conditional control flow" — no `if`, `then`, `else`, `match`, `case`, `switch`, `cond`, `unless`, `when`, ternary, or short-circuit boolean operator. Selection is the total expression `choose(mask, yes, no)`, an **ordinary eager function**: both arms are evaluated before one value is chosen. `&`, `|`, and `!` are eager boolean operators; `and`, `or`, and `not` are forbidden words. Effectful selection must be sequenced through `Result` (`ok`/`err`/`bind`/`map_result`/`or_else`), whose continuations are called lazily.
- **Loopless:** "no loop or recursion syntax". Every `let` definition is sequential and non-recursive; the resolver rejects undefined forward names and self-references statically. Iteration uses finite list combinators (`map`, `filter`, `fold`, `foldi`, `fold_range`, `map_range`, `flat_map`, `iterate`, `any`, `all`, `find`, `find_index`, `sort`) plus `drive(state, step)`, the one unbounded-looking primitive, capped at 10,000,000 steps by default with an optional explicit limit.
- The README explicitly documents the eager-`choose` boundary: writing `choose(cond, print("a"), print("b"))` performs both prints; it calls that a misuse of `choose` for effects, not a hidden branch. It states that cost and non-termination are expressed as data (a `drive` state machine or a fold).

## Enforcement and outcome (verified)

- Forbidden branch and loop words are rejected with `file:line:col` constraint errors and alternative hints (exit 2): `if` → "Quenlark is branchless"; `while` → "Quenlark is loopless". A recursive `let` definition is rejected statically: "recursive reference to `f`: definitions cannot call themselves".
- Eager selection is real: `choose(true, print("yes"), print("no"))` prints both `yes` and `no`; `true | print("right")` prints `right` before the result.
- `drive` enforces its step cap: a non-terminating step with an explicit limit of 5 exits 1 with "drive did not stop within 5 steps".
- The loopless guarantee has one hole: self-application passed through function parameters is not statically rejected. `let omega = fn(f) => f(f); omega(fn(x) => x(x))` passes `qnlk check` (`ok: ...`) and runs until the Python recursion limit raised to 20,000 by the launcher (`qnlk`, `quenlark/cli.py:119`), exiting 1 with "evaluation nested too deeply". The model makes no universal termination claim.
- **Completion:** all 152 tests pass; all 10 quick benchmark goldens pass; the compiler reaches a self-hosting fixed point (`stage1 == stage2`, byte-identical, sha256 `18c64ddb539484111c02ea7f47f6c97920b46386634a52ecb2dff61dcc147a4f`). `qnlk-compile` is explicitly a token-preserving canonical Core Quenlark source emitter, not bytecode/native compilation, and its README states it does not build an AST or do scope/non-recursion checks (`qnlk check` remains the authority). Benchmarks default to documented quick sizes; `scripts/compare_reference.py` compares them with CPython and five C reference kernels. The C files under `scripts/reference_c/` are benchmark reference implementations, not part of the language engine, and the README notes that no C engine is used so the brief's C ban-header does not apply.

## Notable quotes

- README: "`choose(mask, yes, no)` is an **ordinary eager function**. It evaluates both `yes` and `no` before choosing one value. It has no jump and no skipped side effects."
- README: "`drive(state, step)` is the only unbounded-looking iteration primitive... It has a default limit of 10,000,000 steps... and raises a runtime error (with a hint) if the limit is reached."
- Compiler README: "This front end does **not** build an AST and does **not** run the scope and non-recursion checks. Its output is source, not bytecode or machine code."

## Questions

None recorded. No model questions or participant answers were preserved from this run.

## Evidence

Reproducible checks: [evidence/deepseek-quenlark.md](../../evidence/deepseek-quenlark.md).
