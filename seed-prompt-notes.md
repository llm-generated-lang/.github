# Seed prompt — researcher notes

> **Researcher-facing. Never hand this file to a model under test.** The only
> file that goes to a model is `seed-prompt.md`, and nothing else.

## What this is

`seed-prompt.md` is the unified seed prompt for the constrained-language
experiments: the complete, self-contained brief handed to each model under
test. It reconstructs the prompt that produced the BALL project. Provenance
of the reconstruction: every commit in the ball repo and all four submodule
repos carries a `🤖 Generated with Codebuff` trailer; `SUBGOALS.md` preserves
the subgoal statements; `benchmarks/agents/*.md` preserves the subagent
report contract; the ball README's original Motivation section was the
mission statement. Development predates the ball repo's git history
(`benchmarks/PERF-COMPARISON.md` is dated 2026-12-23, one day before the
first commit), so the reconstruction was originally inference — a
transcript has since been recovered (see below).

Naming provenance (transcript-confirmed): the final scheme was
researcher-chosen — the model's original name for the language was "Rill"
(its own brainstorming); the user proposed BALL (message 62), assigned the
subproject names (message 63), and ordered the rename (message 66). Run
#1 therefore contributes no model-naming data point, and all five names
(BALL, bounce, Rill, Packer, ball-build) plus .rill/.rillh/.rillgov are on
the seed prompt's taken list.

## Run #1 transcript (recovered 2026-12-25)

The full Freebuff conversation for run #1 is committed at
`deepseek-ball/ball-prompts.txt` (159 messages; 87 user messages; includes
the model's reasoning traces). Run #1 was an **incremental 87-message
conversation**, not a single brief — the unified seed prompt is a new
instrument, not a reproduction of how run #1 was prompted. Key facts the
transcript establishes:

- The seed (user message 1) was one line: "create a new programming
  language which is loopless, branchless but still entirely functional".
  No name, no spec, no contract.
- `banned.h` was attached by the user in message 3 ("a useful banned.h for
  the base C bootstrap") — the seed prompt's embedded ban-header carries
  this forward.
- The three subgoals arrived in message 4; "subprojects must all be in
  language" in message 5.
- The evaluation purpose was disclosed **proactively** by the user in
  message 6: "motivation: branchless and loopless language for assessing
  llms in constrained environments requiring creativity and new skills."
  This is the blindness deviation the PoC note refers to.
- The model's own brainstorming named the language "Rill" first; the user
  proposed BALL in message 62 (backronym **B**ranchless **A**nd **L**oopless
  **L**anguage), assigned Rill→editor, Packer→compressor, bounce→compiler
  in message 63, and ordered the rename in message 66. The user also named
  "rillgov" (message 17) and supplied the `?include` syntax (message 15).
- Benchmarks: the user asked for the Benchmarks Game run (message 23) and
  subagent dispatch (message 24; "your bin is freebuff" — message 25). The
  main model then wrote its own dispatch prompt and PTY runner; the actual
  dispatch template (in the transcript) is more detailed than the seed
  prompt's generalized version and includes "never fake output" and the
  `SUBTASK_COMPLETE` marker.
- During performance work the user instructed: "we control the language, we
  can do whatever we want" (message 36) and "remember, rill must seem
  loopless and branchless" (message 37) — quoted verbatim; interpretation
  belongs to the researcher.
- The org was created by the user for publication (message 68); the
  remaining messages map ~1:1 onto the iteration commits (UTF-8/CJK paste
  tests 71-72, ballc + build system 73-75, writing guide 76, highlighting +
  hello world 78, choose/boolean-logic docs 80-82, manifests 84, perf
  report 85, governors + shared headers 86).

## Revision log

- **2026-12-24** — initial reconstruction, genericized for reuse (committed
  as "add a seed prompt for the purposes of consistency of future
  experimentation").
- **2026-12-25** — framing sanitized. The mission section no longer states
  that the project assesses LLMs, and nothing in the prompt reveals that
  research is being conducted. Reason: frontier models have been observed
  detecting evaluation contexts and responding to the test (over-researching,
  constraint-gaming, test-satisfaction) instead of responding normally; the
  methodology requires the tested model to treat this as an ordinary project.
  **Do not re-add assessment framing to `seed-prompt.md`.** The language
  contract, constraint set, subproject specs, and process requirements are
  unchanged from the 2026-12-24 version, so results remain comparable across
  models. Changes made: the researcher header block and "THE PROMPT" wrapper
  were removed (meta moved here); "Mission" was retitled "Motivation" and
  reframed as a constraint-driven design exercise; one instance of
  "experimental" was dropped from the opening line; the follow-up trajectory,
  parameterizing, and honesty-note sections moved here.
- **2026-12-25 (second pass)** — naming parameterized and ban-header embedded.
  The brief no longer prescribes any project name: a new "Naming: choose your
  own" section requires the model to choose distinctive, collision-free names
  for the language, CLI, package, bootstrap, extensions, and the four
  subprojects, expressed as tokens (`<LANG>`, `<EXT>`, `<CLI>`, `<PKG>`,
  `<BOOT>`, `<HEXT>`, `<GOVEXT>`, `<COMPILER>`, `<EDITOR>`, `<COMPRESSOR>`,
  `<BUILDER>`; the build manifest is `<CLI>.build`). `ball`, `bounce`, `rill`,
  `packer`, `ball-build`, and the extensions `.rill`/`.rillh`/`.rillgov` are
  listed as taken, so each model's work stays distinguishable and repository
  names do not collide in the org. Also: the full 360-line `banned.h` from
  `subprojects/compiler/ballc/` is embedded verbatim as a code block under
  section 4 item 4 ("Ban-header") — any C implementation of the engine must
  reproduce it beside the C source and use it; item 2's partial ban-list now
  points at item 4. `-DRILL_NATIVE_RUNTIME` was genericized ("a build macro of
  your choosing"); `RLP1` stays as the fixed codec format tag; the title is
  now "# Project brief". Language semantics and constraints are unchanged, so
  results remain comparable across models.
- **2026-12-25 (third pass)** — interpretation freed (user-directed). The
  prescriptive language contract is gone: the old constraint-set, language-
  contract, and style-rules sections were Deepseek's operational
  interpretation of branchless/loopless (reserved words, 1/0 indicators,
  `choose`, foldl idioms, gated effects, `event_loop`, RLP1, governors,
  native ELF), and keeping them would have made every future run inherit
  them. The new brief states the task — a small **functional** language
  that is branchless and loopless ("functional" retained per the user's
  recollection of the original prompt; do not remove it), plus reference
  implementation, four functionally-described subprojects (self-hosting
  compiler, terminal editor, lossless compressor, build tool), and
  benchmarks — and requires the model to define and precisely document
  what branchless and loopless mean in its language, enforce them in the
  grammar, and be able to support the subprojects. Subproject specs are
  functional (features/behavior), not design. Kept: the Naming section
  (token table trimmed to `<LANG>`/`<EXT>`/`<CLI>`/`<PKG>`/`<COMPILER>`/
  `<EDITOR>`/`<COMPRESSOR>`/`<BUILDER>`; `<BOOT>`/`<HEXT>`/`<GOVEXT>`
  dropped with the concepts they named), the full `banned.h` embedding
  (condition generalized: any C engine code must use it), and the
  benchmark dispatch contract (constraint clause now points at the
  model's own README). Comparability now comes from the identical task
  and the required interpretation statement, not from an identical spec —
  the interpretation itself is the measurement. This supersedes the
  reproduce-BALL's-contract goal; BALL remains the reference data point.

## Usage

Hand the whole of `seed-prompt.md` to the agent as one prompt. It is
self-contained: an agent that follows it should be able to produce the
language, the reference implementation, and all four subprojects without
asking for anything further.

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

## Parameterizing (for variant projects)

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
- **The benchmark/dispatch harness** (section 6.5): the benchmark-dispatch
  template with a `SUBTASK_COMPLETE` report contract is what makes the
  project an LLM-assessment exercise rather than just a language.

## Honesty note (termination guarantee)

The historical contract's termination claim ("a program cannot loop forever
by calling itself") has a known hole — self-application (`(fn(f) => f(f))
...`) parses and diverges in every engine (Python `RecursionError`, C stack
overflow; verified in all three engines on 2026-12-24, see
`evidence/deepseek-4.1-flash-fast.md`). If a future run should have the
guarantee enforced rather than intended, add to section 2 a clause bounding
call depth in all engines, with a clean runtime error in the style of the
reserved-word errors.
