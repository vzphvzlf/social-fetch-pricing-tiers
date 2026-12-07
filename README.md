# Social Fetch Pricing: Credit Packs From $14, Plans From $29/Month, $1.35 per 1,000 on Scale Annual — Which Tier Fits Your Call Volume? (Full Plan Table + Billing Rules)

Social Fetch is free to start: 100 credits at signup with no card, plus 250 more if you save a payment method, and nothing is charged for either. After that you either buy a credit pack from $14 that never expires, or take a monthly plan starting at $29 for 18,000 credits. The lowest published rate is $1.35 per 1,000 credits on Scale annual, which is $2,430 a year for 1,800,000 credits.

What follows is every paid option on the current price page, the arithmetic behind each per-1,000 figure, and the three billing rules that decide whether a plan saves you money or quietly drains it: what a credit buys on a paginated endpoint, which empty results still get charged, and how much unused balance survives the month.

> If you run a few hundred lookups a month, buy the $14 Starter pack and skip the subscription. Past roughly 18,000 credits a month, the $29 Starter plan beats any pack on unit price by a wide margin. Groups of more than one person should start at Growth, which ships with five seats.
>
> 👉 [See the current plan and pack prices](https://socialfetch.dev/r/cash20)

## Every plan and pack on the page

The subscription table below is what the pricing page shows for monthly billing, with the annual column alongside it. Included credits reset each billing period on both billing cycles.

| Plan | Credits per month | Monthly | Annual (per year) | Seats | Sign up |
| --- | --- | --- | --- | --- | --- |
| Starter | 18,000 | $29 | $310 | 1 | [ Starter](https://socialfetch.dev/r/cash20) |
| Growth | 50,000 | $79 | $850 | 5 | [ Growth](https://socialfetch.dev/r/cash20) |
| Scale | 150,000 | $225 | $2,430 | 25 | [ Scale](https://socialfetch.dev/r/cash20) |

Credit packs are one-time purchases and the credits do not expire. There is no subscription attached and no renewal.

| Pack | Credits | Price | Per 1,000 credits | Buy |
| --- | --- | --- | --- | --- |
| Starter | 1,000 | $14 | $14.00 | [ Starter pack](https://socialfetch.dev/r/cash20) |
| Project | 5,000 | $29 | $5.80 | [ Project pack](https://socialfetch.dev/r/cash20) |
| Growth | 25,000 | $59 | $2.36 | [ Growth pack](https://socialfetch.dev/r/cash20) |
| Scale | 230,000 | $379 | $1.64 | [ Scale pack](https://socialfetch.dev/r/cash20) |

Above 1M credits, or if you need invoicing and custom terms, the self-serve tiers stop and Enterprise takes over; that route is a quote, not a listed price. Workspaces share one balance and one bill, and Growth and Scale can add seats at $5 per seat per month, which is $60 per seat per year. That number matters if you plan to put a five-person data team on Starter, which includes one seat.

## The per-1,000 numbers, and when annual billing earns its $38

Annual billing saves money on all three tiers, and the amounts are small enough to state exactly. Starter goes from 12 × $29 = $348 down to $310, a $38 saving. Growth drops from $948 to $850, saving $98. Scale falls from $2,700 to $2,430, saving $270. All three land near 10%, which is the whole discount.

The more useful comparison is what annual does to unit price. Divide the annual fee by the credits you get across twelve months and Starter works out to about $1.44 per 1,000, Growth about $1.42, Scale $1.35. On monthly billing the same three tiers run $1.61, $1.58 and $1.50. Either way, climbing from the smallest subscription to the largest changes your unit cost by under 7%. The enormous spread sits between packs and plans, not between tiers: the $14 Starter pack costs $14 per 1,000 against $1.64 on the Scale pack, roughly 8.5 times more per credit.

So choose a tier by volume and seat count, not by the discount. Paying an extra $196 a month to move from Starter to Scale buys you 132,000 more credits and 24 more seats; it does not buy you a meaningfully better rate.

Rollover is where the two billing cycles really diverge. Annual plans carry unused credits into the next month, capped at one month's allowance. Monthly plans do not roll over at all, so a quiet month on Starter monthly simply loses the remainder. Auto-refill is separate from both: when your balance runs low it purchases a prepaid refill pack rather than extending your monthly allowance.

## What one credit actually buys

The credit is not a request. Each endpoint carries its own cost, printed on its docs page and listed in the API's endpoint reference, and the response reports the exact deduction in `meta.creditsCharged`. `meta.requestId` identifies the call if you ever need support to trace it.

Instagram is a good yardstick because the per-action costs are published plainly: 1 credit per profile, plus 1 credit for the recent posts or about section, 1 credit per page of a profile's posts or Reels, 1 credit per page of comments, and 1 credit per transcript. A single enriched profile with an about section, two pages of posts, two pages of comments and one transcript comes to 7 credits. At that depth, 18,000 credits is around 2,500 profiles rather than 18,000. Pull only the profile objects and the same balance covers 18,000.

That gap is the difference between a plan that lasts six weeks and one that lasts six months, and it depends entirely on whether your job paginates and whether it needs comments and transcripts. Before committing to a tier, run your real query shape through the free credits and check `meta.creditsCharged` on each response. Multiply by your monthly volume and you have a number instead of a guess.

## Three billing rules that decide your real cost

**Empty results still cost credits.** A lookup that ends with `lookupStatus` of `not_found`, `private` or `restricted` returns HTTP 200, not an error, and the credits are still deducted. Anyone enriching a purchased lead list should price in the dead entries, because private and deleted accounts are a normal share of any large list.

**An empty balance returns 402.** Metered routes respond with `402 insufficient_credits` rather than degrading or queuing. Nothing silently breaks, but nothing silently retries either, so your client needs a handler for that status.

**Two endpoints are free.** `GET /v1/whoami` and `GET /v1/balance` cost nothing. Polling balance on a schedule keeps you ahead of the 402 in production without spending a credit to check.

👉 [Start on the free credits and check meta.creditsCharged before buying a pack](https://socialfetch.dev/r/cash20)

## Refunds, renewals, and the missing SLA

The pricing page says nothing about refunds; the Terms of Service (updated October 14, 2026) do, and the window is narrow. Only the first subscription payment is refundable, requested through support within 30 days. Use no more than 10% of the included credits and you get a full refund; go past that and you get the unused share back and the subscription ends. Renewals, credit packs and auto-refill charges are not refundable once credits are delivered. A $379 Scale pack is a one-way purchase.

There is also no contractual SLA. Uptime is published on the reliability page, which is a transparency measure rather than a commitment with remedies attached. If your contract or your customer requires a signed availability guarantee, the self-serve tiers cannot provide one, and that is a reason to talk to Enterprise or to look elsewhere.

The API itself is one product across 87 platforms: a single `x-api-key` header, one JSON response shape, plus a TypeScript SDK, an OpenAPI file, an MCP server for AI clients and an Ask route for plain-English questions. Platforms changing their markup is handled upstream, which is the part you are actually paying for when you compare the per-credit price to the cost of maintaining your own scrapers.

👉 [Compare Starter and Growth with the 30-day refund window in mind](https://socialfetch.dev/r/cash20)

## Who shouldn't buy a plan at all

If your total need is a few hundred lookups a month, the $14 Starter pack covers you for a year or more and never expires. Subscribing at $29 for 18,000 credits you won't finish is the most common way to overspend here, and monthly plans won't carry the leftovers forward.

If you need 1M+ credits, invoicing, custom terms or an SLA, skip the three self-serve tiers entirely and go to Enterprise, because none of the listed plans include any of that.

And if you're still evaluating, the 350 free credits (100 on signup, 250 for saving a card) cost nothing and are enough to profile a few hundred accounts and see your real per-call cost.

## Picking a tier in one pass

- **Testing the API:** the free credits. No card needed for the first 100.
- **Spiky or occasional volume, under ~18,000 credits a month:** a pack. Starter at $14 for a light month, Project at $29 if you need 5,000 credits in one go. Same $29 as a Starter month, but the credits don't expire.
- **Steady 18,000+ credits a month, one person:** Starter monthly at $29, or $310 annually if you're confident about twelve months of usage.
- **50,000+ credits a month, or two to five people:** Growth at $79 monthly or $850 annually, with five seats included.
- **150,000 credits a month and a large team:** Scale at $225 monthly or $2,430 annually, 25 seats included, best published rate at $1.35 per 1,000.

Two things to confirm at checkout before you pay. First, whether you're on monthly (no rollover) or annual (one month of rollover), since that changes how much of a slow month you keep. Second, that the refund applies only to your first subscription payment, not to renewals or packs.

👉 [Open the pricing page and pick the tier that matches your monthly credit burn](https://socialfetch.dev/r/cash20)
