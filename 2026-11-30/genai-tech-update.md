# Gen AI Daily Tech Update — 2026-11-30

> Covers the last 24 hours of developments in Generative AI: model releases, tools, frameworks, platforms, inference, and free resources.

---

## 1. Frontier Model Releases (November 2026 Recap)

### Anthropic
- **Claude Fable 5.2** (`claude-fable-5-2`) — Released November 9, 2026. Anthropic's new top-tier model built for demanding reasoning and long-horizon agentic work.
- **Mythos 5.2** — Restricted variant, available only to verified organizations.
- **Claude Sonnet 4.5 deprecation** — End-of-life date: November 30, 2026. Migration target: `claude-sonnet-5-5`.
- Sources: [Anthropic API Release Notes](https://docs.anthropic.com/en/release-notes/api), [Claude Code Changelog](https://code.claude.com/docs/en/changelog)

### OpenAI
- **GPT-6.2 Astra** and **GPT-6.2 Sol** — Released November 17, 2026 via API; consumer rollout (ChatGPT) November 23.
- **GPT-6 Cyber** — Released November 5, restricted to trusted-access security teams for vulnerability research.
- **OpenAI Agent Builder** — Shutting down November 30, 2026.
- Sources: [November 2026 AI Model Releases](https://tecadmin.net/november-2026-ai-model-releases/), [LLM Gateway Timeline](https://llmgateway.io/timeline)

### Google DeepMind
- **Gemini 4 Carbon** — November 10, available to paid developers and AI Ultra subscribers.
- **Gemini 4 Hydrogen** — November 12.
- **Gemini 4 Neon** — November 18.
- **Gemini Decision 1** — November 11 (specialized decision model).
- **Gemini Omni 1.2 Flash** — November 5 (video modality).
- Sources: [tecadmin.net](https://tecadmin.net/november-2026-ai-model-releases/)

### Meta
- **Muse Ember** — November 9, 2026. Meta's latest open-weight model.

### Alibaba
- **Qwen4-Max** — November 16, 2026.

### Microsoft
- **MAI family** (new models) — November 17, 2026.

### DeepSeek
- **deepseek-v4-pro-0813** — November 27, 2026 (most recent listed on model-tracking sites).

### Moonshot AI
- **Kimi K3.1 Pro Prime** — November 20, 2026.

### Others
- **ElevenLabs Scribe v3** and **Scribe v3 Live** (audio) — November 10.
- **MiniMax H3-Image** — November 11, open-weight image generation model.
- **ERNIE 5.5 Flash Preview** (Baidu) — November 11.
- **Inkling 2 Mini** (Thinkingmachines) — November 20.

> Total: ~24 new AI models from 14+ providers in November 2026. Sources: [capitalandcompute.net](https://capitalandcompute.net/blog/new-ai-models-november-2026/), [tooldirectory.ai](https://tooldirectory.ai/blog/ai-tools-news-november-2026)

---

## 2. Frameworks & Tools

### LLM Inference Engines (2026 Landscape)
| Engine | Status | Best For |
|---|---|---|
| **vLLM** | Actively maintained; v0.24.0 released | High-throughput GPU serving |
| **SGLang** | Active; v0.5.22 (Oct 2026); SGLang Summit Nov 12–13, SF | Structured generation, agentic workloads |
| **TensorRT-LLM** | Actively maintained by NVIDIA | Maximum throughput on NVIDIA hardware |
| **llama.cpp / Ollama** | Stable | Local/edge, CPU+GPU hybrid |
| **TGI (HuggingFace)** | **Maintenance mode** since Dec 2025 — bug fixes only, no new features | Existing deployments only |

- **vLLM v0.24.0** highlights: security hardening, breaking change — no longer sets `CUDA_VISIBLE_DEVICES` internally. Ships roughly monthly.
- **SGLang Summit recap** (Nov 12–13 SF): focused on agentic orchestration and structured output performance. [LMSYS Blog](https://www.lmsys.org/blog/2026-11-17-sglang-summit-recap)
- **NVIDIA vLLM Release Notes 26.11**: [docs.nvidia.com](https://docs.nvidia.com/deeplearning/frameworks/vllm-release-notes/rel-26-11.html)
- Sources: [KDnuggets — 8 LLM Inference Frameworks 2026](https://www.kdnuggets.com/8-llm-inference-frameworks-you-should-try-in-2026), [pdpspectra.com](https://pdpspectra.com/blog/model-serving-frameworks-2026)

### Application Frameworks
- **LangChain / LangSmith** — Still the dominant orchestration layer; LangSmith adds observability, evaluation, and deployment.
- **LlamaIndex** — Indexing and RAG pipelines.
- **Haystack** — NLP application framework.

### Agent Development
- **Anthropic Agent SDK** — New `onFailure: "block"` behavior for hook callbacks (November 3): a failing callback now blocks the action instead of silently continuing.
- **Claude Ship** — Announced November 23: can review, fix, and approve pull requests end-to-end.
- Sources: [Claude Code Changelog](https://code.claude.com/docs/en/changelog), [DEV Community](https://dev.to/abubakarsiddik/claude-ship-openai-cuts-limits-characterai-chat-sale-5g18)

---

## 3. LLM Deployment Platforms

### Cloud-Native / Managed
| Platform | Provider | Notes |
|---|---|---|
| **AWS SageMaker** | Amazon | Best for teams already on AWS |
| **Google Vertex AI** | Google | Strong Gemini integration |
| **Azure ML** | Microsoft | Best for enterprise on Azure |
| **Fireworks AI** | Fireworks | Optimized open-source LLM hosting, transparent pricing |
| **Together AI** | Together | Popular for open models (Llama, Qwen, etc.) |
| **Replicate** | Replicate | Serverless, pay-per-use model hosting |
| **BentoML** | Open source | Build and deploy model APIs; self-hostable |

### Self-Hosted / Kubernetes
- **Kubeflow** / **Seldon Core** — Recommended when Kubernetes is the existing orchestration layer.
- Sources: [Anaconda AI Deployment Guide](https://www.anaconda.com/guides/ai-model-deployment-platforms), [Turingpost — Open-Source Deployment Tools](https://www.turingpost.com/p/tools-for-model-deployment)

---

## 4. Free GPU & Free AI Resources

### Hugging Face
- **ZeroGPU (Spaces)**: Dynamically allocates NVIDIA RTX Pro 6000 Blackwell (or H200) GPUs.
  - Free tier: **~5 minutes/day** GPU quota (terms updated Oct 21, 2026).
  - PRO tier ($9/month): ~25 minutes/day.
  - Community grants available for open-source projects (T4 GPU for a Space).
- **Inference Provider Credits**: 100K monthly credits on free tier (single source — verify on HF site).
- [What Is ZeroGPU on Hugging Face?](https://unanswered.io/guide/what-is-zerogpu-hugging-face), [HF Pricing Guide](https://www.metacto.com/blogs/the-true-cost-of-hugging-face-a-guide-to-pricing-and-integration)

### Other Free GPU Options
| Platform | Free Allowance |
|---|---|
| **Kaggle Notebooks** | 30 GPU hours/week |
| **Google Colab (free)** | Limited T4 access, session-capped |
| **Lightning AI** | Free plan available; limits vary |
| **GMI Cloud** | Credits for AI startups |

- Sources: [RunAICode — Best Free GPU 2026](https://runaicode.ai/best-free-gpu-resources-machine-learning-2026/), [aifree.dev — Free GPU Cloud](https://aifree.dev/compare/free-gpu-cloud), [gpuperhour.com](https://gpuperhour.com/blog/free-cloud-gpus-and-credits)

---

## 5. Research Highlights (arXiv — Late November 2026)

- **TideCache** — Hybrid LLM serving combining KV-cache tiering for cost-efficient high-throughput inference.
- **Cost-Aware Agentic Feature Optimization** — Fleet-scale ranking improvements using cost-aware agent feature selection.
- **Zero-Gradient Circuit-Grafting Primitives** — Compiling deterministic computation directly into frozen LLM weights without gradient updates.
- **AutoScaffold** — AI-generated scaffolds (hints, strategies) injected during RL training to improve agent reasoning.
- **Beyond Semantic IDs: Atomic Creator Tokens for Large-Scale Generative Recommendation** (`arXiv:2611.00323`).
- Overall trend (Nov 2026 digests): shift from raw capability to **efficiency, practical deployment, and robust agent reasoning**.
- Sources: [arXiv cs.AI November 2026](https://arxiv.org/list/cs.AI/current), [arXiv Digest 2026-11-20](https://github.com/datnguyenquy94/news-radar/issues/1145), [arXiv Digest 2026-11-12](https://github.com/duanyytop/agents-radar/issues/4253)

---

## 6. Quick Links

| Category | Resource |
|---|---|
| Model Tracker | [LLM Gateway Timeline](https://llmgateway.io/timeline) |
| arXiv AI | [cs.AI listing](https://arxiv.org/list/cs.AI/current) |
| HF Models | [huggingface.co/models](https://huggingface.co/models) |
| vLLM Releases | [vllm.ai](https://vllm.ai) |
| SGLang Releases | [github.com/sgl-project/sglang/releases](https://github.com/sgl-project/sglang/releases) |
| Anthropic Docs | [docs.anthropic.com/en/release-notes/api](https://docs.anthropic.com/en/release-notes/api) |
| Claude Code Changelog | [code.claude.com/docs/en/changelog](https://code.claude.com/docs/en/changelog) |

---

*Generated: 2026-11-30 | Branch: claude/intelligent-pascal-8o7ii3*
