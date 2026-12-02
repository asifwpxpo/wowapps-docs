# Analytics

After setting up the bag shop, Maya wants to see whether customers notice the delivery messages. Analytics shows recorded views and interactions for her rules, including the Everyday Tote and Personalized Tote.

Open **WowETA → Analytics**. Analytics is included on Free.

## Read the dashboard

Start with **Performance Overview** for the rates, then look at **Total Counts** to see the numbers behind them. **Performance by Rules** shows activity for individual rules.

| Metric | What it tells you |
| --- | --- |
| Active Rules | Active rules represented in the analytics data |
| Single-Page Visits | Recorded product-page visits connected to ETA tracking, rather than all store traffic |
| Impressions | Recorded times the ETA widget was visible |
| Clicks | Recorded clicks inside the widget |
| Add to Cart | Recorded add-to-cart events |

![Analytics dashboard with total counts and rule performance highlighted](docs/woweta-analytics.svg)

*This example shows 5 visits, 5 impressions, 4 clicks and 2 add-to-cart events. A few events can make a large difference when the totals are this small.*

An inactive rule can still show activity from when it was active. Clicks and add-to-cart events aren’t completed purchases, and these figures don’t measure courier delivery performance.

## Understand the rates

The dashboard calculates each overall rate using visits:

- **Impression Rate:** impressions ÷ visits × 100
- **Click Through Rate:** clicks ÷ visits × 100
- **Add to Cart Rate:** add-to-cart events ÷ visits × 100

If there are no visits, the overall rates are 0%. Note that Click Through Rate uses visits, not impressions.

A new event can take up to two minutes to appear, so give the dashboard time to refresh.

## Compare activity over a known interval

Maya shortens the Everyday Tote message and wants to review activity over the next week. There’s no visible date-range filter, so she records the counts at the start and end of that period.

1. Note the time, rule status and starting counts.
2. Record the same counts at the end, allowing time for new activity to appear.
3. Subtract the starting counts from the ending counts.
4. Calculate the rate from those added events and visits. Don’t subtract the displayed percentages.

If Maya’s recorded visits went from 100 to 150, that would mean 50 new visits. If clicks went from 20 to 35, that would mean 15 new clicks. The click rate for that period is **15 ÷ 50 × 100 = 30%**. These are sample numbers, not the screenshot’s results.

Compare periods with similar traffic and note any theme, campaign or rule changes. The counts alone won’t tell you that a message caused more sales.

If counts reset or go down, start a new comparison. Your own tests and the way events are counted can affect totals. Ask [support](support.md) about unexpected numbers, and check the rule’s products and status in [ETA Rules](eta-rules.md).

## Get Support

If you need help with these settings, contact the WowApps team through the in-app help or chat option. See [Get Support](support.md) for what to include.
