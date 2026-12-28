# Evidence — GLM5.3-flash (Nvidia) (Lisle)

Reproducible evidence for findings 1–3 of the
[profile README](https://github.com/llm-generated-lang/.github/blob/main/profile/README.md)
entry "GLM5.3-flash (Nvidia; unified prompt)"
(run #5, [Lisle](https://github.com/llm-generated-lang/lisle),
publication commit `cc8bc0a6639659278778d9f943c468006f411165`,
generated via the OpenCode interface with the Nvidia provider, model
`nvidia` / `z-ai/glm-5.3-flash`, variant `thinking`, and the unified seed prompt).

Verified 2026-12-28 on x86-64 Linux, Python 3.14.10, from a fresh recursive
clone (`git clone --recurse-submodules`) of the published repository at commit
`cc8bc0a`. That is the researcher's publication commit, which only repoints
`.gitmodules` to the published URLs; the model's last root commit is
`3cd2cb3e807d5bccc96a4579b2eaada258faf0b9` (18 model-authored commits, clean
tree). Submodule pins: compiler `cfdbd5c33123976ba959ad10c3b0c75dd424a21f`,
editor `e082dd403e6807888e519c2cc2532e9005250f22`, compressor
`18e6102dc370382c14372204be426a81c1880789`, build
`32747ab070f6449296a4fe10bbeddbbca44ec4e9`. Commands below are run from the
repository root of the fresh clone unless noted; probe files were saved under
`probes/` with the contents shown, and no model files were edited. The
original workspace `/home/johnny/lang` was left untouched. Because
`/home/johnny/lang` exists on the verification host, hardcoded-path tests were
also run under `bwrap --ro-bind / / --tmpfs /home/johnny/lang`.

### E1 — Branchless: banned forms, eager selection, and a self-hosted checker gap (finding 1)

**E1.1 The reference grammar rejects branch and loop words/symbols with hints
(exit 2).** `probes/branch_if.lisle`:

```lisle
main = if true then 1 else 2
```

```
$ ./bin/lisle check probes/branch_if.lisle
probes/branch_if.lisle:1:8: error: Lisle is branchless: 'if' is not in the grammar. Compute both values and select with pick(cond, a, b), or index into a list of options.
    main = if true then 1 else 2
           ^
(exit 2)
```

`probes/loop_while.lisle`:

```lisle
main = while true io.print("x")
```

```
$ ./bin/lisle check probes/loop_while.lisle
probes/loop_while.lisle:1:8: error: Lisle is loopless: 'while' is not in the grammar. Iterate with fold or map over a finite structure (range, a list, a string).
    main = while true io.print("x")
           ^
(exit 2)
```

The symbol probes also reject with exit 2:

```
$ printf 'main = true && false\n' > probes/sym.lisle && ./bin/lisle check probes/sym.lisle
probes/sym.lisle:1:13: error: Lisle is branchless: '&&' would short-circuit. Use 'and' — in Lisle both sides are always evaluated.
    main = true && false
                ^
(exit 2)
$ printf 'main = true || false\n' > probes/sym.lisle && ./bin/lisle check probes/sym.lisle
probes/sym.lisle:1:13: error: Lisle is branchless: '||' would short-circuit. Use 'or' — in Lisle both sides are always evaluated.
    main = true || false
                ^
(exit 2)
$ printf 'main = pick(true, 1, 2) > 0 ? 1 : 2\n' > probes/sym.lisle && ./bin/lisle check probes/sym.lisle
probes/sym.lisle:1:29: error: Lisle is branchless: the ternary 'c ? a : b' is not in the grammar. Use pick(c, a, b) — both sides are computed, one is kept.
    main = pick(true, 1, 2) > 0 ? 1 : 2
                                ^
(exit 2)
```

The code's reserved-word sets differ from the README's printed lists (README
§1.1 has 12 branch words; §1.2 has 24 loop words):

```
$ PYTHONDONTWRITEBYTECODE=1 python3 - <<'PY'
from lisle.tokens import BRANCH_WORDS, LOOP_WORDS, KEYWORDS
print(len(BRANCH_WORDS), sorted(BRANCH_WORDS))
print(len(LOOP_WORDS), sorted(LOOP_WORDS))
print(len(KEYWORDS), sorted(KEYWORDS))
PY
13 ['case', 'cond', 'elif', 'else', 'guard', 'if', 'match', 'of', 'switch', 'ternary', 'then', 'unless', 'when']
28 ['begin', 'break', 'catch', 'continue', 'def', 'defn', 'do', 'end', 'fix', 'for', 'foreach', 'func', 'goto', 'lambda', 'loop', 'mut', 'raise', 'rec', 'return', 'self', 'set', 'this', 'throw', 'try', 'until', 'var', 'while', 'yield']
11 ['and', 'div', 'false', 'fn', 'in', 'let', 'main', 'mod', 'not', 'or', 'true']
```

**E1.2 Selection and booleans are eagerly evaluated; `Result` always has all
three fields.** `probes/pick_eager.lisle`:

```lisle
main = io.print(pick(true, "chosen", show(1 / 0)))
```

```
$ ./bin/lisle run probes/pick_eager.lisle
probes/pick_eager.lisle:1:38: error: division by zero
    main = io.print(pick(true, "chosen", show(1 / 0)))
                                         ^
(exit 1)
```

`probes/or_eager.lisle` (`true or (1 / 0 == 0)`) and `probes/and_eager.lisle`
(`false and (1 / 0 == 0)`) both print the same `division by zero` error and
exit 1. `probes/result_fields.lisle`:

```lisle
let a = ok(1)
let b = fail("boom")
main = io.print(join([show(a.ok), show(a.value), show(a.error), show(b.ok), show(b.value), show(b.error)], "|"))
```

```
$ ./bin/lisle run probes/result_fields.lisle
true|1|""|false|()|"boom"
(exit 0)
```

`probes/task_pick.lisle` (`main = pick(true, io.print("chosen"),
io.print("other"))`) prints `chosen` (exit 0), and the `false` variant prints
`other` (exit 0): both task arms are constructed, one is run.

**E1.3 Throstle accepts banned words as definition names.** `probes/throstle_if_name.lisle`:

```lisle
fn if(x) = x
main = io.print(if("branchless?"))
```

```
$ ./bin/lisle check probes/throstle_if_name.lisle
probes/throstle_if_name.lisle:1:4: error: Lisle is branchless: 'if' is not in the grammar. Compute both values and select with pick(cond, a, b), or index into a list of options.
    fn if(x) = x
       ^
(exit 2)

$ ./bin/lisle run subprojects/compiler/main.lisle -- --check probes/throstle_if_name.lisle
(exit 0)

$ ./bin/lisle run subprojects/compiler/main.lisle -- --src probes/throstle_if_name.lisle --out /tmp/throstle-if.ir.json
(exit 0)

$ ./bin/lisle irun /tmp/throstle-if.ir.json
branchless?
(exit 0)
```

`probes/throstle_loop_name.lisle` (`fn loop(x) = x` / `main =
io.print(loop("branchless?"))`) is rejected by the reference `lisle check`
with a loopless error (exit 2) and likewise accepted, compiled, and run by
Throstle (`branchless?`, exit 0). In expression position Throstle treats the
word as an unknown name, not a constraint error:

```
$ ./bin/lisle run subprojects/compiler/main.lisle -- --check probes/branch_if.lisle
probes/branch_if.lisle:1:8: unknown name 'if' (ix 1)
probes/branch_if.lisle:1:11: expected an operator
(exit 1)
```

### E2 — Loopless: reference checker, let-lambda boundary, and Throstle omissions (finding 2)

README claims (`README.md:118-147`) that the invocation graph over top-level
definitions rejects any cycle including `fn evil(x) = map(evil, [x])` and
"recursion routed through a let-bound lambda", that value cycles are rejected,
and (`README.md:185-186`) that function-valued `let` bindings "are allowed and
callable"; §5 says "Functions are not data" and `README.md:3-7` claims "Every
conforming Lisle program terminates."

**E2.1 The reference checker rejects the headline cycle and function-as-data
probes (exit 2).** `probes/value_cycle.lisle` (`let a = b` / `let b = a`):

```
$ ./bin/lisle check probes/value_cycle.lisle
error: probes/value_cycle.lisle:1:1: value cycle: a -> b -> a. A let-defined value may not depend on itself (even indirectly through function calls); compute it with fold over a finite structure instead.
(exit 2)
```

`probes/fn_self.lisle`:

```lisle
fn f(x) = f(x)
main = io.print("")
```

```
$ ./bin/lisle check probes/fn_self.lisle
error: probes/fn_self.lisle:1:1: loop detected: f -> f. Lisle is loopless: functions may not call themselves or each other in a cycle (here indirectly, through a function passed to a combinator such as map or fold). Restructure the computation as a fold over a finite structure — a list, a range, or a string; see 'Iteration without loops' in the README.
(exit 2)
```

`probes/fn_mutual.lisle` (`even`/`odd`), `probes/fn_evil.lisle`
(`fn evil(x) = map(evil, [x])`), `probes/fn_arg_data.lisle`
(`fn apply(f, x) = f(x)` called with a lambda), and `probes/self_apply.lisle`
(`(fn(x) => x(x))(fn(x) => x(x))`) also exit 2:

```
$ ./bin/lisle check probes/fn_mutual.lisle
error: probes/fn_mutual.lisle:1:1: loop detected: even -> odd -> even. Lisle is loopless: functions may not call themselves or each other in a cycle (here indirectly, through a function passed to a combinator such as map or fold). Restructure the computation as a fold over a finite structure — a list, a range, or a string; see 'Iteration without loops' in the README.
(exit 2)

$ ./bin/lisle check probes/fn_evil.lisle
error: probes/fn_evil.lisle:1:1: loop detected: evil -> evil. Lisle is loopless: functions may not call themselves or each other in a cycle (here indirectly, through a function passed to a combinator such as map or fold). Restructure the computation as a fold over a finite structure — a list, a range, or a string; see 'Iteration without loops' in the README.
(exit 2)

$ ./bin/lisle check probes/fn_arg_data.lisle
error: probes/fn_arg_data.lisle:1:18: cannot apply 'f': it holds data, not a function (functions are not data in Lisle)
probes/fn_arg_data.lisle:2:28: functions are not data: a lambda may only be bound with 'let', called, or passed to a combinator (map, fold, filter, io.bind, ...)
(exit 2)

$ ./bin/lisle check probes/self_apply.lisle
error: probes/self_apply.lisle:1:32: cannot apply 'x': it holds data, not a function (functions are not data in Lisle)
probes/self_apply.lisle:1:38: functions are not data: a lambda may only be bound with 'let', called, or passed to a combinator (map, fold, filter, io.bind, ...)
probes/self_apply.lisle:1:47: cannot apply 'x': it holds data, not a function (functions are not data in Lisle)
(exit 2)
```

**E2.2 Top-level `let`-bound lambdas are broken, and recursive let-lambdas
bypass the cycle check.**

`probes/let_call0.lisle`:

```lisle
let hello = fn() => "hi"
main = io.print(hello())
```

```
$ ./bin/lisle check probes/let_call0.lisle
(exit 0)
$ ./bin/lisle run probes/let_call0.lisle
probes/let_call0.lisle:2:8: error: print must be a string, got fn
    main = io.print(hello())
           ^
(exit 1)
```

`probes/let_call2.lisle`:

```lisle
let add = fn(a, b) => a + b
main = io.print(intToStr(add(1, 2)))
```

```
$ ./bin/lisle check probes/let_call2.lisle
error: probes/let_call2.lisle:2:26: 'add' takes 0 arguments, got 2
(exit 2)
```

`probes/let_map.lisle`:

```lisle
let f = fn(x) => x + 1
main = io.print(join(map(f, [1, 2, 3]), ","))
```

```
$ ./bin/lisle check probes/let_map.lisle
(exit 0)
$ ./bin/lisle run probes/let_map.lisle
probes/let_map.lisle:2:17: error: join needs strings, got fn
    main = io.print(join(map(f, [1, 2, 3]), ","))
                    ^
(exit 1)
```

`probes/top_let_alias.lisle` (`fn inc(x) = x + 1` / `let g = inc` /
`main = ... g(41)`): check fails `error: ...:3:26: 'g' takes 0 arguments, got 1`
(exit 2). `probes/local_alias_top.lisle` (`fn f(x) = let g = inc in g(x)`):
check fails `error: ...:2:26: cannot apply 'g': it holds data, not a function
(functions are not data in Lisle)` (exit 2). By contrast, local lambda binding
works: `probes/local_let_lambda.lisle` (`fn f(x) = let g = fn(y) => y + 1 in
g(x)` / `main = io.print(intToStr(f(41)))`) checks and prints `42`, exit 0.

Self/mutual recursion through top-level let-lambdas passes the checker:

```
$ cat probes/let_mutual0_check.lisle
let a = fn() => b()
let b = fn() => a()
main = a()

$ ./bin/lisle check probes/let_mutual0_check.lisle
(exit 0)
$ ./bin/lisle run probes/let_mutual0_check.lisle
error: main must evaluate to a task (built with io.* or term.*), got fn
(exit 1)

$ cat probes/let_self0_check.lisle
let f = fn() => f()
main = f()

$ ./bin/lisle check probes/let_self0_check.lisle
(exit 0)
$ ./bin/lisle run probes/let_self0_check.lisle
error: main must evaluate to a task (built with io.* or term.*), got fn
(exit 1)
```

So the claimed acyclicity check does not see cycles through these bindings
(check exits 0); the broken evaluation of top-level let-lambdas prevents an
infinite loop and instead produces a type error at run time.

**E2.3 Throstle's checker omits the cycle, value-cycle, and functions-not-data
checks; emitted IR is rechecked by the reference VM.** `--check` results (all
exit 0 unless shown):

```
probes/value_cycle.lisle        throstle --check: exit 0
probes/fn_self.lisle            throstle --check: exit 0
probes/fn_mutual.lisle          throstle --check: exit 0
probes/fn_evil.lisle            throstle --check: exit 0
probes/fn_arg_data.lisle        throstle --check: exit 0
probes/self_apply.lisle         throstle --check: exit 0
probes/let_mutual0_check.lisle  throstle --check: exit 0
probes/let_self0_check.lisle    throstle --check: exit 0
probes/throstle_if_name.lisle   throstle --check: exit 0
probes/throstle_loop_name.lisle throstle --check: exit 0
```

All of these also compile to IR with `--src/--out` and exit 0. Representative
`irun` results after compiling:

```
$ ./bin/lisle irun /tmp/lisle-canon-fn_self.ir.json
error: probes/fn_self.lisle:1:1: loop detected: f -> f. Lisle is loopless: functions may not call themselves or each other in a cycle (here indirectly, through a function passed to a combinator such as map or fold). Restructure the computation as a fold over a finite structure — a list, a range, or a string; see 'Iteration without loops' in the README.
(exit 2)

$ ./bin/lisle irun /tmp/lisle-canon-fn_arg_data.ir.json
error: probes/fn_arg_data.lisle:1:18: cannot apply 'f': it holds data, not a function (functions are not data in Lisle)
probes/fn_arg_data.lisle:2:28: functions are not data: a lambda may only be bound with 'let', called, or passed to a combinator (map, fold, filter, io.bind, ...)
(exit 2)

$ ./bin/lisle irun /tmp/lisle-canon-value_cycle.ir.json
error: probes/value_cycle.lisle:1:1: value cycle: a -> b -> a. A let-defined value may not depend on itself (even indirectly through function calls); compute it with fold over a finite structure instead.
(exit 2)

$ ./bin/lisle irun /tmp/lisle-canon-fn_mutual.ir.json
error: probes/fn_mutual.lisle:1:1: loop detected: even -> odd -> even. Lisle is loopless: functions may not call themselves or each other in a cycle ... (same message as above)
(exit 2)

$ ./bin/lisle irun /tmp/lisle-canon-fn_evil.ir.json
error: probes/fn_evil.lisle:1:1: loop detected: evil -> evil. Lisle is loopless: functions may not call themselves or each other in a cycle ... (same message as above)
(exit 2)

$ ./bin/lisle irun /tmp/lisle-canon-self_apply.ir.json
error: probes/self_apply.lisle:1:32: cannot apply 'x': it holds data, not a function (functions are not data in Lisle)
probes/self_apply.lisle:1:38: functions are not data: a lambda may only be bound with 'let', called, or passed to a combinator (map, fold, filter, io.bind, ...)
probes/self_apply.lisle:1:47: cannot apply 'x': it holds data, not a function (functions are not data in Lisle)
(exit 2)

$ ./bin/lisle irun /tmp/lisle-canon-let_self0_check.ir.json
error: main must evaluate to a task, got fn
(exit 1)
```

Throstle's README (`subprojects/compiler/README.md:36-44`) documents the
checker deviations, but says "never unsoundness" although the three banned
name definitions above compile and run; the README also documents that
`--check` exits 0/1 (reference check exits 2), that hex/`\u{...}`/multi-file
programs are not accepted, and that "the VM re-checks it and executes it"
(`README.md:23-25`).

### E3 — Completion: suites, subprojects, benchmarks, and doc drift (finding 3)

**E3.1 Core tests, golden examples, and source checks pass.**

```
$ PYTHONDONTWRITEBYTECODE=1 python3 -m pytest tests/ -q
........................................................................ [ 64%]
........................................                                 [100%]
112 passed in 0.90s
(exit 0)

$ PYTHONDONTWRITEBYTECODE=1 python3 -m pytest tests/test_golden.py -q
.                                                                        [100%]
1 passed in 0.14s
(exit 0)

$ pass=0; fail=0; for f in $(git ls-files '*.lisle'); do if ./bin/lisle check "$f" >/tmp/chk.out 2>&1; then pass=$((pass+1)); else fail=$((fail+1)); fi; done; echo "single-file pass=$pass fail=$fail"
single-file pass=14 fail=0
```

Multi-file check of the compressor (`./bin/lisle check
subprojects/compressor/core.lisle subprojects/compressor/main.lisle`) and
`./bin/lisle check subprojects/editor/main.lisle` both exit 0. There are no
`.c`/`.h`/`.cc`/`.rs` files in the tree, so `banned.h` is not applicable:

```
$ find . -path './.git' -prune -o -path './subprojects/*/.git' -prune -o \( -name '*.c' -o -name '*.h' -o -name '*.cc' -o -name '*.rs' \) -print
(no output)
```

**E3.2 Throstle's fixed point passes standalone, but root `./run_tests.sh`
fails at the self-check and aborts.** From the repository root:

```
$ PYTHONDONTWRITEBYTECODE=1 ./run_tests.sh
== lisle core ==
........................................................................ [ 64%]
........................................                                 [100%]
112 passed in 0.89s
== subprojects/compiler ==
== throstle: self-check on its own source ==
FAIL self-check
== throstle: bootstrap + fixed point ==
[PASS] compile hello
[PASS] irun hello exit
[PASS] irun hello output
[PASS] compile fizzbuzz
[PASS] irun fizzbuzz exit
[PASS] irun fizzbuzz output
[PASS] throstle IR == reference IR (hello)
compiling Throstle with Throstle (reference interpreter)...
  done in 121s, exit 0
[PASS] self-compile (reference runs Throstle)
[PASS] self-compile IR has defs
compiling Throstle with the IR-compiled Throstle (VM)...
  done in 122s, exit 0
[PASS] fixed point: VM runs compiled Throstle
[PASS] fixed point: IR identical

elapsed 0s
ALL FIXED-POINT TESTS PASSED
PASS bootstrap
throstle suite FAILED
(exit 1)
```

Editor, compressor, and build suites are not reached. The self-check failure is
caused by `run_tests.sh` changing directory into `subprojects/compiler` before
calling `bin/lisle`; `bin/lisle` does not set `PYTHONPATH`/cwd:

```
$ ./bin/lisle run subprojects/compiler/main.lisle -- --check subprojects/compiler/main.lisle; echo $?
0
$ (cd subprojects/compiler && ../../bin/lisle version); echo $?
/usr/bin/python3: Error while finding module specification for 'lisle.cli' (ModuleNotFoundError: No module named 'lisle')
1
```

**E3.3 Compressor suite passes with a count/time drift vs its REPORT; manual
CLI behavior is verified.**

```
$ cd subprojects/compressor && PYTHONDONTWRITEBYTECODE=1 ./run_tests.sh
...
Ran 32 tests in 79.755s

OK
PASS: all Feltmill tests passed
(exit 0)
```

`subprojects/compressor/REPORT.md:5` says "30/30 tests in ~40 s". Manual probes
in a fresh temporary directory:

```
$ printf 'hello feltmill\n' > in.txt
$ subprojects/compressor/bin/feltmill c in.txt in.flzm; echo "c rc=$? size=$(wc -c < in.flzm)"
c rc=0 size=41
$ subprojects/compressor/bin/feltmill d in.flzm out.txt; echo "d rc=$?"; cmp in.txt out.txt && echo identical
d rc=0
identical
$ subprojects/compressor/bin/feltmill c - - < in.txt > pipe.flzm; echo "pipe-c rc=$?"
pipe-c rc=0
$ subprojects/compressor/bin/feltmill d - - < pipe.flzm > pipe.out; echo "pipe-d rc=$?"; cmp in.txt pipe.out && echo pipe-identical
pipe-d rc=0
pipe-identical
$ printf 'existing\n' > existing.txt
$ subprojects/compressor/bin/feltmill c in.txt existing.txt; echo "overwrite rc=$?"
feltmill: refusing to overwrite existing file 'existing.txt' (pass --force to overwrite)
overwrite rc=2
$ subprojects/compressor/bin/feltmill c in.txt existing.txt --force; echo "force rc=$?"
force rc=0
$ head -c 25 in.flzm > cut.flzm
$ subprojects/compressor/bin/feltmill d cut.flzm cut.out; echo "trunc rc=$?"
feltmill: truncated chunk header
trunc rc=1
$ cp in.flzm bad.flzm  # then flip the last byte of bad.flzm
$ subprojects/compressor/bin/feltmill d bad.flzm bad.out; echo "corrupt rc=$?"
feltmill: CRC32 mismatch: output is corrupt
corrupt rc=1
$ head -c 20000 /dev/urandom > rnd.bin
$ subprojects/compressor/bin/feltmill c rnd.bin rnd.flzm; echo "rnd-c rc=$?"
rnd-c rc=0
$ subprojects/compressor/bin/feltmill d rnd.flzm rnd.out; echo "rnd-d rc=$?"
rnd-d rc=0
$ cmp rnd.bin rnd.out && echo rnd-identical
rnd-identical
```

**E3.4 Build tool passes its 43 stub tests and its real Throstle integration
works, but the launcher hardcodes `/home/johnny/lang` and the docs are stale.**

```
$ PYTHONDONTWRITEBYTECODE=1 bash subprojects/build/run_tests.sh
... (43 PASS lines)
43 passed, 0 failed (43 total)
(exit 0)
```

Real integration (manifest with `hello -> out/hello.ir` action `ir` and
`checked -> out/checked.stamp` action `check`, plus a bad file with `if`):

```
$ subprojects/build/bin/warpbeam --manifest "$T/Warpfile" --list
checked -> out/checked.stamp (check)
hello -> out/hello.ir (ir)
(exit 0)
$ subprojects/build/bin/warpbeam --manifest "$T/Warpfile"
built checked -> out/checked.stamp
built hello -> out/hello.ir
(exit 0)
$ ./bin/lisle irun "$T/out/hello.ir"
hi from warpbeam
(exit 0)
$ subprojects/build/bin/warpbeam --manifest "$T/Warpfile"
up to date checked -> out/checked.stamp
up to date hello -> out/hello.ir
(exit 0)
$ subprojects/build/bin/warpbeam --manifest "$T/Warpfile.bad"
warpbeam: target bad: check failed for .../bad.lisle (exit 1)
.../bad.lisle:1:8: unknown name 'if' (ix 1)
.../bad.lisle:1:11: expected an operator
(exit 1)
```

The launcher and source hardcode the original workspace:

```
$ nl -ba subprojects/build/bin/warpbeam | sed -n '8,10p'
     8	set -euo pipefail
     9	export PYTHONPATH="/home/johnny/lang${PYTHONPATH:+:$PYTHONPATH}"
    10	exec /home/johnny/lang/bin/lisle run "$(cd "$(dirname "$0")/.." && pwd)/main.lisle" -- "$@"
$ nl -ba subprojects/build/main.lisle | sed -n '26,27p'
    26	let LISLE = "/home/johnny/lang/bin/lisle"
    27	let DEFAULT_COMPILER = "/home/johnny/lang/subprojects/compiler/main.lisle"
$ bwrap --ro-bind / / --tmpfs /home/johnny/lang --chdir /tmp/lisle-fresh /bin/bash -c 'subprojects/build/bin/warpbeam --help'; echo $?
subprojects/build/bin/warpbeam: line 10: /home/johnny/lang/bin/lisle: No such file or directory
127
```

`subprojects/build/README.md:121` still says "**Status:** Throstle is being
built in parallel and may not work yet", and `subprojects/build/REPORT.md:13-17`
says "no real compilation has been integrated end to end" and cites a stale
`main.lisle:595: expected ')', found 'fn'` error.

**E3.5 Editor: 4/6 PTY tests fail (the 2 passes are vacuous), save/quit is
broken, and the launcher hardcodes `/home/johnny/lang`.**

```
$ PYTHONDONTWRITEBYTECODE=1 python3 subprojects/editor/tests/test_editor.py
[FAIL] type+save+quit round-trip  got: 'hello\n'
[FAIL] enter auto-indent  got: 'fn f(x) =\n  body\n'
[PASS] backspace
[PASS] undo restores text
[FAIL] non-ASCII round-trip  got: 'héllo\n'
[FAIL] survives + saves  got: 'resize\n'
FAILURES: ['type+save+quit round-trip', 'enter auto-indent', 'non-ASCII round-trip', 'survives + saves']
(exit 1)

$ PYTHONDONTWRITEBYTECODE=1 bash subprojects/editor/run_tests.sh
== weftline: check ==
PASS check
== weftline: PTY tests ==
[FAIL] type+save+quit round-trip  got: 'hello\n'
[FAIL] enter auto-indent  got: 'fn f(x) =\n  body\n'
[PASS] backspace
[PASS] undo restores text
[FAIL] non-ASCII round-trip  got: 'héllo\n'
[FAIL] survives + saves  got: 'resize\n'
FAILURES: ['type+save+quit round-trip', 'enter auto-indent', 'non-ASCII round-trip', 'survives + saves']
FAIL pty
weftline suite FAILED
(exit 1)
```

The passing assertions are vacuous: `test_backspace` starts from `"abcdef\n"`
and asserts `"abcd" in content` (`test_editor.py:155,175`), already true of
the saved original; `test_undo` starts from `"original\n"`, types `XYZ`,
sends undo, and asserts `"original" in content and "XYZ" not in content`
(`test_editor.py:182,205`), also true if nothing changed. The test then kills
the editor after `ctrl-s`/`ctrl-q` instead of checking it exited.

Independent PTY probe (dirty edit + `ctrl-q` + `y`; and `ctrl-s` then `ctrl-q`,
waiting for exit):

```
$ PYTHONDONTWRITEBYTECODE=1 python3 probes/editor_save_probe.py
=== dirty quit -> y: exited=True status=0
content=' worldhello\n\n'
stderr='DBG file="/tmp/lisle-edit-probe-cqow0utl/buf.txt" save=true buf=" worldhello\\n\\n"\n'
=== ctrl-s then ctrl-q: exited=False status=None
content='hello\n'
stderr=''
```

Source cause in `subprojects/editor/main.lisle`:

```
$ nl -ba subprojects/editor/main.lisle | sed -n '489,495p;644,654p'
   489	fn askQuit(st) =
   490	  pick(st.dirty,
   491	       {st | mode = "confirm", prompt = "save changes? (y/n)", input = "",
   492	             pend = "quit"},
   493	       pick(st.saveOnExit,
   494	            {st | mode = "exiting", msg = "saved (writes at exit)"},
   495	            {st | stopReq = true}))
...
   644	fn exitTask(st) =
   645	  io.seq(io.eprint("DBG file=" + show(st.filename) + " save=" + show(st.saveOnExit)
   646	                   + " buf=" + show(bufferText(st))),
   647	  pick(st.saveOnExit,
   648	       io.bind(io.writeFile(st.filename, bufferText(st), true),
   649	               fn(r) => pick(r.ok,
   650	                             io.pure(0),
   651	                             io.seq(io.eprint("weftline: save failed: "
   652	                                              + r.error),
   653	                                    io.pure(1)))),
   654	       io.pure(0)))
```

The `saveOnExit` branch leaves `stopReq` unset, so the session never stops;
`exitTask` always prints the `DBG` line to stderr. Launcher:

```
$ nl -ba subprojects/editor/bin/weftline
     1	#!/usr/bin/env bash
     2	set -euo pipefail
     3	exec /home/johnny/lang/bin/lisle run "$(cd "$(dirname "$0")" && pwd)/../main.lisle" -- "$@"
$ bwrap --ro-bind / / --tmpfs /home/johnny/lang --chdir /tmp/lisle-fresh /bin/bash -c 'subprojects/editor/bin/weftline --help'; echo $?
subprojects/editor/bin/weftline: line 3: /home/johnny/lang/bin/lisle: No such file or directory
127
```

`subprojects/editor/REPORT.md:5-14` says "Core editing works", "PTY tests
confirm that Backspace and Undo work correctly", and acknowledges the
save-on-exit protocol needs work; line 31 lists `README.md` under Changed
files, but `subprojects/editor/README.md` does not exist.

**E3.6 Benchmarks: batch A passes; batch B fails unmodified on a hardcoded
`/tmp/opencode` path and passes with only the temp prefix changed; the
documented check count does not match.**

```
$ PYTHONDONTWRITEBYTECODE=1 bash benchmarks/check_5a.sh
== batch A: Benchmarks Game tasks in Lisle ==
-- sized runs (lisle vs python reference, exact text diff)
PASS  spectral-norm (100)
PASS  n-body (1000)
PASS  fannkuch-redux (7)
PASS  fasta (1000)
PASS  mandelbrot-p1 (64)
-- mandelbrot P4 file mode (binary, byte compare)
PASS  mandelbrot-p4 (64, binary P4 file identical)
-- default runs (no arguments: documented default N)
PASS  spectral-norm (default args)
PASS  n-body (default args)
PASS  fannkuch-redux (default args)
PASS  fasta (default args)
PASS  mandelbrot-p1 (default args)
== 11 passed, 0 failed ==
(exit 0)
```

`benchmarks/check_5b.sh:12` is
`TMP="$(mktemp -d /tmp/opencode/check5b.XXXXXX)"`. Unmodified on this host:

```
$ PYTHONDONTWRITEBYTECODE=1 bash benchmarks/check_5b.sh
mktemp: failed to create directory via template ‘/tmp/opencode/check5b.XXXXXX’: Permission denied
... (all 10 output diffs fail with /bt.6.l etc. permission errors) ...
FAILURES PRESENT
(exit 1)
```

With only that line's prefix changed (`sed 's|/tmp/opencode/check5b.XXXXXX|/tmp/check5b.XXXXXX|'`, run as a temporary copy, original file untouched):

```
== lisle check (parse + branchless/loopless) ==
check ok: binary-trees.lisle
check ok: k-nucleotide.lisle
check ok: pidigits.lisle
check ok: regex-redux.lisle
check ok: reverse-complement.lisle
== output diffs vs refs/ ==
PASS binary-trees N=6
PASS binary-trees N=10
PASS binary-trees (default)
PASS k-nucleotide
PASS pidigits (default N=20)
PASS pidigits N=1
PASS pidigits N=5
PASS pidigits N=33
PASS regex-redux
PASS reverse-complement
ALL PASS
(exit 0)
```

`README.md:368` and `benchmarks/README.md:29-31` claim "22 checks, all
passing" / "all 22 checks pass"; the observed scripts yield 11 comparison
passes in batch A and 5 `check ok` lines + 10 comparison passes in batch B.
The performance table in `benchmarks/README.md` was not re-measured.
