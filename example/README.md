# 📚 Example Knowledge Base

A pre-populated sample knowledge base to help you quickly understand how LLM Wiki works.

## Directory Structure

```
example/
├── _surface.md          # Root index — AI's navigation entry point
├── _rules.md            # Operation rules
├── log.md               # Operation log
├── inbox/
│   └── sample_article.md  # A sample article waiting to be digested
└── wiki/
    ├── llm_basics.md      # Digested knowledge page
    └── prompt_engineering.md
```

## Try It Out

1. Copy this directory into your project
2. Tell AI: "Process the files in inbox"
3. Watch how AI digests `inbox/sample_article.md` and updates the index

## Note

This is a minimal example. In real-world usage, the knowledge base evolves automatically as content grows — from a flat structure to topic-based categorization.
