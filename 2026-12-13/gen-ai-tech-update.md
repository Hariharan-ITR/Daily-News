# Gen AI Tech Update — December 13, 2026

> Recap of Generative AI developments from roughly the last 24 hours (window: Dec 12–13, 2026): model releases, tools, frameworks, deployment platforms, and free compute.
>
> **Reliability note:** Search coverage for this window was thin. Most items below come from secondary aggregators and newsletters, not official lab posts. Items marked ⚠️ are unconfirmed and should be checked against the primary source before use.

---

## 1. Latest Model Releases

### Frontier / Closed-Source

| Lab | Model | Status | Notes |
|-----|-------|--------|-------|
| **OpenAI** | GPT-6.3 Astra | Rolling out (⚠️ date reported as Dec 11 or Dec 12) | Available in ChatGPT, Codex and the API; adds audio and video understanding |
| **Google** | Gemini Transcribe Live 1 / Gemini Transcribe 1 | Released (⚠️ secondary source) | Streaming speech-to-text (Live 1) and recorded-audio transcription up to 8 hours (Transcribe 1), via Gemini API and Google AI Studio |
| **Anthropic** | No new model found | — | Newest models per secondary sources: Claude Fable 5.2 and Claude Mythos 5.2 |

### Open-Weight / Open-Source

| Model | License | Notes |
|-------|---------|-------|
| **Qwen4-35B-A3B** (Alibaba Qwen) | Apache-2.0 | Multimodal MoE; reported on HF in early December (⚠️ secondary source) |
| **Amazon Ergo** | — | ~1.1T-parameter release, reported as launched Dec 1 (⚠️) |
| **Inkling 2 Mini** | — | Added in Transformers release v5.24.0 (⚠️) |
| **Granite Docling V2** (IBM) | — | Reported Dec 1 by an aggregator; not confirmed on the official blog (⚠️) |
| **MolmoWeb 2** (Ai2) | — | Open visual web-agent model using RL; Hugging Face blog, Dec 11 |

**Sources:**
- [AI Brief — December 12, 2026 (Sam on AI)](https://samonai.substack.com/p/ai-brief-december-12-2026)
- [AI Daily Digest — 2026-12-12, Issue #241](https://github.com/diclogic/ai-daily-digest/issues/241)
- [Hugging Face Release Notes, December 2026 (Releasebot)](https://releasebot.io/updates/huggingface)
- [AI News, December 11, 2026 (aitoolly)](https://aitoolly.com/ai-news/2026-12-11)

---

## 2. Hugging Face Platform Updates (Dec 7–11)

- **MolmoWeb 2** — open visual web agents trained with reinforcement learning (Dec 11).
- **Petabyte-scale streaming copy from Amazon S3 to Hugging Face Buckets** (Dec 11).
- **Open data behind Nemotron models** and **training the next Olmo with Google Cloud TPUs** (Dec 10).
- **QVAC TranscribePsy2** speech recognition (Dec 10).
- **recall-eval** — an evaluation for agent memory (Dec 9).
- **Harness Adapters for All** (Dec 7; body text not retrieved).
- **State of Open Source on Hugging Face: Fall 2026** — periodic report; worth reading for the broader landscape.

**Sources:**
- [Hugging Face Blog](https://huggingface.co/blog)
- [State of Open Source on Hugging Face: Fall 2026](https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026)

---

## 3. Tools & Frameworks

- **Hugging Face Transformers v5.25.1** — patch release following v5.24.0 (⚠️ from release notes aggregator; verify on GitHub).
- **Agent tooling trend** — agent memory evaluation (recall-eval) and visual web agents (MolmoWeb 2) are the most active areas this window.

**Sources:**
- [Hugging Face Release Notes (Releasebot)](https://releasebot.io/updates/huggingface)

---

## 4. LLM Deployment & Inference Platforms

- **llm-d 1.0** — Kubernetes-native distributed inference stack (announced Oct 20, 2026; still widely covered). Relevant for production multi-node serving.
- **Amazon SageMaker Inference** — AWS 2026 year-to-date review lists 13 new capabilities including capacity-aware instance pools and inference observability dashboards.
- **Together AI** — inference platform update with controlled rollouts, rollbacks, and deployment-lifecycle management.
- **Cirrascale Inference Platform** — production release (Sep 2026); routes workloads across NVIDIA, AMD and other accelerators.
- **vLLM v0.26.0** — adds Kubernetes Dynamic Resource Allocation (DRA) support for GPU scheduling (⚠️ date not confirmed here).

**Sources:**
- [Red Hat — llm-d 1.0 press release](https://www.redhat.com/en/about/press-releases/llm-d-1-advances-open-cost-efficient-ai-inference-production-scale)
- [AWS — SageMaker Inference 2026 YTD](https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-inference-2026-year-to-date-launches-in-review/)
- [Together AI — production platform for open-weight inference](https://together.ai/blog/the-production-platform-for-open-weight-ai-inference)
- [HPCwire — Cirrascale Inference Platform](https://www.hpcwire.com/aiwire/2026/09/15/cirrascale-inference-platform-routes-ai-workloads-across-nvidia-amd-and-other-accelerators/)
- [DEV Community — vLLM v0.26.0](https://dev.to/soytuber/vllm-v0260-improves-cuda-graphs-plus-llamacpp-stockfish-161-amd-gpu-operator-2ipg)

---

## 5. Free GPUs & Free AI Resources

| Provider | Free Tier | Notes |
|----------|-----------|-------|
| **Lightning AI** | ~80 free GPU hours/month (cloud IDE) | Per June 2026 guide; verify current quota |
| **Hugging Face ZeroGPU** | ~5 min GPU time/day | Free accounts; good for Spaces demos |
| **Cloudflare Workers AI** | 10,000 Neurons/day | Hosted-model allowance, not raw GPU |
| **Kaggle** | GPU notebooks, weekly quota | No credit card required |
| **Google Colab** | Dynamic GPU allocation | No published hard limit |
| **AMD Developer Cloud** | Free GPU credits for developers | How-to claim guide, 2026 |

**Changes to watch (⚠️ conflicting sources):**
- AWS reportedly closing new-customer access to its free GPU tier (July 30, 2026 cutoff per one roundup).
- Oracle Always Free: one source reports the Ampere A1 allocation was reduced in June 2026; another says it continues. Check Oracle's current page. Note that Always Free is CPU-only.

**Startup programs:** Google for Startups AI (up to $350K credits); AWS Activate.

**Sources:**
- [Best Free GPU Cloud Options (GMI Cloud)](https://www.gmicloud.ai/en/blog/best-free-gpu-cloud-options-for-ai-startups-and-researchers)
- [Free GPU Credits for AMD AI Developers](https://www.amd.com/en/developer/resources/technical-articles/2026/how-to-claim-amd-cloud-credits.html)
- [Free GPU Cloud Credits 2026 (Spheron)](https://www.spheron.network/blog/free-gpu-cloud-credits-2026/)
- [Awesome Free Compute 2026](https://amitpandeytiktok.github.io/awesome-free-compute-2026/compute.html)

---

## 6. Research Papers (arXiv)

No papers dated Dec 12, 2026 could be verified in this search pass. Recent listings found were from early December 2026:

- **arXiv:2612.04517** — hallucination in multimodal LLMs.
- **arXiv:2612.05422** — memory for personalized LLM agents.

**Sources:**
- [arXiv cs.AI listings](https://arxiv.org/list/cs.AI/current)
- [arXiv cs.AI, December 2025 archive](https://arxiv.org/list/cs.AI/2025-12)

---

## 7. Methods & Trends

- **Native multimodal APIs** — audio, video and transcription are being folded into flagship and API models (GPT-6.3 Astra, Gemini Transcribe).
- **Agent evaluation and memory** — recall-eval on Hugging Face and the arXiv memory paper point to memory as a measured capability.
- **Open-weight MoE models** — Qwen4-35B-A3B and Amazon Ergo continue the trend toward large sparse models with Apache-2.0 or permissive licensing.
- **Controlled rollouts for inference** — Together AI and SageMaker emphasize staged deployment, rollback, and observability.

---

*Last updated: December 13, 2026 | Sources: Hugging Face blog and release notes, lab announcements via aggregators, AWS/Red Hat/Together AI, arXiv listings. Items marked ⚠️ need primary-source verification.*
