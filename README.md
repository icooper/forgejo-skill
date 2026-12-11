# Forgejo REST API skill

An agent skill for working with issues, pull requests, reviews, CI runs, releases, and
repositories on Forgejo or Codeberg over HTTPS. Its installed name is `forgejo`.

## Setup

The examples use Bash, curl 7.82 or later, and jq. The skill requires
`FORGEJO_TOKEN` for every API request, including public reads. On the target
instance, open **Settings → Applications → Generate New Token** and select the
scopes the task needs. [Forgejo API usage](https://forgejo.org/docs/latest/user/api/usage/)

For one session, enter the token at the hidden prompt in the Bash shell that will launch the agent.

```bash
read -rs -p 'Forgejo token: ' FORGEJO_TOKEN
printf '\n'
export FORGEJO_TOKEN
```

The token identifies the account. Set `export FORGEJO_USERNAME='your-login'`
only for tasks that need the configured login, such as verifying the expected
account. When a required variable is missing, the skill stops and explains how
to set it.

Give the agent a repository URL or run it in a checkout with a Forgejo remote. For example,
ask “List the open issues in this repository” or “Check CI on pull request 34.”

The [skill](skills/forgejo/SKILL.md) covers authentication, target selection, and
pagination. The [endpoint recipes](skills/forgejo/references/api.md) cover common
reads and writes. Each instance publishes its own API reference at `/api/swagger`.

### User-level credentials for local agents

If your repositories share a Forgejo instance, you can configure its token once
for your local agent. The settings below make the token available to commands
across projects. Use it only with the instance that issued it. If you work with
several instances, you can give the skill a trusted, Git-ignored `.env` for each
repository.

Replace the token placeholder locally. These files store the value in plain text,
so keep them out of version control and restrict access to your user account
(on macOS or Linux, use `chmod 600` on the settings file).

**Codex CLI and IDE extension.** In `~/.codex/config.toml`, add the token to
`shell_environment_policy.set`. If the table already exists, add the entry to
it. [Codex configuration](https://developers.openai.com/codex/config-basic/) · [Shell environment policy](https://developers.openai.com/codex/config-advanced/#shell-environment-policy)

```toml
[shell_environment_policy.set]
FORGEJO_TOKEN = "your-forgejo-token"
```

**Claude Code.** In `~/.claude/settings.json`, merge the token into the
top-level `env` object. [Claude Code user settings](https://code.claude.com/docs/en/settings) · [Environment variables](https://code.claude.com/docs/en/env-vars)

```json
{
  "env": {
    "FORGEJO_TOKEN": "your-forgejo-token"
  }
}
```

For tasks that need an expected login, add `FORGEJO_USERNAME` alongside the token
in the same table or object. Start a new agent session and ask it to run
`test -n "${FORGEJO_TOKEN:-}"` in its shell. An exit status of zero confirms the
token is available without printing it.

## Install

From the project where you want to use the skill, give your agent this instruction.

> Install the forgejo skill for this project. Clone `https://github.com/icooper/forgejo-skill` and copy the entire `skills/forgejo` folder into your project's skill directory.

The agent needs Git read access to clone the repository. If you already have a local
checkout, point the agent at its `skills/forgejo` folder. Choose the project
destination to share the skill with that repository, or the personal destination
to use it across your projects.

| Agent | Project destination | Personal destination |
| --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/forgejo/` | `~/.claude/skills/forgejo/` |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/forgejo/` | `~/.agents/skills/forgejo/` |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) | `.github/skills/forgejo/` | `~/.copilot/skills/forgejo/` |

Copilot can also use an existing Claude Code or Codex project installation.

For the manual commands below, keep a checkout at `~/src/forgejo-skill`. A
`git pull` there updates every installation symlinked to it. If you installed the
skill under its previous name, point the symlink at the new skill directory or
reinstall your copy.

```bash
git clone https://git.icoop.dev/vertekta/forgejo-skill.git ~/src/forgejo-skill
```

### Claude Code

For all your projects (personal skill):

```bash
mkdir -p ~/.claude/skills
```

```bash
ln -s ~/src/forgejo-skill/skills/forgejo ~/.claude/skills/forgejo
```

For one project only, so teammates get it too, copy it into that repository and commit it:

```bash
mkdir -p .claude/skills && cp -R ~/src/forgejo-skill/skills/forgejo .claude/skills/
```

Claude Code picks up new skills in existing skill directories without a restart. If
`~/.claude/skills` or `.claude/skills` did not exist when the session started, run
`/reload-skills` or start a new session.

To check: type `/forgejo` to load it explicitly, or just ask something like
"what issues are open on this repo?" in a Forgejo checkout and Claude should load it on
its own.

### Claude desktop and claude.ai

These take a ZIP upload instead of a folder on disk.

```bash
cd ~/src/forgejo-skill/skills && zip -r ~/Downloads/forgejo.zip forgejo
```

Then open **Customize → Skills**, click **+**, choose **Create skill → Upload a skill**,
and pick `forgejo.zip`. The ZIP must contain the `forgejo` folder at its top
level, which the command above does.

The examples require a shell with network access to the target Forgejo instance.

### Codex

Codex reads skills from `~/.agents/skills` (personal) and from `.agents/skills` in a
repository (project).

For all your projects:

```bash
mkdir -p ~/.agents/skills
```

```bash
ln -s ~/src/forgejo-skill/skills/forgejo ~/.agents/skills/forgejo
```

For one project only:

```bash
mkdir -p .agents/skills && cp -R ~/src/forgejo-skill/skills/forgejo .agents/skills/
```

Codex detects new skills automatically; restart it if the skill does not show up.
To check: run `/skills` to see the list, or mention it explicitly with `$forgejo`.

### Other agents

Any agent that supports the `SKILL.md` convention can use the same folder: place or
symlink `skills/forgejo` in that agent's skills directory. Agents without skill
support can still be pointed at `skills/forgejo/SKILL.md` as a reference document.

## Updating

```bash
git -C ~/src/forgejo-skill pull
```

Symlinked installs update immediately. Copied installs (project folders, ZIP uploads)
need the copy or upload repeated.
