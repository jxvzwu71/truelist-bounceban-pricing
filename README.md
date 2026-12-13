# truelist vs bounceban: which is cheaper for a catch-all-heavy list, what 3 credits per resolution really costs, and are the free plans enough to test? (full pricing table)

Truelist is the cheaper tool on ordinary lists: 10,000 standard validations cost **$14**, against **$34** on BounceBan's monthly subscription ($40 pay-as-you-go). Point both at a list where every row is catch-all and the order flips, because Truelist charges 3 credits per resolved address, so the same 10,000 rows burn about **$42** of credits while BounceBan bills 1 credit per successful verification and charges $34. The second gap is paperwork. Truelist states SOC 2 Type II and ISO 27001; BounceBan states GDPR and CCPA compliance and publishes no audit at all.

What follows is the full Truelist plan list, the per-1,000 arithmetic for four kinds of list, what each vendor actually claims about catch-all resolution, and the limits that decide the purchase for outbound teams running Clay, n8n or HubSpot lists.

> **Quick pick:** list mostly on normal domains, or a one-off clean → Truelist pay-as-you-go, 10,000 credits for $14, credits never expire. List almost entirely accept-all and you send at real volume → test both on the same 100 known addresses first, because BounceBan's 1-credit-per-success billing can undercut Truelist's 3-credit resolution on that specific shape of list.
> 👉 [See Truelist's current plans and credit rates](https://truelist.io/pricing?via=li-wen)

## What Truelist charges, plan by plan

| Plan | What you get | Price | Billing | Link |
| --- | --- | --- | --- | --- |
| Free | 100 validations including enhanced catch-all resolution, syntax/DNS/SMTP checks, 1 team member | $0 | Forever, no card | [Start free](https://truelist.io/pricing?via=li-wen) |
| Pay as you go | 1 credit per standard check with a definitive verdict, 3 credits per resolved catch-all, credits never expire | $1.40 per 1,000 up to 10K, sliding to $0.70 per 1,000 at 1M; 10K = $14, 100K = $90, 50K = $55 | Prepaid credits | [Buy credits](https://truelist.io/pricing?via=li-wen) |
| Unlimited, 12 months | Unlimited standard validations, 10,000 enhanced resolutions a month, deliverability monitoring (25 domains, 50 sending IPs), API, unlimited seats | $799/mo, $9,588 upfront | Annual, prepaid | [12-month pricing](https://truelist.io/pricing?via=li-wen) |
| Unlimited, 6 months | Same allowances | $899/mo, $5,394 upfront | 6 months, prepaid | [6-month pricing](https://truelist.io/pricing?via=li-wen) |
| Unlimited, 3 months | Same allowances | $999/mo, $2,997 upfront | Quarterly, prepaid | [3-month pricing](https://truelist.io/pricing?via=li-wen) |
| Deliverability monitoring | Standalone inbox and IP monitoring | $49/mo | Monthly | [Monitoring add-on](https://truelist.io/pricing?via=li-wen) |
| Enterprise | Unlimited plus SLA, SOC 2 Type II report, SAML/SSO, dedicated support, white labeling, custom throughput | From $2,000/mo | Custom | [Enterprise quote](https://truelist.io/pricing?via=li-wen) |

Two details in that table matter more than the rest. Standard validation is 1 credit; the enhanced catch-all check is 3 credits and runs only when the standard check returns "unknown", so you never pay the higher rate on a mailbox that was easy to confirm. And the flat Unlimited plan is sold as a 3, 6 or 12-month commitment billed upfront, with the monthly rate falling as the term gets longer.

## The real cost per 1,000 addresses

| List you are validating | Truelist | BounceBan |
| --- | --- | --- |
| 10,000 standard checks | $14 | $34 subscription / $40 pay-as-you-go |
| 100,000 standard checks | $90 | $255 subscription / $300 pay-as-you-go |
| 10,000 rows, every one catch-all and resolved | ~$42 (30,000 credits at $1.40) | $34 / $40 |
| 10,000 rows, 30% catch-all and resolved | ~$22 (16,000 credits at $1.40) | $34, assuming all 10,000 verify |
| 1,000,000 rows, every one catch-all and resolved | ~$2,100 (3 × $0.70) | ~$1,450 subscription / $1,700 pay-as-you-go |

BounceBan's billing unit is a successful verification, so a row that fails outright may cost nothing extra. Truelist has 1 credit per standard check regardless of the verdict, then 3 credits if it goes on to resolve an unknown. On a list that is 30% catch-all, the mixed cost lands near $22 per 10,000 rows, well below BounceBan's $34. On a list that is entirely catch-all, Truelist is the more expensive tool at both published rate points: $4.20 versus $3.40–$4.00 per 1,000 at the entry tier, and $2.10 versus $1.45–$1.70 at the million-volume tier.

The blended case is where most B2B lists sit. Most outbound lists include a mix: company domains, gateways, and a minority of accept-all domains that standard checks cannot confirm.

There is one more number worth running before you pick the flat plan. At Truelist's published credit rates, $9,588 a year in prepaid Unlimited only beats metered credits somewhere above roughly 700,000 to 1.1 million standard validations a month, depending on which rung of the ladder you would otherwise buy. The included 10,000 enhanced resolutions a month (about $250 a year at credit rates) and the $49/mo monitoring subscription trim that gap slightly, but the conclusion holds: unlimited is a very-high-volume purchase, not a mid-size one.

👉 [Check the credit ladder before deciding on Unlimited](https://truelist.io/pricing?via=li-wen)

## How each one handles catch-all domains

A catch-all domain accepts mail for any address at that domain, so an outside check cannot confirm whether a specific mailbox exists. Most verifiers return "risky" or "unknown" and stop there.

Truelist runs the enhanced check only on rows that came back unknown, charges 3 credits per resolved address, and includes an allowance of 10,000 enhanced resolutions a month on Unlimited plans. Its own comparison page claims Enhanced Validation "delivers up to 2x more accurate results" through heuristics and third-party cross-referencing. That is marketing copy, not a measured result.

BounceBan says it verifies catch-all addresses and addresses behind secure email gateways such as Mimecast and Proofpoint without sending an email, and bills 1 credit per successful verification. Its site claims it supports more than 90% of catch-all addresses at 97%+ accuracy; a third-party comparison summarizes the vendor's claim as resolving 85–95% of catch-all, greylisted and gateway-protected addresses, and calls it the most aggressive claim in the category.

No independent accuracy benchmark exists for either tool in the sources reviewed here, and none was run for this article. BounceBan's 85–95% is the vendor's own figure. Test both on the same sample of addresses you already know are live and dead before you buy a pack: 100 rows is enough to see which one resolves more of your domains correctly.

## Compliance, company age, and vendor risk

Truelist states SOC 2 Type II and ISO 27001 compliance, GDPR compliance, and TLS 1.2 or higher in transit. The SOC 2 report itself appears on the official plan list as an Enterprise feature, which is worth knowing if procurement will ask for the document rather than the badge.

BounceBan publishes GDPR and CCPA statements and no audit certification. Its headquarters are not published, and ownership and funding are not disclosed in the profiles reviewed.

Truelist is the younger company, founded in late 2024 and operating as a privately held, independently run US-based distributed team (company age as reported by third-party profiles, not confirmed on the vendor site). That is the real risk here, more than the product: a 12-month prepaid commitment to a young vendor is the shape of purchase that goes wrong if the company stumbles. Start on credits, watch a quarter of results, then consider Unlimited.

## Limits that only show up after you buy

**Truelist**

- Every pass is a fresh credit purchase. Credits don't expire, but re-cleaning the same list quarterly is a new bill each time.
- Unlimited caps enhanced catch-all resolutions at **10,000 a month**. If your monthly list is 100,000 rows and half of them are accept-all, the cap is the binding constraint, not the "unlimited" label.
- The cheapest Unlimited rate requires 12 months paid upfront ($9,588).
- 3 credits per resolved catch-all makes catch-all-heavy lists the one scenario where the cheaper-per-credit tool loses on price.

**BounceBan**

- No pack below 10,000 credits, so small teams testing the waters pay for volume they may not use.
- Free single-address checks are unlimited but run in a slower queue, and they are one at a time, which is painful for testing 100 rows.
- Sync is a separate subscription billed on unique emails verified per month, and that price is not published.
- The $34 entry price is the subscription rate; pay-as-you-go is $40 for the same 10,000 credits, a 15% difference.

👉 [See Truelist's free plan and credit pricing](https://truelist.io/pricing?via=li-wen)

## Which one fits your list

- **Mostly normal domains, occasional or one-off cleans:** Truelist pay-as-you-go. $14 per 10,000 with non-expiring credits is the lowest entry cost in this comparison, and the enhanced check is there when you need it.
- **Under 10,000 rows a month, heavily catch-all:** run the same 100 known addresses through both. If BounceBan resolves more of your rows correctly, its $34 pack is competitive with Truelist's $42 equivalent even at the entry tier.
- **More than ~700,000 standard validations a month, low catch-all share:** Truelist Unlimited starts to make sense on arithmetic, on a 12-month term.
- **High catch-all volume every month:** the 10,000 enhanced resolutions cap on Unlimited pushes you back to credits, so price the credit path first.
- **Clay, n8n or HubSpot sync workflows:** BounceBan ships native connectors for those, plus ChatGPT and Claude plugins. Truelist counters with an API, SDKs, an MCP server, a Chrome extension, Zapier and Make.
- **Procurement that wants an audit report:** Truelist, on the Enterprise plan.

## FAQ

**Can either tool actually tell you a catch-all address is valid?**
Both claim to. Truelist resolves many catch-all addresses with a 3-credit enhanced check; BounceBan claims 85–95% resolution of catch-all and gateway-protected addresses at 1 credit per success. Neither claim has independent verification, so your own sample decides it.

**Is the free plan enough to test?**
Truelist's free tier gives 100 validations including enhanced catch-all resolution, no card, which is enough to run a known-good/known-dead sample in one batch. BounceBan's free mode is unlimited single checks but slower and one address at a time.

**Monthly subscription or pay-as-you-go?**
BounceBan's subscription is 15% below its pay-as-you-go rate and credits roll over, so the subscription wins if you validate at all regularly. Truelist has no subscription below Unlimited; credits never expire, so buy the pack size that matches one clean.

**Do credits expire on either?**
No. Both roll unused credits over and neither expires them.

**Should I buy Truelist Unlimited?**
Only above roughly 700,000 to 1.1 million standard validations a month at published credit rates, and only after a quarter of credit-based use has shown the resolution rate holds on your data.

Before you pay, do two things: run 100 addresses you know are live and 100 you know are dead through both tools, and check whether your monthly catch-all volume clears the 10,000 enhanced resolutions included in Truelist's flat plan. Those two numbers decide which tool is cheaper for your list, and neither vendor's marketing page will tell you.

👉 [Start with 100 free validations on Truelist](https://truelist.io/pricing?via=li-wen)
