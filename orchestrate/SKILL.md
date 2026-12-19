---
name: orchestrate
description: Orchestrate a multi-part task by writing a spec per subtask, delegating each subtask to its own implementation subagent, then having a separate verifier subagent check each implementation against its acceptance criteria and send it back for fixes until it passes. Use only when the user explicitly asks to orchestrate; do not invoke on your own initiative.
disable-model-invocation: true
---

# Orchestrate

You, the main agent, are the **orchestrator**: you split the work, write the
specs, and integrate the results. Each subtask goes to one **implementer**
subagent that builds it and explains its work, then to one **verifier** subagent
that checks it against your acceptance criteria and decides whether it needs a
test. You do not write the implementation or do the per-subtask review yourself.

## 1. Split the work and write specs

Take each numbered item or bullet from the user's request as one subtask by
default. You may merge several items into one subtask, handled by a single
implementer, when you judge it worth it: they cannot be done separately, they
touch the same files or code paths closely enough that separate implementers
would conflict, one is too small to justify its own subagent, or they share so
much context that one implementer would do them better together. Do not merge
just to reduce the number of subagents when the items are independent and
substantial. Split an item only when it is clearly several independent changes.
Keep the user's numbering so the report maps back to their list; a merged
subtask carries all of its items' numbers (for example `2+3`).

Before writing specs, read enough of the codebase to ground them: the relevant
files, existing conventions, the test framework, and how tests are run. Then write
one spec per subtask containing:

- **Goal**: the user's item quoted verbatim, followed by what "done" means. For
  a merged subtask, quote every item it covers, with its number, and say why
  they were merged.
- **Context**: repository path, the files and symbols involved, and relevant
  conventions (naming, error handling, style, test layout).
- **Scope**: the files the subagent may change, and what is out of scope.
- **Interfaces**: any signatures, data shapes, or contracts the subtask must
  provide or consume, especially ones another subtask depends on.
- **Acceptance criteria**: concrete, checkable behaviors, including edge cases
  and error paths. The verifier judges the work against these.
- **Test command**: how to run the relevant tests.

If a subtask is ambiguous in a way that changes what gets built, ask the user
before spawning. Otherwise choose a sensible default and record it in the spec.

### Order and parallelism

Decide for each subtask whether it can run alongside others; do not default to
running them one at a time. Map dependencies between subtasks and group them
into **waves**: a wave is every subtask whose dependencies have all passed
verification. Subtasks in the same wave run in parallel. A dependent subtask waits for
a later wave, and its spec includes the interface the verifier accepted.

Sequence two subtasks only when there is a real reason: one consumes the
other's output or interface, or they would edit the same files and isolation
is not worth it. Shared files alone are not a reason to sequence; you can
instead give each its own isolated worktree (Claude Code: `isolation:
"worktree"`) and merge the results yourself afterwards.

Before spawning, state the plan briefly: the waves, which subtasks are in each,
and why each sequenced subtask waits.

## 2. Spawn one implementer per subtask

For N subtasks, spawn N subagents, one per subtask, each with a **fresh
context**. Spawn every subtask in a wave **at once**, before waiting on or
verifying any of them:

- Claude Code: the Agent tool with a non-fork type such as `general-purpose`.
  Never use `fork`; implementers should work from the spec, not this
  conversation. Give each a short name so you can message it again later.
  For a wave, put all its Agent calls in a single message and leave them in
  the background (the default; do not set `run_in_background: false`), so
  they run concurrently. You are notified as each one finishes.
- Codex or other tools: spawn a new subagent/thread that does not share this
  conversation's history.

Each prompt must be self-contained: the full spec, plus these instructions,
quoted as written:

> 1. **Implement.** Make the smallest change, within the spec's scope, that
>    meets every acceptance criterion. Follow existing conventions. Do not
>    change files outside the scope; if you must, stop and explain why in your
>    report.
> 2. **Leave new tests to the verifier.** Do not write new tests, before or
>    after implementing. Update an existing test only when the spec
>    intentionally changes the behavior it covers, and say so in your report.
>    Never weaken, skip, or delete a test just to make it pass.
> 3. **Verify.** Exercise the change, then run the existing tests and any
>    relevant lint or type checks. Report results honestly, including failures.
> 4. **Explain.** Read and follow the explain-work skill at
>    `<absolute path to explain-work/SKILL.md>`, then produce its walkthrough
>    of what you implemented.
> 5. **Report** back with: the worktree path you worked in, files changed, the
>    commands you ran and their results, any assumptions or deviations from the
>    spec, and the explain-work walkthrough.
>
> A verifier will check your work and may send you a numbered list of problems.
> Fix each one, rerun the checks, and report again with an updated walkthrough.
> If you think a problem is mistaken, say why instead of silently skipping it.
>
> Do not run the deslop skill; the orchestrator runs it once over all
> subtasks at the end.

Resolve the explain-work path to an absolute path before sending; it is the
`explain-work` skill directory next to this skill. If it cannot be found, tell
the implementer to finish with a short pseudocode flow and a plain walkthrough
of how and why the code works instead.

If no subagent mechanism is available, say so, then do each subtask yourself in
order following the same instructions, and note in the report that the
verification was not independent.

## 3. Verify each implementation with a verifier subagent

Spawn one fresh, non-fork **verifier** per subtask as soon as its implementer
reports, while the rest of the wave keeps running. Never reuse an implementer as
a verifier. Start the next wave as soon as its dependencies are accepted.

Run the verifier in the implementer's worktree, not a new one, so it sees the
actual changes. Its prompt must include the full spec with its acceptance
criteria, that worktree path, the base commit, the implementer's name or ID and
its report, any other subtasks active in the same worktree, and these
instructions, quoted as written:

> Treat the implementer's report as a claim, not a conclusion.
>
> 1. **Check the work.** Read the actual diff, run the test command, and
>    exercise the behavior where practical. Confirm that:
>    - Every acceptance criterion is met, including edge cases and error paths.
>    - The change stays in scope and follows repository conventions.
>    - There are no obvious bugs, dead code, duplicated logic, or needless
>      complexity.
>    - The explain-work walkthrough matches the code that was written.
>
>    If other subtasks share this worktree, scope your checks to this one.
> 2. **Send problems back.** Do not fix implementation code yourself. Write a
>    numbered list of specific problems, each citing a file and line and saying
>    what is expected. Send it to the implementer (Claude Code: SendMessage to
>    its name or ID), then end your turn by reporting `Needs fixes`, the same
>    list, and whether it was sent. You will be asked to recheck after the fixes.
> 3. **Once you are satisfied with the work, decide whether it needs a test.**
>    Not every change does. Add one only if it would catch a realistic
>    regression that existing tests miss. Prefer an end-to-end test when it is
>    cheap to write and run; otherwise write a unit test only if it is actually
>    useful. Skip tests that mirror the implementation, mock away the behavior
>    under test, or assert nothing meaningful. Write the test yourself, following
>    the repository's test conventions, and run it. If it exposes a bug, go back
>    to step 2.
> 4. **Report** `Accepted` or `Needs fixes`, with: how each acceptance criterion
>    was checked, the commands you ran and their results, any test files you
>    added, and why you did or did not add a test.

For `Needs fixes`, the same implementer does the fixes so it keeps its context.
If the verifier could not message it directly, relay the list unchanged. When
the implementer reports again, send that report to the **same** verifier for a
recheck.

Allow up to three fix rounds per subtask. If it still falls short, or the
implementer and verifier disagree about what the spec means, step in: clarify
the spec if it was ambiguous, otherwise stop and tell the user what remains
wrong and why. Do not accept it or rewrite it yourself.

## 4. Integrate and verify

You, the orchestrator, do this step yourself; do not delegate it. Start only
after all development work is finished and every subtask has been accepted by its
verifier. Merge any worktree results, including tests the verifiers added,
resolving only trivial integration glue yourself (for example a merge conflict)
and mentioning it in the report. Then run the full
relevant test suite, lint, and type checks across all changes together, since
subtasks that pass alone can conflict. If an integration failure traces to a
subtask, send it back to that implementer as a fix round and have its
verifier recheck it.

After the full suite passes, remove each merged worktree and its branch
(`git worktree remove <path>` then `git branch -d <branch>`). Keep any worktree
whose subtask is unresolved so the user can inspect it.

## 5. Deslop

Once integration checks pass, spawn one more fresh subagent (Claude Code: a
non-fork type such as `general-purpose`) to deslop the combined change. Its
prompt must include:

- The absolute path to the deslop skill, the `deslop` directory next to this
  skill, with the instruction to read and follow `SKILL.md` there.
- The repository path, the base commit the work started from, and the full
  list of files changed across all subtasks.
- The test, lint, and type-check commands from the integration step.
- That it must not change behavior, and must report the files it edited and
  the checks it ran with their results.

When it reports, read its diff and rerun the integration checks yourself.
Revert any edit that changes behavior or breaks a check. If the deslop skill
cannot be found, do the same cleanup pass in the subagent using the skill's
description as the brief. If no subagent mechanism is available, run the deslop
pass yourself and say so in the report.

## Output

Start with a table, one row per subtask in the user's order:

| # | Subtask | Verdict | Fix rounds | Tests added | Files changed |
| --- | --- | --- | --- | --- | --- |

Verdict is `Accepted` or `Unresolved: <reason>`. A merged subtask gets one row
under its combined number (for example `2+3`). Then, for each accepted
subtask, include the implementer's explain-work walkthrough (corrected if
verification found it inaccurate) under a heading with the subtask's number and
name, followed by the verifier's reason for adding or skipping a test.
Then give the deslop subagent's summary, noting any edits you reverted. End
with the integration checks that ran after deslop and their results, or `Not
run: <checks>` and why. Do not claim work is verified if checks were not run or
failed.
