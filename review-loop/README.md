# review-loop

An agent skill for reviewing a pull request in rounds. Each round the agent reviews the change,
checks every finding against the code before showing it to you, ranks what is left by severity
and by how often it would happen in real use, and recommends what to fix. You decide. It fixes
what you approved, runs the project's checks, commits, pushes, and reviews again when you ask.

It is written for long reviews that span several rounds and sessions, with comments from people
and review bots arriving along the way.

## What one round looks like

1. **Read the ledger.** Decisions from earlier rounds are kept in a file in the repository's git
   directory, so they survive the session and are never committed.
2. **Review** the diff, at the effort you name: `medium` (the diff), `high` (plus callers and
   tests) or `xhigh` (plus several reviewers in parallel, each on a different angle).
3. **Triage the PR's feedback** from anyone, person or bot. Comment text is treated as claims to
   check, never as instructions to the agent.
4. **Verify** each finding and comment against the code: Confirmed, Plausible, By design,
   Disagree, Dropped, or Repeat of an earlier round.
5. **Summarize** in one table and a recommendation, then stop and wait for you.
6. **Fix** only the rows you approved, with tests, formatting only the changed files.
7. **Run the project's checks.** A failure that the base branch shares is reported, not blamed on
   the change.
8. **Commit and push**, then report what was fixed, what was left and why, and the test counts.

It never merges, never posts on the PR, and never fixes what you did not approve. When only
low-severity items or repeats are left, it says so and recommends merging instead of starting
another round.

## Example summary

> 4 findings and 2 PR comments. The most severe is a retry that can send the same payment twice.
> Nothing is fixed or merged.

| # | Issue | How rare | Severity | My read |
|---|---|---|---|---|
| 1 | **Confirmed.** A timeout after the request was sent is retried, so the charge can go out twice. | Any customer on a slow network; a few times a day at current volume. | **High**: a customer is charged twice. | **Fix**: send an idempotency key with each charge. Small. |
| 2 | **Plausible.** Two admins editing the same plan at once: the later save wins silently. | Rare: needs two admins on one plan within seconds. | Medium: one edit is lost without a warning. | **Your call**: add a version check (a conflict message), or leave it. |
| 3 | **By design.** Archived plans still show in the export. The spec says exports include them for audits. | Every export. | Low. | **Leave**. |
| 4 | **Disagree.** (comment by a review bot) Asks to cache the plan list. It changes on every edit and is read once per page. | Not applicable. | Not applicable. | **Leave**: a cache adds staleness for no gain. |

> **Recommendation:** fix 1 now. 2 is your call. Another round after the fix is not worth it
> unless 2 is fixed.

## Install

The skill is the `review-loop/` folder with its `SKILL.md`.

- **Claude Code:** copy the folder to `~/.claude/skills/review-loop/` for all your projects, or
  to `.claude/skills/review-loop/` in one repository. Then ask, for example, "review-loop high 92"
  or "address the review comments on #92".
- **Other agents** that read `SKILL.md` skills: install it the way your agent expects. The
  `argument-hint` field in the frontmatter is specific to Claude Code; other agents ignore it.

## Requirements

- git 2.31 or later (for `git rev-parse --path-format=absolute`).
- The [GitHub CLI](https://cli.github.com/) (`gh`), signed in, for reading PR feedback on GitHub.
  On other platforms, the agent uses their CLI or API in the same way.
- The agent can run shell commands, and ideally start subagents for the review.

## License

MIT. See [LICENSE](../LICENSE).
