# CRM + wiki loop

This page describes how **structured CRM output** and a **markdown wiki** reinforce each other.

## Data flow

1. **Exports** (calendar, messaging, LinkedIn) feed a Python pipeline that produces a normalized contact JSON.
2. **Notion** holds the operational CRM (stages, tasks, last touch).
3. **Wiki** captures narrative context: who someone is, how we met, what we owe each other.

## Why both?

- Notion is great for workflows; long-form context clutters it.
- Markdown in git is great for narrative + LLM diffs; it is weak for task queues.

## Automation

After a pipeline run, an LLM session updates `wiki/` pages and appends a row to `log.md`, following the pattern in [Karpathy’s gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).
