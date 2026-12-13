# favorite-coding-skills

My favorite coding skills for Claude Code and the Antigravity CLI (`agy`),
shared between machines.

| Skill | What it covers |
| --- | --- |
| `coding-guidelines` | One file, one thing, and how to split a file; comments kept to a strict minimum. All languages. |
| `cpp-coding` | Plain C++20, naming, data members via `this->`, library layout, includes, third-party frameworks as plain libraries. |
| `rust-coding` | One thing per file in Rust terms, a trait apart from its impls, `mod.rs` with flat re-exports, visibility. |
| `scripting` | Shell only for a few commands in a row, Python once a script gets complex; style for both. |
| `recap` | Catches up on the last topic of a previous chat from its saved transcript, checked against git, and carries on with it when asked. |
| `memory-cleanup` | Prunes a project's memory to what the code and docs can't tell, then fixes its links and index. |
| `commit` | Writes commit messages and PR titles and descriptions in plain English. A subject line starts with a type tag (`[feat]`, `[fix]`, `[doc]`, `[refactor]`, `[test]` or `[chore]`) and a list of the changes follows it. |
| `typst-assistant` | Watches a Typst project for `// @ai` notes in the source, does what each note asks, checks the rendered page and answers under the note. |
| `doc-writing` | The process for technical documents: check each claim against the source, choose the reader, draft section by section, test the draft on a fresh reader. |
| `gui-testing` | Looks at and drives GUI apps on macOS while the user keeps working: headless Chrome, Electron apps in a background mode (invisible, never active, dialogs and menus stubbed), and screenshots of any window. Pages are driven over the Chrome DevTools Protocol. |
| `business-writing` | Writes and rewrites Chinese business text for clients and partners, such as decks, proposals and letters. Fixes colloquial words, template-like phrasing and weak positioning, and keeps every fact and number. One reference file is third party, see below. |

## Install

```sh
git clone <this repo> ~/projects/favorite-coding-skills
~/projects/favorite-coding-skills/install.sh
```

`install.sh` symlinks each `skills/<name>` into two folders:

- `~/.claude/skills/<name>` (or `$CLAUDE_CONFIG_DIR/skills`) for Claude Code;
- `~/.gemini/config/skills/<name>` for Antigravity: the CLI, the app and the
  IDE all read it.

Re-run it after adding or removing a skill: it also removes the link of a
skill that is no longer in `skills/`. In a running `agy`, run `/skills reload`
after that. Editing a skill through either folder edits this repo; commit
and push from here.

`recap` reads only the saved chats of the agent that runs it. For
Antigravity it reads the CLI's own databases, whose format has no
documentation, so a new CLI version can break it. `memory-cleanup` works on the memory folder of Claude Code.
Antigravity has no memory folder of its own.

## Third-party material

`skills/business-writing/references/ai-patterns.md` adapts 12 of the 31
checks in [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) at
commit `f4518a8`, with new examples for business text. The upstream MIT
license is in `skills/business-writing/references/LICENSE-humanizer-zh`.

## Acknowledgements

LLMs and AI agents have assisted in contributing to this project.
