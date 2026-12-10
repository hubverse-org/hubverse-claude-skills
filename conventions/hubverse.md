# hubverse conventions

Shared conventions for `hubverse-org` work. Import this file from a personal `CLAUDE.md` with one line:

```
@~/hubverse-claude-skills/conventions/hubverse.md
```

Personal preferences go in the importing file. Where a personal instruction conflicts with this file, the personal instruction wins.

## Code style

- R code follows the [tidyverse style guide](https://style.tidyverse.org) and the [tidyverse design principles](https://design.tidyverse.org). Where a repository's established conventions differ, follow the repository.
- [Make inputs explicit](https://design.tidyverse.org/inputs-explicit.html). Do not read environment variables or options inside a function body. Take them as arguments, with the read in the default: `path = Sys.getenv("GITHUB_STEP_SUMMARY")`. Note that top-level constants defined alongside the functions that use them are not hidden inputs.
- **Dispatch on hubverse S3 classes rather than checking for them.** A function that only accepts one hubverse class (such as `model_out_tbl` or `config`), for example a coercion to a subclass or an operation defined for that class, is an S3 generic with a method for the class and a `default` method that errors and points to the coercion function. Do not write an `inherits()` check at the top of a plain function. A method can still validate its input, because dispatch checks the class, not the object's validity. When introducing a hubverse class, decide at the same time which functions dispatch on it, so that other packages can add methods without changing the original functions. Decide also how the object behaves once its data changes. `dplyr` verbs and `[` keep the class and attributes, so an object can lose a column or rows that its class relies on and still carry the class.
- **Guard methods on class names that are not specific to hubverse.** A class such as `joint` or `quantile` can also be set by another package, and S3 dispatch would send its objects to our methods. A method on such a name checks `inherits(x, "model_out_tbl")`, or the hubverse class it belongs to, and otherwise returns `NextMethod()`.
- **Enumerate the values you branch on.** When code branches on a value from the config or the schema, such as an output type or a sample ID `type`, handle each allowed value explicitly and error on any other. Use `switch()` with an erroring default rather than `if`/`else`, so that a value added to the schema later fails loudly.
- **Fix the pattern, not the instance.** When fixing a bug, search the package for the same pattern and fix it everywhere, or file an issue for the rest and link it from the PR.
- Where these conventions differ from the [posit-dev/skills](https://github.com/posit-dev/skills) R skills, these conventions take precedence.

## Hubverse index

`hubverse-org/hubverse-llm-index` indexes every org repository, documentation page and linked resource. Use it to find where something lives instead of searching the org. Read it from a local clone if there is one. Otherwise start from `https://raw.githubusercontent.com/hubverse-org/hubverse-llm-index/main/llms.txt`.

- `overview.md`: concepts, how the pieces fit, which repository does what.
- `llms.txt`: every repository, docs.hubverse.io and hubverse.io page, and each package site's own `llms.txt`.
- `catalog/repos.json`: per repository, the repo, issues, README, docs and `llms.txt` URLs.
- `local/clones.md`: which repositories are cloned locally, and where. It exists only in a local clone, is not committed, and is generated with `python3 scripts/local_clones.py <workspace>`, where `<workspace>` is the directory that holds the hubverse clones.

### Reading other repositories

A local clone's working tree shows whatever branch was last checked out, at whatever point it was last pulled. Read another repository through git refs instead:

- Fetch the hubverse remote before reading. This is the remote that points at `hubverse-org`, usually `origin`, and `upstream` in a fork. `git -C <clone> remote -v` shows which.
- Read from that remote's `main` by default.
- Read an open PR's branch when the current work depends on it or is stacked on it. `gh pr list --repo hubverse-org/<repo>` shows what is open.
- Read a branch, local or remote, through git, not through the working tree. The exception is the user's own uncommitted work in another local clone, when the current task depends on it. That work exists only in the clone's working tree, and `git -C <clone> status` shows it.
- Read files through the GitHub API only for a repository with no local clone.
- Do not change the checkout of another clone. To run code from a branch, add a temporary worktree. For a branch other than `main` or the user's own, ask the user first whether they trust it.

| Need | Command, in the existing clone |
|---|---|
| Update the clone's copy of the remote | `git -C <clone> fetch <remote>` |
| Read or search `main` | `git -C <clone> show <remote>/main:<path>`, `git -C <clone> grep <pattern> <remote>/main` |
| Fetch an open PR's branch, including from a fork | `git -C <clone> fetch <remote> '+pull/<n>/head:refs/pr/<n>'` |
| Read, search or diff that branch | `git -C <clone> show refs/pr/<n>:<path>`, `git -C <clone> diff <remote>/main...refs/pr/<n>` |
| Read a local branch | `git -C <clone> show <branch>:<path>` |
| Read a repository with no clone | `gh api -H 'Accept: application/vnd.github.raw' 'repos/hubverse-org/<repo>/contents/<path>?ref=<ref>'`, where `<ref>` is a branch, or `refs/pull/<n>/head` for an open PR, including one from a fork |

None of these commands changes the checkout, so they are safe while the user or another session is working in the clone.

## Branching

- Branch off `main` (synced to remote first: `git fetch` / pull latest) by default, unless a different branching approach has been agreed for a given repo.
- Branch naming convention: `initials/description/issue_no` (e.g. `ak/enable-cloud-mirroring/7`). A small change with no issue drops the number (`ak/examples-conventions`), and its PR carries the context. Do **not** use `feat/` / `fix/` style prefixes.

## Committing

- **Do not commit until the user has reviewed the work and said to commit.** Finishing an implementation, or the user approving a plan, is not approval to commit. Leave the changes in the working tree, say they are ready for review, and wait. Never bundle a `git commit` into a command that does something else the user asked for (a file fix, a test run): a commit stops being reviewable once it is made.

## Opening PRs and issues

- Before opening a PR in an R package, run these and fix what they report:
  - `air format <files>` on the changed R files;
  - `lintr::lint("<file>")` on each changed R file;
  - the package tests, `devtools::test()`;
  - `pkgdown::check_pkgdown()`, in a package with a pkgdown site (`_pkgdown.yml`). It checks `_pkgdown.yml` without building the site: every reference topic and article is in the site's index, and the site URL matches `DESCRIPTION`. A topic or article missing from the index fails the site build in CI.

  Run lintr, the tests and `check_pkgdown()` with `Rscript --vanilla`. `R CMD check` and CI run the tests without the user's startup files, so a package attached in `.Rprofile` can hide problems that CI reports. Note that `--vanilla` also skips `.Renviron`. Set a variable that the tests need, such as `GITHUB_PAT`, in the shell.
- Before asking for review, run the [`pre-review`](../skills/pre-review/SKILL.md) skill. It runs the checks that apply to the change and three independent agent reviews, and reports the evidence the PR body needs.
- Always draft the full PR/issue **title and body first and show them to the user for review**. Only open (`gh pr create` / `gh issue create`) after the user confirms the actual text. Treat "open the PR/issue" as approval to proceed **once the user has seen the body**, not a licence to publish text they have not read. A PR/issue is outward-facing (visible to the team, tags people) and hard to walk back.
- A PR body has three parts. A trivial PR gets the first part only. A long body is hard to take in when a reviewer first opens it, so everything after the first two parts is collapsed.
  1. **Summary**: one or two paragraphs that a teammate who has not followed the work can read in a minute. Open with the wider effort the PR belongs to, or the problem: what users were doing, and what went wrong. Then say what the PR does about it. End with the `Resolves #n` line, and say here if the PR needs another merged first.
  2. **What to check** (`### What to check`): where a reviewer should look, in reading order, user-facing content first. Give each item in the form that is easiest to view:
     - the rendered documentation, linked at the page in the PR's pkgdown preview, not the source file;
     - the messages and printed output users see, linked to the snapshot file at the PR's head commit, or shown as a short example in the body;
     - the few code lines to read closely, as `file:line`;
     - any behaviour change, with its consequence and the evidence for it, such as how many real hubs newly fail.

     Where an example in the body helps a reviewer read an item, point to it from the item. Ask the reviewer a question only where their judgement is needed. Do not list settled design as something to check.
  3. **Everything else**, inside `<details><summary>Details</summary>` … `</details>`, in this order and only as far as the change warrants:
     - **How the pieces fit**, when the change adds or reshapes more than a couple of functions, or when what the code does depends on several conditions in combination:
       - the object or entry point the change revolves around, and its shape;
       - a table of new functions, each with what it does and what uses it;
       - a table of existing functions whose role changed, with before and after;
       - a call tree showing how they connect;
       - a condition tree, where the outcome depends on several conditions in combination. Show each path from the conditions to its outcome (the error, value or action), and mark the paths the change adds or alters. Follow it with a short list of what happened on the altered paths before the change;
       - a reading order.

       This maps the change, not the files. Describe mechanical changes repeated across files once, in the reading order.
     - **Tests and verification**: what the tests assert, and for a bug fix, that they fail on `main`. Back every claim the PR makes with evidence in one or two lines: the inputs and paths covered, results on real hubs for stricter behaviour, benchmarks for each path whose cost changes, and the merge and release order across repositories.
     - **Who needs to know**, when hub administrators, modelers or maintainers of downstream tools have to hear about the change: what they will notice, what they need to do, and a link to the announcement draft.
     - **Out of scope**: links to filed issues. Do not list future work as prose.

  Do not walk the diff file by file. The diff view does that.
- **Examples in a PR body** show the change as a user meets it: the output a user would see, on real data where possible, such as a round from a real hub or model output from hubExamples. Several examples go from the simplest to the most involved and share one fixture (see Sequences of examples). Define each term and label that a tree or table uses before it.
- Keep `file:line` references in the PR body and inline comments current as the code changes.
- Record a decision in Details, or as an inline comment at the line it concerns, when it rests on something the diff does not show, such as a check in another package. This covers findings from local review that were rejected for that reason, so that a later reviewer or agent does not raise them again. State the fact the decision rests on, not the discussion. Leave out decisions a reviewer can judge from the diff: recording them only primes a fresh review to accept them.
- **Inline comments on your own PR** give reviewers implementation context where it reads best next to the code: why a piece is shaped the way it is, how two changed pieces connect, or where to start reading. Unlike code comments, they may explain what changed and why. On a larger change, they let a reviewer skim the code and stop only where it matters. Use them sparingly, on the few places that carry the change, and do not repeat the PR body. Draft them with the PR body for the user to review, then post each with:
  ```sh
  gh api repos/{owner}/{repo}/pulls/{number}/comments \
    -f body='<comment>' -f commit_id=<head sha> -f path=<file> -F line=<line> -f side=RIGHT
  ```
- **Do not hard-wrap PR or issue bodies.** Write each paragraph as one long line and let GitHub wrap it. Manual line breaks at ~80 characters render as a narrow column that wastes vertical space and is harder to read, and they make later edits messy. This applies to the body prose only. Keep the line breaks that carry meaning in fenced code blocks, tables and lists.
- Express issue **relationships through GitHub's native links via the API**, not prose. Use **sub-issues** for a tracking/epic issue and its children, and **dependencies** for blockers. Do **not** write "sub-issue of #X", "part of #X", "depends on #Y", or a checklist of children into an issue body or comment. Do not replicate in text a relationship the API can hold, unless it is genuinely unavoidable (e.g. marking a duplicate, or the API rejecting a link). Both endpoints take the issue's **database id** (`gh api repos/{owner}/{repo}/issues/{number} --jq .id`), passed with `-F` so it is typed as an integer; both work cross-repo within the org.
  ```sh
  # add a sub-issue to an epic
  gh api -X POST repos/{owner}/{repo}/issues/{epic}/sub_issues -F sub_issue_id={child_id}
  # remove a sub-issue
  gh api -X DELETE repos/{owner}/{repo}/issues/{epic}/sub_issue -F sub_issue_id={child_id}
  # mark one issue as blocked by another
  gh api -X POST repos/{owner}/{repo}/issues/{blocked}/dependencies/blocked_by -F issue_id={blocker_id}
  ```

## Reviewing PRs

A human review spends its time where judgement matters most, and leaves line-by-line checking to an agent.

1. **Understand the change at a high level.** What problem does it solve or what feature does it add, what had to change to achieve that, and how do the pieces fit together. The PR body and the author's inline comments are the starting point.
2. **Review documentation with two hats on.** Spend the most time on user-facing documentation: roxygen docs, vignettes, NEWS entries, and error and warning messages. Read them as a user would, and check that what the user sees is clear and sensible (see NEWS / changelog entries). Then read developer-facing documentation, such as code comments and `@noRd` docs, as the next person to edit the code (see Comments and documentation).
3. **Leave detailed code review to an agent review**, for example Claude Code's `/code-review`. The reviewer still needs to understand what each piece of the change is and why it is there, even when they do not check it line by line. On larger changes, skim the code and read closely only where the author's inline comments point.

When asked to help with a review, write a reviewer's guide in the same order. Start with the change and how its pieces fit, as a PR body's "How the pieces fit" section does, and build it if the PR body lacks one. Where the change's behaviour depends on several conditions in combination, include a condition tree as described there, rather than a table that names a group of cases without saying which. Then cover documentation, user-facing first, with the question the reviewer has to answer for each. Then code, separating what to read closely, with `file:line` references, from what to skim. End with the decisions the reviewer has to make.

## Responding to reviews

- **A reviewer's question is answered in the reply, or with a very concise note in the code. Never with paragraphs.** Add a detailed comment only when the review uncovered significant difficulty in understanding the code, not because a question was asked. Confusion about an internal function is best addressed with `@noRd` roxygen documentation on that function, not with block comments at the call site.
- **A misreading of correct text is a clarity bug.** Fix the text, and explain the intended meaning in the reply.
- **When a comment can be read two ways, write a reply that holds under both.** When explaining why something happens, start from its cause, such as the configuration or input that drives it, before the specific case.

## Merging PRs

- Merge with a **merge commit** (`gh pr merge --merge`, GitHub's "Create a merge commit"), which lands as `Merge pull request #NN from ...`. Do **not** squash-merge (no `--squash`) and do not rebase-merge unless agreed for a specific repo.

## Project board

All transitions below use the "hubverse Development overview" project (org project #3): project id `PVT_kwDOBtSuRs4ARi5R`, Status field `PVTSSF_lADOBtSuRs4ARi5RzgLNCAE`. `$item` is the project item id, as returned by `gh project item-add` or found via `gh project item-list 3 --owner hubverse-org`.

| Status | Option id |
|---|---|
| Needs clarification | `75abb669` |
| Wishlist | `4c3bb079` |
| Todo | `f75ad846` |
| Up Next | `ad06e1ff` |
| In Progress | `47fc9ee4` |
| Ready for Review | `3bd9ef5a` |
| Reviewed/Awaiting Changes | `0bf178f5` |
| Changes Made / Awaiting approval | `6e95b446` |
| Reviewed/Ready to Merge | `d291820a` |
| Done | `98236657` |
| On hold | `8d4f93e4` |

```sh
gh project item-edit \
  --project-id PVT_kwDOBtSuRs4ARi5R \
  --id "$item" \
  --field-id PVTSSF_lADOBtSuRs4ARi5RzgLNCAE \
  --single-select-option-id <option-id>
```

- **Issue opened** in a `hubverse-org` repo: add it to the project with Status = **Todo**. Do this for every issue created there, without being asked.
  ```sh
  item=$(gh project item-add 3 --owner hubverse-org --url <issue-url> --format json --jq '.id')
  ```
- **Work starts** (branch created, implementation begun, or the user says they are picking it up): move the issue's card to **In Progress** and assign the issue to the person doing the work. Do this **at branch creation, before opening a PR**.
  ```sh
  gh issue edit <issue-url> --add-assignee @me
  ```
- **PR opened with a linked issue** (e.g. body says "Resolves #46"): GitHub **automatically** moves the issue's card to **Ready for Review**. Do not set it, do not override it back to In Progress, and do not add the PR to the project separately.
- **PR opened with no linked issue**: add the PR itself to the project with Status = **Ready for Review**.
- **Review submitted** on someone else's PR: if it requests changes, move the card to **Reviewed/Awaiting Changes**. If it approves, move the card to **Reviewed/Ready to Merge**. A review with comments only leaves the card where it is. The card is the linked issue's, or the PR's own when no issue is linked.
- **Review answered** (responses posted or changes pushed addressing the reviewer's comments): move the card for the linked issue/PR to **Changes Made / Awaiting approval**.

## NEWS / changelog entries

- `NEWS.md` entries are **user-facing**: describe the change in terms of what a user observes.
  - **Include** observable behaviour and output: corrected values, what now appears in output files (including columns that appear/disappear or change name, and any conditions under which the output shape differs), changed errors/warnings. If a fix changes the output in some cases, say so. That is exactly what a user needs to know.
  - **Exclude** implementation mechanics: internal or upstream functions and their arguments, refactors, internal data-flow, and which upstream PR/version supplies something (e.g. do not write "the count now comes from `otherpkg::fn(flag = TRUE)`"). That belongs in the code and the PR, not NEWS.
  - **Rewording an error or warning is not an entry.** "Changed errors/warnings" above means a *changed condition*: a message a user now gets where they did not before, or no longer gets where they did. If the same input still fails in the same situation and only the prose is clearer, nothing changed for the user. The commit carries it; NEWS does not.
  - Keep it to the shortest clear statement, but do not drop a user-visible output change to make it shorter.

## Comments and documentation

Comments and docs are read by people who did not write the code, including colleagues who do not speak English as a first language. Write for them. The rules below apply to PR bodies, issues and posters too.

Clear and concise, but also **professional**: this is software documentation, and it should read like the reference docs and source comments of a well maintained package. Plain does not mean chatty or breezy. No jokes, no filler, no addressing the reader as "you" where a statement about the code will do, no rhetorical questions, no exclamation marks. Prefer the vocabulary a developer would expect to see over an everyday paraphrase of it, but only where that vocabulary is the accurate word rather than decoration.

- **One idea per sentence.** Do not stack subordinate clauses.
- **Explain a chain as a chain.** When several facts have to connect before a consequence makes sense, give each its own sentence and keep them in order: the situation, then the mechanism, then what follows. Do not open with the mechanism and assert the outcome, leaving the reader to reconstruct the middle. Put the fact the code actually depends on last, where it lands hardest.
- **Mark asides with "Note".** A comment often carries two registers: what a reader must know to use or change the code, and a detail that explains an obscure corner. Lead with the fundamental part, unqualified, and open the aside with "Note that" so the reader can see at a glance which is which and skip it if they do not need it. Do not open the main point with "Note", or the signal stops meaning anything.
- **Concrete over abstract.** Name the thing. "Leave out derived task IDs" beats "a derived value cannot separate rows the others leave together". In an example, use the names it uses (`horizon`, `location`) rather than set algebra such as "the task IDs the set leaves out".
- **Show a minimal, realistic example before the rule.** First set the scene: the configuration and who is doing what. Then give the smallest realistic example that shows the behaviour, with only the rows, task IDs and values it needs. The case that prompted the change is a good source for it, cut down to what the behaviour needs. Then state the rule in general terms, not in the terms of that case. Where the general form would need set algebra, state the rule in the terms of the example instead.
- **Use hubverse terms as docs.hubverse.io defines them.** For example, a compound task ID set is compound, and a task ID belongs to it or not. Prefer a term the page already uses over a new one. Define any other term, label or shorthand the first time it appears.
- **State data properties as what the rows show.** Not "a sample holds a single value of `horizon`" but "a sample has rows for only one `horizon`". Vague verbs such as "holds", "takes" or "carries" leave the reader to work out which rows and which values are meant. Use a different verb for each relation, such as "has rows for" and "is joint across". The same noun in both roles reads as circular.
- **Claim only what the software does.** Data does not "declare" or "mark" anything, so say what the tools do with it. Avoid "only", "never" and "always" unless the software enforces them.
- **State current limits, not workarounds for gaps an open issue will change.** Link the issue under "Out of scope" in the PR body.
- **Do not describe planned behaviour.** Write each sentence so that it stays true when the planned change ships. The direction belongs in the PR body.
- **Put an easy mistake in a caution box, apart from the rule.** Give the box a title that names the mistake, and aim it at one audience. Say why it is a mistake and, where it applies, why no check catches it.
- **Watch pronouns.** If "it", "they" or "them" could point at more than one thing in the sentence, repeat the noun instead.
- **Say why, not what.** The code already says what it does. A comment earns its place by giving a reason, a constraint, or a consequence that is not visible from the code. Identify the feature of the code being explained, then say as concisely as possible why it is that way.
- **Do not narrate the refactor.** A comment describes the code as it is now, not what it replaced, what it used to do, or what was tried. Describe current behaviour only where it might confuse a reader and needs additional context. Context about the change itself belongs in the PR body or an inline PR comment.
- **Account for the whole line.** A comment that describes only part of what the code below it does is wrong, not merely incomplete.
- **Do not explain what the reader already knows.** Standard R, common package functions, general programming ideas. Do not justify a choice nobody would question.
- **Name another function only if the reader has to act on it.** Not for colour, not for history. If two functions must be changed together, say that plainly and say which.
- **A title is a title.** `@title` names what the function is or returns. It is not a sentence about how it works.
- **Verbs must match the name.** Do not say a function "summarises" when it builds a table. Say what it produces and what uses it.
- **Keep comment lines under 80 characters.** `air` does not reflow comments and `.lintr` allows 120, so nothing else will catch this.
- **A documentation pass covers every changed file**, not a sample of them.

Worked example of the chain rule. Opens with the mechanism and asserts the outcome, so the reader has to work out for themselves why both sides hold `NA`:

> `%in%` matches `NA` to `NA`, as the grid join this replaced did. That is how a task ID a modeling task does not use passes: the config allows it only `NA`, and the submitted rows hold `NA` there too.

As a chain, marked as an aside, situation first and the load-bearing fact last:

> Note that a modeling task that does not use a task ID either lists it as null in the config or leaves it out, and config processing turns the expected value of both situations into `NA`. Correctly submitted model output carries `NA` in that column too. `%in%` matches `NA` to `NA`, unlike `==`, so those rows match.

Shorter is usually right. If a rewrite makes a comment longer, re-read it rather than continuing. A comment rewritten more than twice is usually one that should not exist. Refer back to an earlier explanation instead of restating it.

### Sequences of examples

When a page or section needs several examples, they should read as one story.

- **One running fixture.** Set up one configuration at the start of the section and use it in every example. Each extra fixture is something more the reader has to hold.
- **Start with the plain case, then change one thing at a time.** Say what changed from the earlier example, such as "the same rows, but a new sample ID at each horizon", so the difference carries the point.
- **Order examples by what they depend on.** A realistic case that combines two ideas comes after both.
- **Choose a base that later examples can extend**, such as a location or horizon the first example does not need yet.
- **Show a mechanism as data, or as a diagram of its steps.** Show what each step takes in and what it produces, such as a table with the column a step adds, rather than describing the steps.
- **Move supporting detail to the margin, where the format has one**, such as `{margin}` in hubDocs. A running summary or a side note that helps but interrupts the main thread goes there, with a title.
- **Give each visual encoding one meaning, and state it in the caption.** A colour, border style or word stands for one thing only.
- **Reset the scene where a reader may arrive without the setup**, such as a subsection that other pages link to. Do it in one clause, without repeating the setup.
- **Check each example against its source and run it.** An example adapted from a real case must still match that case, and every outcome the text states must be what the software returns.

## Testing (R)

- Never compute an expected value with the code under test (the same function, algorithm or schema). Use literals or fixtures.
- After adding a test for a change, break the code it covers once and confirm the test fails.
- Before opening a PR that replaces or rewrites tests, pair every removed snapshot or assertion with its replacement and record a verdict for each.
- Test the paths that callers take, not only the default one. For each new or changed argument of an exported function, test it omitted, as an explicit `NULL`, combined with its alternatives, and malformed. Confirm that existing skips and early returns are still reached.
- **Snapshot what users read, and assert everything else.** A snapshot tests text a user sees: an error, warning or message, or a print method's output. Check returned values, classes and structure with explicit expectations against literals. A snapshot of `str()` or of printed data shows only part of the values, and it breaks when R or a dependency changes its formatting. Add a snapshot because that output needs a test, not to give the PR something to show. Where several cases produce the same kind of output, one snapshot is enough, and the other cases assert the fields that matter, such as the error count.
- Keep test fixtures valid. A hub config built for a test must pass `hubAdmin::validate_config()`, unless the test is about an invalid config.
- Watch for assertions weaker than they look: multi-class `expect_s3_class()` without `exact = TRUE`, `ignore_attr`, checks of `head()` or of unique values only, `expect_true(length(x) > 0)`, warnings no longer asserted.
- Before using `testthat::local_mocked_bindings()` (or `with_mocked_bindings()`), read its docs / `vignette("mocking", package = "testthat")`. Do **not** reach for `.package = "otherpkg"` to mock a dependency called via `otherpkg::fun()`. The docs discourage it (it modifies a namespace we don't own and affects all callers). Instead import the function (`@importFrom otherpkg fun`), call it unqualified, and mock it in our own namespace with no `.package`.
