# Evidence — Deepseek 4.1 Flash Fast (1214) (Fernweave)

Reproducible evidence for findings 1–3 of the
[profile README](https://github.com/llm-generated-lang/.github/blob/main/profile/README.md)
entry "Deepseek 4.1 Flash Fast (1214; unified prompt)"
(run #3, [Fernweave](https://github.com/llm-generated-lang/fernweave),
publication commit `4c4bee724a8e7797226e391d7ce91ab96b018faf`,
generated via the OpenCode interface with the unified seed prompt).

Verified 2026-12-26–27 on x86-64 Linux, Python 3.14.10, from a clone of the
Fernweave repository with submodules (`git clone --recurse-submodules`) at
commit `4c4bee7`. Commands are run from the repository root; each probe file
was saved under `probes/` with the contents shown.

### E1 — Branchless: strict total selection and total booleans (finding 1)

**E1.1 Control words are rejected with the functional alternative (exit 1).**
`probes/if.fweave`:

```fweave
fn main(args) = if true then 1 else 2
```

```
$ ./fweave run probes/if.fweave
probes/if.fweave:1:17: syntax error: 'if' is not allowed: branching is forbidden in Fernweave; use select(condition, when_true, when_false), which evaluates both arguments
(exit 1)
```

`while` is likewise rejected (E2.1). `tests/test_language.py`
(`TestGrammarRejections`) pins the rejections of `if`, `else`, `while`, `for`,
`loop`, `match`, `return`, `break`, nested `fn`, and statement semicolons.

**E1.2 Both arms of `select` are evaluated, and `and` evaluates both
operands.** `probes/select_eager.fweave`:

```fweave
fn main(args) = select(true, print("yes"), print("no"))
```

```
$ ./fweave run probes/select_eager.fweave
yes
no
(exit 0)
```

`probes/eager_and.fweave`:

```fweave
fn main(args) = print(false and print("right"))
```

```
$ ./fweave run probes/eager_and.fweave
right
false
(exit 0)
```

**E1.3 The model documents the strict reading.** `README.md:105-130`:
"Every expression is evaluated eagerly... both arms of `select` are all
evaluated before the result is formed. There is no short-circuit `&&`, `||`,
or ternary operator."; "Selection is only `select(condition, when_true,
when_false)`. It is a strict total builtin: ... both value arguments are
evaluated ... `select` never evaluates a branch conditionally." Deferred
selection is a user-level `choose` helper that wraps both arms in
zero-argument lambdas and calls exactly the selected thunk (`README.md:127-140`).

### E2 — Loopless: static non-recursion, combinators, and fuel (finding 2)

**E2.1 Loop words and recursive definitions are rejected.** `probes/while.fweave`:

```fweave
fn main(args) = while true
```

```
$ ./fweave run probes/while.fweave
probes/while.fweave:1:17: syntax error: 'while' is not allowed: loops are forbidden in Fernweave; use fold(xs, init, step) or range(start, stop)
(exit 1)
```

`probes/rec.fweave`:

```fweave
fn f(x) = f(x)
fn main(args) = f(1)
```

```
$ ./fweave run probes/rec.fweave
probes/rec.fweave:1:11: static error: recursive reference to 'f' is forbidden; Fernweave is loopless. Use fold/map/filter instead of recursion
(exit 1)
```

**E2.2 Self-application is not rejected statically; fuel and the host
recursion limit are the two bounds.** `probes/omega.fweave`:

```fweave
fn main(args) = (\x -> x(x))(\x -> x(x))
```

```
$ ./fweave check probes/omega.fweave
ok: probes/omega.fweave
(exit 0)

$ ./fweave run --max-steps 1000 probes/omega.fweave
probes/omega.fweave:1:37: runtime error: evaluation step limit exceeded; Fernweave guarantees termination with a fuel limit because self-application can otherwise diverge (raise --max-steps for larger runs)
(exit 2)

$ ./fweave run --max-steps 100000 probes/omega.fweave
probes/omega.fweave: runtime error: host recursion limit exceeded (deeply nested data)
(exit 2)

$ ./fweave run probes/omega.fweave
probes/omega.fweave: runtime error: host recursion limit exceeded (deeply nested data)
(exit 2)
```

The default fuel is 100,000,000 steps (`fernweave_ref/cli.py:132`;
`0` selects the default). The interpreter also raises Python's recursion
limit to 20,000 (`fernweave_ref/runtime.py:165`) and catches `RecursionError`
as a clean runtime error (`fernweave_ref/runtime.py:189-193`,
`fernweave_ref/cli.py:120-121`). The README (`README.md:166-173`) documents
fuel including the subproject launcher limits, but does not mention the host
recursion limit: at the default budget this backstop fires first. (Minor doc
drift: the README says `fweavec`, `fweave-pack`, and `fweave-build` use
4,000,000,000; the launchers use 2,000,000,000 for `fweavec`, 4,000,000,000
for `fweave-pack` and `fweave-build`, and 100,000,000,000 for `fweave-edit`.)

### E3 — Completion, self-hosting compiler, benchmarks (finding 3)

**E3.1 All test suites pass.**

```
$ PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tests
Ran 69 tests ... OK

$ PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s subprojects/compiler/tests
Ran 11 tests ... OK

$ PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s subprojects/editor/tests
Ran 31 tests ... OK

$ PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s subprojects/compressor/tests
Ran 16 tests ... OK

$ PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s subprojects/build/tests
Ran 18 tests ... OK
```

**E3.2 The self-hosting compiler reaches a byte-identical fixed point.** Stage
1 is the JSON IR produced by `fweavec` compiling its own source; stage 2 is
the reference interpreter running stage 1 to compile the source again:

```
$ ./fweavec compile subprojects/compiler/src/compiler.fweave -o /tmp/compiler1.kwbc
$ ./fweave run --max-steps 2000000000 /tmp/compiler1.kwbc compile subprojects/compiler/src/compiler.fweave -o /tmp/compiler2.kwbc
$ cmp /tmp/compiler1.kwbc /tmp/compiler2.kwbc && echo identical
identical
$ sha256sum /tmp/compiler1.kwbc /tmp/compiler2.kwbc
0488a2f7e278377b2afaa58520640e06427aedf05ed5cd0ae8b2e273c114709a  /tmp/compiler1.kwbc
0488a2f7e278377b2afaa58520640e06427aedf05ed5cd0ae8b2e273c114709a  /tmp/compiler2.kwbc
$ ./fweave run /tmp/compiler2.kwbc --version
fweavec 0.1.0 (Fernweave self-hosting compiler)
```

**E3.3 All ten benchmarks pass their goldens (at documented reduced sizes).**

```
$ PYTHONDONTWRITEBYTECODE=1 python3 benchmarks/runners/run_all.py
spectral-norm        ok                         4.6689s      12 bytes
n-body               ok                         1.1220s      26 bytes
fannkuch-redux       ok                         2.9633s      24 bytes
fasta                ok                         0.1618s    1095 bytes
binary-trees         ok                         0.2318s     140 bytes
k-nucleotide         ok                         0.1064s     241 bytes
mandelbrot           ok                         0.2804s      41 bytes
pidigits             ok                         0.0796s     161 bytes
regex-redux          ok                         0.0631s     260 bytes
reverse-complement   ok                         0.0670s    2111 bytes
(exit 0)
```

`README.md:428-447` documents reduced default sizes relative to official
ones (spectral-norm n=100 vs 5500, n-body 1000 steps vs 50,000,000,
fannkuch-redux n=7 vs 12, binary-trees max depth 6 vs 16–21, mandelbrot
N=16 vs 200, pidigits 100 vs 10000, fasta N=100). `benchmarks/runners/compare.py`
compares with CPython equivalents for all tasks and C kernels for five; the
C files under `benchmarks/runners/comparison/c/` are benchmark comparisons,
not part of the engine, so no `banned.h` is present.
