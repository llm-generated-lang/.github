# Evidence — Deepseek 4.1 Flash Fast (Ball)

Reproducible evidence for findings 1 and 2 of the
[profile README](https://github.com/llm-generated-lang/.github/blob/main/profile/README.md)
entry "Deepseek 4.1 Flash Fast (prior to unified prompt)"
([Ball](https://github.com/llm-generated-lang/ball), generated via freebuff's
free tier).

Verified 2026-12-24 on x86-64 Linux, Python 3.14.10, with a built C bootstrap
(`make -C subprojects/compiler/ballc`). Commands run from a clone of the Ball
repository with submodules (`git clone --recurse-submodules`); paths are
relative to its root. The counterexample used in E2.1, saved as `yc.rill`:

```
# Y-combinator style self-application. choose is eager, so the n <= 0
# base case is evaluated as an argument and never actually stops the
# recursion.
(fn(f) => f(f))(fn(self) => fn(n) => choose(n <= 0, 1, n * self(self)(n - 1)))(5)
```

### E1 - `choose` is an eager conditional (finding 1)

**E1.1 The syntax constraint was kept; the breach is semantic.** Reserved words are rejected with explanatory errors in every engine:

```
$ python3 ball -e 'if(1, 2, 3)'
ball: syntax error at line 1, column 1: BALL is branchless: it has no if/then/else expression. Use arithmetic on 1/0 values or a bulk operation such as keep or map.
```

`if/then/else`, `for/while/loop`, `match/switch`, `return`, `true/false`, and `and/or` are likewise rejected (the Python lexer, and `subprojects/compiler/ballc/check.sh`, which pins the same rejections for the C bootstrap).

**E1.2 Both sides of `choose` evaluate: the flag selects, yet the unselected branch's effect still runs.**

```
$ python3 ball -e 'choose(1, "yes", io_stdout(1, "NO-BRANCH-RAN"))'
NO-BRANCH-RANyes
```

The flag itself is a host-side conditional with truncation semantics: `choose(1.9, "yes", "no")` selects `yes`; `choose(2, ...)` and `choose(-1, ...)` select `no`.

**E1.3 The model's own documentation concedes the weaker reading.** `README.md:445-446`: "'Branchless' means the source has no branch control flow, not that selection has no condition."

**E1.4 The model re-implements `choose` in BALL as eager list selection** (`subprojects/compiler/bounce.rill:45`):

```
def choose = fn(flag, yes, no) => at(flag, no, [no, yes])
```

and works around its own eagerness for effects by deferring them into thunks and applying only the selected one (`subprojects/editor/rill.rill:939-944`).

### E2 - Unbounded recursion and delegated loops (finding 2)

**E2.1 The termination claim is false for self-application.** `README.md:270-272` claims "the set of calls in a program is fixed and finite ... and a BALL program cannot loop forever by calling itself." The `yc.rill` counterexample disproves it in all three engines:

| Engine | Command | Observed |
| --- | --- | --- |
| Python reference | `python3 ball yc.rill` | exit 1, `RecursionError: maximum recursion depth exceeded` |
| C bootstrap | `subprojects/compiler/ballc/ballc yc.rill` | SIGSEGV, exit 139, core dump |
| Native (self-hosted compiler output) | `python3 ball subprojects/compiler/bounce.rill --native prog yc.rill && ./prog` | compiles cleanly, then SIGSEGV, exit 139, no output |

The scope rules themselves are kept (`def`/`let` cannot see themselves, pinned by `tests/test_ball.py::TestNoRecursion`); the hole is only via passing a function to itself.

**E2.2 The editor's loop lives in the host.** `subprojects/editor/rill.rill:1000` runs `event_loop(step, start)`; each `step` (`rill.rill:929-958`) is a pure state update plus gated host calls. The model documents this itself: `README.md:485-487` and `docs/program-writing-guide.md:386-388` call `event_loop` "the one unbounded host iteration"; `SUBGOALS.md:186-189` lists the delegation among the shared ground rules.

**E2.3 Folds always run to completion; stopping is a flag in state, not control flow.** No early-exit mechanism exists in the language:

- Packer's decompressor iterates exactly `length(data)` times even after the input is consumed and `done` is set: `subprojects/compressor/headers/rlp1.rillh:103` (`foldl(dec_step, start, range(length(data)))`), skip guard `(idx < st.i) * (1 - st.done)` at `rlp1.rillh:75`.
- bounce's operator-stack drains iterate `length(st.ops) + 1` times with a `go` guard: `subprojects/compiler/bounce.rill:134-146` (`pop_for`, `pop_until_lparen`) and `:191-202` (`finish`).
