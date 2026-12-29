# GitHub Issues

Use `gh` for issues and specs. Before the first write, verify
`gh repo view --json nameWithOwner` returns `Bogdao27/agent-kit`.
This repository is public. Keep private information out of issues.

**PRs as a request surface: no.**

- Publish with `gh issue create --title "..." --body "..."`.
- Read with `gh issue view <n> --json number,title,body,labels,comments`.
- Search with `gh issue list --state open --search "..."`.
- Update labels with `gh issue edit <n> --add-label ... --remove-label ...`.
- Explain the outcome with `gh issue comment <n> --body "..."` before `gh issue close <n>`.
- Use `--parent` and `--blocked-by` on creation. For existing issues,
  use `gh issue edit <parent> --add-sub-issue <child>` and
  `gh issue edit <child> --add-blocked-by <blocker>`.
  Work can start once all blockers are closed.

## Wayfinder

Use a `wayfinder:map` issue and child issues labelled `wayfinder:<type>`.
Claim the first open, unassigned child in map order with no open
blockers using `gh issue edit <n> --add-assignee @me`.
Comment with the answer, close the child and link the result
under `Decisions so far` in the map.
