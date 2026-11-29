# Gen AI Daily Tech Update — November 29, 2026

> Covering the last 24 hours in Generative AI: model releases, tools, frameworks, platforms, inference, free GPU resources, and notable research.

---

## 1. Model Releases

### OpenAI — GPT-6.2 Astra & Sol (Released Nov 17)
- **GPT-6.2 Astra**: The frontier model targeting hard coding, research, and reasoning tasks.
- **GPT-6.2 Sol**: The efficient everyday variant for general use.
- Both are available via OpenAI API.

### Anthropic — Claude Fable 5.2 & Mythos 5.2 (Released Nov 9)
- Fable 5.2: Next generation in the Fable family, the current session model.
- Mythos 5.2: A second variant focused on creative and long-form tasks.

### Google DeepMind — Gemini 4 Carbon, Hydrogen, Neon (Nov 10–18)
- **Carbon** (Nov 10): Likely the base efficient model.
- **Hydrogen** (Nov 12): Mid-tier multimodal variant.
- **Neon** (Nov 18): Frontier-class model in the Gemini 4 lineup.

### DeepSeek — deepseek-v4-pro-0813 (GA Aug 13, latest checkpoint Nov 27)
- 1.6–1.7 trillion total parameters; ~49B active per token (MoE architecture).
- **1M-token context window** with up to 384K output tokens.
- Scoring 87.9 on Terminal Bench 2.1, focused on agentic capabilities.
- Three reasoning effort levels: `low`, `high`, `max`.
- Native OpenAI Responses API compatibility and built-in Codex integration.
- **MIT licensed** open weights on Hugging Face.
- Sources: [i-scoop.eu](https://www.i-scoop.eu/deepseek-v4-pro/), [HuggingFace Blog](https://huggingface.co/blog/ResterChed/deepseek-v4-pro-ga-release), [SemiAnalysis](https://inferencex.semianalysis.com/model/deepseek-v4)

### Alibaba — Qwen4-Max (Released Nov 16)
- Latest in the Qwen4 family from Alibaba Cloud.

### Moonshot AI — Kimi K3.1 Pro Prime (Released Nov 20)
- Latest Kimi model from the Chinese AI lab.

### Tencent — Hy4 (Open Weights, Nov 2026)
- Open-weights release from Tencent, available on Hugging Face.

### Cloudflare — Clairic & Clairic Flash (Apache 2.0)
- Two new models from Cloudflare's AI division under the permissive Apache 2.0 license.

### Microsoft — MAI Code 2
- Code-focused model released via Microsoft in November 2026.

### JetBrains — Mellum 2.1 Instruct
- Code completion model updated and released this month.

---

## 2. Tools & Platforms

### ChatGPT Wallet
- OpenAI introduced **Wallet** — a feature allowing AI agents to complete purchases on your behalf. User approval required at checkout.

### Claude Whiteboards & Sheets (Anthropic)
- Anthropic reportedly introduced **collaborative whiteboards** and **editable spreadsheets** directly inside Claude.

### Google Antigravity
- A new Google platform where you can delegate complex coding and research tasks to AI agents.

### Google Tabletop (Google Labs, Nov 11)
- Currently on a waitlist. Early-access collaborative AI workspace tool from Google Labs.

### Suno Bridge (Beta for Mac)
- Suno's new integration with **Ableton Live** for AI-generated music workflows. Beta available for Mac users.

### W&B MCP Server — ARIA
- Weights & Biases added **ARIA** (an AI assistant) to its MCP server, enabling deeper LLM experiment tracking integrations.

---

## 3. Frameworks & Libraries

### Google ADK 2.0 (Announced at Google I/O 2026)
- Major update to the **Agent Development Kit**. Pluggable backends for memory, tools, and multi-agent orchestration.
- Source: [Shakudo — Top AI Agent Frameworks](https://www.shakudo.io/blog/top-9-ai-agent-frameworks)

### HuggingFace smolagents (v1.26.0, May 2026 — current)
- Rebranded from Transformers Agents to **smolagents**.
- v1.26.0 highlights:
  - `Remote WasmExecutor` removed.
  - **Exa** added as a new search engine option in `WebSearchTool`.
  - MCP support, multi-agent orchestration, human-in-the-loop, streaming, and tracing all available.
  - Agents write Python code to call tools or orchestrate other agents (minimal-library philosophy).
- Source: [smolagents GitHub](https://github.com/huggingface/smolagents)

### CrewAI (v1.15.1)
- Pluggable backends for memory, knowledge, and RAG in multi-agent workflows.
- Source: [Shakudo](https://www.shakudo.io/blog/top-9-ai-agent-frameworks)

### HuggingFace Transformers v5.24.0
- Added support for:
  - **Inkling 2 Mini** (Thinking Machines Lab)
  - **Apertus 1.5**
  - **Omnilingual ASR** — multilingual speech recognition model
- v5.23.0 had added Inkling 2 Small.

### AMD Nitro-P (Released Nov 20)
- Text-to-image diffusion framework from AMD that generates **directly in pixel space** (no latent space encoding).

---

## 4. Inference & Deployment Platforms

### Token API Providers (Quick Start, Catalog Models)
| Provider | Notes |
|----------|-------|
| **Together AI** | Broad model catalog; serverless & dedicated inference. Nov pricing: Qwen3.7-Max serverless dropped from $4.50 → $2.50/M tokens. |
| **Fireworks AI** | Fast inference, OpenAI-compatible API, wide open model support. |
| **DeepInfra** | Recently raised $107M Series B; competitive pricing on open models. |
| **Groq** | Proprietary LPU chips, extremely low latency. gpt-oss-120b at ~$0.15/$0.60 (input/output per 1M tokens). |
| **Cerebras** | Custom silicon inference; gpt-oss-120b at ~$0.35/$0.75. |
| **OpenRouter** | Unified API gateway over 100s of models from multiple providers. |

### GPU Cloud Platforms (Custom / Fine-tuned Models)
| Platform | Notes |
|----------|-------|
| **Baseten** | Pre-optimized Model APIs; supports custom fine-tunes, OpenAI-compatible endpoints. |
| **Modal** | Serverless GPU with an inference product for serving any LLM. |
| **RunPod** | Broad GPU selection; best-of guides updated November 2026. |
| **Nebius AI Lift** | Highest free-tier value for startups; requires Inception membership. |

### Hyperscalers
- **AWS SageMaker / Bedrock**: Real-time, serverless, async, and batch endpoints.
- **Google Cloud Vertex AI**: Gemini and third-party model access.
- **Microsoft Azure AI Foundry**: Full Azure-hosted model deployment suite.

### Opper Partnership (Nov 17)
- Opper gateway added **100+ DeepInfra-hosted models** to its routing layer.

---

## 5. Free GPU Resources (Updated 2026)

| Platform | Free Tier | Notes |
|----------|-----------|-------|
| **Kaggle** | ~30 hrs/week GPU + ~20 hrs/week TPU | Most consistent free option |
| **Google Colab** | ~15–30 hrs/week T4 | No hard published quota |
| **HuggingFace ZeroGPU** | 5 min/day (logged in), 2 min/day (anonymous) | Demo scale only |
| **Cloudflare Workers AI** | Daily limits | Good for edge inference demos |
| **Groq** | Daily rate limits on GroqCloud free tier | Very fast for supported models |
| **Lightning AI** | ~10–22 hrs/month (sources vary) | Includes GPU notebook credits |

### Startup / Education Credit Programs
- **Google for Startups AI** — Large cloud credits
- **AWS Activate** — Up to $200K (doubled in 2026)
- **Microsoft for Startups** — Azure credits including AI services
- **Together AI / Fireworks** — Free-tier API credits for prototyping

> Note: Free tiers are suitable for prototyping and small experiments, not sustained production inference. Always check the provider's current page for exact limits.

---

## 6. Notable Research (arXiv, Nov 2026)

### "How Generative Models Generate" ([2611.24728](https://arxiv.org/abs/2611.24728))
- Submitted Nov 18, cs.LG
- A generation-centered technical guide connecting how models produce new observations with the modeling and learning principles that make generation possible.

### "Generative AI and the Crisis of Higher Education Assessments" ([2611.21476](https://arxiv.org/abs/2611.21476))
- Submitted Nov 16, cs.AI
- Evaluates three SoTA LLMs on college-level "AI-resistant" questions; identifies five strategies for making assessments more robust to LLMs.

### Agentic RAG with Deep Reasoning (Survey, 2025 — still active reference)
- Covers RAG-reasoning systems. Training-optimized models (OpenAI o3/o4, DeepSeek-R1) are cited as drivers of agentic RAG design.
- Source: [arxiv.org/pdf/2507.09477](https://arxiv.org/pdf/2507.09477)

### Open-RAG
- Mixture-of-experts + contrastive learning + adaptive retrieval for multi-hop reasoning in open-source RAG models.
- Source: [arxiv.org/html/2410.01782](https://arxiv.org/html/2410.01782)

---

## 7. HuggingFace Hub Highlights (November 2026)

New models trending on the Hub this month:
- **Inkling 2 Mini** — Thinking Machines Lab multimodal model
- **Haru-4B** — Small efficient language model
- **MiniMax H3-Image** — Image generation model
- **Rumble-2-Flash** — 0.5B speech model supporting 40+ languages
- **Inworld voice isolation models** — Audio/voice separation
- **Tencent Hy4** — Open weights from Tencent
- **Cloudflare Clairic / Clairic Flash** — Apache 2.0 LLMs

> For live model listings: [huggingface.co/models](https://huggingface.co/models) sorted by creation date.

---

## Sources

- [LLM Gateway Timeline 2026](https://llmgateway.io/timeline/2026)
- [Opper AI Model Releases](https://opper.ai/model-releases)
- [November 2026 AI Releases — ThursdAI](https://thursdai.news/releases/2026-11)
- [Top 9 AI Agent Frameworks — Shakudo](https://www.shakudo.io/blog/top-9-ai-agent-frameworks)
- [New AI Tools November 2026 — Tool Directory](https://tooldirectory.ai/blog/ai-tools-news-november-2026)
- [DeepSeek V4-Pro Overview — i-scoop](https://www.i-scoop.eu/deepseek-v4-pro/)
- [DeepSeek V4-Pro HuggingFace Blog](https://huggingface.co/blog/ResterChed/deepseek-v4-pro-ga-release)
- [DeepSeek V4 Architecture — SemiAnalysis](https://inferencex.semianalysis.com/model/deepseek-v4)
- [HuggingFace Inference Models](https://huggingface.co/inference/models)
- [HuggingFace Blog](https://huggingface.co/blog)
- [smolagents GitHub](https://github.com/huggingface/smolagents)
- [Best LLM Inference Platforms — RunPod](https://www.runpod.io/articles/guides/best-ai-inference-platforms)
- [Best Inference APIs for Open Models — Unite.AI](https://www.unite.ai/the-best-inference-apis-for-open-llms-to-enhance-your-ai-app/)
- [Inference Providers — Infrabase](https://infrabase.ai/inference-apis)
- [Best Free GPU Cloud — GMI Cloud](https://www.gmicloud.ai/en/blog/best-free-gpu-cloud-options-for-ai-startups-and-researchers)
- [Free GPU Cloud Credits 2026 — Spheron](https://www.spheron.network/blog/free-gpu-cloud-credits-2026/)
- [Free & Low-Cost GPU Cloud — OpsNexus](https://opsnexusai.com/labs/free-low-cost-gpu-hosting-ai-models/)
- [arXiv 2611.24728 — How Generative Models Generate](https://arxiv.org/abs/2611.24728)
- [arXiv 2611.21476 — GenAI and Higher Education](https://arxiv.org/abs/2611.21476)
- [Agentic RAG Survey — arXiv 2507.09477](https://arxiv.org/pdf/2507.09477)
- [Together AI Pricing — PricingSaaS](https://pricingsaas.com/companies/together/diffs/2026W46)
- [LLM API Providers — DigitalOcean](https://www.digitalocean.com/resources/articles/llm-api-providers)
- [Inference-as-a-Service 2026 — Taskade](https://www.taskade.com/blog/inference-as-a-service)
