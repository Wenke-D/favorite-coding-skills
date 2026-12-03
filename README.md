# favorite-coding-skills

My favorite coding skills for Claude Code and the Antigravity CLI (`agy`),
shared across machines.

## Install

```sh
git clone <this repo> ~/projects/favorite-coding-skills
~/projects/favorite-coding-skills/install.sh
```

`install.sh` symlinks each `skills/<name>` into two folders:

- `~/.claude/skills/<name>` (or `$CLAUDE_CONFIG_DIR/skills`) for Claude Code;
- `~/.gemini/config/skills/<name>` for Antigravity: the CLI, the app and the
  IDE all read it.

Re-run it after adding a new skill, then run `/skills reload` in any running
`agy`. Editing a skill through either folder edits this repo directly; commit
and push from here.

`recap` reads only the saved chats of the agent that runs it. For
Antigravity it reads the CLI's own databases, whose format is undocumented,
so a new CLI version can break it. `memory-cleanup` works on the memory
folder of Claude Code, since Antigravity has no memory folder of its own.

## Third-party skills

`skills/asd-ste100` is copied from
[danyuchn/asd-ste100-skill](https://github.com/danyuchn/asd-ste100-skill)
v0.4.0 at commit `8da6b63`, under the MIT license in its `LICENSE` file. The
upstream `README.md` and `.claude-plugin/` directory are omitted.

Upstream scopes the skill to text parsed by agents. Here, `SKILL.md` and
`references/writing-rules.md` extend it to all technical English, including
documentation written for humans. To update it, copy `LICENSE`, `examples/`,
and `scripts/` from a newer upstream commit, then merge upstream changes to
`SKILL.md` and `references/writing-rules.md` by hand to preserve the extended
scope, and update the commit hash above.

`skills/business-writing/references/ai-patterns.md` adapts 12 of the 31 checks
in [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) at commit
`f4518a8`, with new examples tailored to business text. The upstream MIT
license is in `skills/business-writing/references/LICENSE-humanizer-zh`.

## Acknowledgements

LLMs and AI agents have assisted in contributing to this project.
