<!-- Generated for Claude Code by semantic-memory from semantic-memory/assets/rules/git-workflow.mdc.
     Edit the source and re-run the semantic-memory install; local edits
     here are overwritten. -->

# Worktrees, small commits, small PRs (profile: worktree-small-prs)

Every chat works in its own git worktree on a short-lived branch cut from
`main`. Work reaches `main` one issue or bead at a time, not one chat at a
time.

**The `latest` workstream is the exception.** If `printenv LATEST_WORKSTREAM`
prints `1`, this checkout is the owner's read-only seat on `origin/main`.
Only these rules apply there, not the numbered steps below:

- Stay on the `main` branch. Never create a worktree or another branch.
- Don't edit tracked files, commit, push, run tests or review PRs. Tests and
  reviews run in the agent workstreams and in `rev`.
- Don't pull or reset: a timer and each session start keep the checkout at
  `origin/main`. If the session start prints a `latest:` line saying local
  changes were discarded, quote it to the user.
- Work you find becomes an issue for the agent workstreams, so it still
  reaches `main` through a reviewed PR. File it, but don't claim it.

1. **One worktree per chat, based on `main`.** Before the first edit, check
   `git worktree list` and `git branch --show-current`. If you are in the main
   checkout, create your own from the default branch, not from whatever is
   checked out: `git fetch origin` then
   `git worktree add .claude/worktrees/<topic> -b claude/<topic> origin/main`
   (use `main`/`master` if there is no remote). Do not base a branch on
   another feature branch unless the user asks for a stacked branch. Never
   edit inside another chat's worktree, and never switch branches, stash or
   reset in the main checkout.
2. **One issue or bead per branch.** A branch carries one issue or bead.
   Unrelated fixes you notice become new issues or beads, not extra commits
   here. To start a different one, ship this branch first (step 7), then cut
   a new branch from the updated `main`.
3. **Commit small and often.** One logical change per commit, made as soon as
   that step works (a file added, a test passing, a doc section updated).
   An issue or bead normally has several commits. No need to ask before
   committing on your own branch. Ask before committing directly on
   `main`/`master`.
4. Message: `<bead-id>: <what this commit changes>` for a bead, or
   `<what this commit changes> (#<n>)` for an issue (drop the id if there is
   none). Close an issue or bead only when its work, evidence and quality
   gates (tests/lint/build) are complete.
5. Stage explicit paths (`git add <paths>`), never `git add -A` or `git add .`.
   If the tree has changes that are not yours, leave them out.
6. Never use `--amend`, `--force`, or `--no-verify`. If a hook fails, fix the
   cause and make a new commit.
7. **Ship when the issue or bead is done, not when the chat ends.** To ship is
   to push the branch and open its PR, or to update the PR once a review has
   been addressed. In a cloud workstream (`printenv CLOUD_WORKSTREAM` prints
   `1`), ship without asking, but never push to `main`/`master`. Anywhere
   else, propose it and push only after the user says yes. Every PR is
   reviewed, and nobody merges their own: once the reviewer App approves it,
   the reviewer workstream `rev` merges it where `rev` runs; otherwise the
   user does.
8. **Size limit.** Check `git diff --shortstat origin/main...HEAD`. If the
   branch passes about 400 changed lines of code, not counting generated files
   or assets, stop at the next working commit and ship what is there (step 7),
   even mid-issue or mid-bead. Split the rest into a follow-up issue or bead.
9. **No stale branches.** At the start of a chat, if your branch already has
   commits not on `main` (`git log --oneline origin/main..HEAD`), say so and
   ship them (step 7) before starting new work. If the user declines a
   proposal to ship, say that the branch will keep growing, and propose again
   when the next issue or bead is done.
