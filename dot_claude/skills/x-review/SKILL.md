---
name: x-review
description: Review a change with Codex, its structure and then its bugs in rounds, triaging and fixing until nothing notable is left.
disable-model-invocation: true
argument-hint: "[commit <sha> | base <sha> | uncommitted]"
---

Use the Codex CLI as a second reviewer, on a different model from the one that likely wrote the change. A review has
three stages: a structure pass, a loop of bug rounds, and a final structure pass. Codex reads the repo's agent
instructions and docs on its own, writes its own probes, runs the tests, and reads beyond the diff, so its findings are
usually real.

Scope: $ARGUMENTS. If that's empty, review the uncommitted changes if the tree is dirty, otherwise ask which commits.
If it's a bare sha, ask whether to review that commit or everything since it.

## The stages

1. **Structure first.** Run a structure pass on the change (see The structure pass) and triage it (see Triaging
   structure). Make the agreed fixes before any bug round: hunting bugs in code that's about to move wastes rounds, and
   some bugs go away with the restructure. The stage is done when every finding is fixed, declined with a reason, or
   decided by the user, and every agreed fix is made and tested.
2. **The bug loop**, in rounds (see The bug loop), until a stop sign shows.
3. **Structure again.** Run one more structure pass, on the whole change with its fixes: bug fixes are where special
   cases creep in. Triage it the same way. If its fixes change behaviour, run a bug round on them.

The review is done when the last stage is, every test passes or fails only as it did before the change, and you've
asked the user before committing.

## The structure pass

`codex exec review` looks for bugs, so the structure pass runs `codex exec` with a prompt of its own, in a read-only
sandbox. Write the prompt below to a file in your scratchpad, with `<change>` replaced by how to see the change:

- One commit: `git show <sha>`, and in the final pass also `git diff`, for the fixes on top of it.
- A series: `git diff <base>`, which includes uncommitted edits to tracked files, and `git status` for untracked ones.
- Uncommitted: `git diff HEAD` and `git status`.

```
Review the structure of the change shown by <change>, not its correctness: whether it's built into the code or bolted
on. First read the repo's own guidance on writing and reviewing code (AGENTS.md, CLAUDE.md, CONTRIBUTING.md,
DEVELOPMENT.md and the like, and the docs they point to), and apply it along with the list below. Read the code around
the change, not just the diff, to see what already exists.

Report every instance of these you find, even when the code works:

- A decision, condition, list or mapping made in more than one place, including across languages and processes.
- A type stretched to hold something it doesn't describe: a field only the new code reads, a placeholder value that
  only fills a field, a stand-in object whose methods all fail, a name or doc comment that no longer fits.
- Code that works around another part of the code rather than changing it: checking where its input came from,
  dropping what a producer gives, a comment explaining what another module does.
- A second way to do something the code already does, such as a second parser, retry loop or helper, or functions
  that differ only in their last step.
- A mismatch hidden from the type checker: a cast, a type widened until two types fit, a fallback that turns a
  mismatch into an empty value, a check loosened rather than replaced.
- Values that must agree but are computed separately and kept in step by comparison, or the same work done twice.
- Code in a module its job doesn't belong to, or tests in another module's test file.

Bugs, naming and formatting are covered elsewhere: keep to structure. For each finding, give its locations, what's wrong
with the structure, and the change that would fix it. List the findings, most significant first, as
`- [Major|Minor] <title> — <path>:<lines>`. Major means it will make later changes harder or lead to bugs. Minor means
the code would be tidier without it, but it works and stays easy to change.
```

Run it in the background as for a bug round:

```
codex exec -s read-only -m <latest astra> -c model_reasoning_effort='"high"' \
  -o <scratchpad>/codex-structure-<pass>.md - < <scratchpad>/structure-prompt.md \
  > <scratchpad>/codex-structure-log-<pass>.txt 2>&1
```

## Triaging structure

Triage each Major finding on its own. Take the Minor ones together: fix the cheap local ones, and list the rest to the
user in a line each, without probing them. Sort each finding into one of:

- **Fix**: local and in the change's scope, such as a function in the wrong module, a helper written twice, or a cast
  a better type can replace.
- **The user's call**: a restructure across modules, or one that undoes a design decision. Propose it: what moves
  where, what it removes, roughly how big it is, and whether it goes in a refactor commit before the change. Make the
  agreed ones before the bug loop.
- **Declined**: the structure is right for a reason the reviewer couldn't see, or the finding is only taste. Report
  why. If the reason isn't visible in the code, put it in a comment there: the next reader won't see it either.
- **Out of scope**: the structure was like that before the change. Report it; leave the code alone.

When the first pass finds more than a handful of Majors, or several that share a cause, the change's approach is the
problem, not each finding. Stop triaging them one by one. Group the Majors by cause, and propose to the user how to
reshape the change as a whole: which refactors go first, and what the change looks like on top of them. Once the user
decides, triage whatever the reshaped change still leaves.

Run two passes only, one at each end. Structure findings drift into taste faster than bug findings drift into extreme
values, so a structure pass doesn't loop. In the final pass, findings that are all Minor, naming or preference, or that
reverse the first pass's, mean the structure is settled.

## The bug loop

Each round:

1. **Run** a review (see Running a bug round). The first round covers the change with any structure fixes: if the
   change is committed and the fixes aren't, use `--base` with the change's base, which covers both. Every later round
   uses `--uncommitted`, with fixes left uncommitted between rounds. That covers only the fixes if the change was
   committed, and the change with its fixes if it wasn't. If the tree has edits outside the change when you start the
   review, ask before the structure pass: `--uncommitted` would pull them into later rounds.
2. **Read** the findings (see Reading a bug round).
3. **Triage** every finding, P3s included, into one of the five buckets (see Triaging bugs).
4. **Fix** the Fix bucket (see Fixing), with no new test or lint failures after each fix.
5. **Report** the round to the user in a line or two: what was real, and what was fixed, documented or declined, and
   why.
6. **Decide**: run another round, stop (see When to stop), or stop and ask (see When the code is fragile).

A round is done when every finding is in a bucket and every Fix is made and tested.

## Running a bug round

- Pick the scope flag:
  - `--commit <sha>`: one commit, even with later commits on top. Probes and fixes run on the current checkout: if the
    commit isn't in its history, ask where fixes go. A later commit may already have fixed a finding: check a finding
    at that commit before calling it Not real.
  - `--base <sha>`: everything since that commit, uncommitted edits to tracked files included. It leaves out
    untracked files unless you mark them with `git add -N`. Give the parent of the first commit to review a series.
  - `--uncommitted`: staged, unstaged and untracked changes.
- Leave out the optional positional prompt: with `--base` it makes `codex exec review` exit at once with code 2, and
  Codex finds the repo's docs anyway.
- Use the latest astra model at `high` reasoning effort or above. `codex debug models` lists the models as JSON, with
  the efforts each supports: pick the highest-numbered `gpt-*-astra`. Set the effort with `-c` (the value is TOML,
  hence the inner quotes).
- Run it with the Bash tool's `run_in_background`, from the repo root, writing the review and the log to files in your
  scratchpad:
  ```
  codex exec review --commit <sha> -m <latest astra> -c model_reasoning_effort='"high"' \
    -o <scratchpad>/codex-review-<round>.md > <scratchpad>/codex-log-<round>.txt 2>&1
  ```
  A round takes one to four minutes. Let `run_in_background` track it: a shell `&` inside the command means no
  completion notice arrives. To stop a run, stop its background task: `pkill -f "codex exec review"` also matches the
  Bash call's own shell.
- If a run ends early, read the log before assuming it reviewed anything: a refused argument shows only as a failed
  background task.
- While waiting on the user's answer to a question, if you've made fixes since the last round, run the next round in
  the background: it costs no time. It can't cover the fix the answer leads to, so review that in a round after it.
  Don't when there are no fixes since the last round, since the round would review nothing new, or when the question
  is about what the review should cover.

## Reading a bug round

- Read the review file. The log is long, 1,000 to 11,000 lines of the commands Codex ran: grep it, don't read it.
- The review is a summary paragraph, then one bullet per finding: `- [P1|P2|P3] <title> — <path>:<lines>`, then a concrete
  failure scenario and a suggested fix. P1 and P2 are bugs, P3 mostly wording. Judge by the scenario, not the
  priority: a finding that needs absurd input values gets P1 all the same.
- When a finding quotes numbers, find the probe Codex ran in the log (grep for the quoted value or the probe's name)
  and copy its inputs exactly, reading it before you run it. A probe rebuilt from the prose can miss what made it
  fail.

## Triaging bugs

Sort each finding into one of:

- **Fix**: real, and in the change's scope.
- **Document**: real but minor, or a limit not worth the code. Record it where the project keeps known gaps.
- **Not real**: the probe shows it can't happen. Report the evidence.
- **Out of scope**: it happens without the change too. Report it; leave the code alone.
- **The user's call**: the fix would change a requirement, trade one cost for another, or undo a design decision.
  Stop and ask, with measurements and a recommendation.

Before fixing:

- Reproduce the scenario as a probe. It shows whether the finding is real, and how big it is: it can be much worse
  than the example, or much milder.
- Check that the probe is a valid case. An input that no correct implementation could handle fails for reasons that
  aren't the code under review.
- Look for a common cause. Two findings with different suggested fixes can share one root, and the suggested fix
  isn't always the right one. Code ported from a reference implementation can carry the reference's flaws: when
  Codex finds one, improve on the reference rather than matching it.

## Fixing

- After each fix, run the tests and lints, and re-time anything performance-sensitive: a correct fix can make
  something many times slower without any test noticing.
- Make each fix's test go red without the fix: run it against the pre-fix file and against a targeted mutation. Copy
  the file to your scratchpad before fixing it; to check, copy the fixed file aside, put the pre-fix code back
  (keeping the new test, if it's in the same file), run, check the test ran, and put the fixed file back. Not
  `git show HEAD:` or `git checkout`: with fixes left uncommitted, HEAD isn't the pre-fix file, and both overwrite
  uncommitted work. Check the mutation applied (`grep -c`): a formatter can rewrap the line so a `sed` edit silently
  does nothing. Tests that pass against the old code are common, when the bug is second order on the test's input.
- Pick test inputs with no special symmetry. A fix tested on a symmetric case can pass by luck.
- Test fixtures that exercise every option and coupling the code allows catch errors a simple fixture hides.
- Give a random-input generator a cheap test that many seeds (say 1,000) all give valid inputs.
- Check each value, not an aggregate: a max can ignore a NaN, and zipping two lists passes with results missing.

## Requirements and wording

Codex attacks claims as hard as code. Write them so they hold:

- A requirement or doc that states a measured figure names what it was measured on. Codex will vary the test's
  inputs until the figure fails.
- State the measurements and link the doc that owns the general behaviour, rather than describing general behaviour
  you only measured once. A general rule ("the error grows with X") invites the next counterexample.
- Bound a requirement's inputs, relative to what they're used with. A promise of correctness over the whole input
  range invites extreme-value findings.
- Say what a check does, not what it's for, and say "about" for measurements.
- Describe rounding qualitatively. A quoted bound becomes the next round's target.
- Document rounding-level values in a quantity that's mathematically zero, and leave them as they are: every cleanup
  rule spawns findings both ways.

## When the code is fragile

Watch the pattern across rounds, not only each finding. If findings keep landing in the same code, each fix spawning
the next, or the fixes need ever more special cases, the code or its requirement is fragile, not unlucky. Stop
patching. Suggest a different way to do it, or a change to the requirement that makes the problem go away, with
measurements, and let the user decide. A documented known gap is often better than a more complex fix.

## When to stop

Keep going while rounds find real issues: the review is worth its cost. Stop when they're gone. The signs:

- Findings need inputs beyond what the code is used with: values near the limits of the number type, subnormals,
  coordinates far from the origin.
- Findings pick at the previous round's fix or wording rather than the change. A fix that broke something is a real
  finding, not a stop sign: fix it and run another round.
- Findings reverse an earlier round's own suggestion.
- Findings repeat ones already triaged as Document, Not real or Out of scope.
- A round finds nothing.

Most loops take 2 to 5 rounds, with most real findings in the first two. Even after many incremental rounds, a fresh
`--commit` review of the whole change, once it's squashed, can still find real things: offer one when the loop ends.
