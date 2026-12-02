# Country Rules

Claire wants her bags delivered to Australia. Maya uses Country Rules to add the extra delivery time for that destination, then checks whether either supplier needs a different adjustment.

Open **WowETA → Country Rules**. Shared country settings are available on Free.

Before adding a country, make sure it’s in your Shopify shipping settings. WowETA gets the country list from there. If a destination is missing, use **Manage Shipping Zones** to check it.

![Country Rules list with country delivery times highlighted](docs/woweta-country-list.svg)

*Use this list to manage the country adjustments shared across your store.*

## Add a country or worldwide rule

1. Click **Add Country**.
2. Choose **Worldwide** or **Specific Country** if both are offered. If you already have a Worldwide entry, the app goes straight to specific countries.
3. For a specific country, use **Search Country...** and select it from **Suggested Countries**.
4. Choose **Range** to enter **Minimum Days** and **Maximum Days**, or **Fixed** to enter one **Days** value.
5. Review the countries and click **Apply**.

Open a matching product and select the country to check its estimate. If you use Worldwide alongside specific countries, try both and check what appears before a country is selected.

These entries adjust delivery time. They don’t create shipping rates or make a destination available for orders in Shopify.

## Edit and organize country durations

Open a country’s row menu and choose **Edit**. Change the Range or Fixed values, then click **Update**. Use **Cancel** to leave them as they were.

![Country editor with Australia and its 5–10-day range highlighted](docs/woweta-country-editor.svg)

*This example shows Australia with 5–10 Days. Use the extra time that fits your delivery service.*

Use **Sort by** to arrange the list by **Country Name (A–Z)**, **Delivery Time (Low to High)** or **Delivery Time (High to Low)**. To remove an entry, choose **Delete** and review the confirmation.

## Show the country selector on a rule

Open the product rule and enable [Message Design → Show country selector](eta-rules/message-design.md#country-selector). The selector needs at least one shared or per-rule country entry.

Save and select a country on the product page. If the preview hasn’t updated, select the destination again. Check the message before a selection as well, especially if it includes the country name.

## Shared timing and paid rule settings

These settings have different jobs:

| Setting | What it does |
| --- | --- |
| Country Rules | Adds shared country delivery days; available on Free |
| Extra days by country in a rule | Sets different country days for that rule; requires a supported paid plan |
| Country visibility | Chooses where a rule’s message can appear; requires a supported paid plan |
| Delivery by postcode | Shows the message for included postcodes, with optional exclusions; requires a supported paid plan |

For example, your shared Australia entry might add 5–10 days. If one supplier needs only 2–4 extra days, put that value in its [Delivery Area settings](eta-rules/advanced/delivery-area.md#extra-days-by-country).

For that rule and country, the 2–4 days replace the shared 5–10 days. They still adjust the base delivery time; they don’t replace the whole estimate. Countries without a rule entry can use the shared value.

## Check the combined estimate

With Days-based timing, the country minimum and maximum are added to the delivery range. Working days, cutoff and holidays still affect the dates.

Country adjustments use Days. If your rule uses Hours, the combination can produce a much longer range than expected. Read [Understanding the calculation](eta-rules/preparation-and-delivery.md#understanding-the-calculation) and check the saved product page before using that estimate.

Try a normal working day and a date that crosses a weekend or holiday. If you also need local area matching, see [Delivery by postcode](eta-rules/advanced/delivery-area.md#delivery-by-postcode).

## Get Support

If you need help with these settings, contact the WowApps team through the in-app help or chat option. See [Get Support](support.md) for what to include.
