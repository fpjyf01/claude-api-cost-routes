# Claude API cheaper: which route really costs less? Batch, caching and reseller prices compared (plus a no-KYC crypto option)

If you're here to make the Claude API cheaper, start with what costs nothing at all: Anthropic's Batch API bills every token at half of list price, prompt caching drops repeated reads to 5–10% of the input rate, and moving a simple job from Fable 5.2 down to Haiku 5.5 spans an 80x price range. Below list price, discount resellers checked this month sell Sonnet 5.5 between roughly $0.36 and $1.09 per million input tokens against $2.00 official. PPQ.ai, a no-KYC pay-per-use gateway, publishes Claude rates about 5.5% above list; it appears in this article because it keeps showing up in this search, and the honest answer is that it competes on payment and privacy, not on token price.

> **Quick pick.** Prompts that can wait: Anthropic's Batch API, Sonnet 5.5 at $1 / $5 per MTok, no third party involved. Real-time traffic on a budget: resellers, with Sonnet 5.5 at $0.36–$1.09 in as of December 13, 2026. Crypto payment, no account, no subscription: 👉 [top up PPQ.ai from $0.10 and pay per query](https://ppq.ai/invite/febae3ed), at about 5.5% above official list.

## PPQ.ai's Claude prices: pay per query, no plan to pick

PPQ.ai sells tokens pay-as-you-go. There is no plan, subscription or monthly fee anywhere in its price structure, so the full list is just the per-token rates, and prices re-check against its live catalog endpoint without needing an API key. One key covers models from Anthropic, OpenAI, Google, xAI and several open-weight providers, with an `auto` mode that routes each prompt and bills at the rate of whichever model answers. The Claude rows:

| Model | PPQ.ai in / out per MTok | Anthropic list | Difference | Open |
| --- | --- | --- | --- | --- |
| Claude Fable 5.2 | $8.44 / $42.20 | $8.00 / $40.00 | +5.5% | [Pay per query](https://ppq.ai/invite/febae3ed) |
| Claude Opus 5.5 | $4.22 / $21.10 | $4.00 / $20.00 | +5.5% | [Pay per query](https://ppq.ai/invite/febae3ed) |
| Claude Sonnet 5.5 | $2.11 / $10.55 | $2.00 / $10.00 | +5.5% | [Pay per query](https://ppq.ai/invite/febae3ed) |
| Claude Haiku 5.5 | $0.1055 / $0.5275 | $0.10 / $0.50 | +5.5% | [Pay per query](https://ppq.ai/invite/febae3ed) |

So a million-token Sonnet 5.5 job costs about $0.11 more on input and $0.55 more on output than going direct. Model IDs carry the provider prefix (`anthropic/claude-sonnet-5.5`), and most models also accept a short alias. Prices move, so confirm on the checkout page before you pay.

## Three levers inside Anthropic's list price

Everything below comes from Anthropic's own pricing pages, snapshot December 5, 2026, and it works no matter who you eventually buy from.

### Lever 1: pick the tier

Input and output prices span an 80x range across the current tiers: Fable 5.2 at $8 / $40 per MTok against Haiku 5.5 at $0.10 / $0.50 for prompts up to 100k tokens. The implementation is a model-name change. Anthropic's own selection advice: "Choose Haiku for simple tasks, Sonnet for most production workloads, and Opus for the most complex reasoning." Previous generations still on sale are worth checking for existing workloads, including Haiku 4.5 at $1 / $5, Opus 5 at $5 / $25 and Fable 5.1 at $10 / $50.

Haiku 5.5 has a step worth knowing about. Past 100k tokens of prompt, input jumps to $0.50 and output to $2.50 per MTok, and cached tokens count toward that threshold. Estimate prompt length before sending long-document work to Haiku, or the cheap tier quietly bills at Sonnet rates.

### Lever 2: Batch API

The Batch API charges 50% of standard prices on input, output and special tokens in exchange for asynchronous processing. Most batches finish inside an hour, but the official planning window is 24 hours, and requests that don't finish inside it expire without being billed. Batch rates per MTok: Fable 5.2 $4 / $20, Opus 5.5 $2 / $10, Sonnet 5.5 $1 / $5, Haiku 5.5 $0.05 / $0.25 for prompts up to 100k tokens. Anything not time-sensitive belongs here first.

### Lever 3: prompt caching

Cache writes bill at 1.25x the input rate with a 5-minute TTL, or 2x with 1 hour. Reads bill at 0.1x on most models, 0.05x on Opus 5.5 and Sonnet 5.5, and 0.025x on the Fable line. On Sonnet 5.5 that means $2.50 / $4 per MTok to write and $0.10 to read; on Fable 5.2, $10 / $16 to write and $0.20 to read. The official breakeven is one read on the 5-minute tier and two reads on the 1-hour tier. Fewer hits than that, and the write premium costs more than plain input would have.

Three reasons caching can end up costing money: the hit count never reaches breakeven; the cache breakpoint sits after content that changes between requests, so writes never get read; and on Haiku 5.5 the cached tokens push long prompts over the 100k threshold.

Batch and caching stack officially. A Sonnet 5.5 cache read is $0.10 per MTok; inside a batch it bills at $0.05. In-batch cache hits are best effort, though, with observed hit rates between 30% and 98% depending on traffic pattern.

Two settings that cost more, not less: fast mode raises output speed up to 2.5x at a premium (Fable 5.2 fast at $16 / $80, Opus 5.5 fast at $8 / $40) and can't be combined with the Batch API. The `inference_geo` parameter, which pins inference to the US, multiplies every pricing category by 1.1x from Claude 4.6 onward, cache reads and writes included. Skip both unless you actually need them.

## Resellers: the real discounts, minus the fees

| Route | Sonnet 5.5, in / out per MTok | vs. official | Fees and limits | Checked |
| --- | --- | --- | --- | --- |
| Anthropic direct | $2.00 / $10.00 | list | credit card | Dec 5, 2026 |
| Anthropic Batch API | $1.00 / $5.00 | −50% | async, 24-hour window | Dec 5, 2026 |
| SU8 Codes | $0.4464 / $2.232 | −78% | no top-up fee; balance never expires | Dec 5, 2026 |
| CheapAI | $0.36 / $1.80 | −82% | balance expires 12 months after each top-up; monthly plans up to −40% | Dec 13, 2026 |
| MartLLM | ~$0.91–1.09 / ~$4.56–5.47 | −45–55% | 5.5% + $0.50 top-up fee; prices rebuild hourly | Dec 13, 2026 |
| Half Off Dev | $1.00 / $5.00 | −50% | none observed; PayPal, crypto, Alipay, WeChat; $5 minimum | Nov 22, 2026 |
| Bedrock / Vertex, global endpoints | $2.00 / $10.00 | list | regional endpoints +10% | Nov 22, 2026 |
| OpenRouter | $2.00 / $10.00 | list | +5.5% credit fee on top of list | Nov 22, 2026 |

These numbers move. Two snapshots of MartLLM's table taken hours apart on December 13, 2026 put Sonnet 5.5 input at $0.9125 and then $1.0945, so treat any single figure as a moment rather than a commitment, and recheck the day you buy.

Top-up fees distort the landed price. MartLLM adds 5.5% plus $0.50 when you add credit (down to 1.9% plus $0.50 at higher account ranks), so a $10 top-up loses $1.05 to fees, more than 10%, and a quoted 50% discount plays closer to 45% on small balances. CheapAI skips the purchase fee but expires your balance 12 months after each top-up, a real cost if usage is spiky. SU8 Codes charges no purchase fee and never expires balance.

One more nuance: cheapest overall is not cheapest on every model. MartLLM's own comparison concedes that Anthropic's Batch API undercuts it on Haiku 5.5 and Sonnet 4.5. If most of your volume is Haiku, run the batch math before paying any reseller a premium. And if someone tells you the big clouds are cheaper, they aren't: Bedrock and Vertex global endpoints follow Anthropic's prices exactly, regional endpoints cost 10% more, and OpenRouter adds its 5.5% credit fee on top of list.

## What the 5.5% premium actually buys

PPQ.ai's draw has little to do with the token rate. It is one of the few ways to run frontier Claude with no account, no subscription and no KYC: top up with crypto or a card from as little as $0.10 and spend the balance down. PPQ's own estimate is that most users spend about $4 a month. For spiky, low-duty usage, that shape beats a $20-plus subscription outright, and for a fallback agent that only fires on a fraction of turns, quiet weeks cost nothing.

Privacy is the second draw. Every model in the catalog carries a privacyLevel of `anon`, `zdr` or `e2e`, with documented zero-data-retention handling, and a set of open-weight `private/*` models runs inside hardware-attested enclaves where the host cannot read your prompt. One honest limit, from a third-party write-up: frontier Claude is forwarded in plaintext to Anthropic, so the enclave guarantee covers the open models, not Claude itself.

Claude Code works through the same gateway. Point `ANTHROPIC_BASE_URL` at PPQ's API host and put your key in `ANTHROPIC_AUTH_TOKEN`. Watch one gotcha: an `env` block in `~/.claude/settings.json` overrides a shell export of the same variable, so clear stale tokens there and run `/status` to see which credential is actually live.

Two gaps to check before relying on it. PPQ's price table doesn't publish Claude cache rates, and its docs don't confirm thinking or `cache_control` passthrough for Anthropic models. If your workload leans heavily on caching, the resellers that explicitly support `cache_control` are the safer bet for now.

PPQ.ai fits you if you want to pay in crypto, skip KYC, avoid subscriptions, or hold one key across Anthropic, OpenAI, Google and xAI models. It doesn't fit if lowest per-token cost is the goal; the official Batch API and the resellers above both land cheaper. If the trade still sounds right, 👉 [open a PPQ.ai balance with crypto or card](https://ppq.ai/invite/febae3ed) and pay only for what you run.

## A rule for choosing

Sort by the job, not by the brand:

- **Prompts that can wait hours** → Anthropic's Batch API at half price. Add caching where the prefix repeats, and a Sonnet 5.5 cache hit inside a batch bills at $0.05 per MTok, the lowest verified number in this whole article.
- **Real-time traffic, cost is the only concern** → compare resellers the week you buy. Do the top-up-fee math (MartLLM's 5.5% + $0.50), check balance expiry (12 months at CheapAI, never at SU8 Codes), and note that prices there can shift within hours.
- **Crypto, anonymity, or one key across providers** → PPQ.ai at list plus 5.5%, from a $0.10 top-up, with zero-data-retention tags on the catalog.
- **Already on Bedrock or Vertex global endpoints** → there's no cheaper move within those clouds; the savings live in batching, caching and tier selection, all of which work there too.

Every price here carries its check date because all of them move. Recheck the day you buy. If the privacy-and-payment trade is what you're after, 👉 [check PPQ.ai's current rates and open a balance](https://ppq.ai/invite/febae3ed) before your next heavy Claude session.
