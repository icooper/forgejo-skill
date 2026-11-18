# Forgejo REST API skill

An agent skill for working with issues, pull requests, reviews, CI runs, releases, and
repositories on Forgejo or Codeberg over HTTPS. Its installed name is `forgejo`.

## Setup

The examples use Bash, curl 7.82 or later, and jq. Set `FORGEJO_TOKEN` in the agent's
environment for private reads and writes. Set `FORGEJO_USERNAME` to the expected login.
The skill sends the token in the HTTP authorization header and can read public data
anonymously. Tokens can be created in the target instance's **Settings → Applications**
with the scopes needed for the task. [Forgejo API usage](https://forgejo.org/docs/latest/user/api/usage/)

Give the agent a repository URL or run it in a checkout with a Forgejo remote. For example,
ask “List the open issues in this repository” or “Check CI on pull request 34.”

The [skill](skills/forgejo/SKILL.md) covers authentication, target selection, and
pagination. The [endpoint recipes](skills/forgejo/references/api.md) cover common
reads and writes. Each instance publishes its own API reference at `/api/swagger`.

## Install

From the project where you want to use the skill, give your agent this instruction.

> Install the forgejo skill for this project. Clone `git@git.icoop.dev:vertekta/forgejo-skill` and copy the entire `skills/forgejo` folder into your project's skill directory.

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
