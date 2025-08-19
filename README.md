# Azure OpenAI Katas

> A clean, hands-on way to learn Azure OpenAI Service, Semantic Kernel, and AI Foundry through focused katas that grow in complexity.

## Why this exists
- **Purpose:** Help you get up to speed with Azure OpenAI Service capabilities quickly and confidently.
- **Approach:** Bite-sized problems/puzzles (katas) arranged from beginner to advanced.
- **Outcome:** Understand core concepts and patterns so you can start building fast.

## What you'll learn
- **Azure OpenAI Service basics:** deployment models, endpoints, authentication, and API usage.
- **Semantic Kernel:** orchestration, plugins, planners, and memory management.
- **AI Foundry:** building, deploying, and managing AI applications at scale.
- **Tool/function calling:** calling functions/tools safely and predictably.
- **Retrieval & RAG:** embeddings, vector stores, retrieval patterns with Azure Cognitive Search.
- **Agents & orchestration:** multi-step reasoning, planning, and tool use.
- **Multimodal:** text + vision + image generation basics.
- **Production patterns:** evals, observability, rate limits, retries, and safety.

## How it works (the kata format)
Each kata is a small, scoped exercise. Expect:
- **Brief:** what you're building and why it matters.
- **Objectives:** specific skills or API features to practice.
- **Starter:** minimal scaffolding (or a blank slate) to move fast.
- **Steps:** progressive milestones with hints.
- **Acceptance checks:** simple tests or criteria to validate your solution.
- **Expansions:** optional extra challenges for deeper mastery.

## Tracks & progression
- **Level 0 — Warm-up:** Azure setup, authentication, costs, and a first request.
- **Level 1 — Essentials:** prompts, system vs user messages, context windows.
- **Level 2 — Semantic Kernel:** plugins, planners, and orchestration patterns.
- **Level 3 — Tool Calling:** function schemas, JSON outputs, validation.
- **Level 4 — Retrieval:** embeddings, Azure Cognitive Search, RAG patterns.
- **Level 5 — AI Foundry:** deployment, monitoring, and scaling AI applications.
- **Level 6 — Agents:** planning, tool orchestration, multi-turn state.
- **Level 7 — Multimodal:** image understanding/generation, input-output formats.
- **Level 8 — Production:** evals, logging, tracing, retries, fallbacks, safety.

A typical layout will look like this as content lands:
```
azureopenai-katas/
  katas/
    level-0-warmup/
    level-1-essentials/
    level-2-semantic-kernel/
    level-3-tool-calling/
    level-4-retrieval/
    level-5-ai-foundry/
    level-6-agents/
    level-7-multimodal/
    level-8-production/
```

## Getting started
1) **Set up Azure OpenAI Service** in your Azure subscription and get your endpoint and API key.
2) **Set environment variables**: `AZURE_OPENAI_ENDPOINT` and `AZURE_OPENAI_API_KEY` (e.g., in `.env`).
3) **Clone** this repository.
4) As katas are published, **open a kata folder** and follow its README.

### Optional sanity check (pick your language)

- JavaScript/TypeScript (Node 18+):

```ts
import { OpenAIClient, AzureKeyCredential } from "@azure/openai";

const endpoint = process.env.AZURE_OPENAI_ENDPOINT;
const apiKey = process.env.AZURE_OPENAI_API_KEY;
const deploymentName = "your-deployment-name"; // e.g., "gpt-4"

const client = new OpenAIClient(endpoint, new AzureKeyCredential(apiKey));

const result = await client.getChatCompletions(
  deploymentName,
  [
    { role: "system", content: "You are a concise assistant." },
    { role: "user", content: "Reply with 'ready'." }
  ],
  { maxTokens: 5 }
);

console.log(result.choices[0].message.content);
```

- Python (3.10+):

```python
from openai import AzureOpenAI
import os

client = AzureOpenAI(
    azure_endpoint=os.getenv("AZURE_OPENAI_ENDPOINT"),
    api_key=os.getenv("AZURE_OPENAI_API_KEY"),
    api_version="2024-02-01"
)

response = client.chat.completions.create(
    model="your-deployment-name",  # e.g., "gpt-4"
    messages=[
        {"role": "system", "content": "You are concise."},
        {"role": "user", "content": "Reply with 'ready'."},
    ],
    max_tokens=5,
)

print(response.choices[0].message.content.strip())
```

- C# with Semantic Kernel:

```csharp
using Microsoft.SemanticKernel;

var kernel = Kernel.CreateBuilder()
    .AddAzureOpenAIChatCompletion(
        deploymentName: "your-deployment-name",
        endpoint: Environment.GetEnvironmentVariable("AZURE_OPENAI_ENDPOINT"),
        apiKey: Environment.GetEnvironmentVariable("AZURE_OPENAI_API_KEY"))
    .Build();

var result = await kernel.InvokePromptAsync("Reply with 'ready'.");
Console.WriteLine(result);
```

## How to use the katas (as they arrive)
- **Pick a kata** that matches your current level.
- **Read the brief** and objectives carefully.
- **Implement iteratively,** running checks at each step.
- **Reflect:** note what generalized pattern you learned.
- **Extend:** try the expansion ideas to deepen understanding.

## Roadmap (high level)
- Level 0–1 initial katas (Azure setup, prompts, context, streaming)
- Semantic Kernel basics and plugin development
- Tool calling and structured outputs
- Retrieval with Azure Cognitive Search
- AI Foundry deployment patterns
- Agents and orchestration patterns
- Multimodal capabilities
- Production hardening (evals, logging, retries, safety)

## Contributing
Contributions are welcome! Feel free to open issues for ideas or PRs for new/updated katas. Keep each kata:
- **Focused** (single concept/pattern)
- **Incremental** (clear progression)
- **Testable** (simple acceptance checks)

---

Made with ❤️ to help you learn faster by building.