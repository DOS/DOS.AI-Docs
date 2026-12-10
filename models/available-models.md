# Available Models

DOS AI serves high-quality open-source LLMs and frontier cloud models via an OpenAI-compatible API. Self-hosted models run on dedicated GPU clusters in Singapore (`asia-southeast1-b`) with NVMe storage and sub-250ms TTFT. Cloud models are served via enterprise partner backends for maximum coverage and high availability.

## Smart Routing (`auto`)

Use `auto` as the model ID to let the DOS AI Smart Router automatically select the best model for each request. The router classifies incoming prompts into 3 complexity tiers (Simple, Medium, Complex) using task classification, reasoning depth, and context length.

```python
response = client.chat.completions.create(
    model="auto",  # Smart routing dynamically selects the optimal model
    messages=[{"role": "user", "content": "Analyze this multi-step agent workflow..."}],
)
```

### Escalation Order for Complex Requests

When a request needs advanced multi-step reasoning, complex coding, or agent loops, the Smart Router escalates through these models in order (as of 2026-12-10, from the `route_members` of `auto` in `GET /v1/catalog`):

| Priority | Model | Model ID | Context | Input (per 1M) | Output (per 1M) |
| :------- | :---- | :------- | :------ | :------------- | :-------------- |
| 1 | Gemini 4 Hydrogen | `gemini-4-hydrogen` | 1.05M | $1.50 | $7.50 |
| 2 | GPT-6 Luna | `gpt-6-luna` | 1.05M | $0.095 | $0.475 |
| 3 | Gemini 3.8 Flash | `gemini-3.8-flash` | 1M | $0.75 | $3.75 |
| 4 | Qwen 3.8 Max | `qwen3.8-max` | 1M | $1.70 | $5.10 |
| 5 | DeepSeek V4.1 Flash 1017 | `deepseek-v4.1-flash-1017` | 1.05M | $0.20 | $0.60 |

*Note: Simple and Medium tier requests remain on the in-house self-hosted model (`dos`) to optimize speed and cost.*

---

## Model Catalog

### Curated Platform Models & In-House Cluster (`dos`)

`dos` is DOS.AI's curated meta-model and intelligent execution endpoint, pre-tuned for DOSClaw agent workflows, ReAct loops, and native tool-calling with zero markup. Requests sent to `model: "dos"` default to the self-hosted Singapore GPU cluster (`qwen3.8-27b` at **$0.07** input / **$0.50** output per 1M tokens).

Other models can be called directly by their model ID at their own rate; see the catalog below.

#### High-Availability & Circuit Breakers
Requests to `model: "dos"` execute on the in-house Singapore GPU cluster with automatic multi-provider circuit breaker failover defined in the Supabase catalog, so requests keep working during upstream provider maintenance.

---

### Frontier & Cloud Models

A selection of the catalog. The full list of 66 chat models is at [dos.ai/models](https://dos.ai/models).

| Model | Model ID | Input (per 1M) | Output (per 1M) | Cached input (per 1M) | Context | Promotion |
| :---- | :------- | :------------- | :-------------- | :-------------------- | :------ | :-------- |
| **GPT-6 Luna** | `gpt-6-luna` | $0.095 | $0.475 | $0.0095 | 1.05M | 5% off list via Azure |
| **GPT-6 Sol** | `gpt-6-sol` | $1.90 | $9.50 | $0.19 | 1.05M | 5% off list via Azure |
| **GPT-6 Astra** | `gpt-6-astra` | $9.50 | $47.50 | $0.95 | 1.05M | 5% off list via Azure |
| **Gemini 3.8 Flash** | `gemini-3.8-flash` | $0.75 | $3.75 | $0.075 | 1M | — |
| **Gemini 4 Hydrogen** | `gemini-4-hydrogen` | $1.50 | $7.50 | $0.075 | 1.05M | — |
| **DeepSeek V4.1 Flash** | `deepseek-v4.1-flash` | $0.21 | $0.84 | $0.0042 | 1.05M | 30% off list via BytePlus |
| **DeepSeek V4 Pro** | `deepseek-v4-pro` | $0.528 | $1.584 | $0.0176 | 1M | 60% off list via BytePlus |
| **Qwen 3.8 Flash** | `qwen3.8-flash` | $0.1275 | $0.3995 | $0.016 | 1M | 15% off list via Alibaba Cloud (Qwen) |
| **Qwen 3.8 27B** | `qwen3.8-27b` | $0.20 | $2.50 | — | 256K | — |
| **Qwen 3.8 Max** | `qwen3.8-max` | $1.70 | $5.10 | $0.25 | 1M | 15% off list via Alibaba Cloud (Qwen) |
| **Claude Sonnet 5.5** | `claude-sonnet-5-5` | $2.00 | $10.00 | — | 1M | — |
| **Claude Opus 5.5** | `claude-opus-5-5` | $4.00 | $20.00 | $0.20 | 1M | — |
| **Claude Sonnet 5** | `claude-sonnet-5` | $2.00 | $10.00 | $0.20 | 1M | — |
| **Claude Opus 5** | `claude-opus-5` | $5.00 | $25.00 | $0.50 | 1M | — |
| **Muse Wonder 1.0** | `muse-wonder-1.0` | $4.00 | $20.00 | $0.20 | 1.05M | — |
| **Muse Spark 1.3** | `muse-spark-1.3` | $1.25 | $4.25 | $0.15 | 1.05M | — |
| **Muse Spark 1.3 (Contributor)** | `muse-spark-1.3-contributor` | $0.10 | $0.20 | $0.002 | 1.05M | — |
| **Muse Spark 1.2** | `muse-spark-1.2` | $1.25 | $4.25 | $0.15 | 1.05M | — |
| **Muse Spark 1.1** | `muse-spark-1.1` | $1.25 | $4.25 | $0.15 | 1.05M | — |

> Prices as of 2026-12-10, in USD per 1M tokens, from the Production catalog (`GET https://api.dos.ai/v1/catalog`). The price shown is the lowest current price across a model's providers. Prices change; the live list is at [dos.ai/models](https://dos.ai/models) and [dos.ai/pricing](https://dos.ai/pricing), and `GET /v1/catalog` returns the exact current prices, including any `promo_pct`.

---

### Embedding Models

| Model | Provider | Dimensions | Max Input Tokens | Model ID |
| :---- | :------- | :--------- | :--------------- | :------- |
| **Qwen3-Embedding-4B** | DOS.AI (self-hosted) | 2560 | 32,768 | `qwen3-embedding-4b` |
| **BGE-Large-EN-v1.5** | Cloudflare | 1024 | 512 | `bge-large-en-v1.5` |

See the [Embeddings API reference](../api-reference/embeddings.md) for request/response formats and code examples.

---

### Image Generation Models

DOS.AI supports specialized text-to-image and visual generation models for autonomous agents, MCP marketing tools (`generate_marketing_image`), and direct visual generation:

| Model | Provider | Resolution / Tiers | Billing Unit | Model ID | Primary Use Case |
| :---- | :------- | :----------------- | :----------- | :------- | :--------------- |
| **Wan 2.2 T2I Flash** | Alibaba Cloud | Up to 1024×1024 | Per image | `wan2.2-t2i-flash` | High-speed creative marketing visual generation, banners |
| **Gemini Image (Nano Banana 2)** | Google Cloud | 1K / 2K | Variable Tokens (Input + Output) | `nano-banana-2` | Multimodal instruction-following, bilingual marketing copy |
| **Nano Banana Pro** | Google Cloud | 1K / 2K | Variable Tokens (Input + Output) | `nano-banana-pro` | High-fidelity photorealistic rendering and design assets |

> **Agent Model Priority Rule**: In DOSClaw, image generation models can be included in an agent's ordered **Model Priority list** (`model_chain`) to designate preferred visual tool routes. However, an image model **cannot** be assigned as the Primary Chat Model (`model_chain[0]`), which strictly requires conversational chat capabilities.

---

## Model Details

### GPT-6 Luna
OpenAI's latest cost-efficient frontier reasoning model. Features state-of-the-art instruction following, coding, structured JSON outputs, and native tool-calling agent capabilities (from $0.095 in / $0.475 out per 1M tokens as of 2026-12-10).

- **Best for**: Autonomous agent loops, function calling, high-volume production chat, code assistance
- **Strengths**: 1.05M context window, exceptional price-to-performance, Azure Foundry low-latency hosting
- **Model ID**: `gpt-6-luna`

### DOS Curated Meta-Model (`dos`)
DOS.AI's curated meta-model pre-tuned for DOSClaw agent workflows, ReAct loops, and low-latency execution. Served from our in-house Singapore GPU cluster (sub-250ms TTFT) with unified zero-markup billing.

- **Best for**: Agent turn executions, customer support, fast interactive chat, CJK bilingual tasks
- **Strengths**: Sub-250ms TTFT, 256K context, automatic catalog circuit breakers
- **Model ID**: `dos`

### Gemini 3.8 Flash
Google's high-speed multimodal reasoning model with hybrid thinking, 1M context window, and sub-second execution.

- **Best for**: Real-time document parsing, large multimodal payloads, high-throughput applications
- **Strengths**: 1M context, sub-second TTFT, native audio/video/image comprehension
- **Model ID**: `gemini-3.8-flash`

### Meta Muse Family (`muse-wonder-1.0` & `muse-spark-1.3`)
Meta Superintelligence Labs' flagship natively multimodal family built for visual chain-of-thought reasoning, multi-agent orchestration, and high-craft front-end/UI engineering.

- **Best for**: UI/UX design & interactive front-end code generation (`muse-wonder-1.0`), multimodal reasoning & tool calling (`muse-spark-1.3`)
- **Strengths**: 1.05M context window, native vision + text input, prompt caching, low-cost `muse-spark-1.3-contributor` tier
- **Model ID**: `muse-wonder-1.0`, `muse-spark-1.3`, `muse-spark-1.3-contributor`, `muse-spark-1.2`, `muse-spark-1.1`

---

## Choosing the Right Model

| Use Case | Recommended Model | Why |
| :------- | :---------------- | :-- |
| **Let DOS AI decide** | `auto` | Smart Router dynamically matches task complexity and cost |
| **Fastest agent execution & lowest latency** | `dos` | Self-hosted 27B dense cluster in Singapore, sub-250ms TTFT |
| **Ultra-low cost frontier reasoning** | `gpt-6-luna` | From $0.095 / $0.475 per million tokens with 1.05M context |
| **Sub-second large document analysis** | `gemini-3.8-flash` | 1M context window, Google Cloud high-throughput backend |
| **UI/UX design & front-end code generation** | `muse-wonder-1.0` | Meta's specialized design & creative coding model |
| **Enterprise agentic coding & architecture** | `claude-sonnet-5` | Frontier agentic coding quality |
| **Deep mathematical reasoning** | `deepseek-v4-pro` | SOTA chain-of-thought problem solving |

---

## Operational Telemetry & Provider Comparison

Every model detail page in the [Dashboard](https://app.dos.ai/models) features live, rolling operational telemetry across all active provider routes:

| Metric | Description | Source / Contract |
| :----- | :---------- | :---------------- |
| **Median Latency (p50)** | Median round-trip execution latency | Real observed inference requests over a 7-day rolling window |
| **P95 Latency** | 95th-percentile response latency | Measures tail latency under peak conditions |
| **TTFT (Time-to-First-Token)** | Time to first streaming token | Observed on streaming requests across edge locations |
| **Throughput (TPS)** | Tokens generated per second (`tok/s`) | Real measured generation throughput |
| **Uptime & Reliability** | Success ratio percentage over total attempts | Excludes client-side cancellations and user-side bad requests |

> **Telemetry Sample Threshold**: To maintain rigorous evidence standards, a model route requires at least **20 valid samples** before publishing live operational telemetry. Routes with fewer observations report `insufficient_data` or `unavailable` with clean dash (`-`) indicators until warmed up.

---

## Independent Benchmarks

DOS AI continuously synchronizes independent benchmark evidence from leading evaluation authorities, attributing each metric with capture dates and direct evaluation links:

- **Artificial Analysis**: Intelligence Index, Coding Index, and Agentic Index.
- **Design Arena**: Elo rating, win rate percentage, and leaderboard rank.

Benchmark scores are displayed directly on each model's detail page, complete with normalized visual progress bars (0–100) and direct hyperlinks to public methodology audits.

---

## Listing Models via API

Retrieve the current list of available models programmatically:

```bash
curl https://api.dos.ai/v1/models \
  -H "Authorization: Bearer $DOS_API_KEY"
```

For the full retail catalog including pricing, context lengths, and capability flags:

```bash
curl https://api.dos.ai/v1/catalog \
  -H "Authorization: Bearer $DOS_API_KEY"
```
