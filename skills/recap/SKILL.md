---
name: recap
description: Summarize where a previous chat in this project left off, either on a specific topic or on the last topic discussed. Use recap.py to read the current agent’s saved chats (Claude Code or the Antigravity CLI) and check progress against Git.
---

# Recap

Summarize one topic so the user can pick up where they left off.

- For “recap”, [find the last topic in the previous chat](#recap-without-a-topic).
- For “recap the login bug”, [search this project's chats for that topic](#recap-with-a-topic).

Run `python3 <skill directory>/recap.py` from the project directory.
The script lives next to this file and reads only the current agent's
chats. Use `--help` for options and a guide to the output.

## Topics

A topic covers these prompts:

- **Start:** a prompt that opens a new subject: a new task or question,
  "regarding X", "now let's ...", "next".
- **Continuation:** a short follow-up, such as "yes, do it", "ok",
  "also ...", a correction or a pasted error.
- **End:** the prompt before the next prompt that opens a new subject.

## Recap without a topic

1. Run `recap.py` with no options. It shows the last prompts of the last
   chat one line each, then its last two turns in detail. That is usually
   enough to start.
2. Find the first prompt `N` of the last topic. Read the prompts from the
   bottom up, and stop at the latest prompt that opens a new subject. If the
   last prompt opens a new subject, the topic is that prompt alone. If the
   topic starts before the listed prompts, list the earlier ones with
   `recap.py --from 1 --to <K> --brief`.
3. If the topic starts before the two turns shown in detail, print it with
   `recap.py --from N`.
4. Continue with [Check and write the recap](#check-and-write-the-recap).

## Recap with a topic

1. Run `recap.py --search '<pattern>'`. If no chat matches, try other
   words, such as related terms, synonyms or the other language. Tell the
   user only when these also find no chat.
2. Pick the chat that matches best. The topic starts at the prompt `N` that
   first raises it. To find where it ends, list the prompts of that chat
   with `recap.py --chat <id> --from N --brief`.
3. Print the topic from prompt `N` to prompt `M` with
   `recap.py --chat <id> --from N --to M`.
4. Continue with [Check and write the recap](#check-and-write-the-recap).

## Check and write the recap

1. If the project is a git repository, check the topic against git:
   - `git log --oneline --since="<date and time of prompt N>"` shows what
     was committed. The header line of `recap.py` gives the date. The prompt
     list gives the time.
   - `git status --short` on the files of the topic shows what is not
     committed.
   - Check files outside this repository in their own repository.

2. Write the recap in a few short lines:
   - **Topic:** one line.
   - **Done:** what the topic built, changed or decided, and what was
     committed.
   - **Files:** the files that the topic changed.
   - **Stopped at:** finished, waiting on the user (give the open question),
     or cut off in the middle of a step.
   - **Next:** the step that the last reply proposed. Leave this line out if
     the last reply proposed no step.

## Rules

- One topic only. No section on what came before it.
- Write the recap from the transcript and git only. Do not open source files
  for it.
- Read transcripts only through `recap.py`, never the files themselves:
  the `.jsonl` files of Claude Code or the `.db` files of the Antigravity
  CLI. They are large, and almost all of their content is tool output and
  the agent's own context.
- Say where git disagrees with the last reply, e.g. the last reply calls a change not committed, but it is committed now.
