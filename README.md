# favorite-coding-skills

I use these skills with Claude Code and the Antigravity CLI (`agy`).
Keeping them in one repo makes it easy to share them across machines.

| Skill | What I use it for |
| --- | --- |
| [coding-guidelines](skills/coding-guidelines/SKILL.md) | Deciding when to split a file, where to put a helper function, and when a comment is worth adding. |
| [cpp-coding](skills/cpp-coding/SKILL.md) | Writing C++20 with consistent names and header layouts, even when a library like OpenFOAM has its own conventions. |
| [rust-coding](skills/rust-coding/SKILL.md) | Splitting Rust traits and implementations across files while keeping imports stable for callers. |
| [scripting](skills/scripting/SKILL.md) | Choosing between shell and Python, including when to rewrite a growing Bash script. |
| [gui-testing](skills/gui-testing/SKILL.md) | Testing web pages and Electron apps in the background on macOS, or taking a screenshot of a window without switching apps. |
| [recap](skills/recap/SKILL.md) | Picking up a topic from an earlier chat and checking which changes made it into Git. |
| [memory-cleanup](skills/memory-cleanup/SKILL.md) | Cleaning up stale or duplicate notes in Claude Code’s project memory and fixing broken links in `MEMORY.md`. |
| [commit](skills/commit/SKILL.md) | Writing commit messages and pull requests in English, with titles like `[fix] Keep the search box focused after a refresh`. |
| [doc-writing](skills/doc-writing/SKILL.md) | Writing and reviewing technical docs, checking examples against the code, and finding gaps that might trip up a new reader. |
| [typst-assistant](skills/typst-assistant/SKILL.md) | Leaving `// @ai` comments in a Typst file and getting replies right below them. The agent checks the rendered page after each edit. |
| [business-writing](skills/business-writing/SKILL.md) | Drafting and editing Chinese proposals, slides, and emails for clients and partners without overstating what a product can do. |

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

`skills/business-writing/references/ai-patterns.md` adapts 12 of the 31
checks in [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) at
commit `f4518a8`, with new examples for business text. The upstream MIT
license is in `skills/business-writing/references/LICENSE-humanizer-zh`.

## Acknowledgements

LLMs and AI agents have assisted in contributing to this project.
