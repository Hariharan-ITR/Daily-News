# Gen AI Tech Update — December 4, 2026

> Daily recap of the latest developments in Generative AI: model releases, tools, frameworks, deployment platforms, and free compute resources.

---

## 1. Latest Model Releases

### Frontier / Closed-Source Models

| Lab | Model | Released | Notes |
|-----|-------|----------|-------|
| **Google DeepMind** | Gemini 4 Live | Dec 2, 2026 | Real-time spoken conversation model; faster & more natural voice in Gemini app and Live API |
| **Google DeepMind** | Gemini 4 Live Translate | Dec 2, 2026 | Live speech translation in 70+ languages; integrated with Google Translate & Meet |
| **Google DeepMind** | CellGemma E4B | Dec 1, 2026 | Biology-focused foundation model (e4b variant) |
| **DeepSeek** | DeepSeek V4.1 Flash 1017 Ultra | Dec 3, 2026 | Ultra-fast Flash variant of V4.1; speed-optimized inference |
| **Amazon** | Ergo 1.0 | Dec 1, 2026 | 1.1T-param MoE, 55B active params, 1M-token context window; Open Reasoning variant available |
| **ByteDance** | Seed TTS 3.0 | Dec 1–2, 2026 | Third-generation text-to-speech model from ByteDance |

### Open-Weight / Open-Source Models

| Model | Lab | Notes |
|-------|-----|-------|
| **Qwen3.8-27B** | Alibaba | Trending #1 on Hugging Face this week; Apache 2.0 license |
| **Inkling-2-Mini** | Thinking Machines Lab | Multimodal (text + image → text); added in Transformers v5.24.0 |
| **GLM-5.4** | Z.AI (Zhipu) | Released Dec 2, 2026 |
| **Kolibri 1.1** | Aleph Alpha | Added in Hugging Face Transformers v5.25.0 |
| **Comet 60B** | (unconfirmed) | Listed Dec 2, 2026 on model trackers; verify on official HF page |
| **Meta SAM 3** | Meta AI | Trending on HF; Segment Anything Model 3 — expands to video & feature extraction |
| **Apple DepthPro2** | Apple | Trending on HF Dec 1; monocular depth estimation |
| **DR Tulu 2** | Allen Institute for AI (Ai2) | Open deep-research agent trained in simulated environments; released Dec 1, 2026 |
| **Millie 2** | (research) | 177B-param model that streams on-device with 1M-token context at 9.9–14.1 tokens/s (arxiv preprint) |

---

## 2. Research Papers (arXiv — Dec 1–4, 2026)

| Paper | arXiv ID | Summary |
|-------|----------|---------|
| **Human-Centered Evaluation of LLMs** | [2612.01089](https://arxiv.org/abs/2612.01089) | Multi-problem reasoning, writing competence, and visual referential communication benchmark |
| **Reward Optimization & Motivated Reasoning** | 2612.04113 | Study on how reward signals can induce motivated reasoning behaviors in LLMs |
| **Surgical Overthinking Reduction** | 2612.04220 | Reduces overthinking in reasoning models by editing ~0.3% of model weights |
| **Off-Policy RL Stabilization** | (Dec 3 digest) | Techniques for stabilizing off-policy reinforcement learning in LLM training |
| **Correlated Reward Model Errors** | (Dec 3 digest) | Finding that many reward models make correlated errors — implications for RLHF pipelines |
| **Large Flow Language Models** | [2610.28559](https://arxiv.org/pdf/2610.28559) | Flow-based architecture for language modeling |
| **Large Language Models Do Not Always Need Readable Language** | [2606.19857](https://arxiv.org/pdf/2606.19857) | Explores compressed/non-human-readable token representations for LLMs |

> **Source:** [ArXiv AI Research Digest 2026-12-04](https://github.com/HuggerHustle/ai-radar/issues/390)

---

## 3. Frameworks, Tools & Platforms

### Agent Frameworks

| Framework | Update | Notes |
|-----------|--------|-------|
| **DR-Anything** | Released Dec 1 | Open-source deep-research agent framework from Ai2; pairs with DR Tulu 2 |
| **OpenCode** | v2.4.3 (stable) | No new release today; latest production version |
| **Pi** | v1.8.0 | Introduced stateless MCP (Model Context Protocol) support |
| **LangChain 0.3 / LangGraph 0.4** | EOL Dec 2026 | Both versions enter maintenance-only in December; plan upgrades now |
| **OpenAI Managed Agents on Bedrock** | Available | OpenAI & Anthropic managed agents now accessible via Amazon Bedrock |

### Inference Engines

| Engine | Status | Key Feature |
|--------|--------|-------------|
| **vLLM** | Active (largest market share) | Model Runner V2 (MRV2) on GPU-native Triton kernels (Mar 2026); best general-purpose choice |
| **SGLang** | Active | 6.4× throughput gains on shared-prefix workloads; popular with DeepSeek & Qwen |
| **TGI (HF)** | Archived (read-only since Mar 21, 2026) | Moved to maintenance Dec 2025; migrate to vLLM or SGLang for new deployments |
| **Ollama** | Active | Local desktop/laptop LLM runner; works with LLMPanel |
| **GPUStack** | Active | Open-source cluster manager aggregating MacBooks, PCs, and GPU servers for teams |
| **LLMPanel** | Active | Open-source deployment dashboard; wraps vLLM/Ollama; supports RunPod, Vast.ai, Lambda |

---

## 4. Deployment Platforms

### Hosted Inference APIs (Paid)

| Platform | Models | Notes |
|----------|--------|-------|
| **Amazon Bedrock** | Ergo 1.0, OpenAI & Anthropic managed agents | Managed agent support newly added |
| **Groq** | LLaMA, Mistral, Gemma, DeepSeek variants | Ultra-fast LPU inference |
| **Cerebras** | LLaMA variants | Wafer-scale chip inference; competitive speed |
| **Fireworks AI** | DeepSeek, MiniMax, and others | Fast API for open models |
| **CometAPI** | MiniMax M3.1-Flash, DeepSeek V4.1-Flash-1017 | Now live per Dec 2026 announcement |
| **NVIDIA Inference** | Nemotron, Llama, and others | NIM microservices for enterprise |
| **Cloudflare Workers AI** | Various open models | Daily free neuron allocation per account |

### Self-Hosted Stacks

| Stack | Description |
|-------|-------------|
| **vLLM + Ray Serve** | Production-grade serving with auto-scaling |
| **SGLang + FastAPI** | High-throughput for multi-turn and shared-prefix workloads |
| **Ollama** | Zero-config local inference; supports GGUF models |
| **GPUStack** | Multi-node GPU cluster management for on-prem teams |
| **LLMPanel** | Web UI for managing vLLM/Ollama across cloud providers |

---

## 5. Free GPU & Compute Resources

| Platform | Free Tier | Notes |
|----------|-----------|-------|
| **Google Colab** | Shared GPU/TPU; sessions up to 12 hours | Resources vary dynamically; idle disconnects apply |
| **Kaggle** | 30 hrs/week GPU (T4×2 or P100); 20 hrs/week TPU v3-8 | Good for training/fine-tuning experiments |
| **Hugging Face Spaces** | Free CPU + limited GPU Spaces | Small monthly credit on every HF account for Inference Endpoints |
| **AMD Developer Cloud** | ~4 GPU hours/month free tier | 120 vCPUs; terms may have changed — verify on AMD site |
| **Cloudflare Workers AI** | Daily neuron allocation free on every account | Rate-limited; good for lightweight inference |
| **Groq Cloud** | Free tier for LLM inference | Indefinitely free per community reports; rate-limited |
| **Cerebras Cloud** | Free tier for LLM inference | Competitive with Groq on speed |
| **Google AI Studio** | Gemini API free tier | Reasonable RPM/TPM limits for prototyping |
| **GitHub Codespaces** | 60 hrs/month free (CPU; no GPU) | Good for coding/dev environments |

---

## 6. Notable Trends (Dec 1–4, 2026)

- **On-device mega-models:** Millie 2's 177B streaming at 9.9+ tokens/s on mobile hints at a new wave of on-device inference for very large models.
- **MoE dominance continues:** Amazon Ergo (1.1T/55B active) joins Mistral Large 4 and Qwen3.8-Max as ultra-large MoE models with manageable active parameter costs.
- **Deep research agents going open:** DR Tulu 2 from Ai2 is the latest open-weight research agent, joining the growing ecosystem alongside Perplexity, OpenAI Deep Research, and Gemini Deep Research.
- **Multimodal voice models:** Google's Gemini 4 Live push indicates voice/real-time modalities are now first-class features, not bolt-ons.
- **TGI retirement:** The archival of Hugging Face TGI signals the consolidation of the inference engine ecosystem around vLLM and SGLang.
- **US chip curbs driving Chinese innovation:** MiniMax's rumored M4 on Huawei Ascend hardware, DeepSeek's continued releases, and GLM-5.4 all reflect Chinese labs adapting to export restrictions by building domestic hardware stacks.

---

## Sources

- [LLM Gateway Model Timeline](https://llmgateway.io/timeline)
- [Opper AI Model Release Tracker](https://opper.ai/model-releases)
- [LLM Reference Changelog Dec 2026](https://www.llmreference.com/changelog/2026-12)
- [ArXiv AI Research Digest 2026-12-04](https://github.com/HuggerHustle/ai-radar/issues/390)
- [ArXiv AI Research Digest 2026-12-03](https://github.com/HuggerHustle/ai-radar/issues/381)
- [HF Trending Models 2026-12-03](https://github.com/datnguyenquy94/news-radar/issues/1270)
- [HF Trending Models 2026-12-01](https://github.com/datnguyenquy94/news-radar/issues/1256)
- [Releasebot Hugging Face Updates Dec 2026](https://releasebot.io/updates/huggingface)
- [AI CLI Tools Digest 2026-12-04](https://github.com/datnguyenquy94/news-radar/issues/1284)
- [MiniMax M4 Overview — CometAPI](https://www.cometapi.com/minimax-m4-everything-we-know-so-far/)
- [MiniMax M4 — GeoPolitechs](https://www.geopolitechs.org/p/minimax-m4-chinas-first-trillion)
- [Best Free GPU Cloud Options 2026 — GMI Cloud](https://www.gmicloud.ai/en/blog/best-free-gpu-cloud-options-for-ai-startups-and-researchers)
- [Free Inference Catalog](https://github.com/surendranb/free-inference)
- [Awesome Free LLM APIs](https://github.com/amardeeplakshkar/awesome-free-llm-apis)
- [Migrate TGI to vLLM/SGLang 2026 — Spheron](https://www.spheron.network/blog/migrate-tgi-to-vllm-sglang-2026/)
- [Baseten Inference Engineering Book](https://www.baseten.co/inference-engineering/book/04-software/inference-engines/)
- [Latest AI News Dec 1 2026 — Eyssen AI](https://www.eyssen.ai/blog/latest-ai-news-35/latest-ai-news-december-1-2026-574)
- [AI Agent Frameworks Timeline — NHIMG](https://nhimg.org/ai-agent-frameworks-timeline)
