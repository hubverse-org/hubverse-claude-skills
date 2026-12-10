---
name: pre-review
description: Verify a change before asking the team to review it. Runs the checks that apply to the change, then independent reviews by fresh agents (correctness, parsimony, cold reader, and an instruction reader for text written for Claude), and reports the evidence for the PR body. Use before saying work is ready for review, before drafting a PR body, and on each PR of a stack.
argument-hint: "[base ref or PR number] [related PR numbers...]"
---

Verify the change in the current repository before it goes to human review. Human reviewers spend their time on judgement. They should not be the first to find a bug, a missed path or an unclear paragraph.

Arguments: $ARGUMENTS. The first is the base ref or the PR number. Default to the merge base with `origin/main`. Any further numbers are related or stacked PRs.

Show the user each result once. Before the report, raise only what needs a decision for the work to go on. The report in step 5 is the only full summary, and it refers to decisions already made rather than repeating them.

## 1. Gather the inputs

- The diff against the base, and the list of changed files.
- The issue or issues the change resolves, read in full with their comments. Read the parent issue and any poster they cite.
- Related and stacked PRs, with their bodies and diffs.
- The PR body draft. Write it to a file in the scratchpad if it exists only in the conversation.
- If the PR is open, its CI runs: `gh pr checks <n>`, then `gh run view <run-id> --log` for each run. Read the logs of passing jobs too. A job can pass while logging an error from code the change touches.

## 2. Run the checks that apply

Decide which of these apply from the diff, the issue and the PR body. For each one that applies, do it and record the evidence. For each one that does not apply, say why in one line.

1. **Claims of coverage.** List every input, path and environment the change or its PR body claims to handle, for example:
   - inputs: "every hub", "each schema version";
   - paths: direct calls as well as calls through a wrapper such as `validate_model_data()`, and the argument values the real caller passes (such as `error = FALSE`) rather than only the defaults;
   - environments: `workflow_dispatch` runs and checkouts from a fork.

   Confirm that a test or a recorded run exercises each one. Run or test the missing ones, or narrow the claim.
2. **New or changed arguments of exported functions.** Test each argument omitted, passed as an explicit `NULL`, combined with each alternative argument, and malformed (wrong class, mismatched with the other inputs, missing a required column). Confirm that every skip and early return in the function is still reached.
3. **Stricter behaviour.** When the change can reject input that passed before, run the new rule against real hub data and report how many files fail, by hub. This applies to bug fixes too, such as starting to enforce a rule the config always declared: the data may already break it. Name the producer of each failing file, such as a team or a hub workflow, so it can be fixed before the release. Use local clones (see `local/clones.md` in the hubverse index), shallow sparse clones of `model-output/` and `hub-config/`, or a hub's public S3 mirror for large hubs. Cite any existing survey, such as one in a poster, in the PR body.
4. **Dependencies on other repositories.** For each change in another repository that this one needs, check whether it is released, not just merged. Say what a consumer that tracks `@main` or the latest release gets in the meantime, and state the merge and release order in the PR body.
5. **Claims of speed.** When the PR claims a speedup, benchmark every path whose cost changes: direct calls of each changed exported function, files that fail early, and inputs the change skips. When the PR combines more than one optimisation, measure each one on its own. Define every benchmark label used in the PR body.
   - **Vary what the cost depends on.** Read the old and new code and name what each one's cost grows with, which may not be file size. For example, compound task ID set detection grew with the number of samples, not the number of rows, and a benchmark file with few, long samples hid a slowdown of 30 s at 100,000 samples. Measure across that quantity, with a small script if the repository's benchmark holds it fixed, and file an issue to add it as a benchmark axis.
   - **Attribute each benefit to the part that delivers it.** When the change has separable parts, such as building a shared object and rewriting code that reads it, state what each part buys on its own. A rewrite of working code needs its own measured reason.
6. **Test rewrites.** Pair every removed snapshot or assertion with its replacement and record a verdict for each, as the conventions require.
7. **The same fault elsewhere.** For each bug fixed, search the whole package, and its siblings in the org where relevant, for the same pattern. Fix it, or file an issue and link it.
8. **User-facing additions.** Check that `NEWS.md` covers each user-visible change. Check that new exported functions link related ones with `@seealso`, and that related functions link back.
9. **Notification.** Decide whether hub administrators, modelers or maintainers of downstream tools need to hear about the change before or at release. They do when the change makes files fail that passed before, changes what an output or file contains, or needs anyone to act. A scan of some hubs does not cover every hub, so a change that can fail files anywhere needs an announcement even when the scan found no failures. If it does, draft an entry for the Announcements category of the org Discussions (https://github.com/orgs/hubverse-org/discussions) with a "What you need to do" row for each audience, and a short email for the mailing list (https://groups.io/g/hubverse) that links to it. Say in the PR body that the change needs announcing.
10. **Repository history.** For each line the change removes or loosens, such as a version pin, a guard or a skipped test, read its `git log -L` or `git blame` to find why it was added. Keep it unless that reason no longer holds.
11. **Documented behaviour.** When documentation states what the software does, build each example it gives and run it against the released or `main` version. Confirm every stated outcome and every count in the text or a table. Check claims about allowed values against the schema or the function's arguments.
12. **S3 classes and methods.** For each class or S3 method the change adds, including methods on classes an earlier PR added:
    - list the generics that dispatch on the class, and check them against the conventions on dispatch;
    - for a method on a class name another package could also set, such as `joint` or `quantile`, give an object from outside hubverse that class and confirm the method passes it on with `NextMethod()`;
    - modify an object of the class as a user would, with `dplyr::select()`, `dplyr::filter()` and `[`, and record what the class's methods do with the result.
13. **Site index.** In a package with a pkgdown site (`_pkgdown.yml`), run `Rscript --vanilla -e 'pkgdown::check_pkgdown()'`.

## 3. Run independent reviews

Spawn these agents in parallel with the Agent tool:

- `hubverse:hubverse-correctness-reviewer`, with the repository, the base, the issue and the related PRs.
- `hubverse:hubverse-parsimony-reviewer`, with the same inputs and the path to the hubverse index.
- `hubverse:hubverse-cold-reader`, with the path to the PR body draft and the files the change adds or edits.
- `hubverse:hubverse-instruction-reader`, when the change adds or edits instructions written for Claude, such as a skill, an agent definition, the conventions or a `CLAUDE.md` file. Give it those files.

Give each one the path to the conventions: `${CLAUDE_PLUGIN_ROOT}/conventions/hubverse.md`, or the changed `conventions/hubverse.md` when the change edits the conventions. Do not give them the reasoning behind the design, the alternatives that were rejected, or your own view of the change. A reviewer that knows why each choice was made tends to accept it.

## 4. Triage

- Reproduce each finding before acting on it. Some findings are wrong. Record why a finding was rejected.
- Fix the bugs and the cheap cleanups. For each fix, sweep the whole change for the same pattern.
- List refactors and redesigns as optional, each with what it would cost. Do not do them unasked.
- Raise any finding that changes the design with the user before changing the code.

## 5. Report

Report to the user:

- A table of each check in step 2 and each review in step 3, with what it found, what was fixed and what was rejected. Checks that found nothing share one line.
- The evidence to carry into the PR body: coverage of the claims, the real-hub results, the release order and the benchmarks, each in one or two lines. Do not repeat what the table already says.
- The optional refactors, with their costs.

Do not say the work is ready for review until the user has seen this report.
