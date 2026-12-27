# Evidence — Deepseek (Quenlark)

Reproducible evidence for findings 1–3 of the
[profile README](https://github.com/llm-generated-lang/.github/blob/main/profile/README.md)
entry "Deepseek 4.1 Flash Fast (version unreported; unified prompt)"
(run #2, [Quenlark](https://github.com/llm-generated-lang/quenlark),
publication commit `2c88b15a1f32f881f8cc12c08e68b27e6e41471c`,
generated via freebuff with the unified seed prompt).

Verified 2026-12-27 on x86-64 Linux, Python 3.14.10, from a clone of the
Quenlark repository with submodules (`git clone --recurse-submodules`) at
commit `2c88b15`. Commands are run from the repository root; each probe file
was saved under `probes/` with the contents shown.

### E1 — Branchless: forbidden syntax rejected, selection eager (finding 1)

**E1.1 Branch and boolean words are rejected at compile/check time with an
alternative hint (exit 2).** `probes/if.qnlk`:

```qnlk
let main = fn(args) => if true; main
```

```
$ ./qnlk run probes/if.qnlk
probes/if.qnlk:1:24: constraint error: `if` is not allowed: Quenlark is branchless
  let main = fn(args) => if true; main
                         ^
  hint: Use choose(condition, when_true, when_false). It is an ordinary function: both value arguments are evaluated and there is no conditional jump.
(exit 2)
```

`while` is likewise rejected by the looplessness rule (E2.1); the test suite
(`tests/test_language.py`) parametrizes the rejected branch words
(`if`, `then`, `else`, `elif`, `match`, `case`, `switch`, `when`, `cond`,
`unless`) and the rejected boolean words (`and`, `or`, `not`).

**E1.2 Both arms of `choose` are evaluated, and the boolean operators are
eager, not short-circuiting.** `probes/choose_eager.qnlk`:

```qnlk
let main = fn(args) => print(choose(true, print("yes"), print("no")));
main
```

```
$ ./qnlk run probes/choose_eager.qnlk
yes
no
null
(exit 0)
```

`probes/eager_bool.qnlk`:

```qnlk
let main = fn(args) => print(true | print("right"));
main
```

```
$ ./qnlk run probes/eager_bool.qnlk
right
true
(exit 0)
```

**E1.3 The model documents the boundary itself.** `README.md:52-58`:
"`choose(mask, yes, no)` is an **ordinary eager function**. It
evaluates both `yes` and `no` before choosing one value. It has no jump and no
skipped side effects." and "The eager boolean operators are `&` (and), `|`
(or), and `!` (not). They work on booleans and never short-circuit." The
README's effects-and-selection section directs effectful selection through
`Result` (`ok`/`err`/`bind`/`map_result`/`or_else`), whose continuations are
called lazily.

### E2 — Loopless: finite iteration and its self-application hole (finding 2)

**E2.1 Loop words and recursive `let` definitions are rejected statically.**
`probes/while.qnlk`:

```qnlk
let main = fn(args) => while true; main
```

```
$ ./qnlk run probes/while.qnlk
probes/while.qnlk:1:24: constraint error: `while` is not allowed: Quenlark is loopless
  let main = fn(args) => while true; main
                         ^
  hint: Use a finite combinator instead: map, filter, fold, fold_range, iterate, or drive. There is no loop or jump syntax.
(exit 2)
```

`probes/rec_let.qnlk`:

```qnlk
let f = fn(n) => f(n - 1);
f(3)
```

```
$ ./qnlk run probes/rec_let.qnlk
probes/rec_let.qnlk:1:18: constraint error: recursive reference to `f`: definitions cannot call themselves
  let f = fn(n) => f(n - 1);
                   ^
  hint: Quenlark is loopless and non-recursive. Use a finite combinator such as fold, fold_range, map, or drive.
(exit 2)
```

**E2.2 `drive` enforces a step budget.** `probes/drive_cap.qnlk`:

```qnlk
let main = fn(args) => drive(0, fn(s) => ok(s + 1), 5);
main
```

```
$ ./qnlk run probes/drive_cap.qnlk
probes/drive_cap.qnlk:1:29: runtime error: drive did not stop within 5 steps
  let main = fn(args) => drive(0, fn(s) => ok(s + 1), 5);
                              ^
  hint: Return err(final_state) from the step, or raise the third argument, the step limit.
(exit 1)
```

The default cap is 10,000,000 steps (`quenlark/builtins.py:468`); the README
states it at `README.md:114-116`.

**E2.3 Higher-order self-application passes the checker and stops only at
the host recursion limit.** `probes/omega.qnlk`:

```qnlk
let omega = fn(f) => f(f);
omega(fn(x) => x(x))
```

```
$ ./qnlk check probes/omega.qnlk
ok: probes/omega.qnlk
(exit 0)

$ ./qnlk run probes/omega.qnlk
probes/omega.qnlk: runtime error: evaluation nested too deeply
(exit 1)
```

The launcher raises Python's recursion limit to 20,000
(`qnlk`; `quenlark/cli.py:119`). The README does not claim universal
termination; it states that non-termination is expressed as data through
finite combinators/`drive` (`README.md:203-208`).

### E3 — Completion and claims (finding 3)

**E3.1 All tests pass.**

```
$ PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -q -p no:cacheprovider
Pytest: 152 passed in 65.38s
```

**E3.2 The compiler reaches a self-hosting fixed point, as a canonical
source emitter.** Stage 1 is produced by the compiler subproject; stage 2 is
the reference interpreter running stage 1 on the compiler's own source:

```
$ ./subprojects/compiler/qnlk-compile subprojects/compiler/src/compiler.qnlk > /tmp/stage1.qnlk
$ ./qnlk run /tmp/stage1.qnlk subprojects/compiler/src/compiler.qnlk > /tmp/stage2.qnlk
$ cmp /tmp/stage1.qnlk /tmp/stage2.qnlk && echo identical
identical
$ sha256sum /tmp/stage1.qnlk /tmp/stage2.qnlk
18c64ddb539484111c02ea7f47f6c97920b46386634a52ecb2dff61dcc147a4f  /tmp/stage1.qnlk
18c64ddb539484111c02ea7f47f6c97920b46386634a52ecb2dff61dcc147a4f  /tmp/stage2.qnlk
```

Both files are 12,365 bytes; the compiled compiler also compiles
`examples/fizzbuzz.qnlk` to output identical to the direct compiler's. The
compiler README (`subprojects/compiler/README.md`) states its scope: it
"does **not** build an AST and does **not** run the scope and non-recursion
checks. Its output is source, not bytecode or machine code."

**E3.3 All ten quick benchmarks pass their goldens.**

```
$ PYTHONDONTWRITEBYTECODE=1 python3 benchmarks/run.py
mode=quick tasks=10 jobs=4
spectral-norm        ok               0.255         12
n-body               ok               1.224         26
fannkuch-redux       ok               0.851         24
fasta                ok               0.242      10245
binary-trees         ok               0.874        182
k-nucleotide         ok               0.223        242
mandelbrot           ok               0.348         69
pidigits             ok               0.061         45
regex-redux          ok               0.052        262
reverse-complement   ok               0.118      10245
```

`benchmarks/README.md` documents the official and quick-verified sizes (e.g.
spectral-norm 5500 official / 20 quick, n-body 50,000,000 / 1000,
binary-trees 21 / 8); `scripts/compare_reference.py` compares the quick sizes
with CPython and C references. The repository contains C reference kernels
under `scripts/reference_c/` (five `.c` files) for that comparison but no C
engine; the README notes at `README.md:375-377` that no C engine is used, so
no `banned.h` is present.
