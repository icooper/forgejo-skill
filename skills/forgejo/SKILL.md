---
name: forgejo
description: Use the Forgejo REST API to work with repositories on Codeberg and self-hosted Forgejo instances. Use for issues, pull requests, reviews, CI checks, releases, and repository or organization management, including when the target is identified by a Forgejo git remote.
---

# Forgejo REST API

Use the instance's `/api/v1` endpoints for forge operations. Use Git for local work such as fetching a PR branch or pushing commits before opening a PR.

## Connect to the repository

Use the repository URL the user supplied. In a checkout, use the relevant Git remote to identify the owner and repository. For example, both `https://git.example.org/team/app.git` and `git@git.example.org:team/app.git` refer to `team/app`. Use the HTTPS web address for the instance, including any deployment subpath. An SSH alias or port can differ from the web address.

Use `FORGEJO_TOKEN` only on the instance it belongs to. The token identifies the account. The repository owner can be another user or an organization.

## Check credentials before making requests

Keep shell tracing off. Use the exported credentials, or load them into the request shell from a trusted `.env` supplied by the user. Run this check in the same Bash session, including for public reads.

```bash
: "${FORGEJO_TOKEN:?Create a token under Settings → Applications on the target Forgejo instance and export FORGEJO_TOKEN in the agent environment.}"
```

Only when the task needs the configured login (for example, to verify the expected account), also run this check.

```bash
: "${FORGEJO_USERNAME:?Set the expected login with export FORGEJO_USERNAME='your-login' in the agent environment.}"
```

If a required variable is unset or empty, stop and give the user its setup instructions. For the token, show the user how to enter it privately in the Bash shell that launches the agent.

```bash
read -rs -p 'Forgejo token: ' FORGEJO_TOKEN
printf '\n'
export FORGEJO_TOKEN
```

Keep the token out of chat and command output. Wait for the credentials before continuing. Do not fall back to anonymous requests, `fj`, `tea`, or other Forgejo or Gitea tools.

Set the target once per Bash session. The examples use curl 7.82+ and jq.

```bash
INSTANCE=https://git.example.org
REPO=team/app
API="${INSTANCE%/}/api/v1"
repo="/repos/$REPO"

set -o pipefail
api() {
  local route=$1
  shift
  : "${FORGEJO_TOKEN:?Export FORGEJO_TOKEN in the agent environment before making a request.}"
  curl --disable --silent --show-error --fail-with-body --globoff \
    --header @<(printf 'Authorization: token %s\n' "$FORGEJO_TOKEN") \
    "$@" "$API$route"
}
```

The header is passed through a file descriptor so the token stays out of curl's arguments and standard input stays available for request bodies. Pass paths relative to `/api/v1` to `api`.

```bash
api "$repo" | jq '{full_name, default_branch, html_url}'
api "$repo/issues?state=open&type=issues" | jq '.[] | {number, title, html_url}'
api "$repo/pulls?state=open" | jq '.[] | {number, title, html_url}'
```

To check the account when both variables are set, run `api /user | jq -e --arg name "$FORGEJO_USERNAME" '.login == $name'`. The token needs user-read access for this check. A repository-scoped task can go directly to its repository endpoint.

## Make and verify requests

- For paginated endpoints, start with `page=1&limit=50`. Use `--dump-header` with a separate file to read the `Link` header. For a complete list, request each successive page on the same instance while `rel="next"` is present. If the endpoint supports `page` but omits pagination headers, continue until its result list is empty. The server may cap the page size.
- Use `--get --data-urlencode "q=$query"` for search text. URL-encode dynamic path segments such as tag names. Build JSON from variables with `jq -n --arg` and from multiline files with `--rawfile`. Pipe the result into `api "$route" --json @-`.
- For a requested write, check the target repository and issue, PR, or ref. Capture the returned number, ID, or URL. Some successful writes return HTTP 204 with an empty body. After a timeout or a partial multi-step write, read back the state before retrying a create, comment, dispatch, or merge.
- On 401, check token validity. On 403, check scopes and repository permissions. A 404 can also mean a private resource or a disabled feature. For 409 or 422, inspect the response message and current state. On 429, honor `Retry-After` when supplied.

Use the [endpoint recipes](references/api.md) for issue and PR writes, reviews, merge checks, Actions, releases, and other repository resources. For version-specific operations, inspect the instance's Swagger UI at `$INSTANCE/api/swagger` or its schema at `$INSTANCE/swagger.v1.json`.

```bash
curl -fsS "${INSTANCE%/}/swagger.v1.json" |
  jq '.paths["/repos/{owner}/{repo}/pulls/{index}/merge"].post, .definitions.MergePullRequestOption'
```
