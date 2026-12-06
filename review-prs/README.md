# review-prs

An agent skill for maintainers reviewing other people's pull requests in a batch. It finds which
PRs had activity, reviews each one in parallel, checks every finding against the code, ranks what
is left by severity and by how likely it is in real use, and drafts a status and a message for
each PR in your voice. It posts only what you name.

Its sibling, [review-loop](../review-loop/), is for your own PR: fix, commit, push, review again.

## What one pass looks like

1. **Read the ledger.** What was reviewed and posted before is kept in a file in the repository's
   git directory, so "which had movement since our reviews?" works a day later.
2. **Pick the PRs.** From a list you give, or a time window minus the authors you leave out. Each
   one is grouped by what moved: the author pushed or replied, only your review moved it, or bots.
3. **Review each PR** with its own read-only reviewer in an isolated worktree, at the effort you
   name: `medium` (the diff), `high` (plus the code around it and earlier feedback) or `xhigh`
   (several reviewers per PR, each on a different angle). Each one checks that the PR still merges
   with the current base. Code from authors outside the repository is only read, never run,
   unless you allow it.
4. **Verify** every finding against the code again before it can go out under your name, and
   check across PRs for overlaps and conflicts.
5. **Rank** everything by severity and likelihood.
6. **Draft** a status (approve, request changes or comment) and a message per PR, each in its own file.
   Approvals also name what would still block the merge, such as unsigned commits. When you
   already approved and the new push only did what you asked, it says your approval stands and
   drafts nothing. A push after your approval is compared tree to tree, so a re-signed or rebased
   branch isn't mistaken for new code.
7. **Post** only the PRs and statuses you name, each from the file you saw, and return the links.

It never posts, approves or merges anything you did not name.

## Example status table

| PR | Status | Why |
|---|---|---|
| #101 | **Request changes** | The new validation is skipped on the first request after a restart; conflicts with the base in several files. |
| #102 | **Comment** | Everything from the last review is addressed; the rebase has to keep a change that landed on the base since. |
| #103 | **Approve** | Nothing blocking left. One commit is unsigned and the base requires signed commits. |

## Install

The skill is the `review-prs/` folder with its `SKILL.md`.

- **Claude Code:** copy the folder to `~/.claude/skills/review-prs/` for all your projects, or to
  `.claude/skills/review-prs/` in one repository. Then ask, for example, "which PRs not from me
  had movement in the last 5 days?" or "review-prs high 803 790 589".
- **Other agents** that read `SKILL.md` skills: install it the way your agent expects. The
  `argument-hint` field is specific to Claude Code.

## Requirements

- git 2.38 or later (for `git merge-tree --write-tree`).
- The [GitHub CLI](https://cli.github.com/) (`gh`), signed in, with permission to review on the
  repository.
- The agent can run shell commands and start subagents, ideally in isolated worktrees.

## License

MIT. See [LICENSE](../LICENSE).
