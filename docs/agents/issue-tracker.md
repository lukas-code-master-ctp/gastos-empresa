# Issue tracker: GitHub

Issues and specs for this repo live as GitHub issues. Use `gh api` (REST) for all operations: it works both locally and in Claude Code cloud sessions, where `gh issue`, `gh pr` and `gh repo view` fail with a 403 because they use GraphQL.

`gh api` fills `{owner}/{repo}` from the clone's git remote.

## Conventions

- **Create an issue**: `gh api repos/{owner}/{repo}/issues -f title="..." -F body=@<file>`, with the body written to a file first. Add `-f 'labels[]=<label>'` per label.
- **Read an issue**: `gh api repos/{owner}/{repo}/issues/<n>`, and `gh api 'repos/{owner}/{repo}/issues/<n>/comments?per_page=100'` for its comments.
- **List issues**: `gh api 'repos/{owner}/{repo}/issues?state=open&per_page=100&page=1' --jq '.[] | select(.pull_request | not) | {number, title, body, labels: [.labels[].name]}'`, adding `&labels=<label>` as needed. The endpoint also returns PRs, hence the `select`. Read the next `page` while one comes back full.
- **Database id**: sub-issues and dependencies take the issue's numeric id, _not_ the `#number` or `node_id`: `gh api repos/{owner}/{repo}/issues/<n> --jq .id`.
- **Make an issue a sub-issue of a parent**: `gh api repos/{owner}/{repo}/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>`. List them with a GET on the same path. Without sub-issues, put `Part of #<parent>` at the top of the child body.
- **Blocking**: GitHub's **native issue dependencies**, the canonical, UI-visible representation. Add an edge with `gh api repos/{owner}/{repo}/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`. Where dependencies aren't available, fall back to a `Blocked by: #<n>, #<n>` line at the top of the child body. A ticket is unblocked when every blocker is closed.
- **Count open blockers**: `gh api repos/{owner}/{repo}/issues/<n> --jq .issue_dependencies_summary.blocked_by` (open blockers only; 0 means startable).
- **Comment on an issue**: `gh api repos/{owner}/{repo}/issues/<n>/comments -F body=@<file>`
- **Apply / remove labels**: `gh api repos/{owner}/{repo}/issues/<n>/labels -f 'labels[]=<label>'` / `gh api -X DELETE repos/{owner}/{repo}/issues/<n>/labels/<label>`
- **Close**: post the explanation as a comment, then `gh api -X PATCH repos/{owner}/{repo}/issues/<n> -f state=closed`.

Repo: `lukas-code-master-ctp/gastos-empresa`.

File issues only into the user's own repo. Never file into `mattpocock/skills` (the repo these skills come from) unless the user owns it. In a fork, `gh` can default to the upstream parent, so before creating the first issue of a session, check the target with `gh api repos/{owner}/{repo} --jq .full_name` and confirm it with the user if it is not their repo.

## Pull requests as a triage surface

**PRs as a request surface: no.** _(Set to `yes` if this repo treats external PRs as feature requests; `/triage` reads this flag.)_

When set to `yes`, PRs run through the same labels and states as issues, using these commands:

- **Read a PR**: `gh api repos/{owner}/{repo}/pulls/<n>`, its comments as for an issue, and `gh api repos/{owner}/{repo}/pulls/<n> -H 'Accept: application/vnd.github.diff'` for the diff.
- **List external PRs for triage**: `gh api --paginate 'repos/{owner}/{repo}/pulls?state=open' --jq '.[] | select(.author_association | IN("OWNER","MEMBER","COLLABORATOR") | not) | {number, title, author: .user.login, author_association, labels: [.labels[].name]}'`.
- **Comment / label / close**: the issue commands above work on PR numbers too.

GitHub shares one number space across issues and PRs, so a bare `#42` may be either: `gh api repos/{owner}/{repo}/issues/42` reads both, and only a PR has a `pull_request` field.

## When a skill says "publish to the issue tracker"

Create a GitHub issue.

## When a skill says "fetch the relevant ticket"

Read it as in **Read an issue** above.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a single issue with **child** issues as tickets.

- **Map**: a single issue labelled `wayfinder:map`, holding the Notes / Decisions-so-far / Fog body.
- **Child ticket**: an issue linked to the map as a GitHub sub-issue (see **Make an issue a sub-issue of a parent**). Where sub-issues aren't enabled, add the child to a task list in the map body and put `Part of #<map>` at the top of the child body. Labels: `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`). Once claimed, the ticket is assigned to the driving dev.
- **Blocking**: see **Blocking** under Conventions.
- **Frontier query**: list the map's open children (its open sub-issues, or the open issues in its task list), drop any with an open blocker (see **Count open blockers**, or an open issue in the `Blocked by` line) or an assignee; first in map order wins.
- **Claim**: `gh api repos/{owner}/{repo}/issues/<n>/assignees -f "assignees[]=$(gh api user --jq .login)"`, the session's first write.
- **Resolve**: comment the answer, close the issue, then append a context pointer (gist + link) to the map's Decisions-so-far.
