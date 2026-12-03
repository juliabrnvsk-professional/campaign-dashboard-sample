<img width="1800" height="873" alt="image" src="https://github.com/user-attachments/assets/4db342d6-e19f-4c5a-a957-db5b3ac570b8" /># Campaign Results Dashboard: a customer success reporting sample

An interactive dashboard that turns raw campaign data into a quarterly business review for an enterprise B2B client. It answers the three questions a client's marketing leaders ask most:

1. **Did we reach the right people?** Lead volume, seniority, industries and top accounts.
2. **Which accounts are ready to buy?** Buying-intent stages and a prioritised follow-up list for the sales team.
3. **Did last quarter's recommendations work?** A Q3 vs Q2 read-out with a clear verdict and next step for each recommendation.

**[View the live dashboard](https://juliabrnvsk-professional.github.io/campaign-dashboard-sample/)**

> **All data is synthetic.** The client ("Northwind Resilience"), companies, leads, content assets and numbers are randomly generated. The page recreates the structure of a dashboard I built for a real client, without any real client data.

---

## Why I built it

As a Senior Client Success Manager, I run Executive Business Reviews with my clients' marketing and sales leaders. Before this dashboard, a quarterly report like this took around **14–16 hours of work, spread over about a week and a half**, to pull together from lead files, email click-through reports, asset performance data and intent scores.

That delay had a real commercial cost. Reports were presented at the very end of the quarter or the start of the next one, often after the client had already made budget decisions for the coming quarter based on previous performance. We were always just about missing that window.

## The impact

| | Before | Now |
|---|---|---|
| **Time to build the report** | 14–16 hours over about 1.5 weeks | **20–30 minutes**, including reviews and adjustments |
| **When the client sees results** | After quarter end, often after budgets were set | **Live, as campaigns reach completion**, with preliminary numbers before quarter end |
| **Data quality checks** | Issues found while building charts, late in the process | **Issues flagged up front** and checked with the delivery team before the report is built |

Because the report is now ready as the campaign finishes, we can:

- **Share preliminary results before budget decisions are made**, which helps retain and grow the client's budget.
- **Collect client feedback promptly** and apply it to the next quarter's campaigns.
- **Optimise future campaigns faster**, based on what is working now rather than what worked last quarter.

## What it shows

| Section | What it answers |
|---|---|
| **Campaign overview** | Leads delivered, share of Director-level buyers and change against last quarter |
| **Delivery and audience** | Which programs, regions, industries and company sizes the leads came from, and how senior they were |
| **Content engagement** | Email click-through rates and asset performance: which content assets got the most opens and clicks, grouped by theme (Technical, Cost Avoidance, Cost Savings, Upside Enablement) |
| **Account buying intent** | How many leads come from accounts actively researching a purchase, plus a priority list for sales follow-up |
| **Strategy read-out** | Whether each of last quarter's recommendations was delivered, with the evidence and a next step |

Every chart can be filtered by region, program, job level, industry, company size and touch type, and clicking a bar filters the whole page.

## How I built it with AI

I used **Claude** as a working partner throughout:

- **Data quality and QA:** combining lead files, email click-through reports, asset performance and intent data, and flagging anything that doesn't add up (missing fields, duplicates, mismatched totals). We cross-check these with the delivery team *before* building the report, instead of discovering them halfway through building charts. This has removed errors from the final report.
- **Design:** the dashboard layout was agreed together as a team, then adjusted to the company's brand guidelines. (This public sample uses neutral styling instead.)
- **Build:** generating the HTML and JavaScript, then reviewing and adjusting it until the numbers matched the source data.
- **Insight:** drafting the strategy read-out, which I then edit based on what I know about the client's goals.

The AI does the heavy lifting; I decide which questions matter, check the numbers and shape the recommendations.

## Running it

It's a single HTML file with no dependencies. Open `index.html` in a browser, or enable **GitHub Pages** on this repository to get a shareable link.

## About me

Senior Client Success Manager with 14+ years in enterprise client services, managing B2B software, cybersecurity and cloud accounts.
[LinkedIn](https://linkedin.com/in/julianoska)
