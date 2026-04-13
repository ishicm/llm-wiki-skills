<div align="center">

# 🧠 LLM Wiki — AI-Native Knowledge Base Skill

**Let AI manage your knowledge, not the other way around.**

*Built on Andrej Karpathy's idea of an "LLM-friendly knowledge base" and extended with progressive matching, LLM Wiki creates a knowledge base for AI and redefines how humans and AI collaborate around knowledge.*

[![Claude Skill](https://img.shields.io/badge/Claude-Skill-blueviolet?style=flat-square&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0Ij48cGF0aCBmaWxsPSJ3aGl0ZSIgZD0iTTEyIDJDNi40OCAyIDIgNi40OCAyIDEyczQuNDggMTAgMTAgMTAgMTAtNC40OCAxMC0xMFMxNy41MiAyIDEyIDJ6Ii8+PC9zdmc+)](https://docs.anthropic.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](http://makeapullrequest.com)

[中文](README.md) | English

</div>

---

## 💡 What is this?

LLM Wiki is a **knowledge base management skill designed for AI**. It's not a search overlay for your note-taking app — it's a complete toolkit that lets LLMs **autonomously create, digest, organize, and maintain** knowledge.

> **Core idea**: Humans feed raw materials. AI digests, classifies, indexes, and maintains everything.

**Who is this for?** Developers, researchers, and knowledge workers using AI — anyone who wants AI to help manage knowledge that keeps accumulating over time.

Traditional knowledge management pain points:

| Traditional Approach | LLM Wiki |
|---------------------|----------|
| 🗂️ Manual tagging & categorization | 🤖 AI auto-classifies & indexes |
| 📝 Manual note organization | 🧹 AI extracts, deduplicates |
| 🔍 Keyword search, often misses | 🎯 AI semantic routing, precise hits |
| 📚 Files grow messier over time | 📊 Auto-reorganization, always tidy |
| ❌ Write and forget | ✅ Health checks, continuous maintenance |

---

## ✨ Key Features

### 1. 🏗️ Progressive Architecture — Grows With You

No need to design a complex taxonomy upfront. The knowledge base **evolves automatically**:

```
Flat Phase (< 20 pages)           Categorized Phase (20+ pages)
─────────────────────            ─────────────────────────────
_surface.md                       _surface.md
  ├── page_a.md           →        ├── programming/ (12 pages)
  ├── page_b.md                    │   └── _index.md
  └── page_c.md                    ├── ai/ (8 pages)
                                   │   └── _index.md
                                   └── reading-notes/ (6 pages)
                                       └── _index.md
```

- **< 20 pages**: Stay flat, keep it simple
- **20–50 pages**: AI proactively suggests categorization
- **> 50 pages**: AI strongly recommends reorganization

> No matter how large the knowledge base grows, `_surface.md` stays short — LLM can locate any target in one read.

### 2. 🔄 Multi-Source Ingestion — Feed Knowledge Anytime

Three flexible input sources that fit your workflow:

| Source | How to Use | Best For |
|--------|-----------|----------|
| **📥 Inbox** | Drop files into `inbox/` folder | Batch processing articles, notes |
| **💬 Conversation** | Paste content directly in chat | Quick ideas, meeting notes |
| **🔗 URL** | Give AI a link | Web articles, documentation |

```
You: "Digest this article https://example.com/article"

AI: ✅ Extracted core knowledge, created wiki/defi_basics.md
    ✅ Updated index _surface.md
    ✅ Logged operation in log.md
    ✅ Archived original to inbox/_processed/
```

### 3. 🧹 Auto-Maintenance — Knowledge Stays Fresh

Built-in **Lint health check** — one command for a complete checkup:

```
📋 Knowledge Base Health Report
=============================

🔍 Orphan Pages (not indexed):
  - wiki/forgotten_note.md

🔗 Broken References:
  - _surface.md → wiki/deleted_page.md (file missing)

📄 Potential Duplicates:
  - wiki/python_basics.md ↔ wiki/python_intro.md

⏰ Stale Pages (90+ days since update):
  - wiki/old_research.md (last updated: 2025-12-01)

✅ No issues: index consistency
```

### 4. 🔗 Full Traceability — Every Fact Has a Source

Every wiki page maintains a **complete provenance chain**:

```markdown
---
source: https://example.com/original-article
source_file: inbox/_processed/article_20260413.md
created: 2026-04-13
updated: 2026-04-13
---
```

- Original files are **never deleted**, archived to `inbox/_processed/`
- Supports **re-digestion** from original source materials
- Operation log `log.md` tracks every change

### 5. 🧭 Two-Layer Index — AI's High-Speed Navigation

A unique **hierarchical index architecture** that lets LLMs pinpoint knowledge instantly:

```
Flat Phase (1 read to hit the target):

  _surface.md  →  Target Page

Categorized Phase (2 reads at most):

  _surface.md          →     _index.md           →     Target Page
  ┌────────────────┐    ┌─────────────────┐      ┌──────────────┐
  │ programming/   │──→ │ Python Async    │ ──→ │ Full content  │
  │ ai/            │    │ Go Concurrency  │      │              │
  │ reading-notes/ │    │ ...             │      │              │
  └────────────────┘    └─────────────────┘      └──────────────┘
```

Smaller wikis are faster; larger ones don't slow down. `_surface.md` stays compact, so scaling cost is near zero.

| Approach | Token Cost | Scalability |
|----------|-----------|-------------|
| Stuff everything into System Prompt | 🔴 Catastrophic | ❌ |
| RAG vector retrieval | 🟡 Medium | 🟡 Needs infrastructure |
| **LLM Wiki layered index** | 🟢 Minimal | ✅ Infinite scale, zero deps |

### 6. 🛡️ Safety Constraints — Automate Safely

For **structural changes** (file moves, renames, merges):

- ✅ AI **must present the plan** and get user confirmation first
- ✅ Original files are **never deleted**, only moved to `_processed/`
- ✅ All operations are **fully logged** in `log.md`

---

## 🚀 Quick Start

### Installation

**Step 1** — Install [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (if you haven't already)

**Step 2** — Clone into your Skills directory

```bash
git clone https://github.com/ishicm/llm-wiki.git .claude/skills/llm-wiki
```

Or download manually and place the `llm-wiki` folder into your project's `.claude/skills/` directory.

**Step 3** — Tell AI in Claude Code:

```
Create a knowledge base at ./my-kb/
```

Done! Now just drop files into `inbox/`, and AI will digest and organize them automatically.

### Usage

**Create a knowledge base:**
```
> Create a knowledge base at ./my-kb/
```

**Feed knowledge:**
```
> Process the files in inbox
> Digest this article https://example.com/xxx
> Organize this into the knowledge base: [paste content]
```

**Health check:**
```
> Check the health of my knowledge base
```

**Auto-reorganize:**
(AI will proactively suggest when file count reaches the threshold)

**Try the example knowledge base:**
Check out the [`example/`](example/) directory for a ready-to-use demo knowledge base. After cloning, tell AI to "process the files in inbox" to experience the full ingestion flow.

---

## 📁 Knowledge Base Structure

```
my-kb/
├── README.md            # Human-readable documentation
├── _surface.md          # Root index (AI's entry point)
├── _rules.md            # Operation rules (human-maintained, AI read-only)
├── log.md               # Append-only operation log
├── inbox/               # Raw material drop zone
│   └── _processed/      # Archived originals after digestion
└── wiki/                # Knowledge pages (AI-maintained)
    ├── page_a.md        # Flat phase: pages sit directly here
    └── crypto/          # Categorized phase: grouped by topic
        ├── _index.md    # Sub-index
        └── page_b.md
```

---

## 🎯 Design Philosophy

### Why Not RAG?

| Dimension | RAG | LLM Wiki |
|-----------|-----|----------|
| **Infrastructure** | Needs vector DB, embedding model | Pure Markdown, zero dependencies |
| **Readability** | Vectors are opaque | Human and AI can read directly |
| **Maintainability** | Re-indexing is expensive | Edit in-place, instant effect |
| **Transparency** | Retrieval is a black box | Index path fully transparent |
| **Portability** | Locked to specific tech stack | Copy anywhere, works everywhere |

### Why Not Notion / Obsidian?

They're excellent tools — if you need visual editing, team collaboration, or rich media layouts, they're still the better choice.

But they're optimized for **human use**. LLM Wiki solves a different problem: **making knowledge efficiently consumable and maintainable by AI**:

- Structured frontmatter for easy AI parsing
- Layered indexes to minimize token usage
- `_rules.md` gives AI a built-in operations manual
- Standardized file formats enable autonomous AI maintenance

The two can coexist: use Notion for daily notes, use LLM Wiki as your AI knowledge base.

### Inspiration

> *"One day, I realized that LLMs basically need a Wikipedia for themselves — a structured, hierarchical knowledge store designed specifically for AI consumption rather than human browsing."*
> — Andrej Karpathy ([Original Gist](https://gist.github.com/karpathy/2c5737cfc9be5d19b5de48a5af02df22))

LLM Wiki turns this insight into a practical, deployable engineering solution.

---

## 🗺️ Roadmap

- [x] First-time creation & existing document migration
- [x] Multi-source ingestion (Inbox / Conversation / URL)
- [x] Progressive auto-reorganization
- [x] Lint health check
- [ ] Cross-referencing between multiple knowledge bases
- [ ] Knowledge base version snapshots
- [ ] MCP tool chain integration
- [ ] Web UI visualization dashboard

---

## 🤝 Contributing

PRs and Issues are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

Especially welcome contributions in:

- New Lint check rules
- Additional input source adapters (RSS, Email, etc.)
- Adapters for other AI coding tools (Cursor, Windsurf, etc.)
- Real-world usage case studies

---

## 📄 License

MIT License — free to use, free to modify.

---

<div align="center">

**Tired of organizing knowledge manually? Let AI handle it.**

⭐ Star if you find this useful ⭐

</div>
