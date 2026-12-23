# FXVM VPS Review: What It Actually Costs, the Fine Print Behind the "100% Uptime" Claim, and Who Should Look Elsewhere

FXVM is a Windows trading VPS provider that has been around since 2013, run by ThinkHuge Ltd out of Hong Kong. The company says it has served more than 107,000 customers across 16 data center locations — that's its own figure, not an audited one, but the footprint is real: Equinix data centers in London (LD4), New York (NY4), Amsterdam (AM6), Tokyo (TY8), plus Chicago, Zurich, Frankfurt, Singapore, Mumbai, and others. Every plan ships with a Windows Server install tuned for MT4, MT5, cTrader, and NinjaTrader, and the whole product is built around one job: keeping your terminals and EAs running when your own machine is off.

One thing before we get into the details: some links in this article are marked 👉 and those are affiliate links. If you buy through one, I earn a commission at no extra cost to you. That doesn't change a word of what follows — the caveats below are the reason this review is worth reading, and they'd be here either way.

## The plans, side by side

FXVM sells on month-to-month billing with no long-term contract and no cancellation penalty. These are the regular prices shown on the site; checkout occasionally runs promotions, so the final total may differ.

| Plan | Price/mo | vCPU / RAM / SSD | Advertised for | Windows Server | Buy |
| --- | --- | --- | --- | --- | --- |
| Virtual Desktop | $15 | 2 cores / 3 GB / 10 GB | One MT4 or MT5 platform only | — | [ Get Virtual Desktop](https://fxvm.net/virtual-desktop/?aff=129142) |
| Lite VPS | $25 | 2 / 1.5 GB / 60 GB | 1–2 terminals | 2022 / 2025 | [ Start with Lite VPS](https://fxvm.net/stock-trading-vps/?aff=129142) |
| Basic VPS | $35 | 2 / 2.5 GB / 80 GB | 3–4 terminals | 2019 / 2022 / 2025 | [ Get Basic VPS](https://fxvm.net/stock-trading-vps/?aff=129142) |
| Advanced VPS | $50 | 2 / 4 GB / 90 GB | 4–6 terminals | 2019 / 2022 / 2025 | [ Get Advanced VPS](https://fxvm.net/stock-trading-vps/?aff=129142) |
| High Freq VPS | $69 | 1 core at 3.4 GHz+ / 3 GB / 110 GB | Latency-sensitive strategies | 2019 / 2022 / 2025 | [ Get High Freq VPS](https://fxvm.net/stock-trading-vps/?aff=129142) |

Two things the table doesn't show. First, the Virtual Desktop is a restricted product: it's locked to a single MT4/MT5 instance, has no browser access, and excludes DLL functions that some EAs need. It has more RAM than the Lite VPS, but if your EA depends on DLLs or you run anything besides one platform, you want a full VPS. Second, the "advertised for" terminal counts are guidance, not load-test results. Real capacity depends on your charts, indicators, and EA count — one trader on the Lite-tier hardware reported running three MT4 terminals with an EA in each at 60–65% RAM usage, which is tight but workable. Per GB of RAM, Basic is the best-value tier at $14/GB against Lite's $16.67 and High Freq's $23.

FXVM also sells dedicated servers, which are priced separately and are not covered by the money-back guarantee.

## The $0.99 trial and the 7-day refund, read carefully

This is where a lot of reviews stop at "7-day money-back guarantee," and it's where you most need the details, because the terms are narrower than the plan pages make them sound.

- **The trial costs $0.99 for 7 days**, not zero. One user reported that when his trial ended, his card was auto-charged for the next month and the VPS was then terminated without explanation — an isolated complaint, but a good reason to know exactly when your trial ends. [👉 Try FXVM for $0.99](https://fxvm.net/trial-forex-vps/?aff=129142)
- **The refund applies to the initial purchase of a full-price VPS only.** Discounted products, dedicated servers, upgrades, downgrades, transfers, and add-ons are excluded. You must contact support within the first 7 days.
- **No prorated refunds.** If you cancel mid-month, you don't get the unused days back. Payment-provider transaction fees are nonrefundable too.
- **Crypto payments are refunded as FXVM account credit**, not back to your wallet.
- **Services renew automatically** unless you cancel. Put a reminder in your calendar a few days before the renewal date. This single habit prevents most of the billing complaints you'll find online.
- The terms also reserve FXVM's right to modify or withdraw the guarantee, which is worth knowing even if it has rarely mattered in practice.

Used correctly, the trial is genuinely low-risk: pay a dollar, get a week, test everything below, and walk away clean if anything bothers you.

## "100% uptime" vs. what the contract actually says

The marketing says 100% uptime. The legal documents say something else, and they don't fully agree with each other. The terms of service guarantee 99.99% availability per month and pay a credit of 5% of your most recent payment for each hour of qualifying downtime. A separate section of the same terms guarantees 99.9% with a stepped credit table from 10% up to 100% of the period's fee. The standalone SLA page still carries a 2015 update date and yet another phrasing ("more than 99.99%"). FXVM pays real compensation when the guarantee is missed — that part is uncommon and to its credit — but which number governs is something you should confirm with support before buying.

The exclusions matter as much as the number. Credits don't cover scheduled or emergency maintenance, planned migrations, account suspensions, force majeure, anything running inside your own VM, third-party attacks, or your own configuration errors. And the guarantee protects infrastructure availability only. It says nothing about your broker staying connected, your EA behaving, or your orders filling without slippage. No VPS can promise those things, and FXVM's own terms explicitly state that hosting doesn't reduce trading risk or guarantee profits.

For calibration: a trader running the Lite plan in London reported 41 minutes of downtime during working hours over a full year. That's roughly 99.99% in practice, which matches the contract — the marketing just rounds up louder than the lawyers allow.

## Locations and latency: the part that actually decides your trades

The network path that matters is between the VPS and your broker's trade server, not between you and the VPS. A server in New York is useless for latency if your broker's MT4 server sits in London.

FXVM's 16 locations cover the major financial hubs: London, Manchester, New York, Washington DC, Chicago, Miami, Amsterdam, Zurich, Frankfurt, Singapore, Tokyo, Mumbai, Sydney, Hong Kong, Dubai, and Seoul. The High Freq plan is limited to New York, London, and Tokyo. User reports are consistent with the "close to the broker" pitch — one customer measured under 1.7 ms from the New York location to his broker, and another saw pings of 2–20 ms from London depending on the terminal.

FXVM publishes a latency table showing measured distances from its locations to the MT4 servers of over 100 brokers. Use it. Find your broker first, then pick the location second, and re-measure from inside the VPS during your trial week — at quiet times and during volatile sessions. [👉 Check your broker's latency on FXVM](https://fxvm.net/forex-broker-latency/?aff=129142)

If your broker isn't listed, ask support directly before ordering. A nearby server reduces network latency; it does not establish the lowest possible latency for your specific route, and no plan name — including "High Freq" — proves better execution. Measure it yourself.

## Support: good on paper, mostly good in practice

Support runs 24/7 through live chat, tickets, and email. The SLA targets ticket replies within 1–5 hours on weekdays and resolution within 6–72 hours depending on complexity. Several users report much faster responses — answers within minutes in some cases, help with MT5 updates, quick location transfers between New York and London. Trustpilot currently shows 4.9 from around 4,200 reviews, and Forex Peace Army shows 4.12 from 22, which is a smaller and more critical sample.

The negative reports cluster around two things: billing disputes around trials and cancellations, and one 2021 complaint about a sluggish VPS where the task manager took 9 seconds to open despite low CPU load — the classic symptom of oversold shared resources. That complaint is years old andFXVM's responses to billing disputes on public forums have been defensive rather than resolving, so treat the auto-renewal reminder advice above as non-optional.

## Who FXVM fits, and who it doesn't

FXVM is a good match if you want a Windows machine that just works for MT4/MT5, with trading-literate support, a location near your broker, and a week to test it for a dollar. The month-to-month billing means you're never locked in, and the SLA compensation gives the uptime promise teeth that most budget hosts don't have.

It's the wrong call in a few specific cases, and honest reviews say so:

- **Your broker offers a free VPS.** Many brokers provide free or discounted VPS access to funded or active clients. If yours does, that's hard to beat — though you'll be bound by the broker's locations and rules.
- **You're technically confident and price-sensitive.** A general-purpose Windows VPS can cost less for the same specs, at the price of doing your own setup, hardening, and troubleshooting. FXVM charges for convenience and trading-specific support; if you don't need those, don't pay for them.
- **You need multiple proprietary data connections simultaneously.** Futures traders running several prop-firm accounts through Rithmic have publicly switched away from FXVM to hosts that support multiple concurrent Rithmic connections on one server.
- **You need heavy RAM.** The full VPS lineup tops out at 4 GB. If your EA stack eats more than that, look at dedicated servers elsewhere or accept the constraint.

## The short version

If you trade MT4/MT5 with EAs and want a managed, trading-focused Windows VPS with real locations near real brokers, FXVM is a sound choice — start with the $0.99 week, test your EA's DLL dependencies, measure ping to your broker's server from inside the machine, and only then commit. If anything disappoints, contact support within 7 days for a refund on the initial purchase, and calendar the renewal date either way.

[👉 See current FXVM plans and start your trial](https://fxvm.net/?aff=129142)
