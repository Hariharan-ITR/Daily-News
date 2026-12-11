# Gen AI Tech Update — December 11, 2026

> Daily recap of Generative AI developments: model releases, tools, frameworks, deployment platforms, and free compute resources.

> **Verification status:** Web search only. The Hugging Face and aitoolly.com pages could not be fetched from this session (network access blocked), so the items below come from search snippets and secondary aggregators. Items are tagged **[Confirmed by snippet]** (matched across several sources) or **[Unverified]** (single aggregator or vendor claim). Confirm against official sources before acting on any of them. Coverage is also thinner than a full 24-hour sweep, because the search tool returned few items dated Dec 10–11, 2026.

---

## 1. Latest Model Releases

### Frontier / Closed-Source

| Lab | Model | Status | Notes |
|-----|-------|--------|-------|
| **Google** | Gemini 4 (Neon, Carbon, Hydrogen) | Rolling out [Confirmed by snippet] | Neon is in the Gemini API / Google AI Studio, Workspace, and the Gemini app. Listed in Google's November 2026 recap. |
| **Google** | Gemini agent "minis" for Workspace | Worldwide expansion, Dec 9 [Unverified] | Admins can attach Claude Opus / Sonnet; OpenAI models reportedly arriving in preview the following week. |
| **Anthropic** | Next flagship | No name or date disclosed [Unverified] | One tracker says pretraining is planned for January 2027. Treat as rumor. |
| **OpenAI** | GPT-6.2 Astra / Sol | In the API [Unverified] | Reported in late-November coverage. |

### Open-Weight / Open-Source

| Model | License | Notes |
|-------|---------|-------|
| **MiniMax M4** | Open weights [Unverified] | Multimodal MoE, 1M-token context. Reported around Dec 3–9. Benchmark claims are the developer's own. |
| **Qwen4-35B-A3B** (Alibaba Qwen) | Apache-2.0 [Unverified] | Multimodal MoE, 1M context. Listed as on Hugging Face in early December. |
| **Amazon Ergo** | Open weights, agentic reasoning for software engineering [Unverified] | Reported ~1.1T parameters, launched Dec 1. |
| **Ai2 DR-Tulu2-4B** + DR-Anything framework | Open [Unverified] | Open deep-research agent, Dec 1. |
| **Ai2 Molmo 3** / **MolmoWeb 2** | Open [Unverified] | Molmo 3 post listed Dec 3. |
| **Meta Muse Ember 1.1** | [Unverified] | Coding and agent workflows, Dec 7. |
| **Cohere Command A+** | Open weights (W4A4 and BF16 on HF) [Unverified] | Named as a headline open release in a weekly roundup. |
| **Recursive Flint 1.1** | Apache 2.0 [Unverified] | Reported Dec 2; sparse listing. |

---

## 2. Hugging Face and Open-Source Ecosystem

- **Transformers v5.26.0** released Dec 4, 2026, after v5.25.0 and v5.25.1 on Dec 3 [Unverified; release-notes aggregator].
- **recall-eval** (Hugging Face): evaluation dataset and toolkit that measures how well memory tools find answers in coding-agent transcripts. Dated Dec 9 [Unverified].
- **"Harness Adapters for All"** Hugging Face blog post (Dec 7–8). Only the title was visible, so no content can be summarized [Unverified].
- **State of Open Source on Hugging Face: Fall 2026** is a Hugging Face blog post. Its title is confirmed, but its content could not be read from this session.

---

## 3. Tools & Frameworks

### Inference Engines

- **llama.cpp**: sources disagree on whether the 1.0 release happened. One newsletter says it did, with semantic versioning for the C libraries from v1.0.0 and removal of `--defrag-thold`. Another reports v0.9.0 with an FP8 file type. Check the GitHub releases page [Unverified].
- **vLLM**: latest reported as v0.33.0 (Nov 2, 2026), with v0.34.0 release candidates in progress [Unverified].
- **SGLang**: latest reported as v0.5.23 (Nov 2, 2026) [Unverified]. A remote-code-execution bug was reported in a November newsletter. Check the advisory before upgrading.
- **Hugging Face Text Generation Inference**: in maintenance mode since Mar 21, 2026. Hugging Face now points users to vLLM, SGLang, llama.cpp, or MLX [Confirmed by snippet, multiple sources].

### Agent Frameworks

- **Microsoft Agent Framework**: successor to AutoGen and Semantic Kernel. One source lists v1.26.0 (Nov 12) [Unverified].
- **Claude Agent SDK**: reported at v0.2.190 on Dec 4 [Unverified].
- **LangGraph**: agent-as-graph framework, covered in recent coverage [Unverified].
- **Spring AI Agent** (Java/Kotlin), reported Dec 3 [Unverified].
- **Salesforce Agent Identity and Agent Memory**, Dec 3, with some pieces GA on Dec 8 [Unverified].

---

## 4. Deployment Platforms for Inference

- **Self-hosted, high-throughput**: vLLM, SGLang. For production, sources generally recommend vLLM by default [Confirmed by snippet, multiple sources].
- **Local and desktop**: llama.cpp, Ollama, LM Studio, MLX.
- **Hosted, provider-routed**: Hugging Face Inference Providers, which route to partner providers over an OpenAI-compatible API.
- **Serverless GPU**: Modal (Starter plan includes $30/month compute credit, per vendor page).

---

## 5. Free Resources for AI Work

### Free inference APIs

- **Google AI Studio**: described as the most generous permanent free tier, with Flash-family models. One source says the free quota for Gemini 2.5 Pro was cut to 50 requests/day in April 2026 [Unverified].
- **Cerebras**: free tier of 1M tokens/day [Unverified].
- **Groq**: free tier, but one source reports several models deprecated in June 2026 [Unverified].

### Free or low-cost GPU

- **Google Colab**: free T4 GPUs, reportedly 15–30 GPU hours/week. The source is an October 2025 guide, so the figures may be stale [Unverified].
- **Changes to watch**:
  - Oracle Cloud Always Free Ampere A1 cut from 4 OCPU / 24 GB to 2 OCPU / 12 GB, effective June 15, 2026. Instances over the new limit face termination from August 18, 2026 [Unverified].
  - Together AI removed its free tier and now requires a $5 minimum prepaid purchase [Unverified].

---

## 6. Research (arXiv)

- The search returned no papers dated December 10–11, 2026. The most recent indexed digests were from early January 2026 on a third-party Korean arXiv mailing list. They are not arXiv listings, so no paper links are cited here from this week.
- **Action:** check arxiv.org listings for cs.CL, cs.LG, and cs.AI for Dec 10–11, 2026 before publishing this recap.

---

## Sources

- [Google AI updates, November 2026](https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-november-2026/)
- [AI Models Released in December 2026](https://www.nocode.mba/ai-release-tracker/2026/12)
- [AI Agents News, week of Dec 10, 2026](https://aiagentstore.ai/ai-agent-news/this-week)
- [AI Agents News Brief, Dec 5, 2026](https://aiagentsdirectory.com/news/ai-agents-news-brief-december-5-2026)
- [Hugging Face Release Notes, Dec 2026 (Releasebot)](https://releasebot.io/updates/huggingface)
- [State of Open Source on Hugging Face: Fall 2026](https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026) (title only; not readable from this session)
- [Hugging Face Blog Overview: Harness Adapters for All (aitoolly, Dec 8)](https://aitoolly.com/ai-news/article/2026-12-08-hugging-face-announces-harness-adapters-for-all-overview-and-what-the-headline-signals) (not readable from this session)
- [vLLM, Ollama, LM Studio, llama.cpp: choosing an inference engine in 2026](https://bizon-tech.com/blog/best-llm-inference-engines)
- [llama.cpp hits 1.0](https://buttondown.com/insiderllm/archive/llamacpp-hits-10-heres-what-breaks/)
- [Best free cloud GPU tiers (Modal)](https://modal.com/resources/best-free-cloud-gpu-tiers)
- [Free AI inference API tiers comparison (GMI Cloud)](https://www.gmicloud.ai/en/blog/free-ai-inference-api-tiers-comparison)
- [Free GPU cloud credits 2026 (Spheron)](https://www.spheron.network/blog/free-gpu-cloud-credits-2026/)
- [Awesome Free Compute 2026](https://amitpandeytiktok.github.io/awesome-free-compute-2026/compute.html)
- [arXiv digest mailing list (third-party, Korean)](https://2shin0.github.io/arxiv-ai-mailing/LLM/2026-01-01)

*Vendor and aggregator pages are commercial content. Their claims are not independently verified here.*
