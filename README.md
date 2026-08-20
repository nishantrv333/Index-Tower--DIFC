# Index Tower, DIFC. A real estate investment analysis

An interactive dashboard that works out whether buying two office floors in Dubai's financial district would make money over ten years.

Built by Nishant Vatnal. Open `https://nishantrv333.github.io/Index-Tower--DIFC/` in any browser.

## The question I set out to answer

Dubai office rents have risen every year since 2021. Vacancy is low and the good buildings are full. That sounds like a market you want to buy into.

But rising rents also push prices up, and by 2026 buyers were accepting much lower yields than they used to. So the real question is not "is Dubai office doing well." It is this:

**If you bought a large office block in DIFC today, at the price the market is actually asking, would the money still work?**

That needs three things. A sensible view of what the space rents for. An honest view of what it costs to own. And a model that shows what happens when the assumptions turn out to be wrong.

## The building

Index Tower, in the Dubai International Financial Centre. It is a real building, 80 storeys, designed by Foster and Partners and finished in 2011. Offices sit on floors 5 to 29 and a typical floor is 21,528 sq ft.

The deal in this analysis is two floors. 43,056 sq ft of floor area, of which 36,600 sq ft is lettable once you take out the lifts, stairs and risers.

**The building is real. The purchase is not.** Index Tower is not on the market at this price, and the office space there is heavily subdivided, so assembling two whole floors might not be possible in practice. Treat it as a worked example that uses a real building for its size, its address and its rent level.

## What is in the dashboard

Seven tabs.

**Overview.** The price, the rent, the yield and the return, plus a note flagging the weakest part of the deal before you read anything else.

**Market.** Two charts covering five years. Office rents in Dubai and in DIFC, and how yields have moved over the same period.

**Model.** The main piece. Ten years of income and costs, built lease by lease rather than as one smooth growth line. Three sliders let you change rent growth, the yield you sell at, and the interest rate when the loan is refinanced in year six. Everything updates as you drag. There is also a button that opens the formulas behind every line, so nothing is taken on faith.

**Comparables.** What similar space rents and sells for nearby, and an explanation of why rent evidence is stronger than price evidence in this particular market.

**Verdict.** The answer written out in plain words, including what has to go right and what would sink it.

**Data used.** Every source, tagged either reported or estimated.

**Analyst.** Who built it, with a CV you can open and print.

## Why the model works lease by lease

Most simple property models raise the rent by a fixed percentage every year. Real buildings do not behave like that.

A tenant signs a lease at a fixed rent and pays that rent until the lease ends, no matter what the market does. When the lease ends, three things happen. The space might sit empty for a while. The new tenant usually gets a few months free. And the owner pays agents, lawyers and a contribution to the tenant's fit out.

So this model tracks six suites separately, each with its own rent and its own end date. When a lease ends, the space goes through a void, a rent free period and a letting fee, then comes back at the market rent on a new three year term.

The result is an income line with teeth in it rather than a smooth curve. Two of the ten years are noticeably worse than the rest, because more than half the space falls due for renewal in both of them. That pattern is the single most useful thing in the whole analysis, and a straight line model would have hidden it completely.

## What the numbers say

At the base case, with 5% rent growth and a 6.5% exit yield:

| Measure | Result |
| :--- | :--- |
| Purchase price | AED 215.3m, or AED 5,000 per sq ft |
| All in cost with fees | AED 231.4m |
| Rent passing | AED 429 per lettable sq ft |
| Market rent | AED 440 per lettable sq ft |
| Average lease left to run | 3.8 years |
| Yield on cost | 5.86% |
| Return on equity over ten years | 12.7% a year |
| Return if bought without a loan | 10.1% a year |
| Money back over money in | 2.89 times |

The short version. It is a fair buy, not a bargain. The rent is set carefully rather than optimistically, and there is a little room to grow before the market has to do anything.

The weak point is the gap between what the building earns and what the loan costs. 5.86% against 5.5% is 36 basis points, and in the years when leases expire the letting costs swallow it. Anyone buying this is being paid in growth, not in income, and the dashboard says so on the front page rather than burying it.

## Where the numbers come from

Market data comes from published reports by Savills and CBRE, from DIFC market briefings, from building facts published by Cushman and Wakefield, and from listed rents and prices on Bayut and Property Finder. A reported deal at Burj Daman gives the closest thing to a true comparable, because it is the only large tenanted block in DIFC with a public rent figure.

Everything I built myself is labelled. The purchase price, the rent roll, the running costs, the loan terms and every cash flow figure are my own estimates. So are the rent and yield figures before 2026, which are worked backwards from published growth rates.

The dashboard tags each source green for reported and gold for estimated, and the comparables tables do the same. If a number is mine, the page says so.

One detail worth calling out. DIFC is not under the Dubai Land Department. It has its own registrar and its own property law, and the transfer fee is 5% rather than the 4% that applies elsewhere in Dubai. It also means DLD transaction data does not cover the district at all, which is why there is so little public price evidence and why the pricing here is built from income instead.

## How to run it

There is nothing to install and nothing to build.

1. Download `index-tower-difc-investment-analysis.html`
2. Open it in a browser

It needs an internet connection the first time, because the charts and the fonts load from a CDN. Everything else, including the photo, is inside the single file.

## Built with

Plain HTML, CSS and JavaScript. Chart.js for the charts. No frameworks and no build step, because a single file that opens anywhere is more useful than something that needs setting up.

## What I would do next

If this were a live deal rather than a work sample, the next steps would be reading the actual leases, checking tenant credit, and confirming how much of the service charge each lease really passes on to the tenant. That last one is the assumption I would most like to replace with a fact.

## Contact

Nishant Vatnal

* LinkedIn: https://www.linkedin.com/in/nishant-vatnal-9b3006285
* GitHub: https://github.com/nishantrv333
* Email: nishantrv333@gmail.com

Prepared as a work sample. Not investment advice.
