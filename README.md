# Personal wiki (LLM-maintained)

Forked in spirit from [Karpathy’s LLM Wiki gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)—a markdown knowledge base the model keeps current by ingesting `raw/` sources and updating interlinked pages under `wiki/`.

This repository is a **clean, public sample** of that workflow. My private notes live elsewhere; what you see here is representative structure and synthetic examples you can copy.

## What I changed vs the gist

- **Concrete folder layout**: `index.md` (table of contents), `log.md` (ingestion changelog), `raw/` (inputs), `wiki/` (compiled pages).
- **Example pages** showing how I categorize network, projects, and systems—without real PII.
- **Automation**: I use the same loop Karpathy describes (drop exports → LLM summarizes → wiki updates), wired to my own tools.

## My workflow

1. Drop new exports, PDFs, or notes into `raw/` (or point the agent at a path on disk).
2. Run an LLM session with the gist-style instructions: merge facts, dedupe entities, add backlinks.
3. Review `log.md` for what changed, then skim `index.md` for navigation.
4. Promote stable facts into `wiki/` pages; keep `raw/` as provenance.

## Repo layout

```
.
├── README.md
├── index.md
├── log.md
├── raw/           # source drops (empty in this sample)
└── wiki/          # compiled markdown pages
```

## License

Sample content in this repo is MIT unless otherwise noted. The underlying idea is credited to Andrej Karpathy’s gist above.
