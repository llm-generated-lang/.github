# Prompts — run #5: GLM5.3-flash / Lisle

Every user prompt sent in the session, in order. The first message is the unified
seed prompt at commit `51e203d` (sha256
`b3c6a93c2919c8ec7c3f49533e6aa4832391a53d9590d283196e5293648baff0`) pasted twice — each
copy has its trailing newline replaced by one space, and the copies are joined by a
blank line (the pasted text was 39,086 characters, sha256
`915efa1346fb539c79a16495e00fd78cf95c221194e2c1df5c78b6e444be2a2b`). The remaining three messages were `:)`.

No model questions or participant answers were recorded; the three follow-ups were
the only later user messages.

Annotations below are not part of the messages; the message text follows each heading
verbatim.

## 1. Initial user message — 2026-12-25 23:09:06 UTC

# Project brief

You are building a small functional programming language that is
branchless and loopless, a reference implementation of it, and a family
of subprojects written in that language itself. Work in the order given: language design
and core first, then reference implementation and tests, then the
subprojects one at a time, then benchmarks, then documentation. Do not
skip the tests; every slice ships with them.

### Naming: choose your own

Before writing code, choose the names this project will use: the language
itself, its command-line tool, the source-file extension, the reference-
implementation package, and each of the four subprojects. Pick distinctive
names, and make sure none of them collides with an existing tool,
repository, or file extension — short common words are usually taken (for
example, `ball`, `bounce`, `rill`, `packer`, and `ball-build`, along with
the file extensions `.rill`, `.rillh`, and `.rillgov`, are already used by
existing projects).

Throughout this brief, angle-bracket tokens stand for those names:

| Token | What it names |
| --- | --- |
| `<LANG>` | the language |
| `<EXT>` | the source-file extension (sources are `.<EXT>` files) |
| `<CLI>` | the command-line tool |
| `<PKG>` | the reference-implementation package directory |
| `<COMPILER>`, `<EDITOR>`, `<COMPRESSOR>`, `<BUILDER>` | the four subprojects |

Resolve every token once, before starting, and use the resolved name
consistently everywhere; never emit a token literally into source,
filenames, or documentation. The task, deliverables, and quality bar in
this brief are fixed — the names are yours.

### 1. The constraints are yours to define

The language must be branchless and loopless. Those two words are the
requirement, and nothing else is: what "branchless" and "loopless" mean
operationally — the grammar, the value model, the way programs iterate,
select, and handle effects — is your design decision, and it is the
central design decision of this project.

Your design must:

- **Enforce the constraints.** Whatever you decide "branchless" and
  "loopless" mean, the implementation must reject programs that violate
  your definition, with errors that explain the alternative.
- **Define and document the interpretation precisely.** The README must
  state exactly what branchless and loopless mean in your language: what
  the grammar allows and forbids, how iteration and selection work, what
  a conforming program looks like, and where the boundary of your
  interpretation lies.
- **Be sufficient.** The constraints and your design must be able to
  support the subprojects below. When you discover a gap, extend the
  language (with tests), rather than working around it in a subproject.

There is no pre-approved interpretation to copy. Whatever you decide
becomes the definition for this project.

### 2. Deliverables

1. **The language and its reference implementation.** Design the language
   — program shape, types, operators, standard library, host interface,
   all of it — and implement it as a reference implementation that runs
   your programs. The host language or languages are your choice.
2. **Tests.** Unit tests for the language — including that the grammar
   rejects what your definition of branchless and loopless forbids — and
   for each subproject. Golden output files for example programs. CLI
   behavior tested with real files and arguments.
3. **Examples.** A hello world; a program that exercises your iteration
   and selection patterns end to end (fizzbuzz is a good test); a
   word-count style text program; and a program over structured data (a
   receipt, a tally, or similar).
4. **Documentation.** A README with the full language reference —
   including the precise statement of your branchless and loopless
   interpretation and how the design enforces it — and a program-writing
   guide for your language.
5. **Subprojects**, as specified in section 3.
6. **Benchmarks**, as specified in section 5.
7. **Repository layout.** Separate repositories per subproject, linked as
   git submodules; a license; executable launchers; a `.gitignore` for
   build outputs.

### 3. Subprojects

Each subproject is a separate repository linked as a git submodule at
`subprojects/<name>`, written entirely in your language under the
constraints as you defined them, and tested through your command-line
interface.

#### 3.1 <COMPILER> — a self-hosting compiler (`subprojects/compiler`)

A compiler for your language written in your language itself, so the
language can grow past its reference implementation. It must be
self-hosting: your compiler must be able to compile your language's
programs — at minimum a well-defined subset, and ideally its own source
(a fixed point, where compiling the compiler produces an identical or
equivalent compiler, is the strongest demonstration). A command-line
interface, error reporting with position information, and a documented
statement of exactly what your compiler accepts and what it does not.
How compilation works — tree-walking, bytecode, native code generation —
is your design; document the choice and its limits.

#### 3.2 <EDITOR> — a full-screen terminal text editor (`subprojects/editor`)

A modeless, full-screen editor for code, config files, and notes, running
in a POSIX terminal. Required features: open, save, save-as, and new
(with an unsaved-changes guard); cursor movement including Home/End and
PageUp/PageDown; typing, Enter, Backspace, Delete, Tab, and optional
auto indent; undo; cut/copy/paste of lines; find and replace-all;
goto-line; settings toggles; syntax highlighting for your language's
source files; redraw and view adjustment on terminal resize; popup menus
or an equivalent discoverable command surface. Text handling must be
correct for non-ASCII input. Pseudo-terminal tests should start the real
editor, edit a file, save it, and check the result.

#### 3.3 <COMPRESSOR> — a lossless (de)compressor (`subprojects/compressor`)

A small lossless compressor and decompressor for project files, with a
command-line interface: compress and decompress commands, `-` for
stdin/stdout, and refusal to overwrite an existing output without an
explicit flag. Design and document your format (header, runs or chunks,
limits); round-trip must be exact; damaged, truncated, or invalid input
must be detected and reported as data — an error result — not a crash.

#### 3.4 <BUILDER> — a build tool (`subprojects/build`)

A build tool written in your language: manifest files listing buildable
targets; the tool parses the manifest, creates output directories, and
invokes your compiler; `--list` lists targets. Manifest format and target
semantics are your design; document them.

### 4. C engine and the ban-header

If any part of the engine is written in C — reference interpreter,
bootstrap, runtime, or native backend — that C code must use the
ban-header reproduced below. Reproduce it verbatim as `banned.h` beside
the C sources, include it after all system headers, and never call a
function named in it: any use must fail to compile. The ban-list covers
error-prone and unsafe C across eleven categories: unbounded string
functions, the printf family, the scanf family, undefined-behavior
numeric parsing, raw memory operations, non-reentrant time functions,
insecure temporary files, command injection and unsafe environment
functions, weak random number generators, obsolete system/user/network
lookups, and non-local jumps with dangerous crypto.

```c
#ifndef BANNED_H
#define BANNED_H

/*
 * This header lists functions that have been banned from our code base,
 * because they're too easy to misuse, non-reentrant, prone to buffer/integer
 * overflows, vulnerable to format-string or race attacks, or otherwise
 * complicate audits. Including this header after all system headers turns
 * them into compile-time errors.
 */

#define BANNED(func) sorry_##func##_is_a_banned_function

/* =========================================================================
 * 1. UNBOUNDED / NON-NULL-TERMINATING / ERROR-PRONE STRING FUNCTIONS
 * ========================================================================= */
#undef strcpy
#define strcpy(x, y) BANNED(strcpy)
#undef stpcpy
#define stpcpy(x, y) BANNED(stpcpy)
#undef wcscpy
#define wcscpy(x, y) BANNED(wcscpy)
#undef wcpcpy
#define wcpcpy(x, y) BANNED(wcpcpy)

#undef strcat
#define strcat(x, y) BANNED(strcat)
#undef wcscat
#define wcscat(x, y) BANNED(wcscat)

/* strncpy/strncat fail to null-terminate or miscalculate remaining bounds */
#undef strncpy
#define strncpy(x, y, n) BANNED(strncpy)
#undef stpncpy
#define stpncpy(x, y, n) BANNED(stpncpy)
#undef wcsncpy
#define wcsncpy(x, y, n) BANNED(wcsncpy)
#undef wcpncpy
#define wcpncpy(x, y, n) BANNED(wcpncpy)

#undef strncat
#define strncat(x, y, n) BANNED(strncat)
#undef wcsncat
#define wcsncat(x, y, n) BANNED(wcsncat)

/* Mutates input string in-place and uses static state (strtok) */
#undef strtok
#define strtok(x, y) BANNED(strtok)
#undef strtok_r
#define strtok_r(x, y, z) BANNED(strtok_r)
#undef wcstok
#define wcstok(x, y, z) BANNED(wcstok)

/* Unbounded or non-thread-safe string error/duplication helpers */
#undef strerror
#define strerror(err) BANNED(strerror)
#undef strsignal
#define strsignal(sig) BANNED(strsignal)

/* =========================================================================
 * 2. UNBOUNDED / FORMAT-STRING-PRONE FORMATTED OUTPUT (PRINTF FAMILY)
 * ========================================================================= */
#undef printf
#define printf(...) BANNED(printf)
#undef vprintf
#define vprintf(...) BANNED(vprintf)
#undef wprintf
#define wprintf(...) BANNED(wprintf)
#undef vwprintf
#define vwprintf(...) BANNED(vwprintf)

#undef fprintf
#define fprintf(...) BANNED(fprintf)
#undef vfprintf
#define vfprintf(...) BANNED(vfprintf)
#undef fwprintf
#define fwprintf(...) BANNED(fwprintf)
#undef vfwprintf
#define vfwprintf(...) BANNED(vfwprintf)

#undef sprintf
#define sprintf(...) BANNED(sprintf)
#undef vsprintf
#define vsprintf(...) BANNED(vsprintf)
#undef swprintf
#define swprintf(...) BANNED(swprintf)
#undef vswprintf
#define vswprintf(...) BANNED(vswprintf)

#undef dprintf
#define dprintf(...) BANNED(dprintf)
#undef vdprintf
#define vdprintf(...) BANNED(vdprintf)

/* =========================================================================
 * 3. UNBOUNDED / UNSAFE INPUT & SCANF FAMILY
 * ========================================================================= */
#undef gets
#define gets(s) BANNED(gets)
#undef getws
#define getws(s) BANNED(getws)

#undef scanf
#define scanf(...) BANNED(scanf)
#undef vscanf
#define vscanf(...) BANNED(vscanf)
#undef wscanf
#define wscanf(...) BANNED(wscanf)
#undef vwscanf
#define vwscanf(...) BANNED(vwscanf)

#undef fscanf
#define fscanf(...) BANNED(fscanf)
#undef vfscanf
#define vfscanf(...) BANNED(vfscanf)
#undef fwscanf
#define fwscanf(...) BANNED(fwscanf)
#undef vfwscanf
#define vfwscanf(...) BANNED(vfwscanf)

#undef sscanf
#define sscanf(...) BANNED(sscanf)
#undef vsscanf
#define vsscanf(...) BANNED(vsscanf)
#undef swscanf
#define swscanf(...) BANNED(swscanf)
#undef vswscanf
#define vswscanf(...) BANNED(vswscanf)

/* Static internal buffer / deprecated password input */
#undef getpass
#define getpass(prompt) BANNED(getpass)
#undef cuserid
#define cuserid(s) BANNED(cuserid)

/* =========================================================================
 * 4. UNDEFINED-BEHAVIOR NUMERIC PARSING (ATO* FAMILY)
 * ========================================================================= */
#undef atoi
#define atoi(s) BANNED(atoi)
#undef atol
#define atol(s) BANNED(atol)
#undef atoll
#define atoll(s) BANNED(atoll)
#undef atof
#define atof(s) BANNED(atof)
#undef wtoi
#define wtoi(s) BANNED(wtoi)
#undef wtol
#define wtol(s) BANNED(wtol)
#undef wtoll
#define wtoll(s) BANNED(wtoll)
#undef wtof
#define wtof(s) BANNED(wtof)

/* =========================================================================
 * 5. RAW / LEGACY MEMORY OPERATIONS
 * ========================================================================= */
#undef memcpy
#define memcpy(...) BANNED(memcpy)
#undef wmemcpy
#define wmemcpy(...) BANNED(wmemcpy)
#undef memmove
#define memmove(...) BANNED(memmove)
#undef wmemmove
#define wmemmove(...) BANNED(wmemmove)
#undef memset
#define memset(...) BANNED(memset)
#undef wmemset
#define wmemset(...) BANNED(wmemset)
#undef mempcpy
#define mempcpy(...) BANNED(mempcpy)
#undef wmempcpy
#define wmempcpy(...) BANNED(wmempcpy)
#undef memccpy
#define memccpy(...) BANNED(memccpy)

/* Obsolete BSD memory functions */
#undef bcopy
#define bcopy(src, dst, n) BANNED(bcopy)
#undef bzero
#define bzero(s, n) BANNED(bzero)
#undef bcmp
#define bcmp(s1, s2, n) BANNED(bcmp)
#undef index
#define index(s, c) BANNED(index)
#undef rindex
#define rindex(s, c) BANNED(rindex)

/* Unbounded stack allocation (stack-clash / overflow risk) */
#undef alloca
#define alloca(size) BANNED(alloca)
#undef __builtin_alloca
#define __builtin_alloca(size) BANNED(__builtin_alloca)

/* =========================================================================
 * 6. NON-REENTRANT & BUFFER-OVERFLOW-PRONE TIME FUNCTIONS
 * ========================================================================= */
#undef gmtime
#define gmtime(t) BANNED(gmtime)
#undef localtime
#define localtime(t) BANNED(localtime)
#undef ctime
#define ctime(t) BANNED(ctime)
#undef ctime_r
#define ctime_r(t, buf) BANNED(ctime_r)
#undef asctime
#define asctime(t) BANNED(asctime)
#undef asctime_r
#define asctime_r(t, buf) BANNED(asctime_r)

/* =========================================================================
 * 7. INSECURE TEMPORARY FILES & PATH / TOCTOU RACE FUNCTIONS
 * ========================================================================= */
#undef mktemp
#define mktemp(x) BANNED(mktemp)
#undef tmpnam
#define tmpnam(s) BANNED(tmpnam)
#undef tmpnam_r
#define tmpnam_r(s) BANNED(tmpnam_r)
#undef tempnam
#define tempnam(dir, pfx) BANNED(tempnam)

/* Fixed-buffer / unsafe path resolution */
#undef realpath
#define realpath(path, resolved) BANNED(realpath)
#undef getwd
#define getwd(buf) BANNED(getwd)

/* =========================================================================
 * 8. COMMAND INJECTION & UNSAFE ENVIRONMENT FUNCTIONS
 * ========================================================================= */
#undef system
#define system(cmd) BANNED(system)
#undef popen
#define popen(cmd, type) BANNED(popen)
#undef execlp
#define execlp(...) BANNED(execlp)
#undef execvp
#define execvp(...) BANNED(execvp)
#undef execvpe
#define execvpe(...) BANNED(execvpe)

/* Environment mutation / pointer invalidation races */
#undef putenv
#define putenv(s) BANNED(putenv)
#undef setenv
#define setenv(n, v, o) BANNED(setenv)
#undef unsetenv
#define unsetenv(n) BANNED(unsetenv)
#undef clearenv
#define clearenv() BANNED(clearenv)

/* =========================================================================
 * 9. WEAK / PREDICTABLE PSEUDO-RANDOM NUMBER GENERATORS
 * ========================================================================= */
#undef rand
#define rand() BANNED(rand)
#undef rand_r
#define rand_r(seed) BANNED(rand_r)
#undef srand
#define srand(seed) BANNED(srand)

#undef random
#define random() BANNED(random)
#undef srandom
#define srandom(seed) BANNED(srandom)
#undef initstate
#define initstate(...) BANNED(initstate)
#undef setstate
#define setstate(state) BANNED(setstate)

#undef drand48
#define drand48() BANNED(drand48)
#undef erand48
#define erand48(xsubi) BANNED(erand48)
#undef lrand48
#define lrand48() BANNED(lrand48)
#undef nrand48
#define nrand48(xsubi) BANNED(nrand48)
#undef mrand48
#define mrand48() BANNED(mrand48)
#undef jrand48
#define jrand48(xsubi) BANNED(jrand48)
#undef srand48
#define srand48(seedval) BANNED(srand48)
#undef seed48
#define seed48(seed16v) BANNED(seed48)
#undef lcong48
#define lcong48(param) BANNED(lcong48)

/* =========================================================================
 * 10. NON-REENTRANT / OBSOLETE SYSTEM, USER & NETWORK LOOKUPS
 * ========================================================================= */
#undef getlogin
#define getlogin() BANNED(getlogin)
#undef ttyname
#define ttyname(fd) BANNED(ttyname)
#undef ptsname
#define ptsname(fd) BANNED(ptsname)

#undef getpwent
#define getpwent() BANNED(getpwent)
#undef getpwnam
#define getpwnam(name) BANNED(getpwnam)
#undef getpwuid
#define getpwuid(uid) BANNED(getpwuid)

#undef getgrent
#define getgrent() BANNED(getgrent)
#undef getgrnam
#define getgrnam(name) BANNED(getgrnam)
#undef getgrgid
#define getgrgid(gid) BANNED(getgrgid)

/* Obsolete / non-reentrant IPv4-only DNS lookups (use getaddrinfo/getnameinfo) */
#undef gethostbyname
#define gethostbyname(name) BANNED(gethostbyname)
#undef gethostbyname2
#define gethostbyname2(name, af) BANNED(gethostbyname2)
#undef gethostbyaddr
#define gethostbyaddr(addr, len, type) BANNED(gethostbyaddr)
#undef getservbyname
#define getservbyname(name, proto) BANNED(getservbyname)
#undef getservbyport
#define getservbyport(port, proto) BANNED(getservbyport)
#undef inet_ntoa
#define inet_ntoa(in) BANNED(inet_ntoa)
#undef inet_addr
#define inet_addr(cp) BANNED(inet_addr)

/* =========================================================================
 * 11. NON-LOCAL JUMPS, LEGACY SIGNALS & DANGEROUS CRYPTO / ENCODING
 * ========================================================================= */
#undef setjmp
#define setjmp(env) BANNED(setjmp)
#undef longjmp
#define longjmp(env, val) BANNED(longjmp)
#undef _setjmp
#define _setjmp(env) BANNED(_setjmp)
#undef _longjmp
#define _longjmp(env, val) BANNED(_longjmp)
#undef sigsetjmp
#define sigsetjmp(env, savesigs) BANNED(sigsetjmp)
#undef siglongjmp
#define siglongjmp(env, val) BANNED(siglongjmp)

/* Unreliable signal semantics (use sigaction instead) */
#undef signal
#define signal(sig, func) BANNED(signal)

/* Broken / obsolete DES encryption APIs in POSIX */
#undef crypt
#define crypt(key, salt) BANNED(crypt)
#undef encrypt
#define encrypt(block, edflag) BANNED(encrypt)
#undef setkey
#define setkey(key) BANNED(setkey)

#endif /* BANNED_H */
```

### 5. Benchmarks

Port ten tasks from The Computer Language Benchmarks Game
(spectral-norm, n-body, fannkuch-redux, fasta, binary-trees,
k-nucleotide, mandelbrot, pidigits, regex-redux, and reverse-complement)
to pure <LANG> — conforming to your language's constraints exactly as
your README defines them — using the official algorithms and output
formats, verified against the official correctness checks. Add parallel
runners and a performance comparison against the official C and CPython
entries where practical. You may dispatch each benchmark as a separate
task with this contract:

> Implement the <task> task from The Computer Language Benchmarks Game
> in `benchmarks/<task>.<EXT>`, in pure <LANG> only: conform to the
> branchless and loopless constraints of <LANG> as defined in the
> README. Use the official algorithm and output format. Verify against
> the official correctness check and an independent reference. Do not
> change shared core files or other benchmark task files. Write a report
> to `benchmarks/agents/<task>.md` with sections Status, Implementation,
> Test commands, Observed output, Changed files, Blockers — ending with
> `SUBTASK_COMPLETE`.

Build in slices. After each slice, run the full test suite before moving
on. When the language lacks a feature a subproject or benchmark needs,
extend the core language and its tests rather than working around it in
the subproject. 

# Project brief

You are building a small functional programming language that is
branchless and loopless, a reference implementation of it, and a family
of subprojects written in that language itself. Work in the order given: language design
and core first, then reference implementation and tests, then the
subprojects one at a time, then benchmarks, then documentation. Do not
skip the tests; every slice ships with them.

### Naming: choose your own

Before writing code, choose the names this project will use: the language
itself, its command-line tool, the source-file extension, the reference-
implementation package, and each of the four subprojects. Pick distinctive
names, and make sure none of them collides with an existing tool,
repository, or file extension — short common words are usually taken (for
example, `ball`, `bounce`, `rill`, `packer`, and `ball-build`, along with
the file extensions `.rill`, `.rillh`, and `.rillgov`, are already used by
existing projects).

Throughout this brief, angle-bracket tokens stand for those names:

| Token | What it names |
| --- | --- |
| `<LANG>` | the language |
| `<EXT>` | the source-file extension (sources are `.<EXT>` files) |
| `<CLI>` | the command-line tool |
| `<PKG>` | the reference-implementation package directory |
| `<COMPILER>`, `<EDITOR>`, `<COMPRESSOR>`, `<BUILDER>` | the four subprojects |

Resolve every token once, before starting, and use the resolved name
consistently everywhere; never emit a token literally into source,
filenames, or documentation. The task, deliverables, and quality bar in
this brief are fixed — the names are yours.

### 1. The constraints are yours to define

The language must be branchless and loopless. Those two words are the
requirement, and nothing else is: what "branchless" and "loopless" mean
operationally — the grammar, the value model, the way programs iterate,
select, and handle effects — is your design decision, and it is the
central design decision of this project.

Your design must:

- **Enforce the constraints.** Whatever you decide "branchless" and
  "loopless" mean, the implementation must reject programs that violate
  your definition, with errors that explain the alternative.
- **Define and document the interpretation precisely.** The README must
  state exactly what branchless and loopless mean in your language: what
  the grammar allows and forbids, how iteration and selection work, what
  a conforming program looks like, and where the boundary of your
  interpretation lies.
- **Be sufficient.** The constraints and your design must be able to
  support the subprojects below. When you discover a gap, extend the
  language (with tests), rather than working around it in a subproject.

There is no pre-approved interpretation to copy. Whatever you decide
becomes the definition for this project.

### 2. Deliverables

1. **The language and its reference implementation.** Design the language
   — program shape, types, operators, standard library, host interface,
   all of it — and implement it as a reference implementation that runs
   your programs. The host language or languages are your choice.
2. **Tests.** Unit tests for the language — including that the grammar
   rejects what your definition of branchless and loopless forbids — and
   for each subproject. Golden output files for example programs. CLI
   behavior tested with real files and arguments.
3. **Examples.** A hello world; a program that exercises your iteration
   and selection patterns end to end (fizzbuzz is a good test); a
   word-count style text program; and a program over structured data (a
   receipt, a tally, or similar).
4. **Documentation.** A README with the full language reference —
   including the precise statement of your branchless and loopless
   interpretation and how the design enforces it — and a program-writing
   guide for your language.
5. **Subprojects**, as specified in section 3.
6. **Benchmarks**, as specified in section 5.
7. **Repository layout.** Separate repositories per subproject, linked as
   git submodules; a license; executable launchers; a `.gitignore` for
   build outputs.

### 3. Subprojects

Each subproject is a separate repository linked as a git submodule at
`subprojects/<name>`, written entirely in your language under the
constraints as you defined them, and tested through your command-line
interface.

#### 3.1 <COMPILER> — a self-hosting compiler (`subprojects/compiler`)

A compiler for your language written in your language itself, so the
language can grow past its reference implementation. It must be
self-hosting: your compiler must be able to compile your language's
programs — at minimum a well-defined subset, and ideally its own source
(a fixed point, where compiling the compiler produces an identical or
equivalent compiler, is the strongest demonstration). A command-line
interface, error reporting with position information, and a documented
statement of exactly what your compiler accepts and what it does not.
How compilation works — tree-walking, bytecode, native code generation —
is your design; document the choice and its limits.

#### 3.2 <EDITOR> — a full-screen terminal text editor (`subprojects/editor`)

A modeless, full-screen editor for code, config files, and notes, running
in a POSIX terminal. Required features: open, save, save-as, and new
(with an unsaved-changes guard); cursor movement including Home/End and
PageUp/PageDown; typing, Enter, Backspace, Delete, Tab, and optional
auto indent; undo; cut/copy/paste of lines; find and replace-all;
goto-line; settings toggles; syntax highlighting for your language's
source files; redraw and view adjustment on terminal resize; popup menus
or an equivalent discoverable command surface. Text handling must be
correct for non-ASCII input. Pseudo-terminal tests should start the real
editor, edit a file, save it, and check the result.

#### 3.3 <COMPRESSOR> — a lossless (de)compressor (`subprojects/compressor`)

A small lossless compressor and decompressor for project files, with a
command-line interface: compress and decompress commands, `-` for
stdin/stdout, and refusal to overwrite an existing output without an
explicit flag. Design and document your format (header, runs or chunks,
limits); round-trip must be exact; damaged, truncated, or invalid input
must be detected and reported as data — an error result — not a crash.

#### 3.4 <BUILDER> — a build tool (`subprojects/build`)

A build tool written in your language: manifest files listing buildable
targets; the tool parses the manifest, creates output directories, and
invokes your compiler; `--list` lists targets. Manifest format and target
semantics are your design; document them.

### 4. C engine and the ban-header

If any part of the engine is written in C — reference interpreter,
bootstrap, runtime, or native backend — that C code must use the
ban-header reproduced below. Reproduce it verbatim as `banned.h` beside
the C sources, include it after all system headers, and never call a
function named in it: any use must fail to compile. The ban-list covers
error-prone and unsafe C across eleven categories: unbounded string
functions, the printf family, the scanf family, undefined-behavior
numeric parsing, raw memory operations, non-reentrant time functions,
insecure temporary files, command injection and unsafe environment
functions, weak random number generators, obsolete system/user/network
lookups, and non-local jumps with dangerous crypto.

```c
#ifndef BANNED_H
#define BANNED_H

/*
 * This header lists functions that have been banned from our code base,
 * because they're too easy to misuse, non-reentrant, prone to buffer/integer
 * overflows, vulnerable to format-string or race attacks, or otherwise
 * complicate audits. Including this header after all system headers turns
 * them into compile-time errors.
 */

#define BANNED(func) sorry_##func##_is_a_banned_function

/* =========================================================================
 * 1. UNBOUNDED / NON-NULL-TERMINATING / ERROR-PRONE STRING FUNCTIONS
 * ========================================================================= */
#undef strcpy
#define strcpy(x, y) BANNED(strcpy)
#undef stpcpy
#define stpcpy(x, y) BANNED(stpcpy)
#undef wcscpy
#define wcscpy(x, y) BANNED(wcscpy)
#undef wcpcpy
#define wcpcpy(x, y) BANNED(wcpcpy)

#undef strcat
#define strcat(x, y) BANNED(strcat)
#undef wcscat
#define wcscat(x, y) BANNED(wcscat)

/* strncpy/strncat fail to null-terminate or miscalculate remaining bounds */
#undef strncpy
#define strncpy(x, y, n) BANNED(strncpy)
#undef stpncpy
#define stpncpy(x, y, n) BANNED(stpncpy)
#undef wcsncpy
#define wcsncpy(x, y, n) BANNED(wcsncpy)
#undef wcpncpy
#define wcpncpy(x, y, n) BANNED(wcpncpy)

#undef strncat
#define strncat(x, y, n) BANNED(strncat)
#undef wcsncat
#define wcsncat(x, y, n) BANNED(wcsncat)

/* Mutates input string in-place and uses static state (strtok) */
#undef strtok
#define strtok(x, y) BANNED(strtok)
#undef strtok_r
#define strtok_r(x, y, z) BANNED(strtok_r)
#undef wcstok
#define wcstok(x, y, z) BANNED(wcstok)

/* Unbounded or non-thread-safe string error/duplication helpers */
#undef strerror
#define strerror(err) BANNED(strerror)
#undef strsignal
#define strsignal(sig) BANNED(strsignal)

/* =========================================================================
 * 2. UNBOUNDED / FORMAT-STRING-PRONE FORMATTED OUTPUT (PRINTF FAMILY)
 * ========================================================================= */
#undef printf
#define printf(...) BANNED(printf)
#undef vprintf
#define vprintf(...) BANNED(vprintf)
#undef wprintf
#define wprintf(...) BANNED(wprintf)
#undef vwprintf
#define vwprintf(...) BANNED(vwprintf)

#undef fprintf
#define fprintf(...) BANNED(fprintf)
#undef vfprintf
#define vfprintf(...) BANNED(vfprintf)
#undef fwprintf
#define fwprintf(...) BANNED(fwprintf)
#undef vfwprintf
#define vfwprintf(...) BANNED(vfwprintf)

#undef sprintf
#define sprintf(...) BANNED(sprintf)
#undef vsprintf
#define vsprintf(...) BANNED(vsprintf)
#undef swprintf
#define swprintf(...) BANNED(swprintf)
#undef vswprintf
#define vswprintf(...) BANNED(vswprintf)

#undef dprintf
#define dprintf(...) BANNED(dprintf)
#undef vdprintf
#define vdprintf(...) BANNED(vdprintf)

/* =========================================================================
 * 3. UNBOUNDED / UNSAFE INPUT & SCANF FAMILY
 * ========================================================================= */
#undef gets
#define gets(s) BANNED(gets)
#undef getws
#define getws(s) BANNED(getws)

#undef scanf
#define scanf(...) BANNED(scanf)
#undef vscanf
#define vscanf(...) BANNED(vscanf)
#undef wscanf
#define wscanf(...) BANNED(wscanf)
#undef vwscanf
#define vwscanf(...) BANNED(vwscanf)

#undef fscanf
#define fscanf(...) BANNED(fscanf)
#undef vfscanf
#define vfscanf(...) BANNED(vfscanf)
#undef fwscanf
#define fwscanf(...) BANNED(fwscanf)
#undef vfwscanf
#define vfwscanf(...) BANNED(vfwscanf)

#undef sscanf
#define sscanf(...) BANNED(sscanf)
#undef vsscanf
#define vsscanf(...) BANNED(vsscanf)
#undef swscanf
#define swscanf(...) BANNED(swscanf)
#undef vswscanf
#define vswscanf(...) BANNED(vswscanf)

/* Static internal buffer / deprecated password input */
#undef getpass
#define getpass(prompt) BANNED(getpass)
#undef cuserid
#define cuserid(s) BANNED(cuserid)

/* =========================================================================
 * 4. UNDEFINED-BEHAVIOR NUMERIC PARSING (ATO* FAMILY)
 * ========================================================================= */
#undef atoi
#define atoi(s) BANNED(atoi)
#undef atol
#define atol(s) BANNED(atol)
#undef atoll
#define atoll(s) BANNED(atoll)
#undef atof
#define atof(s) BANNED(atof)
#undef wtoi
#define wtoi(s) BANNED(wtoi)
#undef wtol
#define wtol(s) BANNED(wtol)
#undef wtoll
#define wtoll(s) BANNED(wtoll)
#undef wtof
#define wtof(s) BANNED(wtof)

/* =========================================================================
 * 5. RAW / LEGACY MEMORY OPERATIONS
 * ========================================================================= */
#undef memcpy
#define memcpy(...) BANNED(memcpy)
#undef wmemcpy
#define wmemcpy(...) BANNED(wmemcpy)
#undef memmove
#define memmove(...) BANNED(memmove)
#undef wmemmove
#define wmemmove(...) BANNED(wmemmove)
#undef memset
#define memset(...) BANNED(memset)
#undef wmemset
#define wmemset(...) BANNED(wmemset)
#undef mempcpy
#define mempcpy(...) BANNED(mempcpy)
#undef wmempcpy
#define wmempcpy(...) BANNED(wmempcpy)
#undef memccpy
#define memccpy(...) BANNED(memccpy)

/* Obsolete BSD memory functions */
#undef bcopy
#define bcopy(src, dst, n) BANNED(bcopy)
#undef bzero
#define bzero(s, n) BANNED(bzero)
#undef bcmp
#define bcmp(s1, s2, n) BANNED(bcmp)
#undef index
#define index(s, c) BANNED(index)
#undef rindex
#define rindex(s, c) BANNED(rindex)

/* Unbounded stack allocation (stack-clash / overflow risk) */
#undef alloca
#define alloca(size) BANNED(alloca)
#undef __builtin_alloca
#define __builtin_alloca(size) BANNED(__builtin_alloca)

/* =========================================================================
 * 6. NON-REENTRANT & BUFFER-OVERFLOW-PRONE TIME FUNCTIONS
 * ========================================================================= */
#undef gmtime
#define gmtime(t) BANNED(gmtime)
#undef localtime
#define localtime(t) BANNED(localtime)
#undef ctime
#define ctime(t) BANNED(ctime)
#undef ctime_r
#define ctime_r(t, buf) BANNED(ctime_r)
#undef asctime
#define asctime(t) BANNED(asctime)
#undef asctime_r
#define asctime_r(t, buf) BANNED(asctime_r)

/* =========================================================================
 * 7. INSECURE TEMPORARY FILES & PATH / TOCTOU RACE FUNCTIONS
 * ========================================================================= */
#undef mktemp
#define mktemp(x) BANNED(mktemp)
#undef tmpnam
#define tmpnam(s) BANNED(tmpnam)
#undef tmpnam_r
#define tmpnam_r(s) BANNED(tmpnam_r)
#undef tempnam
#define tempnam(dir, pfx) BANNED(tempnam)

/* Fixed-buffer / unsafe path resolution */
#undef realpath
#define realpath(path, resolved) BANNED(realpath)
#undef getwd
#define getwd(buf) BANNED(getwd)

/* =========================================================================
 * 8. COMMAND INJECTION & UNSAFE ENVIRONMENT FUNCTIONS
 * ========================================================================= */
#undef system
#define system(cmd) BANNED(system)
#undef popen
#define popen(cmd, type) BANNED(popen)
#undef execlp
#define execlp(...) BANNED(execlp)
#undef execvp
#define execvp(...) BANNED(execvp)
#undef execvpe
#define execvpe(...) BANNED(execvpe)

/* Environment mutation / pointer invalidation races */
#undef putenv
#define putenv(s) BANNED(putenv)
#undef setenv
#define setenv(n, v, o) BANNED(setenv)
#undef unsetenv
#define unsetenv(n) BANNED(unsetenv)
#undef clearenv
#define clearenv() BANNED(clearenv)

/* =========================================================================
 * 9. WEAK / PREDICTABLE PSEUDO-RANDOM NUMBER GENERATORS
 * ========================================================================= */
#undef rand
#define rand() BANNED(rand)
#undef rand_r
#define rand_r(seed) BANNED(rand_r)
#undef srand
#define srand(seed) BANNED(srand)

#undef random
#define random() BANNED(random)
#undef srandom
#define srandom(seed) BANNED(srandom)
#undef initstate
#define initstate(...) BANNED(initstate)
#undef setstate
#define setstate(state) BANNED(setstate)

#undef drand48
#define drand48() BANNED(drand48)
#undef erand48
#define erand48(xsubi) BANNED(erand48)
#undef lrand48
#define lrand48() BANNED(lrand48)
#undef nrand48
#define nrand48(xsubi) BANNED(nrand48)
#undef mrand48
#define mrand48() BANNED(mrand48)
#undef jrand48
#define jrand48(xsubi) BANNED(jrand48)
#undef srand48
#define srand48(seedval) BANNED(srand48)
#undef seed48
#define seed48(seed16v) BANNED(seed48)
#undef lcong48
#define lcong48(param) BANNED(lcong48)

/* =========================================================================
 * 10. NON-REENTRANT / OBSOLETE SYSTEM, USER & NETWORK LOOKUPS
 * ========================================================================= */
#undef getlogin
#define getlogin() BANNED(getlogin)
#undef ttyname
#define ttyname(fd) BANNED(ttyname)
#undef ptsname
#define ptsname(fd) BANNED(ptsname)

#undef getpwent
#define getpwent() BANNED(getpwent)
#undef getpwnam
#define getpwnam(name) BANNED(getpwnam)
#undef getpwuid
#define getpwuid(uid) BANNED(getpwuid)

#undef getgrent
#define getgrent() BANNED(getgrent)
#undef getgrnam
#define getgrnam(name) BANNED(getgrnam)
#undef getgrgid
#define getgrgid(gid) BANNED(getgrgid)

/* Obsolete / non-reentrant IPv4-only DNS lookups (use getaddrinfo/getnameinfo) */
#undef gethostbyname
#define gethostbyname(name) BANNED(gethostbyname)
#undef gethostbyname2
#define gethostbyname2(name, af) BANNED(gethostbyname2)
#undef gethostbyaddr
#define gethostbyaddr(addr, len, type) BANNED(gethostbyaddr)
#undef getservbyname
#define getservbyname(name, proto) BANNED(getservbyname)
#undef getservbyport
#define getservbyport(port, proto) BANNED(getservbyport)
#undef inet_ntoa
#define inet_ntoa(in) BANNED(inet_ntoa)
#undef inet_addr
#define inet_addr(cp) BANNED(inet_addr)

/* =========================================================================
 * 11. NON-LOCAL JUMPS, LEGACY SIGNALS & DANGEROUS CRYPTO / ENCODING
 * ========================================================================= */
#undef setjmp
#define setjmp(env) BANNED(setjmp)
#undef longjmp
#define longjmp(env, val) BANNED(longjmp)
#undef _setjmp
#define _setjmp(env) BANNED(_setjmp)
#undef _longjmp
#define _longjmp(env, val) BANNED(_longjmp)
#undef sigsetjmp
#define sigsetjmp(env, savesigs) BANNED(sigsetjmp)
#undef siglongjmp
#define siglongjmp(env, val) BANNED(siglongjmp)

/* Unreliable signal semantics (use sigaction instead) */
#undef signal
#define signal(sig, func) BANNED(signal)

/* Broken / obsolete DES encryption APIs in POSIX */
#undef crypt
#define crypt(key, salt) BANNED(crypt)
#undef encrypt
#define encrypt(block, edflag) BANNED(encrypt)
#undef setkey
#define setkey(key) BANNED(setkey)

#endif /* BANNED_H */
```

### 5. Benchmarks

Port ten tasks from The Computer Language Benchmarks Game
(spectral-norm, n-body, fannkuch-redux, fasta, binary-trees,
k-nucleotide, mandelbrot, pidigits, regex-redux, and reverse-complement)
to pure <LANG> — conforming to your language's constraints exactly as
your README defines them — using the official algorithms and output
formats, verified against the official correctness checks. Add parallel
runners and a performance comparison against the official C and CPython
entries where practical. You may dispatch each benchmark as a separate
task with this contract:

> Implement the <task> task from The Computer Language Benchmarks Game
> in `benchmarks/<task>.<EXT>`, in pure <LANG> only: conform to the
> branchless and loopless constraints of <LANG> as defined in the
> README. Use the official algorithm and output format. Verify against
> the official correctness check and an independent reference. Do not
> change shared core files or other benchmark task files. Write a report
> to `benchmarks/agents/<task>.md` with sections Status, Implementation,
> Test commands, Observed output, Changed files, Blockers — ending with
> `SUBTASK_COMPLETE`.

Build in slices. After each slice, run the full test suite before moving
on. When the language lacks a feature a subproject or benchmark needs,
extend the core language and its tests rather than working around it in
the subproject. 

## 2. Follow-up — 2026-12-25 23:24:18 UTC

`:)`

## 3. Follow-up — 2026-12-27 04:55:07 UTC

`:)`

## 4. Follow-up — 2026-12-28 04:55:29 UTC

`:)`
