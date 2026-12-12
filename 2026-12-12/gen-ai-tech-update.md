# Gen AI Tech Update — December 12, 2026

> Recap of Gen AI developments from roughly the last 24 hours (Dec 11–12, 2026), with verification status on each item. Verified items are backed by a primary source that was readable from this session; leads are from secondary search results and still need checking.

**Source access note:** `huggingface.co`, `arxiv.org`, `nocode.mba` and `theneuron.ai` did not resolve from this session's network, so this recap has no direct Hugging Face Hub or arXiv data. Those sections are marked as gaps rather than filled in. Allow these hosts in the session's network settings to get full coverage on the next run.

---

## 1. Summary

- **Confirmed in the window:** Google's Python GenAI SDK shipped three releases in the past week (v3.7.0, v3.8.0, v3.9.0), the latest on Dec 9. This is the only item this run could verify with a primary source dated inside the window.
- **Unconfirmed leads from the window:** a Thinking Machines "Inkling 2 small" release (reported Dec 11) and a Microsoft Agent Framework 1.29.0 release (reported Dec 7).
- **Context, outside the window:** Google's Gemini 4 Neon was announced Nov 18, 2026, not Dec 11 as one aggregator suggested. It is listed below only as context.
- **No confirmed new frontier model launch** from OpenAI, Anthropic, Meta or Mistral dated Dec 10–12 was found.

---

## 2. Latest Model Releases

### Verified (primary source readable)

| Item | Date | Detail |
|------|------|--------|
| Google Gen AI SDK for Python **v3.9.0** | Dec 9, 2026 | Language-code support for audio transcription; exposes agent environment settings; cache-control options; redacts sensitive fields in `repr`/`str` output. Source: [googleapis/python-genai releases](https://github.com/googleapis/python-genai/releases) |
| Google Gen AI SDK for Python **v3.8.0** | Dec 8, 2026 | Image configuration and metadata fields; exposes `service_tier` usage data; retries HTTP 529 errors by default. Same source. |

### Unconfirmed leads (secondary sources only; verify before relying on)

| Item | Reported date | Detail | Status |
|------|---------------|--------|--------|
| Thinking Machines **Inkling 2 small** | Dec 11, 2026 | Listed in a model release tracker (opper.ai). No vendor post was read. | Unverified |
| Amazon **Ergo** (open-weights agentic model) | Dec 1, 2026 | Reported as first available through Amazon Bedrock. Dates conflict across sources, so the exact date is unconfirmed. | Unverified |
| Ai2 **MolmoWeb 2** (4B / 9B / 27B visual web agents) | Dec 2026 | Listed in a tracker, with weights, training data and code. | Unverified |
| Google **CellGemma** (built on Gemma 4 E4B) | Dec 2026 | Listed in a tracker. | Unverified |

### Context only (outside the 24-hour window)

| Item | Date | Detail |
|------|------|--------|
| Google **Gemini 4 Neon** | Nov 18, 2026 | Mid-tier model between Carbon and Hydrogen. $3 / $15 per 1M input/output tokens. Available on the Gemini API and to AI Pro/Ultra subscribers. Source: [9to5Google](https://9to5google.com/2026/11/18/gemini-4-neon-announcement/), [VentureBeat](https://venturebeat.com/technology/google-launches-gemini-4-neon-with-opus-5-5-level-coding-performance-at-25-lower-api-token-prices) |

---

## 3. Tools, SDKs and Frameworks

| Tool | Date | Update | Source |
|------|------|--------|--------|
| Google Gen AI SDK (Python) | v3.9.0 Dec 9; v3.8.0 Dec 8; v3.7.0 Dec 2 | v3.7.0 added **Agent Templates** and server-side tool invocations; streamed function-call arguments. | [GitHub releases](https://github.com/googleapis/python-genai/releases) |
| Microsoft Agent Framework | v1.29.0, Dec 7 (reported) | Opt-in saving of partial replies when streaming is cancelled. **Breaking change:** workflow tracing span names aligned to OpenTelemetry GenAI conventions. Check dependent dashboards after upgrading. | [Releasebot](https://releasebot.io/updates/microsoft/agent-framework) (secondary) |
| Claude Code TypeScript SDK | v0.1.50 (reported) | Bundles CLI 0.29.9. | [agents-radar digest](https://github.com/duanyytop/agents-radar/issues/4712) (secondary) |

---

## 4. Deployment and Inference Platforms

These are ongoing platforms, not dated to the last 24 hours.

- **llm-d 1.0** — open-source distributed LLM inference on Kubernetes. Red Hat announced it as production-ready; Google Cloud says it is integrating llm-d 1.0 into GKE. Date not confirmed in the search result. [Red Hat press release](https://www.redhat.com/en/about/press-releases/llm-d-1-advances-open-cost-efficient-ai-inference-production-scale)
- **Alchemy Inference API** — launched Nov 3, 2026. Unified interface that routes requests across models by latency, cost or capability. (secondary)
- **Cirrascale Inference Platform** — production release Sept 2026, routing workloads across NVIDIA, AMD and other accelerators. [HPCwire](https://www.hpcwire.com/aiwire/2026/09/15/cirrascale-inference-platform-routes-ai-workloads-across-nvidia-amd-and-other-accelerators/)
- **Together AI** — open-weight inference platform with performance, cost and quality controls (update July 2026). [Together AI](https://together.ai/blog/the-production-platform-for-open-weight-ai-inference)
- **Cerebras** — pay-per-token inference access. [Cerebras](https://cerebras.ai/blog/cerebras-inference-now-available-via-pay-per-token)

---

## 5. Free Resources for AI Work

### Free inference APIs (no GPU of your own)

| Provider | Free offer | Caveat |
|----------|-----------|--------|
| **NVIDIA NIM / build.nvidia.com** | Access to 100+ hosted models via an OpenAI-compatible API; signup credits (about 1,000, with a request-based increase) | Credit terms change; check the live page |
| **Hugging Face Inference Providers** | About 100K credits/month, no card required (per one secondary source) | Verify amount on the Hub's billing page |
| **Arcee Trinity Builders Program** | Free inference on Trinity models for accepted applicants, with credits sized to the project | Selective application; undated in search result |
| **Novita AI** | Some open-weight models at $0/token | The free list rotates |
| **Weights & Biases Inference** | Credits included with Free, Pro and Academic plans | Limited-time promotion |
| **Groq, Cerebras, Google AI Studio, Cloudflare Workers AI** | Free tiers for hosted models | Hosted models only, not a GPU for your own code |

### Free GPU compute

| Provider | Free offer | Caveat |
|----------|-----------|--------|
| **Google Colab** | Free tier with T4 GPU access | Sources disagree on weekly limits; free notebooks are public, so do not use sensitive data |
| **Kaggle** | Weekly GPU quota | Quota size varies |
| **Lightning AI** | About 80 free GPU hours/month (one source; an older guide says 22) | Conflicting figures |
| **Modal** | Monthly free compute credit (reported as $30/mo) | Conflicting reports on whether a recurring tier exists |
| **Oracle Cloud** | Always Free tier; a 30-day $300 credit reaches GPUs | Sources disagree on whether Always Free includes a GPU |
| **Hyperscaler credits** | Google Cloud ~$300, Azure ~$200, AWS up to ~$200 for new users | AWS default GPU quota is zero; request an increase |
| **AMD Developer Cloud** | Free GPU credits for AMD AI developers ([AMD guide](https://www.amd.com/en/developer/resources/technical-articles/2026/how-to-claim-amd-cloud-credits.html)) | Eligibility rules apply |

Check each provider's pricing page before committing. Several sources here conflict or date from mid-2026.

---

## 6. Research (arXiv / Hugging Face)

**Not covered in this run.** `arxiv.org` and `huggingface.co` were unreachable from this session, so no papers or Hub releases dated Dec 11–12 are listed. No arXiv IDs are given, to avoid guessing them. Re-run with those hosts allowed to fill this section.

---

## 7. Sources

- [googleapis/python-genai releases](https://github.com/googleapis/python-genai/releases) — verified
- [Releasebot: Microsoft Agent Framework](https://releasebot.io/updates/microsoft/agent-framework) — secondary
- [9to5Google: Gemini 4 Neon](https://9to5google.com/2026/11/18/gemini-4-neon-announcement/) — context
- [VentureBeat: Gemini 4 Neon](https://venturebeat.com/technology/google-launches-gemini-4-neon-with-opus-5-5-level-coding-performance-at-25-lower-api-token-prices) — context
- [Red Hat: llm-d 1.0](https://www.redhat.com/en/about/press-releases/llm-d-1-advances-open-cost-efficient-ai-inference-production-scale)
- [HPCwire: Cirrascale](https://www.hpcwire.com/aiwire/2026/09/15/cirrascale-inference-platform-routes-ai-workloads-across-nvidia-amd-and-other-accelerators/)
- [Together AI](https://together.ai/blog/the-production-platform-for-open-weight-ai-inference)
- [Cerebras](https://cerebras.ai/blog/cerebras-inference-now-available-via-pay-per-token)
- [AMD: free cloud credits](https://www.amd.com/en/developer/resources/technical-articles/2026/how-to-claim-amd-cloud-credits.html)
- Not reached (blocked): huggingface.co, arxiv.org, nocode.mba, theneuron.ai
