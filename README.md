# DOS AI

**Fast, affordable AI inference and agent platform for open-source models.**

DOS AI is an inference platform that lets you run leading open-source language models through a simple, OpenAI-compatible API. Deploy AI agents with DOSClaw, protect your users with DOSafe, and route intelligently with smart model selection -- all from a single platform.

## Why DOS AI?

- **OpenAI-compatible** -- Swap your base URL and you're done. Works with the OpenAI Python SDK, Node.js SDK, LangChain, LlamaIndex, and any HTTP client.
- **Smart routing** -- Use `auto` to let our 15-dimension classifier pick the best model for each request automatically.
- **Low latency** -- Models served on dedicated GPUs with optimized inference (vLLM). No cold starts, no queues.
- **Pay-as-you-go** -- Only pay for the tokens you use. Eligible new accounts may receive a one-time signup bonus (subject to anti-abuse checks) that covers DOS-provided models and BYOK platform fees; third-party paid models require a real-money top-up, an active paid subscription, or BYOK.
- **Open-source models** -- Access the best open-source models without managing your own infrastructure.

## Quick start

Get up and running in under a minute:

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.dos.ai/v1",
    api_key="dos_sk_...",  # Get your key at app.dos.ai
)

response = client.chat.completions.create(
    model="auto",  # Smart routing picks the best model (or use "dos" for the DOS model)
    messages=[
        {"role": "user", "content": "Explain quantum computing in one paragraph."}
    ],
)

print(response.choices[0].message.content)
```

## Platform

### LLM Inference API

OpenAI-compatible API with smart routing, streaming, function calling, and structured outputs.

| Section | Description |
| --- | --- |
| [Quickstart](getting-started/quickstart.md) | Create an account, get an API key, and make your first request |
| [Authentication](getting-started/authentication.md) | API key management, rate limits, and security best practices |
| [Available Models](models/available-models.md) | Full model catalog with pricing |
| [OpenAI Compatibility](getting-started/openai-compatibility.md) | Migration guide and compatibility details |

### DOSClaw Agents

Deploy AI agents powered by [OpenClaw](https://github.com/nicejoy/openclaw) with multi-channel messaging (Telegram, Zalo OA, Messenger, Discord, Slack, WhatsApp, Lark). Each agent runs in its own isolated container with persistent workspace, memory, tools, and 5,000+ installable skills.

Explore the complete documentation in the **DOSClaw Agents** tab, or jump directly:

- [DOSClaw Overview](dosclaw/README.md)
- [Agent Architecture & Runtime](dosclaw/architecture.md)
- [Workspace Files & Prompt Contract](dosclaw/workspace-files.md)
- [Tools, MCP Connectors & Action Invariants](dosclaw/tools-and-actions.md)
- [Channels Overview](dosclaw/channels/overview.md)
- [Connectors Directory](dosclaw/connectors/overview.md)

### DOSafe

Safety and threat intelligence engine with AI detection capabilities.

| Feature | Description |
| --- | --- |
| [Entity/URL Check](dosafe/overview.md) | Risk assessment against 3.93M+ threat intelligence entries |
| [AI Text Detection](dosafe/partner-api.md) | Detect AI-generated text |
| [AI Image Detection](dosafe/partner-api.md) | Detect AI-generated or manipulated images |
| [AI Video Detection](dosafe/partner-api.md) | 7-layer pipeline for AI video detection |
| [AI Audio Detection](dosafe/partner-api.md) | Detect AI-generated speech and voice clones |
| [Face/Voice Verification](dosafe/partner-api.md) | Liveness detection and biometric matching |

## Available models

| Model ID | Model | Context | Pricing (as of 2026-12-10) |
| --- | --- | --- | --- |
| `auto` | Smart routing (auto-select) | varies | Rate of the model that serves the request |
| `dos` | DOS (in-house, Qwen 3.8 27B on the Singapore cluster) | 256K | $0.07 in / $0.50 out per 1M |
| `gpt-6-luna` | GPT-6 Luna | 1.05M | $0.095 in / $0.475 out per 1M |
| `gemini-3.8-flash` | Gemini 3.8 Flash | 1M | $0.75 in / $3.75 out per 1M |
| `deepseek-v4.1-flash` | DeepSeek V4.1 Flash | 1.05M | $0.21 in / $0.84 out per 1M |
| `qwen3.8-max` | Qwen 3.8 Max | 1M | $1.70 in / $5.10 out per 1M |
| `claude-sonnet-5-5` | Claude Sonnet 5.5 | 1M | $2.00 in / $10.00 out per 1M |
| `llama-3.3-70b` | Llama 3.3 70B | 23K | $0.293 in / $2.253 out per 1M |

Prices are from the Production catalog on 2026-12-10 and may change. See [dos.ai/models](https://dos.ai/models) for every model and its current price, or call the [catalog endpoint](https://api.dos.ai/v1/catalog).

> **Note:** `auto` (smart router) and `dos` ([dos.ai/models/dos](https://dos.ai/models/dos)) are distinct model IDs. Backward-compatible aliases `dos-auto` (for `auto`) and `dos-ai` (for `dos`) remain supported.

## Links

- **Dashboard**: [app.dos.ai](https://app.dos.ai)
- **API base URL**: `https://api.dos.ai/v1`
- **DOSafe**: [dosafe.io](https://dosafe.io)
- **Status**: [status.dos.ai](https://status.dos.ai)
- **Community**: [Telegram](https://t.me/dosai_community) | [Discord](https://discord.gg/dosai)
