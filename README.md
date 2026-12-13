# favorite-coding-skills

I use these skills with Claude Code and the Antigravity CLI (`agy`).
Keeping them in one repo makes it easy to share them across machines.

## Install

```sh
git clone <this repo> ~/projects/favorite-coding-skills
~/projects/favorite-coding-skills/install.sh
```

`install.sh` symlinks each `skills/<name>` into two folders:

- `~/.claude/skills/<name>` (or `$CLAUDE_CONFIG_DIR/skills`) for Claude Code;
- `~/.gemini/config/skills/<name>` for Antigravity: the CLI, the app and the
  IDE all read it.

If you add or remove a skill, rerun `install.sh` to update the links.
The script removes broken links that point back into this repo’s `skills/`
directory. If `agy` is already running, run `/skills reload` afterward.

Edits you make through either link change the files in this repo.
Commit and push from here.

`recap` can only search chats from the agent you’re using. In Antigravity,
it reads the CLI’s local databases. Their format is undocumented, so a CLI
update could break `recap`.

`memory-cleanup` always works on Claude Code’s memory for the current
project. Antigravity has no memory folder of its own.

## Third-party material

`skills/business-writing/references/ai-patterns.md` adapts 12 of the 31 checks
in [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) at commit
`f4518a8`, with new examples tailored to business text. The upstream MIT
license is in `skills/business-writing/references/LICENSE-humanizer-zh`.

## Acknowledgements

LLMs and AI agents have assisted in contributing to this project.
