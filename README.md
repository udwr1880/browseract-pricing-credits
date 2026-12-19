# BrowserAct Pricing: What Each Plan Costs, How Fast You'll Burn Credits, and Whether the Free Tier Is Still Enough (Including the Proxy Costs Most Reviews Skip)

BrowserAct, a no-code AI browser automation and web scraping platform, has four published plans: a Free tier at $0 with 200 signup credits, Basic at **$29/month or $23/month billed yearly** ($276/year) with 20,000 monthly credits, Essential at $70/$56, and Advanced at $120/$96. Yearly billing saves 20% across every tier, and eligible new users can try a paid plan free for 7 days.

That's the short version. The longer version matters more, because BrowserAct bills everything through a single credit pool — bot builds, runs, workflow steps, proxies, even local fingerprint browsers — and how fast that pool drains depends heavily on what you build. A plan that looks cheap on paper can burn through a quarter of its monthly credits on proxy traffic alone.

## Quick answer: which plan should you get?

> For most individuals and small teams running a handful of monitoring or scraping bots, **Basic at $23/month on yearly billing** is the right pick. The 20,000 monthly credits cover roughly 30–60 simple daily-price-check bots in run costs, before build fees. If you're just testing the waters, start on Free and spend the 200 signup credits on one real bot before paying anything. 👉 [Check BrowserAct's current plans and yearly prices](https://browseract.com/pricing?fpr=li-b77c3d)

## All plans side by side

These are the figures shown on BrowserAct's public pricing page as of early December 2026. Third-party price trackers verified the same numbers in November 2026, so they've been stable for at least a few weeks.

| Plan | Monthly billing | Yearly billing | Monthly credits | Concurrent tasks | Buy |
| --- | --- | --- | --- | --- | --- |
| Free | $0 | $0 | 200 on signup (one-time) | 2 | [Start free with 200 credits](https://browseract.com/pricing?fpr=li-b77c3d) |
| Basic | $29/mo | $23/mo, billed $276/yr | 20,000 | 10 | [Get Basic at $23/mo yearly](https://browseract.com/pricing?fpr=li-b77b3d) |
| Essential | $70/mo | $56/mo, billed $672/yr | 50,000 | 20 | [View Essential's yearly price](https://browseract.com/pricing?fpr=li-b77b3d) |
| Advanced | $120/mo | $96/mo, billed $1,152/yr | 100,000 | 40 | [View Advanced's yearly price](https://browseract.com/pricing?fpr=li-b77b3d) |

All paid tiers also include unlimited MCP servers, extra local browsers (10 on Basic, 50 on Essential, 100 on Advanced), static proxy slots (5/25/50 respectively), and access to purchasable credit packs. There's a fifth **Custom plan** for custom credit packages, managed browser infrastructure, and API/MCP integrations — you have to talk to sales for a quote.

One note on what the tiers are actually selling: moving from Basic to Essential doesn't make each credit cheaper. You're buying headroom — a bigger credit pool, double the concurrency, and more proxy slots. If your usage estimate fits inside Basic's 20,000 with room to spare, the extra $33/month (yearly) buys you nothing you'll use.

Also worth knowing: BrowserAct's dashboard shows two further tiers, **Premium at $200 and Ultra at $400**, that the public pricing page doesn't list. Their exact configs aren't published, so treat them as options to ask sales about if 100,000 credits isn't enough.

## How BrowserAct credits actually get spent

Every service draws from one balance. The official rates:

- **Bot-Agent builds**: a simple task costs roughly **300–500 credits** to build; a complex one, 800–1,500. These are the page's own estimates, and actual usage varies by site.
- **Bot-Agent runs**: 10–20 credits per run for simple tasks (about 5% of the build cost), 20–30 for complex ones.
- **Bot Workflow steps**: **3 credits per executed step**, covering standard actions like navigate, click, input, extract, wait, and scroll. This dropped from 5 credits on September 20, 2026.
- **Local fingerprint browsers**: 100 credits each time you create one. Deleting a browser doesn't refund the charge, and creating a replacement costs another 100.
- **Cloud browsers and the built-in dynamic proxy**: currently free for a limited time, so a straightforward cloud bot run can be nearly free in practice.

BrowserAct's own worked example: a headphone price-tracker bot costs 320 credits to build, then 20 credits per run. That ratio is the whole economics of the platform — the build is the expensive part, and every run after it is cheap.

To put Basic's pool in perspective, one review estimated that a simple bot doing a daily price check on one site uses 300–600 credits per month in runs. So Basic's 20,000 monthly credits sustain roughly 30–60 of those bots, not counting their one-time build costs. If you're planning dozens of bots across many different sites, builds alone can eat a month's allocation, which is the scenario where Essential starts to make sense.

Two quirks from a September 2026 hands-on review are worth internalizing before you budget:

1. **Run costs aren't deterministic.** The same bot, on the same 20 pages, with identical output, cost 21 credits on one run and 27 on the next — 29% more, for the same result. In dollar terms that's noise (a few cents per run on Basic), but don't expect line-item predictability.
2. **The task detail panel can lie.** That same review found the panel reporting "Credits used: 0" for a run the history list priced at 21 credits, seconds later. The account-level balance reconciled perfectly with the history list, so the meter itself is honest — trust the history list and your balance, not the task panel.

Another build-time gotcha: the AI agent makes silent design decisions. In that review, a prompt saying "the first 20 books" produced a bot with 20 hard-coded and no parameter. If you want a reusable bot, say so explicitly during the build and ask for the count to be an input.

## The free tier shrank, and the proxy costs nobody mentions

Three pieces of recent history that most pricing write-ups haven't caught up with:

**The free tier is much smaller than it was in September.** New accounts signing up in early September 2026 received 1,500 credits. The pricing page now lists **200 signup credits plus 2 free agent builds**. BrowserAct's own llms.txt file still claims 2,000 free credits, which contradicts its pricing page; when asked, the company confirmed the pricing page is authoritative. So budget for 200, treat anything above that as a bonus — and note the docs describe other ways to top up, like 2,000 credits for an approved G2 review or 500 for starring the GitHub repo.

**Proxy traffic is the real hidden cost.** BrowserAct's rotating residential proxy charges 5,000 credits per GB. On Basic, one gigabyte of proxy traffic consumes a quarter of your entire monthly pool. A December 2026 performance review measured that rate at **$4.00–$7.25/GB depending on plan tier** — for comparison, dedicated residential proxy providers in the same review's benchmark charge roughly $2–4/GB (Decodo), $5 (Browser Use), or $10–12/GB (Browserbase). BrowserAct's rate sits in the middle, but you're paying for it from the same pool as your bot runs.

**Static proxies cost more than the page implies.** The official docs say static proxies are billed per proxy per month, priced by location and tier, without a published number. The December review measured **4,000 credits/month for a US static IP**, working out to $3.20–$5.80 depending on your plan. Basic includes up to 5 static proxy slots, but the credits to fill them come out of your pool.

To be fair, lightweight usage is genuinely cheap. That same review worked out a 4-page cloud bot run at about $0.01 in credits on Basic, and a 10-minute local session with 0.2 GB/hour of rotating traffic at roughly $0.24. A practical example: a local session doing hourly checks for 10 hours a month at 2 GB total proxy traffic would use 10,000 credits — half of Basic's pool — for the proxy alone. That's the line where Basic stops being enough, or where you plug in your own third-party proxy instead (more on that below).

One last metering footnote: BrowserAct's llms.txt claims a workflow step costs "about $0.0019," but at Advanced's tier, one credit works out to about $0.00096, making a 3-credit step closer to $0.0029. The lower figure apparently belongs to a credit pack whose price isn't shown publicly. At Basic's yearly rate, a step is roughly a third of a cent. Small numbers, but if you're running workflows at thousands of steps per month, the discrepancy compounds.

## Monthly vs yearly, and the 7-day trial

Yearly billing is a flat **20% off** every tier:

| Plan | Monthly/yr | Yearly/yr | You save |
| --- | --- | --- | --- |
| Basic | $348 | $276 | $72 |
| Essential | $840 | $672 | $168 |
| Advanced | $1,440 | $1,152 | $288 |

Basic was repriced on November 21, 2026 — it moved to $23 yearly / $29 monthly with 20,000 credits — so older articles quoting $20/month are out of date. Prices on the pricing page are the source of truth; confirm the amount shown at checkout before you pay. Payment goes through PayPal or cards processed via Stripe.

If you're unsure whether to commit to a year, the docs describe a 7-day free trial of a paid plan for eligible new users. The smarter sequencing, which BrowserAct itself recommends: use the free credits to build and run your first real bot, look at what it actually cost, then pick a tier. Monthly billing first is also a legitimate hedge — it costs about 25% more per month, but it caps your downside at one month if the credit math doesn't work for your use case.

Also know how credits behave: they reset at the start of each billing cycle and don't roll over, and purchased Credit Packs aren't permanent either — they expire at your next monthly reset. If your balance hits zero mid-task, the current step finishes and the run pauses; proxy connections pause once the balance reaches zero. You resume by adding credits or upgrading.

## Who BrowserAct pricing doesn't work for

Three situations where you should look elsewhere, with honest reasons:

**Proxy-heavy workloads.** If your bots pull down hundreds of megabytes to gigabytes of residential traffic monthly, 5,000 credits/GB is a poor deal against dedicated proxy providers, and it competes with your bot-run budget in the same pool. The December review's cost model is stark: 25 agents on rotating IPs with 880 GB/month of traffic would cost $3,520–$6,380 in BrowserAct credits, versus $1,760–$3,520 through your own proxy provider. BrowserAct does let you connect third-party proxies to local browser profiles without consuming its proxy credits — that's the workaround.

**Developers who want a remote cloud browser for their own code.** As of November 2026, there's no remote browser you can drive from your own scripts the way tools like Browserbase offer. Your code drives a local browser through the CLI, and sessions persist only on the machine that created them — a review testing in a fresh Linux container found sessions lost and fingerprints changed. If you need cross-machine session portability, that's a dealbreaker at any price.

**High-volume teams with long track records needed.** For heavy recurring scraping through an API, Apify (free plan with $5/month of usage, Starter at $19/month plus pay-as-you-go) offers a much larger marketplace of ready-made scrapers and more developer control, and scored higher (7.8 vs 7.0) in SaaSPic's November 2026 comparison. Browse AI is worth a look for simple point-and-click monitoring from $19/month (billed yearly, free tier 50 credits/month, 60-day refund guarantee). Axiom.ai runs as a Chrome extension locally with no concurrency limits and gives new accounts 2 free runtime hours. None of these have BrowserAct's natural-language build flow, which is the tradeoff in both directions.

On reputation, one more data point: BrowserAct holds a **4.5 rating from 13 G2 reviews** (the badge on its own pricing page shows 4.6, based on the same review set). Praise clusters around natural-language extraction from messy pages, no-code setup, CAPTCHA handling, and structured output; complaints mention fiddly login-page scraping config and, from one CEO, price as the main drawback. Trustpilot lists the company's contact location as China, which some buyers factor in for data-handling reasons. Worth knowing: the local browser stores cookies unencrypted and sends visited URLs to telemetry by default (an environment variable disables it) — findings from that December review, not my speculation.

## FAQ

**What happens when I run out of credits?** The current step finishes, then the run pauses. Proxy connections pause at zero. Add a credit pack or upgrade to resume. Credits reset monthly and don't roll over, so don't stockpile packs late in a cycle.

**Can I try it without paying?** Yes. The Free plan gives 200 signup credits, 2 free agent builds, 2 concurrent tasks, and 5 free local browsers, with no card requirement mentioned on the pricing page. Eligible new users can also trial a paid plan for 7 days.

**Can I bring my own proxy?** Yes, for local browser profiles. Third-party proxies connected this way don't consume BrowserAct's dynamic proxy credits, and local execution itself carries no runtime fee.

**Is there a refund policy?** No public refund policy appears on the pricing page or FAQ. The 7-day paid trial is the closest thing to a safe entry point. Browse AI's 60-day guarantee, by contrast, is one of the more generous in this category.

## The bottom line, by scenario

- Testing the waters or one-off scraping: **Free**, and spend your 200 credits on one real bot before deciding anything.
- A handful of monitoring or scheduled bots on normal sites: **Basic yearly at $23/month** — most people fit here.
- Dozens of bots, many different sites (build costs add up), or 15+ concurrent tasks: **Essential**.
- Sustained high volume, 30+ concurrent tasks, heavy static-proxy use: **Advanced**, or contact sales about Custom.
- Proxy traffic measured in gigabytes, or you need your own code to drive a remote cloud browser: BrowserAct's credit model fights you here, and a dedicated proxy provider or a developer-focused platform will serve you better.

If you're in the first four buckets, the next step is simply running one real bot and reading its credit cost off the history list — the 7-day trial makes that free. 👉 [Open BrowserAct's pricing page to pick your plan](https://browseract.com/pricing?fpr=li-b77c3d)
