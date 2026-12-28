# Personal wiki

A knowledge base that my agents write and I read. It started from [Andrej Karpathy's LLM wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f), and I've run my life and my work on it since April 2026.

This is the template. The rules in [AGENTS.md](AGENTS.md) and the notes in [knowledge/](knowledge) come from my real setup, without what's private. The people, the project and the sources are made up.

## Why

I run 15 to 20 agent sessions a day. A new session starts from zero, and I don't want to explain twice who someone is, what we decided in October, or how I like a review. So they write it down, and the next one reads it.

On December 23, 2026, mine holds:

| What | How many |
|---|---|
| Pages about people, projects and systems | 74 |
| Sources | 2,000+ |
| Notes on how to work with me and on our product | 613, of which 211 are corrections |
| Operations in the log since April | 3,500+ |

## Two kinds of memory

| | [wiki/](wiki) | [knowledge/](knowledge) |
|---|---|---|
| Holds | Facts: people, projects, decisions | How to work: my corrections, what broke, how a tool really behaves |
| Written when | I say something new in a chat, a source arrives, or a question gives an answer worth keeping | I correct an agent, or it learns something the hard way |
| Read | On demand, starting from [index.md](index.md) | The [index](knowledge/MEMORY.md) loads in every session, a note opens when it matters |

A correction becomes a file with three parts: the rule, **why** (what happened, with the date) and **how to apply** it. The why is what lets an agent judge a case the rule didn't think of. Real ones: [a simple question gets a simple answer](knowledge/simple-question-simple-true-answer.md), [reviews say Keep, Edit or Add](knowledge/reviews-keep-edit-add-only.md), [beef up means precision](knowledge/beef-up-means-precision-not-volume.md).

## Start

1. Click **Use this template**, make it **private**, and delete the made-up pages.
2. Fill in the owner section of `AGENTS.md`.
3. Point Claude Code's memory at `knowledge/`. It's [one setting](#one-folder-for-claude-code-and-codex).
4. Work as usual. Say something new in a chat, and the right page changes.
5. Drop a document in `raw/` and tell your agent: "ingest this".
6. When you correct it, add: "save this".
7. Once in a while: "lint the wiki".

## One folder for Claude Code and Codex

* `AGENTS.md` holds the rules. Codex reads it.
* `CLAUDE.md` has one line, `@AGENTS.md`, so Claude Code reads the same file. It can also [read AGENTS.md alone](https://code.claude.com/docs/en/memory#agents-md), but only when there is no `CLAUDE.md` in the folders above, and I have one.
* Claude Code keeps its memory in its own folder, so point it at yours. Open your copy in Claude Code and tell it:

  > Set `autoMemoryDirectory` to the absolute path of `knowledge/`, in `.claude/settings.local.json`.

  It asks before it writes that file. You end up with [this setting](https://code.claude.com/docs/en/memory#storage-location):

  ```json
  {
    "autoMemoryDirectory": "/absolute/path/to/your/copy/knowledge"
  }
  ```

  To check, open a new session and ask which notes it has in memory. Codex reads the same ones: `AGENTS.md` tells it to.

## What I learned

* **Watch the size of the index.** Claude Code loads the first 200 lines or 25 KB of `MEMORY.md` at the start of a session. I split mine in three areas, and merge lines when one gets close.
* **One fact per file.** Two sessions can then write at the same time, and a wrong note can be deleted alone.
* **Keep contradictions visible.** When two sources disagree, the page shows both with their dates. See the [example](wiki/projects/demo-saas.md).
* **Log the questions too.** They are 4 in 10 of my log entries, and the best way to see what is missing.
* **Never store what the code already says.** It goes stale.

## What I changed from Karpathy's version

The `knowledge/` half, one tree for two agents, five fixed fields on top of each page, and a rule for where new files go. The rest is his: the three layers, ingest, query, lint, the index and the log.

[MIT](LICENSE)
