# Tally Forms pros and cons: Is the free plan really unlimited, when does Pro start to pay off, and what does a year actually cost? (Free vs Pro vs Business)

Tally's free plan gives you unlimited forms and unlimited submissions, and it throws in conditional logic, calculations, Stripe payments, signatures and file uploads. The ceiling is a published fair use policy: roughly 50,000 submissions a month, 100 GB of uploads a month, 500 GB of total storage or 50,000 notification emails a month, sustained for three to four consecutive months. Pro costs **$29 a month, or $290 a year** (about $24 a month when billed yearly) and adds white-labelling, a custom domain and unlimited team members. Business costs **$89 a month, or $890 a year** (about $74 a month when billed yearly) and adds automatic data deletion, respondent email verification and 90-day version history.

What follows is what each plan actually changes, where the free tier genuinely stops, and the costs that most comparisons leave out.

> **Quick verdict**
> - **Most people should stay on Free.** Newsletters, event signups, job applications, customer surveys and internal requests rarely come near 50,000 submissions a month.
> - **Move to Pro** when you need the Tally badge gone, a custom domain, a shared team workspace with unlimited members, partial submissions, custom CSS, drop-off analytics or uploads larger than 10 MB per file.
> - **Business only makes sense** if you need submissions deleted automatically after a set period, verified respondent emails, or 90 days of version history.
>
> 👉 [See all three plans and current prices on Tally](https://tally.cello.so/WVJISjtLWDg)

## All three Tally plans side by side

| Plan | What actually changes | Price | Billing | Get it |
| --- | --- | --- | --- | --- |
| **Free** | Unlimited forms and submissions under fair use; logic, calculations, Stripe payments, signatures, 10 MB per file uploads; 45+ languages; Google Sheets, Notion, Airtable, Zapier, Make and webhooks; API; "Made with Tally" badge | $0 | No time limit | [Start free](https://tally.cello.so/WVJISjtLWDg) |
| **Pro** | Removes branding; custom domain; unlimited team members in one workspace; partial submissions; custom CSS; emails to respondents; drop-off analytics; no file size limit; GA4 and Meta Pixel | $29/month, or $290/year (≈$24/month billed yearly) | Monthly or yearly | [Get Pro](https://tally.cello.so/WVJISjtLWDg) |
| **Business** | Everything in Pro plus automatic per-form data deletion, respondent email verification and 90-day version history | $89/month, or $890/year (≈$74/month billed yearly) | Monthly or yearly | [Get Business](https://tally.cello.so/WVJISjtLWDg) |

Prices move; confirm the number on the checkout page before you pay. Tally's help centre and older third-party reviews still quote $29/$89 as if they were the only figures, while several 2026 reviews quote $24/$74 as monthly prices. The $24 and $74 are the yearly-billed monthly equivalents: $290 ÷ 12 ≈ $24.17 and $890 ÷ 12 ≈ $74.17.

## The pros, with the numbers behind them

**1. The free tier's limit is written down, in numbers.** Tally's Fair Use Policy, checked on 24 November 2026, describes extensive use as around 50,000 submissions a month, 100 GB of uploads a month, 500 GB of total storage or 50,000 notification emails a month. Occasional spikes are fine; Tally says it steps in when high volume lasts three to four consecutive months. Compare that with Typeform's free plan, which allows 10 responses a month, and the difference in kind is obvious: you can run a real project on Tally free and never think about the counter.

**2. Card payments cost you nothing extra.** You collect through Stripe, and Tally adds no fee on top of Stripe's own pricing. One-time payments, donations, event tickets and product orders all work on the free plan.

**3. Webhooks are free on every plan.** Each submission fires a JSON POST containing an event ID, the form and submission IDs, and every field's key, label, type and value. You can attach a signing secret, which adds a `Tally-Signature` header (the docs verify it as a base64 HMAC-SHA256 of the payload), plus custom HTTP headers. Your endpoint has 10 seconds to return a 2XX; failed deliveries retry up to five times (5 minutes, 30 minutes, 1 hour, 6 hours, 1 day), and you get an events log per webhook. This is the escape hatch that makes the smaller integration list survivable.

**4. Thirty-one integrations and a free API.** The integrations page names 9 direct integrations (Google Sheets, Notion, Coda, Airtable, Slack, Discord, Linear, Attio, webhooks), 8 automation platforms (Zapier, Make, n8n, IFTTT, Pipedream, Integrately, ApiX-Drive, Pluga), GA4 and Meta Pixel on Pro, the API, 8 embed targets and 3 AI tools including a Claude and a ChatGPT connector. The API runs at 100 requests a minute and can read, list and delete submissions, but not create them.

**5. It ships fast without repricing.** At least 19 dated updates landed between 18 November 2025 and 30 October 2026, including page-level show/hide logic (3 March 2026), PDF export of submissions (28 April 2026), Tally AI for all users and one-click Typeform import (8 July 2026), importing forms from PDF, images, JSON, CSV and Markdown (4 August 2026), and the ChatGPT and Claude connectors (27 August 2026). None of those entries came with a price change.

**6. Pro is priced per organisation, not per seat.** Unlimited team members are included, so a 5-person team pays $58 per person per year and a 20-person team $14.50. Teams that share forms should compare Tally's flat $290 against per-seat tools before anything else.

**7. Reviews are strong where it matters.** Capterra shows 4.9/5 from 43 reviews with ease of use and customer service both at 4.9, and TrustRadius 8.5/10 from 41 ratings, both checked on 24 November 2026. On G2, the recurring praise themes are the generous free tier (39 mentions) and the clean, modern interface (38 mentions).

## The cons, including the ones in the fine print

**1. Exceeding fair use means a custom plan with no published price.** Tally proposes a quarterly-billed plan that sits on top of your subscription. It says it gives you time to migrate if you decline, which is decent, but you will be negotiating after you already depend on the tool. Know your monthly volume before you build.

**2. No SOC 2, ISO 27001 or HIPAA certification is published for Tally itself.** The DPA, dated 9 September 2024, says Tally reviews its subprocessors' ISO 27001 or SOC 2 reports where available; it does not claim certification for Tally. There is also no SSO/SAML. If procurement requires any of these, treat Tally as unconfirmed and plan accordingly.

**3. Free uploads cap at 10 MB per file.** File count is unlimited, so a portfolio or document-collection form is fine, but video, design files or scanned PDFs will hit the wall. Pro and Business remove the size limit.

**4. The layout is locked to a single column.** Fields cannot sit side by side. G2 reviewers raise layout fiddliness 7 times, mostly around columns, repeated blocks and page height. If you want pixel-level control without writing custom CSS, this is the wrong tool.

**5. Complex logic gets hard to maintain.** Conditional logic and calculations draw 10 critical mentions on G2, and 10 more for the learning curve on advanced features. One reviewer puts it plainly: "more advanced logic can get manual pretty quickly." Another: "If you're not tech savvy, it can be time consuming." Simple branching is fast; a 40-field application with calculated scores is not.

**6. Copying a form drops its integration settings.** Native integrations draw 9 mentions as a gap, and reviewers note that duplicated forms lose their connections. Partial submissions also cannot be pushed to Google Sheets, which undercuts the main reason to buy Pro for a long lead form.

**7. No recurring payments.** Stripe one-off charges only. If you sell a subscription, Tally cannot be your checkout.

**8. No free trial and no refunds.** Tally states there is no trial, and no refunds except in the case of a prolonged technical outage. Liability is capped at three months of fees. The free plan is the trial; use it before paying.

**9. One paid subscription covers one organisation.** Running ten client brands off a single Pro account breaks the terms. Agencies serving multiple clients need a plan per client or a different arrangement.

**10. Spam protection is thin.** You get a reCAPTCHA v2 block. Email verification exists only on Business, and no other spam filtering is documented.

## What a year of Tally actually costs

Paying yearly is worth two months on both paid tiers:

| Plan | Monthly billing | Yearly billing | Saving |
| --- | --- | --- | --- |
| Pro | $29 × 12 = $348 | $290 | $58 |
| Business | $89 × 12 = $1,068 | $890 | $178 |

Put against the alternatives, the shape of the market gets clearer:

| Tool | Entry paid plan | What you get | Team cost |
| --- | --- | --- | --- |
| Tally Pro | $290/year | Unlimited forms and submissions, unlimited team members, custom domain, no branding | Flat, per organisation |
| Typeform Basic | $28/month billed yearly ($39 monthly) | 100 responses a month, 1 user | Typeform Business is $91/month billed yearly for 5 seats and 10,000 responses |
| Jotform Bronze | $34/month billed yearly ($39 monthly) | 1,000 submissions a month, 1 user | 20 users requires Enterprise, no public price |
| Google Forms | Free with a Google account | Unlimited responses and team editing | Free |

Tally is cheaper than Typeform at every usage tier, and the gap widens with team size because Tally does not charge per seat. Jotform's $34 buys 1,000 submissions and a single user; Tally's $290 a year buys unlimited submissions and unlimited users, which is a different category of purchase. Google Forms stays free forever, but its logic is linear, it cannot show or hide fields dynamically on the same page, it has no built-in payments and it cannot be white-labelled. Internal polls are fine there; customer-facing forms are not.

One caveat on Typeform: its pricing page has carried two different rate tables at once, so verify which one applies before comparing.

👉 [Check Tally's current Pro and Business pricing before you commit](https://tally.cello.so/WVJISjtLWDg)

## Who should not buy Tally

- **Anyone selling subscriptions.** No recurring payments, full stop.
- **Agencies wanting one account for many client brands.** The paid plan is tied to a single organisation, and sharing it across clients can get the account suspended.
- **Teams whose procurement demands SOC 2, ISO 27001, HIPAA or SSO.** None is published, and there is nothing to send a security questionnaire beyond the DPA and GDPR page.
- **Designers who need multi-column layouts** and do not want to maintain custom CSS, which is a Pro feature anyway.
- **Anyone consistently above roughly 50,000 submissions a month** for months at a time. You will end up on a negotiated quarterly plan with no listed price.
- **People who need a backend rather than a builder.** Tally hosts the form. It is not an HTML form endpoint you self-host.

## FAQ

**Does the free plan have a submission cap?**
No hard cap. The Fair Use Policy gives examples of extensive use (about 50,000 submissions a month, 100 GB of uploads, 500 GB of storage, 50,000 notification emails) and looks at sustained volume over three to four months. Short campaigns that spike and settle are fine.

**Is the yearly discount really two months?**
Yes, on both tiers. Pro at $290 against $348 monthly saves $58, roughly two months at $29. Business at $890 against $1,068 saves $178, roughly two months at $89.

**Can I get a refund or a trial?**
No trial, and no refunds except for a prolonged technical outage. Test on the free plan first.

**Where is my data stored?**
In Europe, on Google Cloud in Belgium, with Cloudflare in front. Data is encrypted in transit and at rest, and the GDPR page lists 15 subprocessors. Deleted data leaves backups within 90 days. Account data is kept 90 days after deletion, payment records 7 years and usage data 2 years. Belgian law applies, with Ghent courts and the Belgian Data Protection Authority as the complaint route.

**Does Tally have SOC 2 or ISO 27001?**
Not published. Its DPA says it reviews its subprocessors' ISO 27001 and SOC 2 Type II reports; that is not the same as holding them.

**Can I collect recurring payments?**
No. Stripe one-off payments only, with no markup from Tally.

**How many people can I add to Pro?**
Unlimited, inside one organisation.

## How to decide

- **Running signups, surveys, applications or internal forms under 50,000 submissions a month → stay on Free.** You lose nothing that a normal project needs.
- **Need your branding, your domain, a shared workspace or partial submissions → Pro at $290 a year.** At 5 people that is $58 per person per year, less than most per-seat tools charge for a single month.
- **Handling sensitive data with a retention rule, or need verified emails and version history → Business at $890 a year.**
- **Selling subscriptions, serving many client brands from one account, or facing a SOC 2 requirement → look elsewhere.** No plan fixes those.

Two things to confirm before you pay: the price shown at checkout (Tally's help pages and third-party reviews still disagree on whether $29 or $24 is "the" monthly figure, and only the checkout page is authoritative), and your own monthly submission volume against the fair use thresholds, so a quarterly custom plan never arrives as a surprise.

👉 [Start on Tally's free plan, then upgrade to Pro or Business only when you need to](https://tally.cello.so/WVJISjtLWDg)
