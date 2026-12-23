# APILayer Reviews: What G2 and Trustpilot Users Actually Say — Plus Pricing, Plans, and Whether You Should Subscribe

If you're researching APILayer reviews, you've probably already noticed something odd: the same company has two completely different reputations depending on where you look. On G2, developers praise how easy the APIs are to integrate. On Trustpilot, the company scores 1.7 out of 5 across 64 reviews, and most of the anger isn't about the APIs at all — it's about billing, cancellations, and refunds.

Both pictures are real, and you need both before you hand over a credit card. This article walks through what reviewers on each platform actually say, what APILayer costs right now (verified against the official product pages), who the platform genuinely fits, and — because the complaint patterns matter — how to protect yourself if you do subscribe.

One disclosure up front: I earn a commission if you subscribe through the links in this article. That's exactly why I'd rather you read the ugly parts too — a subscriber who regrets the purchase helps no one, least of all you.

## What APILayer actually is

APILayer is a hosted API marketplace based in Vienna, Austria, offering 40+ production-ready APIs under one account and a single API key. The catalog spans finance (Marketstack for stock data across 30,000+ tickers), geolocation (IPstack, Positionstack), aviation (Aviationstack with real-time flight tracking across 13,000+ airlines), currency (Exchange Rate API), email validation (Mailboxlayer), news (Mediastack), weather, and more.

The official site claims 211K active developers, 5.1 billion API calls per month, 99.99% uptime, and 24/7 customer support. Those are the company's own figures — keep them in mind when you read the uptime and support complaints below.

The core pitch is convenience: one signup, one key, one invoice, consistent authentication across every API. Instead of negotiating with five data vendors, you integrate five endpoints in an afternoon. For a solo developer or a small team building an MVP, that's genuinely valuable — and it's the part of the APILayer reviews that G2 users confirm.

## What G2 reviewers say

G2 feedback skews positive, and the pattern is consistent:

**What users like**

- **Easy API integration** (5 mentions in G2's review summary). Developers describe configuration and implementation as straightforward, from first setup to installing APIs in their applications. One web developer put it plainly: instead of building everything from scratch, she can "simply integrate an API and get things working much faster," with documentation that makes it easy to get started.
- **The marketplace itself** (4 mentions). Users value browsing and buying APIs from one place, and the ability to publish your own API and earn revenue share. One reviewer specifically called out the breadth — everything from Spotify data to sports stats.
- **A specific product gets named praise**: one small-business developer singled out IPstack, calling IP geolocation retrieval "incredibly easy."

**What users dislike**

- **Pricing for small projects** (4 mentions). Multiple reviewers said paid plans feel expensive if you're a developer testing things out or working on a side project — the free tier is fine, but the jump to paid stings at low usage.
- **Slow responses on some endpoints** (3 mentions). Reviewers report delayed responses when fetching currency or IP data specifically. A mid-market user of the Fixer currency API reported 6% HTTP 5XX error rates and latencies they described as unacceptable.
- **Support quality** (2 mentions). Users say there's no meaningful priority support for paying subscribers, and one put it bluntly: even after purchasing APIs through a subscription, "there should be a dedicated support" channel — there wasn't.

So the G2 picture: the product works, integration is genuinely easy, the catalog is broad — but you're paying for convenience, and support and latency have rough edges.

## What Trustpilot reviewers say — and why this section matters more

Trustpilot is where APILayer's reputation falls apart: **1.7/5 from 64 reviews**, only 9 left in the past 12 months. Read enough of them and a clear pattern emerges. Almost nobody is complaining that the data is wrong. The complaints cluster around money and administration:

- **Auto-renewal without warning.** Multiple reviewers state that subscriptions renew automatically, and that the terms require cancellation **in writing, 30 days before** renewal. One reviewer's summary: "They ask you to cancel IN WRITING 30 days before, you better write it down yourself as they won't tell you before it's due."
- **Refunds refused.** A May 2026 reviewer had an active subscription their team never used — zero API calls for months — and was strung along for 12 days before being told no refund was possible, "not even a single cent." Their advice, echoed by others: skip support and go straight to your bank for a chargeback. One reviewer did exactly that, filed a police report for the chargeback, and got their money back after two months when the bank sided with them.
- **Charges after cancellation attempts.** A January 2025 reviewer on a paid Fixer plan cancelled, then months later found an annual subscription charge on their card. When they tested the self-service portal, the interface *claimed* the package was cancelled while the subscription stayed active. Similar reports: double billing two months in a row, charges to an expired card, and continued charges after account deletion.
- **Overage charges without the promised notifications.** An October 2024 reviewer reported nearly $600 in overage charges despite APILayer's claim that it notifies users at 75%, 90%, and 100% usage. They also reported no response across two months of outreach through email, web forms, and the parent company. The same review flagged a gap between marketing and reality on update frequency: advertised updates every 30–60 seconds, actual updates arriving every 5–6 minutes.
- **Product maintenance gaps.** A UK reviewer's VAT-number validation tool broke after HMRC changed the system; the review claims APILayer never acted on the change notifications and charged for another year anyway.

To be fair: there is a recent positive review (November 2026) praising the convenience of having multiple API services from one place. And it's worth noting that 64 reviews is a small sample, and people with billing problems are far more motivated to leave reviews than satisfied customers. But the *specificity* of these complaints — the 30-day written cancellation clause, the cancellation interface that doesn't actually cancel, the overage notifications that didn't fire — is what makes them hard to dismiss.

## APILayer pricing: what you'll actually pay

Here's the first thing to know: **APILayer prices each API separately.** There is no single catalog-wide plan. The clearest published example is the Exchange Rate API, whose current plans (verified on the official product page in November 2026) look like this:

| Plan | Price | Requests/month | Update frequency | Unlocks | Subscribe |
| --- | --- | --- | --- | --- | --- |
| Free | $0 | 100 | Hourly | Historical data, SSL encryption | [Get a free API key](https://apilayer.com?fpr=li-5f6bd9) |
| Starter | $14.99/mo | 10,000 | Hourly | Base currency switching, conversion endpoint, commercial use, standard support | [Start Starter plan](https://apilayer.com/products/exchange-rate-api?fpr=li-5f6bd9) |
| Professional | $59.99/mo | 100,000 | Every 10 minutes | Time series endpoint | [Start Professional plan](https://apilayer.com/products/exchange-rate-api?fpr=li-5f6bd9) |
| Enterprise | $99.99/mo | 500,000 | Every 60 seconds | Fastest updates available | [Start Enterprise plan](https://apilayer.com/products/exchange-rate-api?fpr=li-5f6bd9) |

Overage pricing after your monthly limit: $0.005996 per extra request on Starter, $0.0023996 on Professional, $0.00079992 on Enterprise — and **none** on the Free plan (you simply stop at 100). A yearly billing option exists on some plans (a third-party pricing transcription from October 2026 lists a Basic yearly rate of $161.99 versus $14.99 monthly, roughly a 10% discount).

Three things about this table that you should weigh against the reviews:

1. **Every plan tier, including Enterprise, shows "Dedicated Technical Support" as unavailable** on the official comparison table. Given the support complaints on both G2 and Trustpilot, this is an honest signal: you are not buying priority support at any tier.
2. **Usage limits and per-request pricing are where the overage complaints come from.** If you subscribe, know your overage rate before you exceed your limit, because reviewers report the promised usage notifications don't always arrive.
3. **The free tier is real.** Every API in the catalog has a free plan, and signup requires no credit card. That makes the free tier the only genuinely $0-risk way to evaluate the service — use it before you pay for anything.

On coupons: APILayer doesn't currently run public promotional codes (third-party coupon trackers confirm this), though their ads have occasionally circulated discounts like "30% off 6 months" or "buy one, get one free" promotions. I can't verify any code is currently active, so I won't print one and have it fail at checkout. If a promo appears on their site when you subscribe, that's the one to use.

Also worth knowing: a third-party editorial review scored APILayer 7.9/10 as a "solid comparison candidate," but scored **support and documentation at 6.9/10** — the weakest sub-score — and noted that per-API pricing is hard to find before signup (the marketing site's general /pricing page has reportedly returned a 404, with real prices visible only inside your account). The same review points out that individual APIs can sometimes be cheaper bought directly from their original product pages than through the marketplace bundle.

## Who APILayer is right for — and who should skip it

**Subscribe if you:**

- Are a solo developer or small team building an MVP or prototype that needs several different data types (say, currency + geolocation + stock data) and you value one key and one bill over squeezing out the lowest unit price
- Want to test-drive real endpoints over a weekend with the free tier, no card required
- Need commercial-use rights at the Starter level without enterprise contracts

**Skip it if you:**

- Are building a production-critical application that leans on a single data source. If your product lives or dies by accurate geolocation or exchange rates, a specialized provider with its own infrastructure is the better risk profile — that's the consistent advice across independent reviews, and it's correct
- Are sensitive to billing surprises, or you're the type who forgets about subscriptions. The Trustpilot pattern here is real and repeated
- Need guaranteed low latency or guaranteed support response on a paid plan. The official plan table itself doesn't offer dedicated support at any tier

## If you do subscribe: a practical protection checklist

The complaints above follow recognizable patterns, and each one is avoidable with a little discipline:

1. **Start on the free tier.** No card, no risk. Verify the API actually returns what you need, at the quality you need, before any payment.
2. **Pick monthly over annual.** Annual plans are where the worst stories come from — a full year charged after a failed cancellation.
3. **Set a calendar reminder 35 days before renewal.** The terms reportedly require cancellation in writing 30 days ahead. Don't rely on the company to remind you; reviewers say they won't.
4. **Cancel in writing and keep the record.** Email support@apilayer.com, save the sent copy, and screenshot your account page after cancelling. One reviewer found the cancellation interface claimed success while the subscription stayed live — a screenshot is your evidence.
5. **Watch your card statements.** Several reviewers caught unauthorized charges only by reading statements. If a charge appears after a proper cancellation, dispute it with your bank — reviewers report chargebacks working where support tickets didn't.
6. **Know your overage rate.** Do the math on what a usage spike would cost at your plan's per-request rate before you ship anything that could spike.

## The bottom line

APILayer is a legitimate product with a genuinely useful proposition — 40+ APIs, one key, easy integration, and free tiers that make prototyping free. The G2 reviews back that up. The 1.7 Trustpilot score is equally real, and it's driven almost entirely by billing, cancellation, and refund behavior rather than bad data.

The honest synthesis: **try free, pay monthly, cancel in writing, watch your statements.** If APILayer fits your project, the convenience is worth paying for — and if you're evaluating it now, the free tier on every API is the right place to start. 👉 [Create your free APILayer account here](https://apilayer.com?fpr=li-5f6bd9) and test the exact endpoints your project needs before you spend a cent on any plan.
