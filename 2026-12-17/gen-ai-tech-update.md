# Gen AI Tech Update — December 17, 2026

> Recap of Generative AI developments in roughly the last 24 hours: model releases, tools, frameworks, inference platforms, methods/papers, and free compute resources.
>
> **Reliability note:** Search coverage for this window was thin. Most results were third-party trackers, aggregators, and vendor blogs, and several sources contradict each other. Items are tagged with a confidence level. Anything marked **Unverified** should be checked against the official vendor or project page before it is relied on.

---

## 1. Latest Model Releases

### Frontier / Closed-Source

| Lab | Model | Status | Confidence | Notes |
|-----|-------|--------|-----------|-------|
| **Google** | Gemini 4 Live / Gemini 4 Live Translate | Launched Dec 2, 2026 | Medium | Live speech translation in 70+ languages across Google Translate, Meet and the Gemini Live API |
| **Google** | Gemini Transcribe 1 | Reported Dec 10, 2026 | Low | Single blog source |
| **OpenAI** | GPT-6.2 family (Astra / Sol) | Newest confirmed by trackers | Low | One tracker lists a "GPT-6.3 Astra" dated Dec 11; another says no new model was listed in December. **Unverified** |
| **Anthropic** | Claude Fable 5.2 / Claude Mythos 5.2 | Listed Nov 9, 2026 | Low | No confirmed December release found |

**Deprecations / API changes to note**
- One source says OpenAI shuts down API endpoints for GPT-5, GPT-5-mini and o3 models and points developers to GPT-6.2-sol. **Unverified**; check OpenAI's deprecation page.
- Another source says OpenAI's self-serve fine-tuning API closes Dec 15. **Unverified.**
- Gemini 4 Argon routing to Gemini 4 Carbon was scheduled for Dec 15. Sources disagree on Argon's status.
- Anthropic's messaging updates include asynchronous tool calling in the Messages API. No date was given.

### Open-Weight

| Model | Notes | Confidence |
|-------|-------|-----------|
| **MiniMax M4** | Announced Dec 3, 2026 | Low (tracker only) |
| **Qwen4-35B-A3B** | Open weights reported Dec 4, 2026 | Low (tracker only) |
| **Cohere Command A+** | 218B-parameter MoE, 25B active, Apache 2.0, reported on Hugging Face | Low (roundup only) |
| **NVIDIA Nemotron 3.5 ASR** | ~600M-parameter open multilingual streaming speech-to-text, aimed at voice agents | Low (roundup only) |
| **Ideogram 4.0** | 9.3B-parameter text-to-image, open weights under a non-commercial license | Low; not clearly dated |

**Image model (not an LLM):** Nano Banana 3 was reported Dec 8, 2026 (tracker only).

---

## 2. Tools, Frameworks and Platform Updates

| Item | What's new | Confidence | Source |
|------|-----------|-----------|--------|
| **Hugging Face `tokenizers` v1.0.0** | Blog post dated Dec 16, 2026, titled "Faster. Correct. Everywhere." Body text not retrieved | Medium (title and date confirmed in blog index) | [HF blog](https://huggingface.co/blog) |
| **Hugging Face Memo Series** | Short policy-focused pieces pairing open-source insights with policy recommendations, launched Dec 16 | Medium | [HF blog](https://huggingface.co/blog) |
| **Hugging Face Diffusers.js** | Blog post dated Dec 15, 2026 | Medium (title only) | [HF blog](https://huggingface.co/blog) |
| **Hugging Face SSH host key rotation** | Users were told to fix SSH host key issues before Dec 9, 2026 | Low (third-party guide) | [explainx.ai](https://explainx.ai/blog/hugging-face-post-quantum-ssh-host-key-rotation-december-9-2026) |
| **Inferact** | Startup founded by vLLM creators and core maintainers, announced via LinkedIn. Date not shown | Low | LinkedIn post (see search trail) |

---

## 3. Platforms for Deploying and Serving LLMs / Inference

- **Modal:** Its docs recommend vLLM for general workloads and SGLang for decode-heavy workloads. For Kimi K3 it offers OpenAI-compatible access through Model APIs and dedicated capacity. [Modal LLM guide](https://modal.com/docs/guide/high-performance-llm-inference)
- **vLLM / SGLang:** Open-source inference engines. One guide says SGLang has better primitives for structured-output-heavy workloads. [Awesome LLM Inference Engine](https://github.com/sihyeong/Awesome-LLM-Inference-Engine)
- **Cerebras:** Third-party guides cite roughly 2,000 tokens/s on supported models. One source notes community benchmarks diverge from vendor-published numbers. **Unverified**
- **Groq:** Reportedly deprecated `llama-3.1-8b-instant`, `llama-3.3-70b-versatile`, `llama-4-scout` and `qwen3-32b` in 2026. **Verify on the Groq model deprecations page before building on it.**
- **Fireworks AI:** Publishes a current "best LLM API providers" comparison. [Fireworks blog](https://fireworks.ai/blog/best-llm-api-providers)

---

## 4. Methods and Research (arXiv)

- An arXiv listing for December 2026 includes IDs in the 2612 range, such as 2612.05422 and 2612.05702. Latest entries seen were dated Dec 4, 2026. [arxiv.org cs.AI](https://arxiv.org/list/cs.AI/2025-12) (check the 2026-12 listing directly)
- **GAPMem**: a graph-constrained memory approach for personalized LLM agents (one aggregator mention). **Unverified** until the paper is opened on arXiv.
- Recent LLM paper roundups are on the Korean arXiv mailing digest. These mostly cover late 2025 items, so they're useful as background only. [2shin0 arXiv digest](https://2shin0.github.io/arxiv-ai-mailing/LLM/2025-12-18)

**Action:** Pull the 2612 listings from arxiv.org (cs.CL, cs.AI, cs.LG) to get titles and abstracts. Search results could not supply them reliably.

---

## 5. Free GPUs and Free Resources for AI

| Resource | Type | Limits / Notes |
|----------|------|---------------|
| **Google Colab** | Free GPU notebooks | Reported ~15–30 weekly GPU hours on T4s. Free-tier notebooks are public, so avoid sensitive data. Platform is reportedly being folded into DigitalOcean. |
| **Lightning AI** | Free GPU hours | Monthly free allotment |
| **Modal** | Serverless GPU | Sources disagree: one says $30/month recurring free credit (per modal.com/pricing), another calls the free tier unclear. Verify on pricing page. |
| **Google AI Studio** | Free inference API | Reported gemini-3.5-flash free at 1,500 requests/day. Gemini 2.5 Pro free quota reportedly cut to 50/day in April 2026. |
| **Groq** | Free inference API | Reported 40 RPM cap; several models deprecated (see Section 3) |
| **Cloudflare Workers AI** | Free inference | Reported 10,000 neurons/day free |
| **AWS** | Credits | Reported $100 credit plus up to $100 earned; always-free tier is CPU-only with a default GPU quota of zero |
| **Oracle Cloud** | Trial / always-free | $300 trial reaches a GPU. Always-free Ampere A1 reportedly cut to 2 OCPU / 12 GB from June 15, 2026 |
| **RunPod** | Starter credits | Reported $5–$10 starting credits |
| **Together AI** | — | Reported to have dropped its free tier entirely |

All limits above come from third-party guides and need to be checked on each provider's pricing page.

---

## 6. Key Sources

- [Hugging Face Blog](https://huggingface.co/blog)
- [Hugging Face Models](https://huggingface.co/models)
- [arXiv cs.AI](https://arxiv.org/list/cs.AI/2025-12) (check 2612 listings)
- [Modal: Best free cloud GPU tiers](https://modal.com/resources/best-free-cloud-gpu-tiers)
- [Google AI Studio](https://aistudio.google.com)
- [OpenAI API deprecations](https://platform.openai.com/docs/deprecations)
- [Anthropic release notes](https://docs.anthropic.com/en/release-notes/overview)
- [Google Gemini API changelog](https://ai.google.dev/gemini-api/docs/changelog)

---

## 7. Open Items for Verification

1. Confirm whether an OpenAI "GPT-6.3" release exists (sources conflict).
2. Confirm Gemini 4 Argon / Carbon routing and the Dec 15 change.
3. Confirm the Groq model deprecation list.
4. Pull the Hugging Face tokenizers v1.0.0 post body for the actual changes.
5. Pull the arXiv 2612 listings for the paper section.
