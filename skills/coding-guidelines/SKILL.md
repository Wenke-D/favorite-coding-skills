---
name: coding-guidelines
description: Follow these file organization and commenting conventions when writing, changing, or reviewing code in any language. They also apply to scripts, build files, refactors, file moves, comment edits, and one-line fixes.
---

# Coding guidelines

These conventions apply across languages. For C++ or Rust, also load
`cpp-coding` or `rust-coding`. For shell and Python scripts, load `scripting`.
If the guidance conflicts, follow the project's `CLAUDE.md` or memory first,
then the language or scripting skill, then this guide.

## What belongs in a file

Give each file one responsibility. It might define a class, a model, an
algorithm, or a group of closely related free functions. If you need “and”
to describe what the file does, split it. Length alone is no reason to split.

When adding code, extend an existing file only if the new code serves the
same purpose. Otherwise, create a file and name it so someone looking for
`FlameletTable` can go straight to `flamelet_table.cpp`. Break up catch-all
files like `utils`, `helpers`, and `misc` by responsibility.

Keep private helpers with the code that uses them until a second file
needs them. Treat a C++ header and its implementation as one file for
this purpose. Put tests in a matching test file.

Group related files in a directory. For example, `models/fsd/` can hold
the FSD model and the components used only by that model.

## Splitting existing code

If a file you touch already has several responsibilities, flag it or
split it in a separate commit so reviewers can check the move on its own.

- **A pure move.** No behaviour changes and no public path changes.
- **Comments travel with their code.** A section header in the old file
  becomes the new file's one-line comment.
- **Verify it:** the build gives no new warnings, the tests pass, any
  end-to-end script gives the same output before and after (diff it), and
  any count the project tracks stays the same.
- **Record it** in the project's journal if it keeps one (usually its
  CLAUDE.md).

## Comments

Keep comments to a strict minimum. Almost never add one, except:

- on non-trivial code, to say why it does what it does (a constraint, a
  workaround, a choice that would otherwise look wrong), not to restate
  what each line does;
- on function definitions whose arguments are not self-explanatory;
- on class definitions and their members.

Don't remove existing comments unless they are directly related to what you
are changing. When a change makes a comment wrong, fix the comment in the
same change.

Comments describe the code as it is, not how it got there: no "added X",
"now uses Y" or "changed from Z". That history belongs in the commit message.

The format of a comment (`//` or `/** */`, doc tags) follows the language
skill or the project's own rule.
