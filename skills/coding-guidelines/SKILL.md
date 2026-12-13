---
name: coding-guidelines
description: Follow these file organization and commenting conventions when writing, changing, or reviewing code in any language. They also apply to scripts, build files, refactors, file moves, comment edits, and one-line fixes.
---

# Coding guidelines

These conventions apply across languages. For C++ or Rust, also load
`cpp-coding` or `rust-coding`. For Python projects and packages,
load `python-coding`. For shell scripts and standalone Python scripts,
load `scripting`.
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

- **Make it a pure move.** Do not change behavior or public paths.
- **Move comments with their code.** Turn a section header from the old file
  into the new file's top-level one-line comment.
- **Verify the split:** the build produces no new warnings, tests pass, any
  end-to-end script produces identical output before and after (diff it), and
  any tracked counts stay unchanged.
- **Record it** in the project's journal if it maintains one (usually
  `CLAUDE.md`).

## Comments

Keep comments to a strict minimum. Avoid adding them except:

- on non-trivial code, to explain *why* it works that way (a constraint,
  workaround, or non-obvious choice), never to restate what each line does;
- on function definitions whose arguments are not self-explanatory;
- on class definitions and their members.

Do not remove existing comments unless they directly relate to what you are
changing. When a change makes a comment inaccurate, update it in the same
change.

Describe the code as it is, not how it evolved: no "added X", "now uses Y", or
"changed from Z". That history belongs in commit messages.

Follow the language skill or the project's conventions for comment format
(`//` vs. `/** */`, doc tags).
