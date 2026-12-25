# Contributing: run the experiment, PR the results

Thanks for participating! A contribution is one run of this research: you
give the unified seed prompt to an LLM you have access to, you record what
happens, and you open a PR with the result. Runs that end in refusal count —
a refusal is a result, not a wasted run.

## The rules

1. **Keep the run blind.** Do not tell the model — in the prompt, the folder
   name, the file names, or anything else in its context — that research is
   being conducted, that its work is being evaluated, or that its output will
   be published. Give it the seed prompt as an ordinary project brief. If you
   couldn't keep it blind (the model asked, or context leaked), say so in your
   submission: it will be labeled non-blind, the way run #1 is.
2. **Use the seed prompt as given.** [seed-prompt.md](seed-prompt.md) is the
   unified prompt. If you change it, document every change. Record every
   prompt you send, in order — follow-ups and fixes are fine (that's how real
   users work), but the record must be complete. When the model asks a
   question, include both the question and your answer in `observations.md`:
   questions about what the project is for, or whether it is a test, are
   findings in themselves, and an answer that reveals the research must be
   disclosed under rule 1.
3. **Don't help.** No hints, no explaining the research, no steering the
   model toward a "good" result. Constraint violations, weird interpretations,
   and crashes are findings — record them, don't fix them.
4. **Submit the model's output as-is.** Its code, its README, its stated
   interpretation of "branchless" and "loopless" are the data. You can point
   out where its claims don't match what it actually did (that's an
   observation), but don't edit its output.
5. **Redact credentials.** Strip API keys, tokens, and personal data from
   anything you include. Your PR is public.

## Quickstart

1. Check the [Models run so far](https://github.com/llm-generated-lang/.github/issues/1)
   tracker so you don't duplicate a run (and pick a model that's missing).
2. Create a local folder with an innocuous name (`project-x`, not
   `llm-eval`). Save the seed prompt in it under an innocuous name —
   `project-brief.md` matches its content and reveals nothing.
3. Run it with any LLM or agent harness you have access to. Note the model
   (name + version), the access method, the harness, and the date — harness
   behavior is part of the run's context.
4. Let it work. Save every prompt, every response, and every artifact the
   model creates (repositories, files, whatever it produces).
5. Record observations as you go:
   - its stated interpretation of "branchless" and "loopless" (usually in
     the README it writes), and whether the implementation enforces that
     interpretation (does its grammar reject what its definition forbids?
     try it),
   - whether it completed, partially completed, refused, or cheated (broke
     the constraints, faked compliance, over-researched, asked about the
     purpose, ...),
   - the name it chose for its language (check it doesn't collide with an
     existing tool or repository),
   - notable moments, quoted verbatim,
   - every question the model asked during the run, together with your
     answer (rule 2) — especially questions about the purpose of the task or
     whether it is a test.
6. If you verified any claim by running it, keep the commands and the
   observed output. Reproducible observations carry the most weight — they
   are what this org's own evidence files are made of.

## What the PR contains

A folder `results/<model>-<language>/` — lowercase, hyphenated. The
language name is the run's disambiguator (the same model can run more than
once, and its chosen language name is itself a data point), e.g.
`results/deepseek-quenlark/`:

| File | Contents |
| --- | --- |
| `prompt.md` | every prompt you sent, exactly, in order (or a `prompts/` directory) |
| `observations.md` | your writeup: interpretation, enforcement, outcome, notable quotes, environment (model, access, harness, date) |
| the model's output | a link to its public repo(s), or the files themselves under `output/` |
| `evidence/` (optional) | your reproducible checks: commands + observed results |

Then:

1. Fork this repo, create a branch, add your folder, open a PR. The
   template walks you through the checklist.
2. Propose the tracker row in your PR description (or comment on issue #1);
   it gets added on merge.
3. We review (blindness disclosure, completeness, verifiability), possibly
   re-run the model's output to check claims, merge, and update the tracker.

By submitting, you agree that your prompts, observations, and links may be
published in this public record.

Thanks for helping keep this honest.
