# Forgejo API recipes

Use the Bash `api` function and `repo` path from [the skill](../SKILL.md). Replace sample issue and PR numbers with the repository-local `number` from Forgejo. Comments, reviews, releases, runs, and jobs have their own IDs.

## Issues and conversation

```bash
api "$repo/issues/12" | jq '{number, title, body, state, labels, assignees}'
api "$repo/issues/12/comments" | jq '.[] | {id, author: .user.login, body}'
api "$repo/issue_templates" | jq '.[] | {name, title, content, body}'
```

For a repository with an applicable issue template, fill in its sections in the body. Leave attestations for the user to make. This request creates the issue from a prepared Markdown file and returns its number and link.

```bash
jq -n --arg title "$title" --rawfile body issue.md '{title: $title, body: $body}' |
  api "$repo/issues" --json @- | jq '{number, html_url}'
```

| Task | Request |
| --- | --- |
| Post a general comment on issue or PR 12 | `POST $repo/issues/12/comments` with `{"body":"..."}` |
| Edit a comment | `PATCH $repo/issues/comments/{id}` with the replacement `body` |
| Close or reopen an issue | `PATCH $repo/issues/12` with `{"state":"closed"}` or `{"state":"open"}` |
| Apply labels | Look up IDs with `GET $repo/labels`. `POST $repo/issues/12/labels` with `{"labels":[3]}` adds labels. `PUT` replaces the whole set. |
| Set milestone or assignees | `PATCH $repo/issues/12` with a numeric `milestone` ID or an `assignees` array of logins. Preserve existing assignees when adding one. |
| Find issues across repositories | `GET /repos/issues/search` with `q`, `type=issues`, and `state` |
| Inspect issue dependencies | `GET $repo/issues/12/dependencies` lists prerequisites. `GET $repo/issues/12/blocks` lists issues it blocks. |

## Pull requests and CI

Create the PR in the **base repository**. Read its `default_branch` when the user hasn't specified a base. The head branch must exist on the forge. For a PR from a fork, use `fork-owner:branch` as the head. For a draft, use the instance's work-in-progress title prefix (commonly `WIP: `) and verify `draft` on the returned PR.

```bash
jq -n --arg title "$title" --arg base "$base" --arg head "$head" --rawfile body pr.md \
  '{title: $title, base: $base, head: $head, body: $body}' |
  api "$repo/pulls" --json @- | jq '{number, draft, html_url}'
```

```bash
api "$repo/pulls/34" | jq '{state, draft, merged, mergeable, base: .base.ref, head: .head.sha}'
api "$repo/pulls/34.diff"                         # unified diff, plain text
api "$repo/pulls/34/files" | jq -r '.[].filename'
api "$repo/pulls/34/reviews" | jq '.[] | {id, state, stale, dismissed, author: .user.login}'
```

For CI, query the PR's current head SHA. A PR can be mergeable while checks are pending. An empty status list means that no commit checks have been reported. When monitoring, refresh the PR head after new pushes and inspect the final status of each relevant check.

```bash
sha=$(api "$repo/pulls/34" | jq -er '.head.sha') || exit 1
api "$repo/commits/$sha/status" | jq '{state, checks: [.statuses[]? | {context, status, target_url}]}'
api "$repo/actions/runs" --get --data-urlencode "head_sha=$sha" | jq '.workflow_runs[] | {id, status, html_url}'
```

| Task | Request |
| --- | --- |
| Edit, close, or reopen a PR | `PATCH $repo/pulls/34` with the changed `title`, `body`, `base`, or `state` fields |
| Ask for a review | `POST $repo/pulls/34/requested_reviewers` with `{"reviewers":["alice"]}` |
| Submit a review | `POST $repo/pulls/34/reviews` with `event` (`COMMENT`, `APPROVED`, or `REQUEST_CHANGES`), `body`, and the reviewed `commit_id`. For inline feedback add a `comments` array with `path`, `body`, and `new_position` or `old_position` for the relevant line. |
| Read inline review comments | `GET $repo/pulls/34/reviews/{id}/comments` |
| Merge the reviewed revision | `POST $repo/pulls/34/merge` with e.g. `{"Do":"squash","head_commit_id":"<reviewed SHA>"}`. Use a merge method allowed by the repository and check the PR's `merged` field afterward. |
| Inspect an Actions run | `GET $repo/actions/runs/{run_id}/jobs`, then `GET $repo/actions/jobs/{job_id}/logs` for plain text |
| Run a workflow | `POST $repo/actions/workflows/{filename}/dispatches` with e.g. `{"ref":"main","inputs":{"target":"staging"}}`. Match the inputs declared by the workflow. |
| Re-run a workflow run | `POST $repo/actions/runs/{run_id}/rerun` |

## Releases and other resources

| Task | Request |
| --- | --- |
| Read a release by tag | `GET $repo/releases/tags/{tag}`. Use the response's numeric `id` for edits and asset uploads. |
| Create a release | `POST $repo/releases` with `tag_name`, `name`, and `body`. Set `target_commitish` for a new tag and `draft: true` for a draft release. |
| Upload a release asset | `api "$repo/releases/$release_id/assets" --form "attachment=@$file"` |
| Read branches, tags, or commits | `GET $repo/branches`, `GET $repo/tags`, or `GET $repo/commits` |
| Read a file at a ref | `api "$repo/raw/README.md" --get --data-urlencode "ref=$ref"` returns file bytes |
| List milestones or wiki pages | `GET $repo/milestones` or `GET $repo/wiki/pages` |
| Find repositories | `GET /repos/search` with `q`. Results are in `.data[]`. |
| Create a repository | `POST /user/repos` for the signed-in account or `POST /orgs/{org}/repos` for an organization. Set `name` and the intended `private` value. |
| Find people and teams | `GET /users/{username}`, `GET /orgs/{org}/members`, or `GET /orgs/{org}/teams`. Use the returned team ID with `GET /teams/{id}/members`. |

For other operations, search the instance schema by path and inspect the method's parameters, response, and referenced definitions. This query looks up repository Actions variables.

```bash
curl -fsS "${INSTANCE%/}/swagger.v1.json" |
  jq '.paths["/repos/{owner}/{repo}/actions/variables/{variablename}"]'
```
