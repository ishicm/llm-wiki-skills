---
source: conversation
created: 2026-04-13
updated: 2026-04-13
---

# Prompt Engineering

Prompt engineering is the practice of designing and optimizing inputs to LLMs in order to guide the model toward more accurate and useful outputs.

## Core Principles

### 1. Be Specific
- ❌ "Write me an article"
- ✅ "Write an 800-word technical blog post about how RAG works, targeting developers with basic programming experience"

### 2. Provide Context
Give the model enough background to understand the full scope of the task:
- Role assignment: "You are a senior Python developer"
- Constraints: "Keep your response under 200 words"
- Output format: "Return the result in JSON format"

### 3. Break It Down
For complex tasks, decompose them into discrete steps:
```
Step 1: Analyze the user's requirements
Step 2: List possible approaches
Step 3: Evaluate the pros and cons of each approach
Step 4: Recommend the best option with reasoning
```

## Common Techniques

### Few-shot Learning
Provide a few examples in the prompt so the model learns the expected input-output pattern:
```
Input: The weather is lovely today → Sentiment: Positive
Input: This product is terrible to use → Sentiment: Negative
Input: The package has arrived → Sentiment: ?
```

### Chain of Thought (CoT)
Ask the model to show its reasoning process rather than jumping straight to an answer:
- "Think through this step by step"
- "First analyze the problem, then give your conclusion"

### System Prompt
Set behavioral guidelines at the system level to shape the tone, style, and rules for the entire conversation.

## Common Pitfalls

| Pitfall | Solution |
|---------|----------|
| Prompt is too vague | Add specific constraints and examples |
| Context is too long | Trim irrelevant information, keep only what matters |
| Expectations are unclear | Specify the output format and evaluation criteria |
| Asking for too much at once | Split into multiple turns or separate prompts |

## Related Pages
- [[llm_basics]]
