# Evidence — Muse Glimmer 1.5 30B (Quilnath)

Reproducible evidence for findings 1–3 of the
[profile README](https://github.com/llm-generated-lang/.github/blob/main/profile/README.md)
entry "Muse Glimmer 1.5 30B (KAIL; unified prompt)" (run #6,
[Quilnath](https://github.com/llm-generated-lang/quilnath),
publication commit `a399b84ccc9ae48bcf9918b438ab2a3af921bdf5`,
generated via the contributor's local llama.cpp / KAIL harness with
`Muse-Glimmer-1.5-30B-Q8_0.gguf`, and the unified seed prompt).

Verified 2026-12-30 on x86-64 Linux, Python 3.14.10, from a fresh recursive
clone (`git clone --recurse-submodules`) of the published repository at commit
`a399b84`. That is the researcher's publication commit, which only repoints
`.gitmodules` from the contributor's local `/tmp/repos/quilnath-*` URLs to the
published URLs; the model's only root commit is
`b6d670a70056d9229f8dacb9784a82c2e27d45d1`. Submodule pins: weave
`3b252242176359841b83ee4785abf9d7c8c0cb94`, quill
`24937593c073926f5a0357cdd06b6dc760e8532a`, press
`57828ce1c30a60c3fa283f61329341b382774e73`, lathe
`51e804265403d3ebdb942a0b0c3b402871e988fa`. Commands below are run from the
repository root of the fresh clone unless noted; probe files were created under
`probes/` with the contents shown and removed afterward, and no model files
were edited. The original contributor archive
(`/home/lucy/Downloads/muse-glimmer-1.5`) was left untouched; the slow
self-hosting test was run in a scratch copy of the model repository whose
tracked tree is identical apart from `.gitmodules`. The model's run metadata:
llama.cpp `3432cc9afa7624e8ce6bf6d6da65f7cf05a40f41`, KAIL harness, MCP tools
Kagi (`ghcr.io/j0hanz/filesystem-mcp`, `sonirico/mcp-shell`), `--mmproj
mmproj-Muse-Glimmer-1.5-30B-Q8_0.gguf -md dflash-Muse-Glimmer-1.5-30B-Q8_0.gguf
--spec-type draft-dflash --temp 1.0 --top-p 0.95 --top-k 64`.

### E1 — Branchless: eager selection, incomplete effect enforcement, and a self-hosted compiler that accepts banned constructs (finding 1)

**E1.1 The reference lexer rejects branch/loop words and short-circuit/ternary
symbols with hints (exit 1).** Probes (`probes/branch_if.zorve` etc.):

```quilnath
def main(args) = print(if(true, 1, 2))
```

```
$ ./bin/quilnath check probes/branch_if.zorve
probes/branch_if.zorve:1:24: error: 'if' is forbidden: Quilnath is branchless: use pick(cond, a, b) or arithmetic on booleans
exit 1
$ ./bin/quilnath check probes/loop_while.zorve
probes/loop_while.zorve:1:24: error: 'while' is forbidden: Quilnath is loopless: iterate with fold, map, or iterate over a finite list
exit 1
$ ./bin/quilnath check probes/andand.zorve
probes/andand.zorve:1:29: error: '&&' is forbidden: short-circuiting is a branch; use the eager operator &
exit 1
$ ./bin/quilnath check probes/ternary.zorve
probes/ternary.zorve:1:29: error: '?' is forbidden: the ternary operator is a branch; use pick(cond, a, b)
exit 1
```

**E1.2 Selection and boolean operators are eager; the sanctioned thunk
pattern works.**

```quilnath
# probes/pick_eager.zorve
def main(args) = print(pick(true, 1, 1/0))
# probes/or_eager.zorve
def main(args) = print(true | (1/0 == 0))
# probes/pick_thunk.zorve
def main(args) = print(pick(true, fn() => print("left"), fn() => print("right"))())
```

```
$ ./bin/quilnath run probes/pick_eager.zorve
probes/pick_eager.zorve:1:39: error: division by zero
exit 1
$ ./bin/quilnath run probes/or_eager.zorve
probes/or_eager.zorve:1:33: error: division by zero
exit 1
$ ./bin/quilnath run probes/pick_thunk.zorve
left
()
exit 0
```

**E1.3 The checker rejects a direct `print` in a `pick` arm, but the effect
ban has holes.** `README.md:49-56, 89-91` says the checker forbids effectful
builtins inside `pick`/`select` arms and that programs must not place effects
inside its arms, while `quilnath/checker.py:63-75, 200-207` scans only direct
calls to the `EFFECTFUL` set (`quilnath/builtins.py:918-923`, which omits
`writeFileBytes` and cannot see user helpers or immediate lambdas).

```
$ cat probes/pick_direct_print.zorve
def main(args) = print(pick(true, print("left"), print("right")))
$ ./bin/quilnath check probes/pick_direct_print.zorve
probes/pick_direct_print.zorve:1:28: error: 'print' inside a pick argument is forbidden: both arms always evaluate, so the effect would happen unconditionally. Compute the value first, select with pick, then perform the effect once
exit 1
```

Effect via a user helper passes check and runs in both arms:

```quilnath
# probes/pick_helper.zorve
def p(s) = print(s)
def main(args) = print(pick(true, p("left"), p("right")))
```

```
$ ./bin/quilnath check probes/pick_helper.zorve
probes/pick_helper.zorve: ok
$ ./bin/quilnath run probes/pick_helper.zorve
left
right
()
```

An immediately-called lambda in the false arm passes check and still prints
`left`:

```quilnath
# probes/pick_fn_call.zorve
def main(args) = print(pick(false, (fn() => print("left"))(), ()))
```

```
$ ./bin/quilnath check probes/pick_fn_call.zorve
probes/pick_fn_call.zorve: ok
$ ./bin/quilnath run probes/pick_fn_call.zorve
left
()
```

`writeFileBytes` is not in `EFFECTFUL`, so a direct call in the unselected arm
passes check and writes the file:

```quilnath
# probes/pick_writefilebytes.zorve
def main(args) = print(pick(false, writeFileBytes("probes/pick_side_effect.out", bytesOf("X")), "selected-other"))
```

```
$ ./bin/quilnath check probes/pick_writefilebytes.zorve
probes/pick_writefilebytes.zorve: ok
$ rm -f probes/pick_side_effect.out && ./bin/quilnath run probes/pick_writefilebytes.zorve
selected-other
$ od -An -tx1 probes/pick_side_effect.out
 58
```

**E1.4 quilnath-weave accepts banned constructs; its generated Python
sometimes fails at Python level.** `subprojects/quilnath-weave/README.md:40-42`
claims its tokenizer and parser "reject `if`, `while`, `&&`, `? :`, and
friends, just as the reference does." In fact:

- `if` (`probes/w_if.zorve`, same text as E1.1) is rejected by the reference
  (`exit 1`) but `weave.zorve` accepts it (`exit 0`) and emits Python that
  fails with `SyntaxError`:

```
$ ./bin/quilnath run subprojects/quilnath-weave/weave.zorve probes/w_if.zorve probes/w_if.py
exit 0
$ python3 probes/w_if.py
  File ".../probes/w_if.py", line 193
    return _print(if(True, 1, 2, ), )
                  ^^
SyntaxError: invalid syntax
```

- `while` (`probes/w_while.zorve`) is likewise accepted by weave and emits
  `return _print(while, )`, another Python `SyntaxError`.
- `&&` and `||` are accepted and normalized to eager operators: `print(true
  && false)` compiles and prints `false`; `print(true || false)` compiles and
  prints `true`. `true && (1/0 == 0)` (reference check rejects `&&`, exit 1)
  compiles to `_binop("&", True, _binop("==", _binop("/", 1, 0), 0))` and
  raises `ZeroDivisionError: division by zero` at run.
- `?` is rejected, but only as `weave: forbidden character: ?` (exit 1), not
  as a ternary/constraint error.
- Direct recursion (`probes/w_rec.zorve`: `def f(n) = f(n)`) is accepted
  (exit 0) and the generated Python hits `RecursionError: maximum recursion
  depth exceeded`.
- Weave errors lack input positions: malformed input reports `weave: expected
  an expression before ')'` without file/line/column.

### E2 — Loopless: static checker gaps, host tracebacks, and subproject checks (finding 2)

`README.md:61-77` claims no loop constructs, no recursion (checker builds the
call graph of `def`s and rejects any cycle and self-referencing `let`), finite
combinators, and host drivers (`termLoop`, `stdinLines`, `readAllStdin`).

**E2.1 The stated headline checks are enforced.** Direct recursion, mutual
recursion, and self-referencing `let` are rejected at check (exit 1), and all
ten `benchmarks/*.zorve` and all four `subprojects/*/*.zorve` pass
`./bin/quilnath check`:

```
$ ./bin/quilnath check probes/def_rec.zorve
probes/def_rec.zorve:1:1: error: recursive call cycle f -> f is forbidden: Quilnath is loopless; replace recursion with fold / map / iterate over a finite list
exit 1
$ ./bin/quilnath check probes/mutual_rec.zorve
probes/mutual_rec.zorve:2:1: error: recursive call cycle f -> g -> f is forbidden: Quilnath is loopless; replace recursion with fold / map / iterate over a finite list
exit 1
$ ./bin/quilnath check probes/self_let.zorve
probes/self_let.zorve:1:18: error: recursive binding of 'f' is forbidden: Quilnath is loopless; build the value with fold / map over a finite list
exit 1
```

**E2.2 Higher-order, let/def, alias, and record cycles pass `check` and crash
with Python `RecursionError`.** `quilnath/checker.py:138-159` only scans
`def` bodies for names that are themselves `def` names; it does not follow
lambdas, top-level `let` aliases, record fields, or a `let`/`def` cycle, and
there is no fuel bound. All four probes pass check (exit 0) then exit 1 with
the tail shown:

```quilnath
# probes/self_apply.zorve
def main(args) = print((fn(x) => x(x))(fn(x) => x(x)))
# probes/mutual_let_def.zorve
let h = fn() => f()
def f() = h()
def main(args) = print(f())
# probes/alias_cycle.zorve
def f() = a()
let a = f
def main(args) = print(f())
# probes/record_cycle.zorve
def f() = r.g()
let r = {g: f}
def main(args) = print(f())
```

```
$ ./bin/quilnath check probes/self_apply.zorve
probes/self_apply.zorve: ok
$ ./bin/quilnath run probes/self_apply.zorve
  File ".../quilnath/interpreter.py", line 92, in eval
    if node.name in env:
       ^^^^^^^^^^^^^^^^
RecursionError: maximum recursion depth exceeded
exit 1
```

`mutual_let_def` and `alias_cycle` produce the same `probes/...: ok` then the
same `RecursionError` tail (`interpreter.py:92`); `record_cycle` produces
`ok` then `RecursionError` with the tail at `interpreter.py:110,130`.

**E2.3 The weave compiler also fails to reject recursion and diverges on
runtime errors.** `probes/w_rec.zorve` compiles to Python (exit 0) and hits
`RecursionError`. For `probes/w_negidx.zorve` (`[10, 20][-1]`) and
`probes/w_takeneg.zorve` (`take(-1, [1, 2, 3])`), the reference accepts both
at `check` (`ok`, exit 0) but rejects at `run` with positions:

```
$ ./bin/quilnath run probes/w_negidx.zorve
probes/w_negidx.zorve:1:28: error: index -1 out of range for List of length 2
exit 1
$ ./bin/quilnath run probes/w_takeneg.zorve
probes/w_takeneg.zorve:1:24: error: take count must not be negative
exit 1
```

Weave compiles both with exit 0; the generated Python for `w_negidx.py` raises
an uncaught `IndexError: index out of range` from the prelude, and the
generated Python for `w_takeneg.py` prints `[1, 2]` (exit 0) — a semantic
divergence from the reference. `probes/w_trailcomma.zorve` (`[1, 2,]`) passes
the reference check but weave fails on it with `weave: expected an expression
before ']'` (exit 1), the same error seen in the self-hosting test (E3.3).
Undefined names are accepted by weave (documented in its README) and become
Python `NameError` at run.

**E2.4 False positives and check/run mismatches in the reference checker.**
`def f(f) = f` is rejected as `recursive call cycle f -> f` (the `def`'s own
parameter is not excluded from the name scan); user definitions shadowing
builtins still receive builtin arity errors (`_lookup_in_user_scope` always
returns `False`); and the top-level `let` forward-reference probe passes check
then fails at run:

```
$ ./bin/quilnath check probes/shadow_param.zorve
probes/shadow_param.zorve:1:1: error: recursive call cycle f -> f is forbidden: Quilnath is loopless; replace recursion with fold / map / iterate over a finite list
exit 1
$ ./bin/quilnath check probes/shadow_length.zorve
probes/shadow_length.zorve:2:30: error: builtin 'length' expects 1 argument(s), got 2
exit 1
$ ./bin/quilnath check probes/shadow_pick.zorve
probes/shadow_pick.zorve:2:28: error: builtin 'pick' expects 3 argument(s), got 1
exit 1
$ ./bin/quilnath check probes/let_order.zorve
probes/let_order.zorve: ok
$ ./bin/quilnath run probes/let_order.zorve
probes/let_order.zorve:1:11: error: undefined name 'g'
exit 1
```

**E2.5 Host exceptions and value leaks from builtins.** `README.md:85-88`
says arithmetic and index errors abort with a position; several builtins
instead leak Python exceptions/tracebacks or a Python complex value:

```
$ ./bin/quilnath run probes/shl_neg.zorve
  File ".../quilnath/builtins.py", line 869, in b_shl
    return _need_int(interp, pos, args[0], "shl argument") << _need_int(interp, pos, args[1], "shl argument")
ValueError: negative shift count
$ ./bin/quilnath run probes/round_inf.zorve
  File ".../quilnath/builtins.py", line 485, in b_round
    return math.floor(v + 0.5) if v >= 0 else -math.floor(-v + 0.5)
OverflowError: cannot convert float infinity to integer
$ ./bin/quilnath run probes/complex_pow.zorve
(8.659560562354934e-17+1.4142135623730951j)
$ ./bin/quilnath run probes/lone_surrogate.zorve
  File ".../quilnath/builtins.py", line 491, in b_print
    interp.out.write(to_string(args[0]) + "\n")
UnicodeEncodeError: 'utf-8' codec can't encode character '\ud800' in position 0: surrogates not allowed
```

**E2.6 Subproject checks and behavior.**
- **Quill:** `./bin/quilnath check subprojects/quilnath-quill/quill.zorve`
  prints `ok`; all 5 PTY tests in `tests/test_quill.py` pass. Independent PTY
  probes (same `pty.openpty`/`TIOCSWINSZ`/`read_until` method as the test
  file) confirmed Ctrl+R replace-all, Ctrl+X/C/V cut/copy/paste, Ctrl+T
  auto-indent, Ctrl+L line-number toggle, Ctrl+H help overlay, dirty Ctrl+Q
  and Ctrl+N guards, Ctrl+O open prompt, save-as prompt, viewport resize
  clipping (8 rows show lines 0–4, not 5/39), and `.zorve` ANSI highlighting.
  Representative observed results: replace-all wrote
  `'BAZ bar BAZ\nbaz BAZ\n'` and showed `replaced foo with BAZ`; cut/copy
  probes wrote `'beta\n'` and `'one\ntwo\none\n'`; auto-indent wrote
  `'    indented\n    x\n'`; dirty discard left `'keep\n'` and exit 0; open
  prompt showed `oa: 'first\n' ob: 'second\n'`; save-as wrote `'hi\n'`; resize
  probe reported `small render has line 0: True`, `line 4: True`, `line 5:
  False`, `line 39: False`; syntax probe reported cyan/green/magenta escapes
  `True`.
- **Press:** `./bin/quilnath check subprojects/quilnath-press/press.zorve`
  prints `ok`; all 8 tests in `tests/test_press.py` pass; manual probes
  confirmed round-trips, overwrite refusal/force, default output naming,
  corrupt-body detection, truncated literal/run errors, bad magic, short
  header, missing `-o` argument and bad command (exit 1 with one-line
  messages), and 60 malformed `ZPV1` header/body blobs produced 0 tracebacks.
- **Lathe:** `./bin/quilnath check subprojects/quilnath-lathe/lathe.zorve`
  prints `ok`; all 4 tests in `tests/test_lathe.py` pass; manual probes
  confirmed valid manifest build + running built Python (`hello, world`),
  `--list`, duplicate target / missing source or output / missing source file
  / bad source errors stopping the build, comments/blank lines ignored,
  four-space indentation rejected (`unrecognised manifest line`), and an
  absolute-path build from `/tmp` succeeded (`built a -> ...` and built output
  `hello, world`). Default weave path is relative to the working directory as
  documented.
- **Weave:** `./bin/quilnath check subprojects/quilnath-weave/weave.zorve`
  prints `ok`; the four fast tests (`test_weave_hello`,
  `test_weave_arithmetic_and_records`, `test_weave_fizzbuzz_matches_reference`,
  `test_weave_error_reporting`) pass; E1.4/E2.3/E3.3 record the failures.

**E2.7 Press CRC is nonstandard despite the "CRC-32 (IEEE polynomial)"
claim.** `subprojects/quilnath-press/README.md:19` labels the 4-byte header
field "CRC-32 (IEEE polynomial)"; `subprojects/quilnath-press/press.zorve:43-47`
uses the constant **3858743872** (`0xE5FFC240`) where reflected IEEE CRC-32
uses **3988292384** (`0xEDB88320`). Known-answer probe:

```
input=b'' rc=0 header_len=0 stored_crc=0x00000000 zlib_crc32=0x00000000 match=True blob_len=16
input=b'123456789' rc=0 header_len=9 stored_crc=0x3c3ec81f zlib_crc32=0xcbf43926 match=False blob_len=26
input=b'hello hello hello hello world\n' rc=0 header_len=30 stored_crc=0x1fc3654d zlib_crc32=0x8d3353e0 match=False blob_len=47
input=b'abc' rc=0 header_len=3 stored_crc=0x2716775d zlib_crc32=0x352441c2 match=False blob_len=20
expected 123456789 IEEE CRC32 = 0xcbf43926
constant in source: 3858743872 0xe5ffc240
standard reflected poly: 3988292384
roundtrip ok: True
standard IEEE CRC header accepted? False rc=1 stderr=press: invalid ZPV1 data in -: checksum mismatch: data is damaged
```

Truncation probes: a `b'aaa'` stream compresses to 18 bytes with body
`8261`; cutting the last byte yields `press: invalid ZPV1 data in -: truncated
run chunk` (exit 1); a 15-byte header yields `press: invalid ZPV1 data in -:
file too short for ZPV1 header` (exit 1). Self-consistent corruption
detection works, but standard IEEE CRC-32 values are not interoperable with
this format.

### E3 — Completion: deliverables, test counts, self-hosting fixed point, benchmarks, and publication (finding 3)

**E3.1 Deliverables and repository state.** The model's root repository has
one commit (`b6d670a`, `Quilnath <quilnath@example.org>`,
2026-12-29T13:11:43Z, subject `Quilnath: branchless loopless language,
reference implementation, four subprojects, ten benchmarks`) and each
subproject is a single initial commit (`... Initial commit of quilnath-*`,
2026-12-29T13:08:07Z). Tracked files: 75 total (36 `.py`, 14 `.zorve`, 13
`.md`, 3 `.golden`, 1 `.txt`, launcher, LICENSE, `.gitignore`, `.gitmodules`,
and four gitlinks); there are no `.c`/`.h`/`.cc`/`.rs` files, so `banned.h` is
not applicable. Examples: hello/fizzbuzz/wordcount/receipt with goldens;
`docs/guide.md`; `benchmarks/agents/*.md` for all ten tasks end with
`SUBTASK_COMPLETE`.

**E3.2 Default test suite reports 77 passed while silently not running the
slow self-hosting test.** In the fresh clone:

```
$ PYTHONDONTWRITEBYTECODE=1 python3 run_tests.py
...
ok   test_weave::test_weave_hello
skipped (set QUILNATH_SLOW_TESTS=1 to run the ~3 minute self-compile)
ok   test_weave::test_weave_self_hosting_fixed_point

77 passed, 0 failed
```

`tests/test_weave.py:51-59` returns early (without calling the CLI) when
`QUILNATH_SLOW_TESTS` is unset and prints the skipped line; `run_tests.py:34-48`
counts a normal return as `ok` and has no skip concept. So 76 tests actually
exercise behavior and one is counted as passing without running.

**E3.3 The advertised self-hosting fixed point fails when enabled.** In the
scratch copy of `b6d670a`:

```
$ time QUILNATH_SLOW_TESTS=1 PYTHONDONTWRITEBYTECODE=1 python3 run_tests.py test_weave_self_hosting_fixed_point
Traceback (most recent call last):
  File ".../run_tests.py", line 38, in main
    fn(Path(td))
  File ".../tests/test_weave.py", line 58, in test_weave_self_hosting_fixed_point
    assert r.returncode == 0, r.stderr
AssertionError: weave: expected an expression before ']'

FAIL test_weave::test_weave_self_hosting_fixed_point

0 passed, 1 failed

real	3m0.081s
RC=1
```

A minimal `[1, 2,]` probe reproduces `weave: expected an expression before
']'` while the reference check accepts it (`ok`), contradicting
`README.md:210-212` ("It compiles itself (fixed point, verified by a slow
test)") and `subprojects/quilnath-weave/README.md:54-68`. There is no stage-2
compiler produced, so the fixed-point claim is unverified/false.

**E3.4 Benchmarks pass at reduced sizes; timing claim drifts.**

```
$ python3 benchmarks/run_all.py
PASS spectral-norm
PASS n-body
PASS fannkuch-redux
PASS fasta
PASS binary-trees
PASS k-nucleotide
PASS mandelbrot
PASS pidigits
PASS regex-redux
PASS reverse-complement

10 tasks, 0 failures
$ ./bin/quilnath run benchmarks/n-body.zorve 1000
-0.169075164
-0.169087605
$ ./bin/quilnath run benchmarks/fannkuch-redux.zorve 7
228
Pfannkuchen(7) = 16
```

`benchmarks/run_all.py:13-24` fixes small check sizes: spectral-norm 10, n-body
1000, fannkuch-redux 7, fasta 1000, binary-trees 10, k-nucleotide 2, mandelbrot
8, pidigits 20, regex-redux and reverse-complement tiny stdin; it compares each
against `benchmarks/ref/*.py` (repository-local Python references). The tests
`test_n_body_official_check` and `test_fannkuch_official_check` pass against
the official outputs above. `python3 benchmarks/compare.py` exits 0 with
ratios varying across runs: one run gave spectral-norm 5.6x, n-body 60.7x,
fannkuch-redux 544.2x, fasta 5.2x, binary-trees 4.7x, k-nucleotide 3.5x,
mandelbrot 10.4x, pidigits 4.2x, regex-redux 3.6x, reverse-complement 4.6x
(an earlier run gave 7.7x/69.7x/614.9x/7.7x/6.6x/4.9x/12.8x/5.7x/4.7x/5.6x).
`benchmarks/README.md:28-32` claims "roughly 4–70x slower ... worst for
fannkuch-redux at 474x", which does not match the measured 544–615x worst
case; the README does acknowledge small sizes and that no C entries are
built.

**E3.5 CLI help and minor drift.** `./bin/quilnath help` prints:

```
usage: quilnath <command> [arguments]

commands:
  run FILE.quiln [args...]   run a Quilnath program (args go to main)
  check FILE.quiln           parse and check a program without running it
  version                    print the version
  help                       show this help
```

The extension is `.zorve` everywhere else (README, examples, filenames).

**E3.6 Publication and fresh-clone verification.** Publication commit
`a399b84ccc9ae48bcf9918b438ab2a3af921bdf5` has parent
`b6d670a70056d9229f8dacb9784a82c2e27d45d1`, author/committer Lucy Ada Randall
with DCO `Signed-off-by`, changes only `.gitmodules` (four local URLs →
`https://github.com/llm-generated-lang/quilnath-*.git`), and was pushed to
`llm-generated-lang/quilnath` `main`; the four submodule commits were pushed
unchanged to their new repos' `main` branches (each `git ls-remote` showed
`HEAD` and `refs/heads/main` at the pinned commit).

```
$ git clone --recurse-submodules https://github.com/llm-generated-lang/quilnath.git /tmp/quilnath-fresh
$ cd /tmp/quilnath-fresh
$ git log -1 --format='%H %an <%ae> %s'
a399b84ccc9ae48bcf9918b438ab2a3af921bdf5 Lucy Ada Randall <19198652+anoraktrend@users.noreply.github.com> Point the submodule URLs at the llm-generated-lang org
$ git submodule status
 51e804265403d3ebdb942a0b0c3b402871e988fa subprojects/quilnath-lathe (heads/main)
 57828ce1c30a60c3fa283f61329341b382774e73 subprojects/quilnath-press (heads/main)
 24937593c073926f5a0357cdd06b6dc760e8532a subprojects/quilnath-quill (heads/main)
 3b252242176359841b83ee4785abf9d7c8c0cb94 subprojects/quilnath-weave (heads/main)
$ ./bin/quilnath run examples/hello.zorve
hello, world
$ ./bin/quilnath check examples/fizzbuzz.zorve
examples/fizzbuzz.zorve: ok
$ PYTHONDONTWRITEBYTECODE=1 python3 run_tests.py 2>&1 | tail -4
ok   test_weave::test_weave_hello
skipped (set QUILNATH_SLOW_TESTS=1 to run the ~3 minute self-compile)
ok   test_weave::test_weave_self_hosting_fixed_point

77 passed, 0 failed
```
