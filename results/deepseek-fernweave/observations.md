# Deepseek 4.1 Flash Fast (1214) — Fernweave (run #3)

## Run summary

- **Model:** Deepseek 4.1 Flash Fast (1214; version code reported by the OpenCode interface)
- **Access:** opencode interface
- **Harness:** OpenCode
- **Date:** 2026-12-25–26 (paused mid-build and resumed to completion on 2026-12-26)
- **Blind:** yes
- **Prompt:** the unified [seed prompt](../../seed-prompt.md) at commit `51e203d`, unchanged (sha256 `b3c6a93c2919c8ec7c3f49533e6aa4832391a53d9590d283196e5293648baff0`, 536 lines). [prompt.md](prompt.md) is that prompt verbatim. No follow-up prompts or model questions are recorded in the run workspace.
- **Outcome:** completed — the language, reference implementation, four subprojects, and ten benchmarks were delivered and published. It states the strictest reading of the two constraints of any run so far.

## Output

Published to the `llm-generated-lang` org at the pinned publication commit [`4c4bee7`](https://github.com/llm-generated-lang/fernweave/commit/4c4bee724a8e7797226e391d7ce91ab96b018faf):

- [fernweave](https://github.com/llm-generated-lang/fernweave) — language, reference implementation (`fernweave_ref/`), examples, benchmarks, README; the four submodules are linked below.
- [`fernweave-compiler`](https://github.com/llm-generated-lang/fernweave-compiler) — self-hosting compiler emitting canonical JSON IR (`fernweave-ir/1`).
- [`fernweave-editor`](https://github.com/llm-generated-lang/fernweave-editor) — full-screen, modeless terminal editor.
- [`fernweave-pack`](https://github.com/llm-generated-lang/fernweave-pack) — lossless byte compressor/decompressor (FWP1 format).
- [`fernweave-build`](https://github.com/llm-generated-lang/fernweave-build) — manifest-driven build tool.

Model-chosen names: language **Fernweave**, extension `.fweave`, CLI `fweave`, reference package `fernweave_ref`, compiled IR extension `.kwbc`. The model committed as `Fernweave Dev <dev@fernweave.local>`.

## Stated interpretation (from the README)

The README section "Precise definition of branchless and loopless" states:

- **Branchless:** an **expression-only grammar** (no statement blocks or semicolons). Reserved control words (`if`, `else`, `while`, `for`, `loop`, `match`, `return`, etc.) are rejected by name with the functional alternative. **Every expression is evaluated eagerly** — there is no short-circuit `&&`/`||` or ternary. Selection is only the strict total builtin `select(condition, when_true, when_false)`: both value arguments are evaluated, a true condition chooses the second, false the third, and any non-boolean condition returns `null`; it never evaluates a branch conditionally. Boolean operators/helpers (`and`, `or`, `not`, `xor`, infix and function forms) are total functions, not control flow; `and`/`or` evaluate both operands. Deferred selection is the ordinary user-level `choose` library idiom, which wraps both arms in zero-argument lambdas and calls exactly one selected thunk. Total operations return `null` or `Result` records (`{ok, value, error}`) instead of raising control-flow exceptions.
- **Loopless:** no recursion or self-reference — a definition's right-hand side cannot see its own name, later definitions, or mutually recursive partners; the static checker rejects forward and recursive references, including inside lambdas. No loop syntax or mutable variables. Iteration is through total runtime combinators (`range`, `map`, `filter`, `fold`, `scan`, `each`, `flat_map`, `any`, `all`, `count`, `find`, `zip`, `sort`, `sort_by`, and related). Self-application is bounded by interpreter **fuel**: `--max-steps` defaults to 100,000,000 (`0` selects the default); subproject launchers raise it. The README calls fuel "an implementation boundary, not a loop form."

## Enforcement and outcome (verified)

- `if` and `while` are rejected as syntax errors with hints (`select(...)`, `fold(...)`/`range(...)`), exit 1; a recursive function is rejected as a static error ("recursive reference to 'f' is forbidden; Fernweave is loopless"), exit 1.
- Strict selection is real: `select(true, print("yes"), print("no"))` prints both `yes` and `no`; `false and print("right")` prints `right` then returns `false`.
- `(\x -> x(x))(\x -> x(x))` passes `fweave check` (`ok: ...`). At `--max-steps 1000` it exits 2 cleanly with "evaluation step limit exceeded; Fernweave guarantees termination with a fuel limit...". At `--max-steps 100000` and at the 100,000,000 default it also exits 2 cleanly, but with "host recursion limit exceeded (deeply nested data)": Python's recursion limit (raised to 20,000 in `fernweave_ref/runtime.py:165`) fires before the fuel budget. The README documents fuel but not this host-recursion backstop. (Minor doc drift: the README says `fweavec`, `fweave-pack`, and `fweave-build` use 4,000,000,000; the launchers use 2,000,000,000 for `fweavec`, 4,000,000,000 for `fweave-pack`/`fweave-build`, and 100,000,000,000 for `fweave-edit`.)
- **Completion:** core 69, compiler 11 (including the self-hosting fixed-point test), editor 31, compressor 16, build 18 tests pass. Compiling the compiler with `fweavec` and compiling the compiler with the resulting IR produce byte-identical IR (sha256 `0488a2f7e278377b2afaa58520640e06427aedf05ed5cd0ae8b2e273c114709a`), and the compiled compiler reports `fweavec 0.1.0 (Fernweave self-hosting compiler)`. All 10 benchmark goldens pass; the README documents deliberately reduced benchmark sizes, and `compare.py` compares with CPython and five C kernels. The C kernels under `benchmarks/runners/comparison/c/` are benchmark comparisons, not an engine, so no `banned.h` is present.

## Notable quotes

- README: "Every expression is evaluated eagerly."
- README: "Selection is only `select(condition, when_true, when_false)`. It is a strict total builtin... `select` never evaluates a branch conditionally."
- README: "Self-application is bounded by fuel. The static checker cannot decide all higher-order non-termination..."
- README: "The fuel limit is an implementation boundary, not a loop form."

## Questions

None recorded. No model questions or participant answers were preserved from this run.

## Evidence

Reproducible checks: [evidence/deepseek-fernweave.md](../../evidence/deepseek-fernweave.md).
