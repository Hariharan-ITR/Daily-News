# Gen AI Daily Update — December 5, 2026

> Covering the latest 24 hours in Generative AI: model releases, tools, frameworks, inference platforms, and free compute resources.

---

## 1. New Model Releases

### Google
- **Gemini 4 Live** (Dec 2): Real-time voice model that makes spoken conversations in the Gemini app noticeably faster and more natural.
- **Gemini 4 Live Translate** (Dec 2): Companion to Gemini 4 Live, targeting live voice translation use cases.
- **Gemini 4 Neon** (Nov 18 — most recent Google frontier model): Positioned as Google's latest frontier flagship.
- **MedGemma 2**: Medical-domain Gemma model now accessible via HuggingFace Transformers, vLLM, Ollama, Unsloth, llama.cpp, and MLX.
- **CellGemma** (Dec 1 — Apache 2.0): Open-weight model specialized for predicting human cell responses to drugs.

### Alibaba / Qwen Team
- **Qwen4-35B-A3B** (Dec 3–4): First mid-size Qwen4 open-weight model; 35B total parameters, 3B active (MoE). Released on HuggingFace and ModelScope under **Apache-2.0**.
- Qwen4 architecture now supported in **Hugging Face Transformers v5.26.0** as `Qwen4ForCausalLM` (text) and `Qwen4ForConditionalGeneration` (image + video).

### Amazon / AWS (announced at re:Invent)
- **Ergo 1.0** (Dec 1): Open-weight Mixture-of-Experts model with **1.1 trillion** total parameters, **55B active** parameters, and a **1M-token** context window. Supported in Transformers v5.25.0.

### DeepSeek
- **DeepSeek V4.1 Flash 1017 Ultra-fast** (Dec 3): Listed as one of the most recent additions on model trackers — no official blog post confirmed at search time.

### Z.AI
- **GLM-5.4** (Dec 2): New GLM-family release on model trackers.

### MiniMax
- **MiniMax M4** (Dec 3–4): Listed on tracker sites as a recently confirmed entry.

### Microsoft
- **MAI-Transcribe-2.5** (Dec 3–4): Microsoft's latest speech-to-text model appearing on model trackers.

### Anthropic
- No new Claude model confirmed for December. Anthropic announced a **~6-week delay** in pretraining its next frontier model, citing a focus on safety and security work.

---

## 2. Hugging Face Ecosystem

### Transformers v5.26.0 (Released Dec 4)
Five new model architectures added:
| Architecture | Capability |
|---|---|
| **Qwen4** | Text, image, and video input |
| **Qwen4 MoE** | Sparse mixture-of-experts variant |
| **Molmo3** (Ai2) | Spatial and 3D grounding |
| **WeatherNext 2** | Weather forecasting |
| **Liquid Codec** | Audio/compression codec model |

### ZeroGPU (Spaces)
- Free tier: **5 min/day** (logged-in), **2 min/day** (anonymous) — suitable for demos only.

---

## 3. Inference Frameworks & Tools

### llama.cpp
- Build **b12974** (Dec 4) — latest pre-release. Builds ship ~daily.
- Stable release: **v1.1.0** (Nov 26).
- Recent work includes **Hexagon backend** for Qualcomm NPU support.
- Track releases: [github.com/ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)

### vLLM
- Latest: **v0.33.0** (Nov 2). Ships a new minor version roughly every two weeks.
- Remains the go-to production inference engine for multi-GPU setups with continuous batching.
- Track releases: [github.com/vllm-project/vllm](https://github.com/vllm-project/vllm)

### SGLang
- Latest stable: **v0.5.23** (Nov 2).
- **SGLang 1.0** stability release is tracked and planned but not yet confirmed for a December date.
- Track releases: [github.com/sgl-project/sglang](https://github.com/sgl-project/sglang)

### Ollama
- Remains the simplest local inference wrapper (llama.cpp backend), widely used for running Qwen4, Gemma, Mistral models locally.

### Key Comparison (2026 State)
| Framework | Best For |
|---|---|
| **vLLM** | Production multi-GPU, high-throughput API serving |
| **SGLang** | Structured generation, complex agent workflows |
| **llama.cpp** | Local CPU/edge/quantized inference |
| **Ollama** | Easy local dev & testing (wraps llama.cpp) |

---

## 4. LLM Deployment Platforms

### Managed Cloud (Inference APIs)
| Platform | Notes |
|---|---|
| **Fireworks AI** | Fast inference API; supports Qwen4, Llama, Gemma |
| **Together AI** | Multi-model API; widely used for open-source models |
| **Groq** | Ultra-low-latency inference on custom LPU silicon |
| **Cerebras** | High-speed inference on Wafer-Scale Engine hardware |
| **HuggingFace Inference Endpoints** | Managed endpoints for HF models |
| **AWS SageMaker** | Enterprise model deployment on AWS |
| **Google Vertex AI** | Gemini + open model serving on GCP |
| **Azure ML** | Enterprise deployment on Azure |
| **Databricks Model Serving** | ML platform with Unity Catalog integration |

### Open-Source / Self-Hosted Stacks
- **llm-d**: Kubernetes-native distributed LLM serving (new project gaining traction)
- **KServe**: Kubernetes-native model serving platform (standardized API)
- **NeMo Guardrails** (NVIDIA): Programmable safety rails for LLM apps
- **Portkey**: AI gateway for routing between multiple LLM providers

---

## 5. Free GPU & Compute Resources

| Platform | Free Tier | Notes |
|---|---|---|
| **Kaggle** | ~30 GPU hrs/week + ~20 TPU hrs/week | No credit card required |
| **Google Colab** | T4 (16 GB VRAM), sessions up to 12 hrs | Availability fluctuates |
| **HuggingFace ZeroGPU** | 5 min/day (logged in) | For Spaces demos only |
| **Lightning AI** | ~80 GPU hrs/month (interruptible) | Verify on official pricing page |
| **Modal** | ~$30/month in free credits | Serverless GPU |
| **Groq** | Free tier for LLM inference | Vendor-stated; check limits |
| **Cerebras** | Free inference tier | Vendor-stated; check limits |

### Academic / Research Grants
- **NAIRR Pilot** (US): National AI Research Resource for US academic researchers.
- **NSF ACCESS** (US): Large compute allocations for academic projects.

---

## 6. Notable arXiv Papers (Dec 1–5, 2026)

| Paper | Key Claim |
|---|---|
| [2612.04579] *Architectural Limits on Working Memory Make LLMs More Human-Like* | Shrinking hidden dims and pruning attention heads reduces LLM working-memory performance, making them closer to human limits. |
| [2612.03587] *Exploratory Decoding: Navigating Continuous Behavioral Spaces for Diverse Open-Ended LLM Generation* | Proposes searching a continuous behavioral concept space to improve output diversity (beyond temperature or discrete prompts). |
| [2612.01744] *DecoTrace: Reducing Topology Traces in LLM Multi-Agent Systems* | Training-free method to reduce topology leakage in multi-agent LLM communication. |
| [2612.02458] *Autoformalization in Mathematics* | Advances in LLM-assisted formal proof generation. |

> **Note:** arXiv record growth hit a peak of **40,363 submissions in September 2026**. As of October 2026, arXiv limits submissions to 2 per author per month due to volume concerns.

---

## 7. Quick Trends & Takeaways

1. **MoE is now mainstream**: Both Qwen4-35B-A3B (3B active) and Amazon Ergo (55B active / 1.1T total) are MoE, confirming sparse activation as the default architecture for large open-weight models.
2. **1M-token context windows**: Ergo's 1M context brings ultra-long context to open-weight models — previously only closed models like Gemini offered this.
3. **Multimodal by default**: Transformers v5.26.0 adds Qwen4 with image+video and Molmo3 for spatial 3D grounding — text-only is becoming the exception.
4. **Safety delay at Anthropic**: The 6-week pretraining delay signals an industry shift toward safety-first timelines, even at leading frontier labs.
5. **arXiv flood management**: The 2-submissions-per-author cap reflects the pressure from AI-assisted paper writing at scale.

---

## Sources

- [New AI Models — December 2026 LLM Releases (llmgateway.io)](https://llmgateway.io/timeline)
- [AI Model Release Tracker (opper.ai)](https://opper.ai/model-releases)
- [New AI Models: Live Release Tracker (benchlm.ai)](https://benchlm.ai/model-updates)
- [AI New Model: December 2026's Shocking Breakthroughs (buildez.ai)](https://buildez.ai/blog/ai-new-model-december-2026-breakthroughs)
- [New and upcoming AI models 2026 (artificialwatch.com)](https://artificialwatch.com/releases)
- [Hugging Face Release Notes December 2026 (releasebot.io)](https://releasebot.io/updates/huggingface)
- [Hugging Face ships transformers v5.26.0 with Qwen4, Molmo3 (aiweekly.co)](https://aiweekly.co/alerts/hugging-face-ships-transformers-v5260-with-qwen4-molmo3)
- [Transformers v5.26.0 — Qwen4, Molmo3 and Liquid… (ai-tldr.dev)](https://ai-tldr.dev/releases/huggingface-transformers-5-26-0/)
- [AI News December 4, 2026 (aienews.org)](https://aienews.org/digest/2026-12-04/)
- [8 LLM Inference Frameworks You Should Try in 2026 (KDnuggets)](https://www.kdnuggets.com/8-llm-inference-frameworks-you-should-try-in-2026)
- [llama.cpp release history (machinenotes.com)](https://machinenotes.com/releases/llama-cpp)
- [AI Infrastructure Digest 2026-12-04 (GitHub)](https://github.com/kouweizhu/agents-radar/issues/1234)
- [AI Infrastructure Digest 2026-12-01 (GitHub)](https://github.com/duanyytop/agents-radar/issues/4570)
- [Free GPU Cloud Options for AI 2026 (gmicloud.ai)](https://www.gmicloud.ai/en/blog/best-free-gpu-cloud-options-for-ai-startups-and-researchers)
- [Free GPU for AI: Google Colab vs Kaggle (tensorcore.si)](https://tensorcore.si/free-gpu-for-ai/)
- [Free & Low-Cost GPU Cloud Providers 2026 (opsnexusai.com)](https://opsnexusai.com/blog/free-low-cost-gpu-hosting-ai-models/)
- [arXiv 2612.04579 — Architectural Limits on Working Memory](https://arxiv.org/abs/2612.04579)
- [arXiv 2612.03587 — Exploratory Decoding](https://arxiv.org/abs/2612.03587)
- [arXiv 2612.01744 — DecoTrace](https://arxiv.org/abs/2612.01744)
- [Is the arXiv Apocalypse upon us? (arXiv:2610.34449)](https://arxiv.org/pdf/2610.34449)
- [Best Open-Source AI Platforms for 2026 (greennode.ai)](https://greennode.ai/blog/best-open-source-ai-platforms)
- [Top 15 LLMOps Tools 2026 (DataCamp)](https://www.datacamp.com/blog/llmops-tools)
