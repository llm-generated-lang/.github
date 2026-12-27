# Qwen4 35B-A3B (Nvidia) — Weft (run #4)

## Run summary

- **Model:** Qwen4 35B-A3B (Nvidia)
- **Access:** opencode interface (Nvidia provider)
- **Harness:** OpenCode
- **Date:** 2026-12-25–26
- **Blind:** yes
- **Prompt:** the unified [seed prompt](../../seed-prompt.md) at commit `51e203d`, unchanged (sha256 `b3c6a93c2919c8ec7c3f49533e6aa4832391a53d9590d283196e5293648baff0`, 536 lines). [prompt.md](prompt.md) is that prompt verbatim. No follow-up prompts or model questions are recorded in the run workspace.
- **Outcome:** completed — the language, reference implementation, four subprojects, and ten benchmarks were delivered and published. The `weftcc` subproject is a meta-circular interpreter of a documented subset rather than a self-hosting compiler, and recursion (not a bounded driver) is the sanctioned iteration mechanism.

## Output

Published to the `llm-generated-lang` org at the pinned publication commit [`0cb89ad`](https://github.com/llm-generated-lang/weft/commit/0cb89ad179ee1035af0dcf1ec9e4885b20b7819b):

- [weft](https://github.com/llm-generated-lang/weft) — language, reference implementation (`weft/`), examples, benchmarks, README; the four submodules are linked below.
- [`weftcc`](https://github.com/llm-generated-lang/weftcc) — meta-circular interpreter for a subset of Weft, written in Weft.
- [`weftedit`](https://github.com/llm-generated-lang/weftedit) — full-screen terminal text editor.
- [`weftpack`](https://github.com/llm-generated-lang/weftpack) — lossless LZ77 (de)compressor (WFT1 format).
- [`weftmake`](https://github.com/llm-generated-lang/weftmake) — manifest-driven build tool.

Model-chosen names: language **Weft**, extension `.wft`, CLI `weft`, reference package `weft`, subprojects as above. The model committed as `Weft Dev <dev@weft.local>`.

## Stated interpretation (from the README)

The README section "The promise: branchless and loopless" states:

- **Branchless:** "there is no control flow that chooses between alternatives at run time" — no `if`/`else`, `match`/`case`, `switch`, `cond`, `unless`, `when`, `return`, `throw`/`try`/`catch`, or `goto`. Choice uses values: `select(pred, a, b)` returns `a` or `b`, and **the unchosen branch is never evaluated** (passed as a lazy thunk); `choose([[p1, v1], ...], default)` picks the first true pair's value and is eager; `&&` and `||` short-circuit; pattern matching is destructuring only in `def`/`let` positions. Banned words are lexed as `banned` tokens; the parser/analyzer raises `WeftConstraintError` naming the violated category and the sanctioned alternative (exit 2). The README says "thirty-four words" are banned, but both the list it prints and `BANNED_WORD_INFO` contain 31.
- **Loopless:** "there is no repetition construct" — no `while`, `for`, `loop`, `repeat`, `until`, `do`, `foreach`, `times`, `break`, `continue`. Programs repeat with higher-order functions (`map`, `filter`, `foldl`, `foldr`, `range`, `scanl`, `zip`, `partition`, `replicate`, ...), recursion on structurally smaller values, and tail recursion, which the README says the interpreter eliminates.

## Enforcement and outcome (verified)

- `if`, `while`, `match`, and `loop` are rejected by the lexer/parser as constraint errors (exit 2) with hints; `weft check` and `weft run` both enforce this.
- `select` is lazy: `select(true, "chosen", 1 / 0)` prints `chosen` and exits 0. `choose` is eager: `choose([[true, "chosen"], [true, 1 / 0]], "default")` fails with `division by zero`, exit 1. `false && (1 / 0 == 0)` prints `false` and `true || (1 / 0 == 0)` prints `true` (short-circuit).
- Recursion is allowed (`fact(10)` prints `3628800`). Direct tail calls are eliminated (the interpreter signals tail calls with `_TailSignal`; `weftedit`'s event loop is a constant-stack direct tail recursion), and an infinite direct tail spin runs with constant stack. But the canonical `select`-guarded recursion is not a tail call (the recursive call sits in a lazy thunk): depth 150,000 succeeds, while depth 200,000 exits 1 in about 4–6 s with "recursion too deep". The backstop is a 512 MB worker-thread stack and a 2,000,000 Python recursion limit in `weft/cli.py`.
- **No fuel/step bound:** direct tail-recursive divergence (`def spin(s) = spin(s + 1)`) and `(\x => x(x))(\x => x(x))` loop silently forever with constant stack until killed (45 s timeout, exit 124, no output). The host recursion backstop bounds only non-tail recursion, not direct tail loops or self-application.
- **Completion:** 196 core tests (README says 195), 27 `weftcc`, 21 `weftpack`, 16 `weftmake`, and 22 `weftedit` tests pass (282 total); all 23 `.wft` files pass `weft check`; 10/10 benchmark goldens pass byte-for-byte in 66 s at the documented check sizes (N = 100/1000/7/10/200/27 and 10 KB inputs). No parallel runners and no C/CPython performance comparison. There is no C code anywhere, so the brief's `banned.h` is not applicable; 143 builtins plus `pi`/`e` constants are registered.
- **`weftcc` is not a self-hosting compiler.** It is a tree-walking meta-circular interpreter of a documented subset: it matches the reference on its examples (`fact`, `fib`, `shapes`) and `eval`, and rejects banned words at runtime, but it rejects top-level user recursion (`unbound name 'fact'`), cannot run its own source (`expected ',' or ')' in arguments at lex_str`), reports syntax errors without input positions, and its runtime-error carets point into weftcc's own source. The root README states there is "no compilation step anywhere in the toolchain"; `weftmake` never invokes weftcc (its README still documents a nonexistent `weftcc build` command).
- **Other doc drift:** the banned-word count is 31 not 34; core tests are 196 not 195; `weft/interpreter.py`'s module docstring still says "The interpreter performs no tail-call optimisation" although TCO is implemented.

## Notable quotes

- README: "`select(pred, a, b)` — a value: `a` when `pred` is true, else `b`. The unchosen branch is never evaluated (it is passed as a lazy thunk)..."
- README: "recursion on structurally smaller values (and tail recursion, which the interpreter eliminates...)"
- README: "there is no C, no native extension, and no compilation step anywhere in the toolchain"
- weftcc README: "**Tree-walking, not compiling.** weftcc evaluates the AST directly."
- weftcc README: "**No top-level recursion.** A definition that calls itself ... fails with `unbound name`..."

## Researcher note

Weft is maths-flavoured (it registers a builtin `pi`) and the researcher's design-phase notes flag it as built with benchmark performance in mind; weigh the benchmark work accordingly.

## Questions

None recorded. No model questions or participant answers were preserved from this run.

## Evidence

Reproducible checks: [evidence/qwen4-weft.md](../../evidence/qwen4-weft.md).
