# Pricing

DOS AI uses a simple **pay-as-you-go** pricing model. You only pay for the tokens you use, with no minimum commitments, no monthly fees, and no hidden charges.

## Zero-Markup Policy

DOS AI sells cloud and third-party models at no more than the upstream provider's official published list price:
- **Never above list price**: You never pay more for tokens than the provider's published list price.
- **Promotions are marked**: Some provider routes run below list price. The catalog marks each one with `promo_pct`, and the tables below show it in the **Promotion** column.
- **Single Transparent Bill**: Consolidate multiple model providers into one unified account, API key, and balance.

---

## Free Tier & Promotional Credits

Every new account receives **$5.00 in free credits** to get started. This is enough for substantial experimentation and prototyping before you need to add funds.

| Model | Approximate Free Usage |
| :---- | :--------------------- |
| **GPT-6 Luna** | ~53 million input tokens (or ~11M output tokens) |
| **DOS (in-house)** | ~71 million input tokens (or ~10M output tokens) |
| **DeepSeek V4.1 Flash** | ~24 million input tokens (or ~6.0M output tokens) |
| **Gemini 3.8 Flash** | ~6.7 million input tokens (or ~1.3M output tokens) |

> Estimates use the 2026-12-10 prices below. Free credits do not expire. No credit card is required to start.

### Cash Gate & Promotional Credit Policy

To prevent multi-account abuse on upstream cloud providers while offering friction-free onboarding, DOS AI implements an account-level **Cash Gate**:
- **First-Time / Unfunded Accounts**: Promotional credits (welcome bonus, coupons, referral rewards) can be used freely for DOS AI's curated in-house endpoints (`model: "dos"`).
- **Cash Gate Unlock**: Once an account completes its first real deposit/top-up (minimum $5.00), the Cash Gate is permanently unlocked for that account. All remaining promotional credits, bonus balances, and coupons can then be spent across **any model in the entire catalog**, including frontier third-party providers.

---

## Per-Token Pricing

Pricing is calculated per **1 million tokens** (input, output, and cached input). For the full, current price list, see [dos.ai/models](https://dos.ai/models) and [dos.ai/pricing](https://dos.ai/pricing), or call `GET https://api.dos.ai/v1/catalog`.

### Smart Router & In-House Model

| Model | Provider | Input Price (per 1M) | Output Price (per 1M) | Billing Policy |
| :---- | :------- | :------------------- | :-------------------- | :------------- |
| **Smart Router (`auto`)** | Dynamic | Variable | Variable | Billed at the rate of the model that served the request |
| **DOS (`dos`)** | DOS.AI (Singapore cluster) | **$0.07** | **$0.50** | Fixed rate |

*Note: Direct calls to individual models (e.g. `gpt-6-luna`, `gemini-3.8-flash`, `deepseek-v4.1-flash`) and requests that `auto` routes to them are billed at that model's rate.*

### Frontier & Partner Cloud Models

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

### Prompt Caching Savings

For supported models, repeated prompt prefixes are billed at the lower **cached input** price shown in the table above. For example, on `gpt-6-luna` cached input costs $0.0095 per 1M tokens instead of $0.095. Cached prices are in `GET /v1/catalog` per provider (`retail_cached_in`, and `retail_explicit_cached_in` for explicit caching). In the tables, "—" means the cheapest route has no implicit cached-input price.

---

### What is a Token?

A token is roughly 3-4 characters of English text, or about 0.75 words. For example:

- "Hello, world!" = approximately 4 tokens
- A typical 500-word blog post = approximately 650-700 tokens
- A full 128K context window = approximately 96,000 words
- A 1.05M context window = approximately 780,000 words

---

## How Billing Works

1. **Add credits** to your account via the [dashboard](https://app.dos.ai).
2. **Make API calls** as normal. Each request deducts tokens used from your balance.
3. **Monitor usage** in real time through the dashboard billing page.

Token usage is calculated after each request completes. Both input tokens (your prompt) and output tokens (the model's response) are counted and billed at the rates above.

### Usage Tracking

Every API response includes a `usage` object showing exactly how many tokens were consumed:

```json
{
  "usage": {
    "prompt_tokens": 125,
    "completion_tokens": 320,
    "total_tokens": 445,
    "prompt_tokens_details": {
      "cached_tokens": 100
    },
    "cost": 0.0001725
  }
}
```

You can also view historical usage and spending breakdowns on the [dashboard](https://app.dos.ai).

## Billing History & Receipts

You can view your complete transaction history at any time on the [Billing Dashboard](https://app.dos.ai/billing):

- **Comprehensive Ledger**: View all credit purchases, signup bonuses, referral rewards, refunds, and usage charges in a unified, sortable table.
- **Direct Stripe Receipts & Invoices**: For any card deposit, subscription, or automated recharge processed via Stripe, click the **Receipt / Invoice** button to instantly open official Stripe receipts and hosted invoice PDFs in a secure new tab.
- **Privacy Protection**: Referral commissions automatically redact internal referee identifiers (`[redacted]`) to safeguard team and member privacy.

---

## Enterprise & Volume Discounts

For organizations with high-volume needs, we offer custom agreements:

- **Volume discounts** for sustained usage above $100/month
- **Dedicated capacity** with guaranteed throughput
- **Custom rate limits** tailored to your workload
- **Priority support** with SLA guarantees

Contact us at **support@dos.ai** to discuss enterprise pricing.

---

## FAQ

### Do free credits expire?

No. Your free credits remain in your account until used.

### Is there a minimum top-up amount?

The minimum credit purchase is $5.00.

### What happens when my balance reaches zero?

API requests will return a `402 Payment Required` error. Add credits to resume usage immediately. No data is lost.

### Can I set spending limits?

Yes. You can configure monthly spending alerts and hard limits in the dashboard settings.

### Are there any hidden fees?

No. You pay only for the tokens you consume. There are no platform fees, no per-request fees, and no bandwidth charges.

### How can I get a tax receipt or VAT invoice?

For international credit card payments processed via Stripe, you can access official Stripe payment receipts and hosted invoices directly from the **Billing History** table at [app.dos.ai/billing](https://app.dos.ai/billing). For corporate billing or Vietnamese tax invoices (e-invoicing via MISA meInvoice), configure your company legal name, tax code, and registered billing address under [Billing Preferences](https://app.dos.ai/billing?tab=tax).
