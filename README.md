# hubverse-claude-skills

Shared [Claude Code skills](https://docs.anthropic.com/en/docs/claude-code/skills) for hubverse development workflows.

## Available skills

| Skill | Description |
|-------|-------------|
| [`dashboard-local-build`](skills/dashboard-local-build) | Build a hub dashboard locally end to end using the three-tool pipeline (predtimechart, predevals, site-builder), with optional swap-in of dev versions of any tool. |
| [`dashboard-smoke-test`](skills/dashboard-smoke-test) | Set up `smoke-test` branches across dashboard tool repos so a skill can be tested against dev versions, then verify and clean up. |
| [`hubverse-release`](skills/hubverse-release) | Walk through the hubverse R package release checklist end to end (version bump, NEWS, release branch and PR, optional CRAN prep, tag, GitHub release, post-release dev bump). |
| [`pre-review`](skills/pre-review) | Verify a change before asking for review: run the checks that apply, then independent correctness, parsimony, cold-reader and instruction-reader reviews by fresh agents, and report the evidence for the PR body. |
| [`respond-to-review`](skills/respond-to-review) | Answer review comments on your own PR: triage each comment, fix the work, re-read the rewritten parts with a fresh agent, and draft the replies, inline where an answer belongs to one line and in the main reply for wider changes. |
| [`explore-hub`](skills/explore-hub) | A prototype skill to help hub administrators explore a hub. See [explore-hub/README.md](explore-hub/README.md) for details. |

## Available agents

| Agent | Description |
|-------|-------------|
| [`hubverse-correctness-reviewer`](agents/hubverse-correctness-reviewer.md) | Finds bugs that a real caller or a real hub would hit, and runs code to confirm them. |
| [`hubverse-parsimony-reviewer`](agents/hubverse-parsimony-reviewer.md) | Checks whether a change is the smallest one that resolves its issue, and looks for existing code that already does part of the job. |
| [`hubverse-cold-reader`](agents/hubverse-cold-reader.md) | Reads the user-facing text as a team member who has not followed the work, and reports what would slow a reader down. |
| [`hubverse-instruction-reader`](agents/hubverse-instruction-reader.md) | Follows instructions written for Claude, such as skills and conventions, on realistic tasks, and reports where Claude would get stuck or do the wrong thing. |

## Setup

This repository is a Claude Code plugin, `hubverse`, with its own marketplace. Clone it to a directory you keep on `main`:

```bash
git clone git@github.com:hubverse-org/hubverse-claude-skills.git ~/hubverse-claude-skills
```

Then, in Claude Code, add the clone as a marketplace and install the plugin:

```
/plugin marketplace add ~/hubverse-claude-skills
/plugin install hubverse@hubverse-claude-skills
```

Claude Code reads a marketplace added from a local directory in place, without copying it ([Host a marketplace](https://code.claude.com/docs/en/plugins/host-marketplace)). The plugin therefore runs whatever that clone has checked out, from the next session or after `/reload-plugins`. Keep this clone, the install clone, on `main`. To work on the plugin, see Developing the plugin.

The skills and agents take the plugin's prefix: `/hubverse:pre-review`, `hubverse:hubverse-cold-reader`.

To update, pull the latest changes:

```bash
git -C ~/hubverse-claude-skills pull --ff-only
```

If you symlinked skills or agents from this repository into `~/.claude/skills` or `~/.claude/agents`, remove those links once the plugin is installed, so that each skill is loaded once.

## Shared conventions

[`conventions/hubverse.md`](conventions/hubverse.md) holds the hubverse conventions for Claude Code: code style, branching, PRs and issues, reviewing PRs, the project board, NEWS entries, comments and documentation, and testing.

To load them, add this line to your personal `~/.claude/CLAUDE.md`, or to a `CLAUDE.md` in the directory that holds your hubverse clones:

```
@~/hubverse-claude-skills/conventions/hubverse.md
```

Put personal preferences in that same file, alongside the import. They take precedence over the shared conventions.

The conventions point Claude to [hubverse-llm-index](https://github.com/hubverse-org/hubverse-llm-index) to find where things live in the org. Claude can read it from GitHub, but a local clone also tells Claude which repositories you have cloned. Clone it into the directory that holds your hubverse clones, then generate the list of clones:

```bash
cd <workspace>
git clone git@github.com:hubverse-org/hubverse-llm-index.git
python3 hubverse-llm-index/scripts/local_clones.py .
```

Re-run the last command after cloning more repositories.

## Developing the plugin

To try a change for one session, load a working clone in place of the installed plugin:

```bash
claude --plugin-dir <path to your working clone>
```

To use a branch in every session until you change it, install the plugin from GitHub, pinned to that branch, in place of the install clone:

```
/plugin marketplace add hubverse-org/hubverse-claude-skills#<branch>
/plugin install hubverse@hubverse-claude-skills
```

The plugin then runs the last commit of the branch that you pushed. To pick up newer commits, push them and run `/plugin marketplace update hubverse-claude-skills`. To go back to `main`, remove the marketplace with `/plugin marketplace remove hubverse-claude-skills` and add the install clone again.

To check the plugin and marketplace manifests in `.claude-plugin/`, run `claude plugin validate .` from the root of your working clone.

## Adding a new skill

1. Create a new directory under `skills/` with a `SKILL.md` file.
2. Open a pull request for review.
3. Once it is merged, team members get the skill when they pull their install clone (see Setup).

See the [Claude Code skills documentation](https://docs.anthropic.com/en/docs/claude-code/skills) for details on writing skills.
