---
source: conversation
created: 2026-04-13
updated: 2026-04-13
---

# LLM Fundamentals

Large Language Models (LLMs) are deep learning models built on the Transformer architecture. By pre-training on massive text corpora, they acquire powerful language understanding and generation capabilities.

## Core Architecture

### Transformer
- **Self-Attention**: Allows the model to attend to the entire context when processing each token
- **Positional Encoding**: Injects positional information for each position in the sequence
- **Multi-Head Attention**: Learns attention patterns in parallel across multiple representation subspaces

### Key Parameters
- **Parameter count**: Ranges from 7B to hundreds of billions — more parameters generally means stronger capabilities
- **Context window**: Maximum number of tokens the model can process at once (e.g., 128K, 200K)
- **Training data volume**: Typically requires trillions of tokens

## Primary Capabilities

| Capability | Description |
|-----------|-------------|
| Text Generation | Produces coherent, meaningful text from a prompt |
| Reasoning | Logical reasoning, mathematical computation, code writing |
| Knowledge Q&A | Answers factual questions based on training data |
| Translation | Translates between multiple languages |
| Summarization | Distills long texts into key takeaways |

## Notable Models

- **GPT Series** (OpenAI): GPT-4, GPT-4o
- **Claude Series** (Anthropic): Claude 3.5 Sonnet, Claude Opus
- **Gemini Series** (Google): Gemini 1.5 Pro, Gemini Ultra
- **Open Source**: LLaMA, Mistral, Qwen

## Related Pages
- [[prompt_engineering]]
