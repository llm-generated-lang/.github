# BALL seed prompt

> **What this is.** A genericized, self-contained reconstruction of the seed
> prompt that started this project. Reverse-engineered from the repo itself:
> every commit (main and all four submodules) carries a
> `🤖 Generated with Codebuff` trailer; `SUBGOALS.md` preserves the subgoal
> statements; `benchmarks/agents/*.md` preserves the subagent task-report
> contract; the README's Motivation section is the mission statement.
>
> **Genericized** means: written as a reusable instruction to any coding
> agent, not as a claim about the exact historical wording. The BALL-specific
> content stays because it is *needed*: the second clause below — the prompt
> must contain the language necessary to recreate the subprojects — requires
> the full language contract, since bounce, Rill, Packer, and ball-build are
> all written in BALL and can only be written against it. To seed a variant
> project, swap the constraint set and standard library (see
> "Parameterizing" at the end); the structure is what generalizes.
>
> Hand this whole document to an agent as one prompt. It is designed to be
> complete: an agent that follows it should be able to produce the language,
> the reference implementation, and all four subprojects without asking what
> BALL is.

---

## THE PROMPT

You are building **BALL**: a small experimental functional programming
language, a reference implementation of it, and a family of subprojects
written in BALL itself. Work in the order given: language core first, then
reference implementation and tests, then the subprojects one at a time, then
benchmarks, then documentation. Do not skip the tests; every slice ships with
them.

### 1. Mission

BALL is a test bed for assessing large language models (LLMs) in constrained
environments. It has no loops and no branches on purpose: a model cannot copy
the usual control-flow patterns. It must use new skills — bulk list
operations, 1/0 indicators, and gated host effects. The small core makes
those choices easy to inspect and compare. Everything you build must serve
that purpose: the language must be small enough to hold in your head, and
strict enough that the only way to compute is through the allowed patterns.

### 2. The constraint set

The language has exactly these constraints. They are absolute; the subprojects
are written under them and must never work around them.

1. **No loops.** The grammar has no loop form. `for`, `while`, and `loop` are
   reserved words; the parser rejects them with an error that explains what to
   use instead. Repetition comes only from standard-library operations over a
   finite list: `map`, `par_map`, `keep`, `foldl`, `foldr`, `any`, `all`,
   `sort_by`, and `range`.
2. **No branches.** The grammar has no conditional form. `if`, `then`,
   `else`, `match`, `switch`, `true`, `false`, `and`, and `or` are reserved
   words, rejected with explanatory errors. There is no boolean type. A
   comparison or predicate returns a **number**: `1` for yes, `0` for no.
   Combine indicators with arithmetic: AND is `a * b`, OR is `max(a, b)`,
   NOT is `1 - a`, clamp is `min(1, x)`. Selection is the function `choose`.
3. **No recursion.** A `def` cannot see itself and a `let` binding cannot see
   itself; each `def` sees only the `def`s above it. The intended guarantee is
   that the set of calls in a program is fixed and finite (apart from
   resource limits and the `range` safety cap), so a program cannot loop
   forever by calling itself.
4. **Immutable.** Every value is immutable. `put`, `with`, and `++` return
   new values. State changes are new values passed to the next step.
5. **No statements.** `let x = e in body` and `fn(...) => body` are
   expressions. `def` only names a top-level expression. No semicolons.
6. **Effects only at the edge.** Evaluation of the pure core has no side
   effects. Host builtins are the only way to read input, write output, or use
   the terminal, and every host effect is gated with a computed 0/1 flag.

### 3. Language contract

This section is complete. Write all subprojects against it alone.

#### 3.1 Program shape

A BALL file (extension `.rill`) is zero or more top-level forms followed by
one final expression:

```
# comment

?include = [lib.rill, more.rillh]   # top-level include, expands in place
?include_path = [headers, ../lib]   # top-level include search directories
?governor = [limits.rillgov]        # top-level resource governor

def name = expression               # top-level binding, in order
def other = fn(x) => x + name       # sees only defs above it

final_expression                    # evaluated; CLI prints its value
```

- A top-level string prints raw; other values print in BALL syntax (so
  `["a", "b"]` keeps its quotes, and a function prints as `<fn>`).
- `io_set_exit(code)` sets the exit status and suppresses the final printed
  value.
- Reserved words (never valid names): `let in fn include` /
  `if then else for while loop` / `match switch return true false and or`.
  The parser must reject them with errors that teach the alternative, e.g.
  "BALL is branchless: it has no if/then/else expression. Use arithmetic on
  1/0 values or a bulk operation such as keep or map."

#### 3.2 Values and types

Dynamically typed. Six kinds; no booleans, no null, no nil.

| Kind | Example | Notes |
| --- | --- | --- |
| Number | `42`, `3.5`, `-7` | IEEE-754 double; there is only one numeric type |
| String | `"hello\n"` | escapes `\n \t \r \e \" \\`; UTF-8; indexing counts characters |
| List | `[1, 2, 3]` | ordered, immutable |
| Record | `{name: "tea", price: 4}` | fixed field names; read with `value.field` |
| Dict | `empty_dict`, `put("a", 1, d)` | dynamic string or number keys, insertion-ordered |
| Function | `fn(x) => x + 1` | first-class, immutable closure |

Use `0`, `""`, `[]`, or a record field as a default instead of null.

#### 3.3 Operators, lowest to highest precedence

| Operators | Meaning |
| --- | --- |
| `\|>` | pipeline, left-associative; `x \|> f(a)` means `f(a, x)` |
| `== != < <= > >=` | comparisons; return `1` or `0`; do not chain; compare two numbers or two strings |
| `++` | join two strings or two lists |
| `+ -` | add or subtract numbers |
| `* / %` | multiply, divide, remainder; divisor `0` gives `0` |
| unary `-` | negate a number |
| `f(...)`, `x.field` | call and field access |

Division and modulo by zero return `0`: arithmetic never needs a guard.

#### 3.4 Functions and pipelines

- Every function takes one argument. `fn(a, b) => e` is sugar for
  `fn(a) => fn(b) => e`; `f(a, b)` is sugar for `f(a)(b)`.
- Any function can be partially applied: `def inc = add(1)`.
- Functions close over the names in scope where they are written.
- `x |> f(a)` passes `x` as the last argument. Pipelines chain left to right:
  `"the fox" |> split(" ") |> map(upper) |> join("-")`.
- `let name = expr in body` introduces a local name that shadows outer names.

#### 3.5 Selection: `choose(flag, yes, no)`

`choose` is a normal function, not syntax. Rules:

- `flag` must be a finite number; anything else is a runtime error.
- The flag is truncated toward zero. `yes` is selected only when the truncated
  flag equals `1`: `1` and `1.9` select `yes`; `0`, `-1`, and `2` select `no`.
- `yes` and `no` may be any values, of any types.
- **`choose` is eager: both arguments are evaluated before selection.**
  Never put an effectful call only inside one branch. Two sanctioned patterns:
  1. pass the guard flag to the effectful builtin itself:
     `io_write_text(flag, path, text)` — the host does nothing when flag is 0;
  2. defer the effect into a thunk and select the function:
     `at(flag, 0, [fn(ignored) => 0, fn(ignored) => do_the_effect])(1)`.
- Equivalence to document: with 0/1 flag and 0/1 values, `choose` is
  if-then-else, equal to `(flag AND yes) OR (NOT flag AND no)`, i.e.
  `max(flag * yes, (1 - flag) * no)`; in hardware it is a multiplexer.
- "Branchless" means the source has no branch control flow; the host still
  tests the flag inside `choose`. Do not claim conditionality is absent.

#### 3.6 Loopless repetition

| Call | Result |
| --- | --- |
| `range(n)` | `[0, 1, ..., n-1]`; `n <= 0` gives `[]`; at most 10,000,000 items |
| `map(f, xs)` | list of `f(x)` for each `x` |
| `par_map(f, xs)` | like `map`; the C runtime may use threads up to `gov_thread_limit`; the Python reference runs serially; use a pure `f` |
| `keep(pred, xs)` | items where `pred(x)` is not zero |
| `any(pred, xs)` / `all(pred, xs)` | `1`/`0`; always visit every item; `all([])` is `1` |
| `foldl(f, init, xs)` | fold from the left; `f(acc, x)` |
| `foldr(f, init, xs)` | fold from the right; `f(x, acc)` |
| `flatten(xss)` | join a list of lists |
| `sort(xs)` / `sort_by(f, xs)` | ascending; `sort_by` stable with numeric key `f(x)` |

Mandatory idioms:

- **Build output repeatedly** with `range`, `map`, and `join`; compute the
  whole output string first, then print it once.
- **There is no early exit.** A fold always runs to completion over its list.
  To stop working early, keep a flag in the state (`done`, `failed`, `active`)
  and gate later work with it; the iteration count stays fixed by the data.
- **Fixed-count guarded folds** for stack-like draining:
  `foldl(step, st, range(length(st.ops) + 1))` where `step` checks
  `go = (length(st.ops) > 0) * should_pop(...)` and returns `st` unchanged
  when `go` is 0.

#### 3.7 Lists, strings, characters

- `length`, `take`, `drop`, `first`, `last`, `at` treat lists and strings
  alike. String indexing counts Unicode characters (UTF-8 aware in both the
  Python reference and the C runtime).
- `first(default, xs)`, `last(default, xs)`, `at(i, default, xs)`: default
  when empty or out of range; a negative `at` index gives `default`; a
  fractional index truncates toward zero.
- `str(x)` text form; `num(s)` number in `s`, or `0` when not a finite
  number; `chars(s)` one-character strings; `ord(s)` code point of the first
  character of a non-empty string (error on `""`).
- `split(sep, s)`; an empty `sep` splits into characters. `join(sep, xs)`
  joins a list of strings. `upper`, `lower`, `trim`.
- `reverse(xs)`; `++` concatenates.

#### 3.8 Records and dicts

| Call | Result |
| --- | --- |
| `with(patch, record)` | new record with `record`'s fields updated by `patch` |
| `empty_dict` | empty dict (a value, not a function) |
| `put(key, value, d)` | new dict with `key` set |
| `get(key, default, d)` | value, or `default` when absent |
| `has(key, d)` | `1`/`0` |
| `delete(key, d)` | new dict without `key` |
| `items(d)` | list of `{key: ..., value: ...}` records in insertion order |

Dict keys must be strings or numbers. Use a record when field names are
fixed and known; use a dict when keys come from data.

#### 3.9 Numbers

`abs(x)`, `min(a, b)`, `max(a, b)`, `not(x)` (`1` when `x` is `0`, else `0`),
`choose(flag, yes, no)` as in 3.5.

#### 3.10 Host interface (gated effects)

`ball FILE [ARGS...]` passes arguments after `FILE` to the program. These
builtins are effectful and live at the edge of the pure language. Every one
that can act takes a 0/1 flag (or takes no flag and is pure):

| Call | Result |
| --- | --- |
| `args` | list of program argument strings (a value, not a function) |
| `arch` | host CPU name, e.g. `"x86_64"` (a value) |
| `io_read_text(flag, path, default)` | file text, or `default` when unreadable; reads only when `flag` is not `0` |
| `io_write_text(flag, path, text)` | `1` on success, `0` on failure; writes only when flagged |
| `io_exists(path)` | `1`/`0` |
| `io_chmod(flag, path, mode)` | `1`/`0` |
| `io_mkdir(flag, path)` | `1` if directory exists or was created, else `0` |
| `io_read_stdin_text(flag)` | all of stdin as text, or `""` when flagged 0 |
| `io_stdout(flag, text)` / `io_stderr(flag, text)` | write when flagged |
| `io_read_bytes(flag, source)` | list of byte numbers from a file, or `-` (stdin) |
| `io_write_bytes(flag, target, bytes)` | write byte numbers to a file, or `-` (stdout) |
| `io_text_bytes(flag, text)` | UTF-8 byte numbers of `text` when flagged |
| `io_native_runtime(flag)` | bytes of the local native runtime when flagged |
| `io_link_runtime(flag, libs, cxx)` | link a native runtime against C/C++ libraries when flagged |
| `io_native_compile(flag, source)` | compile BALL source to a native executable, return bytes when flagged |
| `io_native_compile_linked(flag, source, libs, cxx)` | same with linked libraries |
| `c_call_num(name, args)` | call a C function with up to 8 numbers, return a number |
| `c_call_int(name, args)` | call a C function with up to 6 numbers/strings/pointer-numbers, return a number |
| `io_set_exit(code)` | set exit status; suppress the final printed value |
| `term_enter(flag)` / `term_leave(flag)` | raw mode + alternate screen |
| `term_size(ignored)` | `[rows, cols]` |
| `term_key(flag)` | wait for and return the next key name (or `resize`) |
| `event_loop(step, state)` | call `step(state)` until its record has `done != 0`, then return `state` |

- **Interactive programs** use `event_loop(step, state)`: each `step` is a
  pure state update plus gated host calls and must return
  `{done: flag, state: next}`. `event_loop` is the one unbounded host
  iteration; the BALL inside it stays loopless and branchless.
- **Reading a file safely:** check `io_exists` first when a missing file must
  differ from an empty one; `io_read_text` returns the default when
  unreadable.
- **Reporting:** compute a message with `choose`, then split it with
  complementary flags: `io_stdout(wrote, msg)` and `io_stderr(1 - wrote, msg)`.

#### 3.11 Governors (resource limits)

A `.rillgov` file holds limit directives:

```
?malloc_limit = 65536   # bytes allowed in use; 0 means unlimited
?thread_limit = 4       # active thread slots; 0 means unlimited
?hardened = 1           # 1 or 0; default 1
```

Attach with `?governor = [file.rillgov]` (resolved like `?include`) or
`--governor FILE` on the command line. The compiler carries governors into
native programs as `# rillgov:` markers; multiple governors combine by taking
the smallest non-zero limit. The compiled-in governor exposes: `gov_malloc(n)`
(charge bytes, `1` or `0` when it would exceed the limit; zero-size charges
as 1; non-negative integer sizes; overflow-checked), `gov_free(n)` (aliases
`gov_release`), `gov_thread_enter(1)` / `gov_thread_leave(1)` (aliases
`gov_thread_acquire`/`gov_thread_release`), and the queries
`gov_malloc_limit(1)`, `gov_malloc_used(1)`, `gov_thread_limit(1)`,
`gov_thread_active(1)`, `gov_hardened(1)`. Zero-argument builtins take one
ignored value, in the style of `term_size(1)`. Hardened checks follow
hardened_malloc practice: validate sizes, normalize zero-size, check budget
arithmetic before charging.

#### 3.12 Includes, headers, native builds

- `?include = [a.rill, b.rillh]` inserts each file's text at that point;
  paths resolve next to the including file first, then in `?include_path`
  entries and CLI `-I DIR` / `--include-path DIR` (repeatable). A missing
  file or an include cycle is a syntax error. Includes work in the Python
  CLI, the C bootstrap, and native builds.
- A `.rillh` file is a BALL header: `def`s that call the numeric C bridge
  `c_call_num(name, args)` (up to 8 numbers) or `c_call_int` (up to 6), plus
  directives `# rillh-link: LIB` and `# rillh-cxx`. `--header FILE.rillh`
  adds the definitions and link directives before the program; source files
  may also use `?include` for headers, which brings their link directives
  into native builds. A helper can translate simple C prototypes
  (`double name(double a, ...);`) into `.rillh`; preprocess macros/includes
  with `cc -E -P` first, or write native headers.
- `--native OUTPUT EXPR` constant-folds an arithmetic expression and writes a
  small static x86-64 Linux ELF64 executable that prints the value with
  direct `write`/`exit` syscalls. `--native OUTPUT FILE.rill` parses the full
  program and emits x86-64 machine code into a new ELF load segment; the
  binary carries no BALL source or bytecode and calls exported runtime
  helpers. Check `arch` and reject non-x86-64 hosts.
- `ball.build` manifests: one target per line,
  `TARGET = SOURCE [bounce options...]`, paths relative to the manifest
  directory, no spaces; targets under `build/` by default; options after the
  source (`--governor`, `--header`, `--link`, `--cxx`, `-I`) pass through to
  the compiler.

#### 3.13 Error model

No `try`, no error values, no exceptions in the language. Invalid operations
are runtime errors with a line and column: adding a string to a number,
calling a number, reading a missing record field, `ord("")`, a non-number
`choose` flag, and so on. For errors you expect, validate with 1/0 flags and
return a result record:

```
def parse_count = fn(text) =>
  let value = num(text) in
  let ok = (length(trim(text)) > 0) * (value >= 0) in
  {ok: ok, value: choose(ok, value, 0),
   error: choose(ok, "", "count must be a non-negative number")}
```

For multi-step work, carry an `error` string in a state record and skip later
steps when it is non-empty (gated, never branched).

### 4. Reference implementation

1. **Python reference** (`ball_lang/` + a `ball` entry point): Python 3.10+,
   no third-party packages. Modules: lexer (reserves loop and branch words),
   parser (AST + recursive descent), values (runtime values, display,
   equality), builtins (core and host), host (arguments, I/O, terminal),
   includes (top-level `?include` expansion), runtime (evaluator and
   operators), cli (argument handling and host lifecycle). The CLI prints the
   final value; a top-level string prints raw.
2. **C bootstrap** (`ballc`, one C11 file plus `banned.h`): implements the
   same core language and standard library without Python. It must include
   `banned.h` after all system headers and never call a function named there
   (no `printf`, `memcpy`, `memset`, `strcpy`, `atoi`, `rand`, `setjmp`, ...).
   Build flags: `-std=c11 -O2 -Wall -Wextra -Werror -pedantic -pthread`. It
   must be able to run BALL programs and bootstrap the compiler and editor
   without Python, and a `-DRILL_NATIVE_RUNTIME` build of the same file is
   the static runtime for native source-file output. The Python reference and
   the C bootstrap must stay in sync for the core language.
3. **The native backend**: direct x86-64 Linux code generation with a small
   exported runtime-helper API (values, closures, calls, binaries, governor
   setup), a link step for existing C/C++ libraries (`--link LIB`, `--cxx`),
   and a self-hosting fixed point: the compiler compiles its own source to
   stage 1, stage 1 to an identical stage 2, and so on.

### 5. Subprojects

Each subproject is a separate repository, linked as a git submodule at
`subprojects/<name>`, written entirely in BALL under the constraint set,
using the host builtins for arguments, files, bytes, and the terminal. Source
files keep the `.rill` extension. Every subproject ships a `ball.build`
manifest, a governor where resource limits matter, and tests run through the
BALL CLI.

#### 5.1 bounce — the in-language compiler (`subprojects/compiler`)

Write a compiler for BALL in BALL itself, so the language can grow past its
host interpreters. First slice: an arithmetic-expression compiler, stack VM,
and native code generator.

- Input: numbers (digits and at most one dot), `+ - * / %`, unary minus,
  parentheses.
- Tokenizer, shunting-yard compiler, and stack VM use `foldl` over finite
  lists. Selection uses `choose`/`at` with a 0/1 flag. The VM's instruction
  ops are `push`, `neg`, `+`, `-`, `*`, `/`, `%` — no call op, so compiled
  arithmetic cannot recurse.
- A command-line entry reads `args`, reads `-` from stdin when requested, and
  prints `bytecode:` lines plus `value: N`; `--code-only` prints only
  instruction lines; invalid expressions print an error to stderr and exit 1.
- `--native OUTPUT EXPR` writes the static constant-folded ELF.
  `--native OUTPUT FILE.rill` compiles the full parsed program to machine
  code (see 3.12), including bounce's own source, giving the self-hosting
  fixed point.
- Include expansion with a work list, cycle detection, and an explicit step
  budget (e.g. `max(5000, lines * 4)` steps, then an "include expansion limit
  reached" error) — folds cannot stop early, so bound the work yourself.
- `.rillgov` governor parsing and `# rillgov:` marker emission; `--header`,
  `--link`, `--cxx`, `-I`; a helper (`rillh.rill`) translating simple C
  prototypes to `.rillh`.
- Not done yet (backlog for follow-up slices): full C header interpretation
  (macros, includes, structs, pointers, non-numeric types); variables, `let`,
  comparisons in compiled output; lists/strings/records/dicts/field access;
  functions/closures/currying/pipelines; serialized bytecode format and
  loader; native backends beyond x86-64 Linux; running bytecode in the C
  bootstrap.

#### 5.2 Rill — the TUI text editor (`subprojects/editor`)

A modeless, full-screen terminal editor for code, config files, and notes.

- Buffer and cursor state are immutable records updated with `with`. The host
  supplies terminal size, key events, and file I/O through gated builtins;
  `event_loop` runs the step function. Each step: pure state update plus gated
  host calls.
- Screen: two-line key bar, editing area, status line, message/prompt line.
  Esc opens centered popup menus (edit, file, search/replace, settings,
  help); Up/Down/Enter move and select, Left/Right for submenus, or press the
  shown letter.
- Features: open/save/save-as/new (Ctrl-S with changed text asks: Y saves and
  prompts, N discards, Esc/^C cancels; Ctrl-N and Ctrl-O need a second press
  before discard); arrows, Home/End, PageUp/PageDown, typing, Enter,
  Backspace, Delete, Tab, optional auto indent; Ctrl-Z undo; Ctrl-X/Ctrl-K
  cut line, Ctrl-C copy, Ctrl-V paste below; Ctrl-F search, Ctrl-R replace
  all, Ctrl-G goto line; settings toggles (tab-to-spaces, auto indent, line
  numbers); syntax highlighting for BALL sources (comments, strings,
  keywords, numbers, operators); Ctrl-L redraw; scrolling in both directions;
  follow terminal resize on the next key.
- Branchless dispatch: select mode handlers by indexing a list of thunks with
  `at`, never by branching. Gate side effects with builtin flags or thunks
  (3.5). Cap any unbounded cache explicitly (e.g. reset the render cache when
  it reaches 256 entries).
- Wide characters: cursor placement and padding must use terminal display
  width (wide and combining characters), not raw character counts.
- Pseudo-terminal tests start the real editor, edit a file, save it, and
  check the result.
- Not done yet: redo and visual selection; multiple buffers, split views,
  file browser; vim-style modes/commands and a config file; BALL-aware
  highlighting everywhere; word wrapping; mouse support.

#### 5.3 Packer — the (de)compressor (`subprojects/compressor`)

A small lossless compressor and decompressor for project files: the RLP1
byte run-length codec and its command line, in BALL.

- Format: header `RLP1` (bytes 82, 76, 80, 49). Literal run: control byte
  `0..127`, then `control + 1` bytes copied as-is. Repeat run: control byte
  `129..255`, then one byte repeated `257 - control` times (2 to 128 bytes).
  Control byte `128` is invalid.
- Compressor: emit a repeat run for three or more equal bytes; flush literal
  runs in chunks of up to 128 bytes. One `foldl` state machine over the input
  bytes; run length capped at 128.
- Decompressor: one `foldl` over `range(length(data))` with a fixed iteration
  count; state carries position and a `done` flag; guard steps with
  `(idx < st.i) * (1 - st.done)` so completed work skips without breaking the
  fold. Reject a bad header, a truncated run, and control byte 128 with a
  result record `{ok, data, error}`.
- CLI: `compress` writes `INPUT.rlp`; `decompress` strips a trailing `.rlp`
  or adds `.out`; `-` means stdin/stdout; refuse to overwrite an existing
  output unless `--force`; every `io_*` call gated by a computed flag; exit
  status via `io_set_exit`.
- Ship a governor (e.g. `?malloc_limit`, `?thread_limit`, `?hardened`).
- Not done yet: format version or checksum; dictionary/LZ77 and Huffman
  coding; streaming for files larger than memory.

#### 5.4 ball-build — the build tool (`subprojects/build`)

The build tool itself, written in BALL: a launcher script at the repo root
starts `subprojects/build/build.rill` through the BALL CLI.

- Parse `ball.build` manifests (3.12): expand includes and governors, create
  output directories (needs `io_mkdir` in both hosts), compile targets
  through bounce, pass through bounce options.
- `--list` lists targets; `--file PATH TARGET` builds from another manifest.
- Fold over lines and args; guard-flag style throughout.
- Ship a governor and a `ball.build` manifest.

### 6. Deliverables and process

1. **Tests** (`tests/`): unit tests for the language (arithmetic,
   comparisons, the no-recursion scope rules, lists/strings/records/dicts,
   builtins, includes, CLI behavior), for the build tool, and for the three
   subprojects (including pseudo-terminal editor tests). Golden output files
   for example programs. A `check.sh` for the C bootstrap with the same
   expectations via `ballc -e`, including `expect_err` cases for every
   reserved word and runtime error.
2. **Examples** (`examples/`): hello world, fizzbuzz (no conditional, no
   loop), word count (dict fold), sales receipt (records, pipelines, 1/0
   indicators). Each example doubles as documentation.
3. **Documentation**: a README with the full language reference (this
   document's sections 2–3, expanded with the host table and design limits),
   and a program-writing guide covering program shape, values, branchless
   and loopless patterns, gated host effects, error records, worked examples,
   running/building/testing, a style checklist, and limits.
4. **SUBGOALS.md**: track each subgoal as Goal / First slice / Not done yet,
   with the shared ground rules (Python and C bootstrap in sync; the language
   keeps its rules; host effects gated with 0/1 flags; C code includes
   `banned.h`).
5. **Benchmarks** (`benchmarks/`): port 10 tasks from The Computer Language
   Benchmarks Game (spectral-norm, n-body, fannkuch-redux, fasta,
   binary-trees, k-nucleotide, mandelbrot, pidigits, regex-redux,
   reverse-complement) to pure BALL with official output formats and
   correctness checks, plus parallel runners and a performance comparison
   against official C/C++ and CPython entries. Dispatch each benchmark as a
   subagent task with this contract:

   > Implement the <task> task from The Computer Language Benchmarks Game in
   > `benchmarks/<task>.rill`, in pure BALL only: no `if`, loops, `match`,
   > recursion, or mutable state. Use the official algorithm and output
   > format. Host I/O only at the edge (`io_stdout`, `io_set_exit`). Verify
   > against the official correctness check and an independent reference. Do
   > not change shared core files or other benchmark task files. Write a
   > report to `benchmarks/agents/<task>.md` with sections Status,
   > Implementation, Test commands, Observed output, Changed files,
   > Blockers — ending with `SUBTASK_COMPLETE`.

6. **Repository layout**: separate repos per subproject under the project
   org, linked as submodules; MIT license; `ball` and `ball-build` as
   executable launchers; `.gitignore` for build outputs.

### 7. Style rules (mandatory)

- Small named helpers instead of deeply nested closures; pipelines for data
  transformation; `let` to name intermediates and indicators.
- Keep flags `0` or `1`; `max` for OR, `*` for AND, `1 - x` for NOT,
  `min(1, x)` to clamp.
- Remember `choose` evaluates both arguments; gate every host effect with a
  flag passed to the builtin (or a selected thunk).
- Build strings and lists with `map`, `keep`, `foldl`, `join`; never try to
  write a loop or recursion.
- Records for fixed schemas, dicts for data-driven keys.
- Validate before dangerous operations; return result records.
- Print output once at the end with `io_stdout`, or let the final expression
  print its value.
- Test pure helpers directly; test CLI behavior with real files and arguments.

Build in slices. After each slice, run the full test suite before moving on.
When a language feature is missing for a subproject, extend the core language
and both hosts together (Python and C), with tests, rather than working
around it in BALL.

---

## Expected follow-up trajectory

The historical project needed these refinements after the seed; a seeder
should expect to be asked for them (or do them proactively):

1. Split subprojects into separate repos as submodules.
2. Unicode correctness: UTF-8 character counting in C string builtins; an
   `ord` builtin; display-width-aware cursor placement for wide/combining
   characters in the editor.
3. A `ball.build` manifest builder, then rewriting the build tool in BALL
   itself; `io_mkdir` in both hosts for output directories.
4. The C bootstrap moved into the compiler repo as `ballc` for Python-free
   bootstrapping.
5. The program-writing guide; editor syntax highlighting; a hello world
   example.
6. Documentation of `choose` semantics: flag truncation, eager evaluation,
   and the boolean-logic/multiplexer equivalence.
7. `ball.build` manifests in every subproject; shared BALL helper headers;
   per-subproject governors; evaluator and editor-rendering optimizations.

## Parameterizing (how this prompt is generic)

To seed a different constrained-language project, keep the structure and swap:

- **The constraint set** (section 2): e.g. replace loopless/branchless with
  no-allocation, no-mutation-only, single-assignment, or a typed subset. The
  rest of the prompt assumes only: reserved-word enforcement with pedagogical
  errors, a finite-list iteration toolkit, indicator arithmetic, a `choose`-
  style eager selector, and gated host effects.
- **The standard library surface** (3.6–3.10): any bulk-operation toolkit can
  stand in; the mandatory idioms (no-break folds, guarded fixed-count folds,
  thunk gating, explicit caps) transfer.
- **The subproject archetypes** (section 5): compiler / editor / compressor /
  build tool are a good demonstration set because between them they exercise
  parsing, state machines, interactive event loops, and self-hosting. Swap
  for: an interpreter, a package manager, a shader, a protocol codec.
- **The evaluation harness** (section 1, 6.5): the benchmark-dispatch
  template with a `SUBTASK_COMPLETE` report contract is what makes the
  project an LLM-assessment test bed rather than just a language.

One honesty note for anyone reusing this: the historical contract's
termination claim ("a program cannot loop forever by calling itself") has a
known hole — self-application (`(fn(f) => f(f)) ...`) parses and diverges in
every engine (Python `RecursionError`, C stack overflow). If you want the
guarantee enforced rather than intended, add to section 2 a clause bounding
call depth in all engines, with a clean runtime error in the style of the
reserved-word errors.
