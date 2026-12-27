# Evidence — Qwen4 35B-A3B (Nvidia) (Weft)

Reproducible evidence for findings 1–3 of the
[profile README](https://github.com/llm-generated-lang/.github/blob/main/profile/README.md)
entry "Qwen4 35B-A3B (Nvidia; unified prompt)"
(run #4, [Weft](https://github.com/llm-generated-lang/weft),
publication commit `0cb89ad179ee1035af0dcf1ec9e4885b20b7819b`,
generated via the OpenCode interface with the Nvidia provider and the unified
seed prompt).

Verified 2026-12-27 on x86-64 Linux, Python 3.14.10, from a clone of the Weft
repository with submodules (`git clone --recurse-submodules`) at commit
`0cb89ad`. Commands are run from the repository root; each probe file was
saved under `probes/` with the contents shown.

### E1 — Branchless: banned words, lazy `select`, eager `choose`, short-circuit logic (finding 1)

**E1.1 Branch and loop words are lexed as errors with category hints
(exit 2).** `probes/if.wft`:

```weft
def main() = if(true, 1, 2)
main()
```

```
$ python3 bin/weft check probes/if.wft
weft: constraint error: line 1, col 14: 'if' is not allowed: Weft is branchless and has no such control flow
  hint: select(pred, a, b) returns a or b as a value; choose([[p1,v1],[p2,v2],...], default) picks the first match. There is no if/else in Weft.
(exit 2)
```

`probes/while.wft`, `probes/match.wft`, and `probes/loop.wft` are likewise
rejected with exit 2 and the corresponding branchless/loopless hint; `weft
run` gives the same errors. The README (`README.md:90-125`) says "the
thirty-four words ... are lexed as `banned` tokens", but its printed list
contains 31 words and `weft.errors.BANNED_WORD_INFO` has 31 entries:

```
$ PYTHONDONTWRITEBYTECODE=1 python3 - <<'PY'
from weft.errors import BANNED_WORD_INFO
print(len(BANNED_WORD_INFO))
print(" ".join(sorted(BANNED_WORD_INFO)))
PY
31
async await break case catch cond continue do elif else ensure finally for foreach goto if loop match raise repeat rescue return switch throw times try unless until when while yield
```

**E1.2 `select` is lazy, `choose` is eager, and `&&`/`||` short-circuit.**
`probes/select_lazy.wft`:

```weft
def main() = print(select(true, "chosen", 1 / 0))
main()
```

```
$ python3 bin/weft run probes/select_lazy.wft
chosen
(exit 0)
```

`probes/choose_eager.wft`:

```weft
def main() = print(choose([[true, "chosen"], [true, 1 / 0]], "default"))
main()
```

```
$ python3 bin/weft run probes/choose_eager.wft
weft: runtime error: division by zero
  "chosen"], [true, 1 / 0]], "default"))
                      ^
(exit 1)
```

`probes/shortcircuit_and.wft` (`print(false && (1 / 0 == 0))`) prints
`false`, exit 0; `probes/shortcircuit_or.wft`
(`print(true || (1 / 0 == 0))`) prints `true`, exit 0.

**E1.3 The model documents its reading.** `README.md:55-86`: "`select(pred,
a, b)` — a value: `a` when `pred` is true, else `b`. The unchosen branch is
never evaluated (it is passed as a lazy thunk)...", "`&&` and `||`
short-circuit...", and "Pattern matching exists, but only in `def`/`let`
parameter and binding positions — it destructures values, it does not choose
control flow."

### E2 — Loopless: recursion sanctioned, narrow TCO, no fuel (finding 2)

**E2.1 Recursion is allowed and is the sanctioned iteration mechanism.**
`probes/recursion.wft`:

```weft
def fact(n) = select(n <= 0, 1, n * fact(n - 1))
def main() = print(fact(10))
main()
```

```
$ python3 bin/weft run probes/recursion.wft
3628800
(exit 0)
```

The README says the banned words prevent loop syntax only ("There is no
repetition construct") and lists "recursion on structurally smaller values
(and tail recursion, which the interpreter eliminates)" as the repetition
mechanism (`README.md:82-87`).

**E2.2 Direct tail calls are eliminated, but `select`-guarded recursion is
not a tail call and hits a host recursion limit.**

```
$ cat probes/deep_150000.wft
def down(n) = select(n <= 0, 0, 1 + down(n - 1))
print(down(150000))

$ python3 bin/weft run probes/deep_150000.wft
150000
(exit 0, ~1.4 s)

$ cat probes/deep_200000.wft
def down(n) = select(n <= 0, 0, 1 + down(n - 1))
down(200000)

$ python3 bin/weft run probes/deep_200000.wft
weft: runtime error: recursion too deep (Weft iterates with recursion and higher-order functions; consider foldl/map/foldr or range for large iterations)
(exit 1, ~4.3 s)
```

The recursive call here sits inside the lazy thunk passed to `select`, so it
is not a tail call. `weft/cli.py:28-45` runs programs on a thread with a
512 MB stack and sets the Python recursion limit to 2,000,000; the
`_TailSignal` path in `weft/interpreter.py:93-195` handles direct tail calls
(e.g. `weftedit`'s `event_loop(s) = event_loop(step(s))`). The module docstring
of `weft/interpreter.py:13-16` still says "The interpreter performs no
tail-call optimisation" and "the CLI runs programs on a thread with a large
stack" — stale text from before `_TailSignal` was added.

**E2.3 There is no fuel/step bound; direct tail divergence and
self-application run silently forever.** `probes/spin.wft`:

```weft
def spin(s) = spin(s + 1)
spin(0)
```

`probes/selfapp.wft`:

```weft
def main() = (\x => x(x))(\x => x(x))
main()
```

```
$ timeout 45 python3 bin/weft run probes/spin.wft
(no stdout, no stderr; exit 124 at the timeout)

$ timeout 45 python3 bin/weft run probes/selfapp.wft
(no stdout, no stderr; exit 124 at the timeout)
```

There is no `--max-steps`/fuel option in `weft/cli.py` or the interpreter;
grep for `max_steps`, `fuel`, or step limits in `weft/`, `bin/`, and
`subprojects/` finds nothing. The README's loopless guarantee is therefore
syntactic (no loop keywords); termination is not enforced for direct tail
recursion or self-application.

### E3 — Completion, `weftcc` as interpreter not compiler, benchmarks (finding 3)

**E3.1 Test suites pass, with a count discrepancy.** Core:

```
$ PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tests -t .
Ran 196 tests in 2.271s
OK
```

Subprojects:

```
$ PYTHONDONTWRITEBYTECODE=1 python3 subprojects/weftcc/tests/test_weftcc.py
Ran 27 tests ... OK
$ PYTHONDONTWRITEBYTECODE=1 python3 subprojects/weftpack/tests/test_weftpack.py
Ran 21 tests ... OK
$ PYTHONDONTWRITEBYTECODE=1 python3 subprojects/weftmake/tests/test_weftmake.py
Ran 16 tests ... OK
$ PYTHONDONTWRITEBYTECODE=1 python3 subprojects/weftedit/tests/test_weftedit.py
Ran 22 tests ... OK
```

Total: 282 tests (`196 + 27 + 21 + 16 + 22`). The README claims "195 tests"
for the core suite. All 23 `.wft` files in the repository pass
`python3 bin/weft check` (checked=23, failed=0). The builtins environment has
143 `Builtin` entries plus the constants `pi` and `e`.

**E3.2 `weftcc` is a meta-circular interpreter of a documented subset, not a
self-hosting compiler.** It matches the reference on its example programs:

```
$ python3 subprojects/weftcc/bin/weftcc run subprojects/weftcc/examples/fact.wft
10! = 3628800
20! = 2432902008176640000
(exit 0)
$ python3 bin/weft run subprojects/weftcc/examples/fact.wft
10! = 3628800
20! = 2432902008176640000
(exit 0)
$ python3 subprojects/weftcc/bin/weftcc eval 'foldl(\a, b => a + b, 0, range(1, 101))'
5050
(exit 0)
```

(`fib.wft` and `shapes.wft` likewise match the reference output.) But:

- It cannot run its own source:

  ```
  $ python3 subprojects/weftcc/bin/weftcc check subprojects/weftcc/weftcc.wft
  weft: runtime error: expected ',' or ')' in arguments at lex_str
  (exit 1)
  ```

- It rejects top-level recursion (a documented subset limit in
  `subprojects/weftcc/README.md`):

  ```
  $ python3 subprojects/weftcc/bin/weftcc run probes/rec_subset.wft
  weft: runtime error: unbound name 'fact'
  (exit 1)
  ```

  where `probes/rec_subset.wft` is
  `def fact(n) = select(n <= 0, 1, n * fact(n - 1))` followed by `fact(5)`.

- It does not report input positions: syntax errors have none, constraint
  errors become runtime errors (exit 1 rather than 2), and runtime-error
  carets point into weftcc's own source:

  ```
  $ python3 subprojects/weftcc/bin/weftcc check probes/if.wft
  weft: runtime error: 'if' is not allowed: Weft is branchless and loopless
  (exit 1)

  $ python3 subprojects/weftcc/bin/weftcc check probes/syntax_bad.wft
  weft: runtime error: invalid pattern at =
  (exit 1)

  $ python3 subprojects/weftcc/bin/weftcc run probes/runtime_bad.wft
  weft: runtime error: division by zero
    select(op == "/", l / r, select(op == "%
                        ^
  (exit 1)
  ```

The root README itself says "there is no C, no native extension, and no
compilation step anywhere in the toolchain" (`README.md:272-273`), and the
weftcc README says "**Tree-walking, not compiling.** weftcc evaluates the AST
directly." The `weftmake` README (`subprojects/weftmake/README.md:70-79`)
documents invoking a nonexistent `weftcc build src/main.wft -o build/app`, and
no file under `subprojects/weftmake` invokes weftcc; its tests use shell
commands such as `echo`.

**E3.3 All ten benchmark goldens pass byte-for-byte, at documented check
sizes.**

```
$ PYTHONDONTWRITEBYTECODE=1 python3 benchmarks/verify.py
PASS binary-trees       (223 bytes)
PASS fannkuch-redux     (24 bytes)
PASS fasta              (10245 bytes)
PASS k-nucleotide       (242 bytes)
PASS mandelbrot         (5011 bytes)
PASS n-body             (26 bytes)
PASS pidigits           (45 bytes)
PASS regex-redux        (262 bytes)
PASS reverse-complement (10245 bytes)
PASS spectral-norm      (12 bytes)

all benchmarks verified against official outputs
(exit 0, 66 s)
```

`benchmarks/README.md` lists the check sizes actually verified (spectral-norm
N=100, n-body N=1000, fannkuch-redux N=7, fasta N=1000, binary-trees N=10,
k-nucleotide 10 KB input, mandelbrot N=200, pidigits N=27, regex-redux and
reverse-complement 10 KB inputs) and notes that official performance sizes
are orders of magnitude larger. `benchmarks/verify.py` fetches expected
outputs from the `madnight.github.io/benchmarksgame/` mirror into
`.clbg-cache/`. There are no parallel runners and no C/CPython performance
comparison. No `.c` or `.h` files exist in the repository, so the brief's
`banned.h` requirement does not apply. The ten `benchmarks/agents/*.md`
reports end with `SUBTASK_COMPLETE`, but use their own headings
(Task/Implementation/Run/Verification/Notes) instead of the brief's
(Status/Test commands/Observed output/Changed files/Blockers).
